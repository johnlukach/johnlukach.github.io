---
layout: post
title: "BuildIt #7 - Protecting Public Cognito Forms"
author: "John Lukach"
tags: [aws, cognito, waf, customer-identity, bot-protection, ses]
---

In [the last post](https://blog.lukach.io/2026/11/27/highly-available-customer-identity.html), I built a customer identity service with Cognito. Self-registration was open, and I had not configured WAF or rate limiting.

The public forms were receiving more than 10,000 bot requests a week and producing over 200 sign-ups. Many never verified their email, but a successful sign-up can count toward Cognito's monthly active user (MAU) bill, even if the unconfirmed account is deleted later.

I updated the [Cognito project](https://github.com/4n6ir/cognito) to filter requests before they reach the primary pool and clean up unconfirmed accounts. I also added a management interface so I don't have to use the AWS console or CLI for routine work.

## Filtering requests

The primary user pool now has a regional AWS WAF Web ACL. Attaching it to the pool covers its app clients, not just one application's login page.

The ACL uses a few rules:

* AWS's IP reputation list checks sign-up and confirmation-code resend requests.
* Separate rate rules limit sign-ups and confirmation-code resends to approximately 10 requests per source IP in five minutes. Each combines Managed Login and Cognito API traffic.
* Bot Control inspects primary-pool traffic. The anonymous-IP managed rule group only counts matches, so a VPN or hosting-provider address is not blocked for that reason alone.
* CAPTCHA applies to HTML page loads of `/login` and `/signup` on the authentication domain.

The limits have gaps. AWS enforces rate rules approximately, and bots can stay under a per-IP limit by slowing down or using multiple addresses. Users behind a shared network can hit the same limit. The CAPTCHA covers page loads, not sign-up POSTs or API requests, so a script can skip it. Bot Control can also block legitimate clients.

Managed Login's TOTP setup also needs care. Its SDK calls can look like bot traffic, so `AssociateSoftwareToken` and `VerifySoftwareToken` are excluded from Bot Control. Broad CAPTCHA rules can break enrollment. Test the full sign-up, login, and MFA setup flows with real clients; AWS describes the constraints in its [Cognito WAF documentation](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-waf.html).

The ACL is only on the primary pool. Requests routed to the read-only replica during failover are not covered. WAF metrics and selected block, count, and CAPTCHA logs show how the rules are behaving, but not every abusive request they miss.

## Cleaning up unconfirmed users

An hourly Lambda lists unconfirmed users in the primary pool. If a registration is at least an hour old, the function disables the user, records available sign-up events, and deletes the account. Depending on when someone registered, the account will usually be removed one to two hours later.

Deleting the account does not undo the MAU usage from the sign-up. The job uses `ListUsers` rather than `AdminGetUser`, which can itself make a user active for billing. AWS explains the distinction in its [cost guidance](https://docs.aws.amazon.com/cognito/latest/developerguide/tracking-cost-managing.html).

The short window has a cost for real users too. Someone who takes too long to confirm may have to register again, and that new registration can create another billable identity. `ListUsers` is eventually consistent, so cleanup can also race with a recent confirmation.

## Blocking addresses

The cleanup function keeps available sign-up events for 30 days. The management interface uses their public IP addresses to maintain a Cognito threat-protection block list of up to 200 distinct addresses. It uses the most recently collected addresses with unexpired evidence and reconciles the list after cleanup and every hour.

An unconfirmed account does not necessarily mean abuse, and an IP address can be shared by legitimate users. The Blocked view shows managed addresses and their expiration dates. An administrator can trust a dashboard-managed address for 30 days to keep it out of automatic blocking. That does not override other Cognito protections or external blocks.

![The Blocked view showing managed IP blocks and trust controls](/images/2026/12/31/blocked.png)

The list has room for only 200 addresses. Newer evidence takes priority, and external blocks are retained only while capacity remains. Reconciliation also depends on the primary pool and the dashboard's Region being available. The stored events can include email addresses and other personal data, so access and retention matter.

## A management interface

The new **Manage IAM** interface has five views:

* **Blocked** shows automatic IP blocks and trust controls.
* **Groups** lists members and adds or removes eligible users.
* **Users** lists confirmed users with verified email.
* **Logins** shows recent successful sign-ins by Region, with IP and device details when available.
* **Health** shows regional SES sending status, reputation, and delivery feedback.

![The group membership management view](/images/2026/12/31/groups.png)

![The users view](/images/2026/12/31/users.png)

![The recent sign-ins view](/images/2026/12/31/logins.png)

![Regional SES health and feedback](/images/2026/12/31/health.png)

The sign-in and feedback views are not complete audit reports. Logins uses the first 60 events returned per Region; feedback shows up to 1,000 records per Region over 90 days. Missing health information does not mean the service is healthy.

The interface has its own Cognito client and checks for `Identity` group membership on every request. Group reads can fall back to the replica, though replication is eventually consistent. Group membership and IP block changes go to the primary. CloudFront signs requests to an IAM-protected Lambda function URL; that protects the origin separately from the viewer authorization check.

Confirmed self-registrations still receive `Dashboard` and `Agent` access by default. An administrator must grant `Identity` and the other restricted groups. Each application still has to enforce its own group authorization; a group selector or hidden link does not do that.

## What it costs

WAF, Bot Control, CAPTCHA, logging, Lambda, and storage add costs. Check [AWS WAF pricing](https://aws.amazon.com/waf/pricing/) against your traffic before assuming the protection costs less than the registrations it prevents.

There is still work to do after deployment: reviewing false positives, SES feedback, and Lambda errors. The project does not configure alarms for the dashboard's CloudWatch errors or SES dead-letter queue.
