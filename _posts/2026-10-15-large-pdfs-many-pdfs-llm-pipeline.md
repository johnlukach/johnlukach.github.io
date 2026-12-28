---
layout: post
title: "BuildIt #4 - Large PDFs, Many PDFs: LLM Pipeline"
author: "John Lukach"
tags: [aws, bedrock, lambda, llm, pdf-processing, document-processing]
---

I wanted shorter AWS study notes, but I did not want them to lose a default, limit, exception, or security condition. I built [lostmedium/alexandria](https://github.com/lostmedium/alexandria) to collect and process AWS PDF documentation, and it now produces Markdown chapters for `lostmedium/papyrus`, which is not publicly accessible.

The LLM does the editing. Alexandria handles the work around it: downloading PDFs, splitting and converting them, dividing the text into chunks, tracking jobs, retrying failures, reviewing the edits, and putting the chapters back together.

## Where the Pipeline Starts

The PDF catalog is a DynamoDB table. Records can point to RSS feeds or wait for a manual download request. The downloader runs once a day at 00:00 UTC.

For RSS records, it compares the latest feed date and PDF hash with the stored values. Unchanged PDFs are ignored. Changed PDFs are cleaned up and downloaded again. Manual records use a `download_pending` flag.

The download is only the first step. A PDF is split into parts, converted to Markdown, and split into chunks before Nova sees it.

## Preparing PDFs

The splitter creates parts of no more than 25 pages. It removes image payloads from the temporary PDF so large images do not make conversion fragile; searchable text and vector elements remain.

PyMuPDF and `pymupdf4llm` convert each part to Markdown. Each part can convert and chunk while the splitter continues with later parts. The process has separate DynamoDB leases for parts and source PDFs, which keeps duplicate S3 events and old PDF versions from publishing stale work.

Alexandria also caches successful conversions. A cached conversion is selected using the PDF-part bytes and extraction settings. This is a real benefit when processing the same source, but it is not a shortcut around the rest of the pipeline: the cache hit still produces generation-specific Markdown and provenance.

Each processing Lambda has a 15-minute timeout and 10 GiB of temporary storage. A 25-page part can still be too complex to finish. Image-only PDFs may produce little or no text.

## Chunking and Staging

Markdown chunks aim for 15,000 characters. Alexandria splits at headings, paragraphs, lines, and, as a last resort, individual character ranges. Tables and code blocks stay intact when they fit.

Every chunk carries its source key, PDF revision, processing generation, part number, document title, section, and chunk position. Continuation chunks repeat the section heading. The chunk hash includes the provenance text, so changing the metadata changes the chunk.

Character limits do not tell me the token count or the model's response size. For that reason, analysis rejects source chunks larger than 100,000 UTF-8 bytes.

Staging waits until every expected part has chunked successfully. It copies the chunks and publishes a manifest containing exact S3 version IDs and SHA-256 hashes. Later stages do not trust a bucket listing. They read the manifest and verify the exact chunk they were given.

## What Nova Keeps

The [analysis prompt](https://github.com/lostmedium/alexandria/blob/main/transfer/transfer.py) asks Nova 2 Lite to write concise AWS foundation notes. It should keep permissions, prerequisites, defaults, limits, exceptions, failure behavior, security conditions, trade-offs, and useful examples.

It should remove table-of-contents fragments, console navigation, marketing language, document history, and repeated instructions. Exact names, values, units, negations, and required sequences stay. Nova should not use facts outside the chunk or fill in text missing at a chunk boundary.

The response format is deliberately strict. Alexandria rejects:

- Truncated output
- Missing or malformed response markers
- H1 and H2 headings
- Setext headings
- Unclosed code fences
- Responses that do not preserve the source order

A recognized Markdown fence around the whole response is removed. A successful result is saved with the source hash, prompt hash, model ID, and output hash.

This validation catches formatting and response failures. It cannot prove that Nova kept every important detail or that it preserved the meaning. I still have to compare representative results with the source.

## Batch and Flex

Chunks are grouped by PDF. Complete groups of 100 use Bedrock batch inference. The remaining 0–99 chunks use Flex.

The same prompt and validation are used for both modes. Batch jobs run asynchronously and are checked every five minutes. Flex chunks go through SQS workers.

Transfer reuses current analyses and exact content caches. If a chunk, prompt, or model has not changed, it does not send the same work to Nova again.

The queue and tracking records matter here. A batch result or Flex response can fail after the PDF has already split and staged. Alexandria records the failure, preserves the staged source, and lets me retry the affected chunks without reprocessing the whole PDF.

## A Second Nova Pass

Analysis is not the final check. A separate review pass gives Nova the exact staged source and the analyzed draft.

The reviewer compares the notes with the source and reports unresolved material issues. It uses Nova 2 Lite in batch or Flex mode, with medium extended thinking for the primary review. Reported issues get an additional issue-resolution check.

The reviewer can split a truncated response and retry the missing review part with Flex. It can continue a response that omitted only the issues section. If that continuation is incomplete, the draft is retained with a human-review warning instead of being silently published as complete.

The issue report is published even if the Markdown itself remains usable. The output process marks unresolved issues around the relevant text. When a quote cannot be found safely, it marks the whole chunk instead.

Review is an extra check, not proof that the notes are correct. PDF extraction can miss text, and Nova can miss or misunderstand a problem.

## Assembly and Upload

After every chunk has a current review, Alexandria verifies the entire reviewed manifest and starts assembly.

The assembler reads exact chunk versions, verifies SHA-256 hashes, sorts chunks by PDF part and chunk number, and adds the chapter title from the DynamoDB PDF record. It writes one Markdown file per source PDF.

It does not run another model pass or combine findings across documents.

The output stack can upload chapters to `lostmedium/papyrus`. The upload Lambda reads a fine-grained GitHub token from Secrets Manager. A source key such as `guides/My guide.pdf` becomes `scrolls/guides/My guide.pdf.md`.

The upload also updates the destination README. PDF names are grouped by their catalog topic and alphabetically sorted. DynamoDB is queried rather than scanned, and unchanged chapters and README content are skipped.

## Running It

The CDK app deploys to `us-east-2` with the `lukach` bootstrap qualifier. I use Python 3.14, the AWS CDK CLI, AWS credentials, and Docker:

```bash
python3.14 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
cdk deploy \
  AlexandriaDynamodbStack AlexandriaCoordinationStack \
  AlexandriaDownloadStack AlexandriaProcessingStack \
  AlexandriaCleanupStack AlexandriaStagingStack \
  AlexandriaTransferStack AlexandriaReviewStack \
  AlexandriaOutputStack AlexandriaUploadStack
```

Before producing output, I replace the `alexandria/github-token` placeholder in Secrets Manager. The token needs Contents read/write access to the destination repository.

The [repository README](https://github.com/lostmedium/alexandria#readme) has the PDF catalog format, stack outputs, manual invocation examples, quota settings, and recovery commands.

## The Parts that Still Need Watching

Nova 2 Lite analysis and review cost real money. Review, issue checks, retries, split repairs, and continuation requests can add to that cost. AWS budgets and CloudWatch logs help me watch usage, but they are not a spending limit.

I also monitor the dead-letter queues and Lambda logs. The most important failure modes are:

- A PDF times out or fails to extract
- A staged PDF has missing chunks
- A batch or Flex result never arrives
- A queue message expires before recovery
- An old PDF version publishes work after a replacement
- A source is rate-limited or content-filtered
- Assembly partially updates the collection

Alexandria gives me checkpoints and exact versions, but it cannot turn PDF processing into a completely unattended promise. I check the failures, inspect representative notes against the source, and review the final issue reports before using the output.
