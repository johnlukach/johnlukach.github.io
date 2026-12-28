---
layout: post
title: "BuildIt #2 - Open Source Intelligence Monitoring"
author: "John Lukach"
tags: dns domain osint
---

Today I launched the third edition of OSINT Monitoring, focused on watchlist-based domain monitoring through a web interface with email alerts.

**Update:** This post documents the service as it existed at launch. The former `osint.4n6ir.com` site is no longer available, and the screenshots, instructions, email details, and implementation below are historical. The current OSINT project is at [johnlukach/osint](https://github.com/johnlukach/osint), with a public [OSINT API](https://api.lukach.io/osint).

This project started as Project Caretaker in August 2023, with a second edition in December 2025. The goal has stayed the same: make monitoring transparent and practical without hiding how results are produced.

Here is the sign-in and review flow from that release.

[![landing page](/images/2026/05/31/1-landing-page.png)](/images/2026/05/31/1-landing-page.png)

The flow started at `osint.4n6ir.com` with **Sign In**.

[![email address](/images/2026/05/31/2-email-address.png)](/images/2026/05/31/2-email-address.png)

Enter your **Email Address**. Depending on account status, you can continue sign-in or complete account creation.

[![verification code](/images/2026/05/31/3-verification-code.png)](/images/2026/05/31/3-verification-code.png)

If this is a new account, enter the **Verification Code** sent to that address.

[![sign in code](/images/2026/05/31/4-sign-in-code.png)](/images/2026/05/31/4-sign-in-code.png)

Enter the one-time **Sign-In Code** to complete authentication.

Login and account verification codes are sent from **hello@4n6ir.com**.

[![home page](/images/2026/05/31/5-home-page.png)](/images/2026/05/31/5-home-page.png)

After sign-in, the **Home View** lets you add or remove domains in your watchlist.

[![submission successful](/images/2026/05/31/6-submission-successful.png)](/images/2026/05/31/6-submission-successful.png)

Each submission returns a result page confirming success or explaining the validation issue.

[![populated home page](/images/2026/05/31/7-populated-home-page.png)](/images/2026/05/31/7-populated-home-page.png)

Back on **Home View**, the domain appears under **Watchlist**. If there are priority findings, the watchlist entry is emphasized.

In the top-right toolbar:

- **? (Help)** opens the in-app step guide.
- **↺ (Refresh)** reloads the current view and requests fresh data.
- **X (Log Out)** ends the session and returns you to sign-in.

[![domain view](/images/2026/05/31/8-domain-view.png)](/images/2026/05/31/8-domain-view.png)

Open the domain to inspect grouped findings. In this release, everyone gets **Suspect Domains -> Open Source Intelligence**.

Exact SLD matches are highlighted in red, and permutation-driven matches are highlighted in orange.

[![domain view expanded](/images/2026/05/31/9-domain-view-expanded.png)](/images/2026/05/31/9-domain-view-expanded.png)

Expanded sections show matching domains with source attribution, so you can quickly review where each signal came from.

[![permutations view](/images/2026/05/31/10-permutations-view.png)](/images/2026/05/31/10-permutations-view.png)

The **Permutations View** shows generated variations and lets you enable or disable each one. Entries include domain and source counts to help tune noise.

One practical note: these are signals for review, not automatic proof of malicious activity. Feeds also refresh throughout the day, so very recent changes may take time to appear.

## How alerts are sent

Digest email is driven by DynamoDB stream **INSERT** events. In plain terms: when a new object is created in the `osint` table, it is added to digest processing. Updates to existing objects are not treated as new digest events.

Digest output is sent as a numbered list, and domain lines are defanged in email body text (for example, `4n6ir.com` becomes `4n6ir[.]com`).

Digest emails were sent from **hello@4n6ir.com** as plain text. At the time, required service emails included sign-in codes and alert digest messages.

## Run timing and first run behavior

When you add a domain to your watchlist, the platform checks the state record for that domain and user.

- If there is no state record for today, it queues a search immediately.
- If it already ran today, it waits for the scheduled daily run.

The daily fan-out job runs at **01:20 UTC** and re-queues tracked domains.

## Permutation threshold behavior

Each account has a **threshold** value. During search, every enabled permutation tracks cumulative unique-domain matches.

- If `unique_domains > threshold` (strictly greater than), that permutation is automatically switched to **OFF**.
- The query is re-run without that permutation so noisy terms do not keep polluting results.

This is why some permutations may appear disabled after processing, even if you initially left them on.

## Original quick start checklist

The original checklist was:

1. Sign in with your email and complete the one-time code flow.
2. Add one base domain per entry (`4n6ir.com`, not subdomains).
3. Check your profile values in the UI (`Sponsor`, `Monitors`, `Threshold`).
4. Stay within your monitor count limit when adding domains.
5. Open each domain and review **Suspect Domains -> Open Source Intelligence** first.
6. Use **Permutations View** to disable obvious noise terms manually.
7. Watch for digest emails with defanged domain entries.

Critical note:

- Basic usage should focus on watchlist hygiene (good base domains, threshold tuned, noisy permutations off).
