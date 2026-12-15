---
title: "Yahoo Blocked My Email. I Wanted to Keep Gmail."
slug: gmail-send-as-yahoo-dkim-failure
date: 2026-12-10
description: "Why Gmail's Send mail as failed with my custom domain, why a DKIM DNS record alone could not fix it, and how SMTP2GO helped."
draft: true
tags:
  - tech
---

I like having my own email address. I also like writing and reading email in Gmail. For this post, let's use `me@basetta.bz` as the example address.

Gmail's **Send mail as** feature connected those two things. Yahoo was less impressed:

```text
550 5.7.9 This mail has been blocked because the sender is unauthenticated.
Yahoo requires this sender to authenticate with DKIM. SPF alone is not sufficient.
Authentication results: DKIM = FAILURE - SPF basetta.bz with ip 209.85.214.170 = FAILURE.
```

The rejection above has been edited to use the example domain, `basetta.bz`. SPF checks a domain, not the full `me@basetta.bz` address.

My first thought was to fix a DNS record and carry on. Preferably before learning another three email acronyms.

The actual problem involved something DNS could not do alone: sign an outgoing message.

> **December 2026 update:** Google now says third-party **Send as** support will end in January 2027. Google Workspace aliases and Gmail-to-Gmail aliases are not affected. The setup below worked for me, but it is not a long-term recommendation for personal Gmail. Read [Google's announcement](https://support.google.com/mail/answer/17101213) before following it.

## The setup that failed

My domain's SPF record included Gandi:

```text
v=spf1 include:_mailcust.gandi.net ?all
```

But Gmail's **Send mail as** settings used:

```text
SMTP server: smtp.gmail.com
From: me@basetta.bz
```

The sending IP in the rejection belonged to Google, not Gandi. The visible address used my domain, while Google delivered the message.

That distinction was the first useful clue.

The SPF record listed Gandi's sending infrastructure, but not Google's. Its `?all` ending means **neutral** for other senders, not an explicit hard failure. The bounce reported SPF failure, but the current DNS record alone cannot reconstruct the exact result Yahoo saw at delivery time.

The DKIM failure was the other important part. This rejection explicitly said SPF alone was insufficient.

That does not mean every Yahoo message always requires custom-domain DKIM. [Yahoo's published requirements](https://senders.yahooinc.com/smtp-error-codes/#authentication-failures) distinguish general senders from bulk senders. But for this rejected message, fixing SPF alone was not a sufficient plan.

## Gmail's interface and Gmail's SMTP server are different things

The Gmail interface and Google's SMTP server have different jobs. One is where I write the message. The other delivers it.

They share a brand name, but they do not have to work as a pair.

Gmail's **Send mail as** feature could use another provider's SMTP server. I could keep the interface and my custom From address while another service handled delivery and signing.

The two arrangements looked like this:

```text
Before:
Gmail → smtp.gmail.com → recipient

After:
Gmail → authenticated SMTP provider → recipient
```

In both cases, I could select `me@basetta.bz` in the From field. The difference was which service delivered and signed the message.

## Why generating a DKIM record was not enough

I also wondered whether I could generate a DKIM key for my domain and publish it myself.

I could. Unfortunately, publishing a key does not make the email sign itself. That would be a much shorter blog post.

DKIM needs two matching parts:

1. A **public key** published in DNS.
2. A **signature** added to each outgoing message using the corresponding private key.

A simplified example looks like this:

```text
DNS record:
selector._domainkey.basetta.bz → public key

Outgoing message header:
DKIM-Signature: ... d=basetta.bz; s=selector; ...
```

The `d=` value identifies the signing domain. The `s=` value selects its public key.

Publishing a public key does not make Gmail use the private key. Personal Gmail's SMTP service does not provide a setting to upload my private key or enable DKIM signing for my custom domain.

Google may add a signature under a Google-controlled domain. That is not the same as signing for `basetta.bz`.

**A DNS record can publish the key. It cannot sign the message.**

Google Workspace provides custom-domain DKIM configuration. Personal Gmail's **Send mail as** feature does not provide that same control.

## The solution I used: SMTP2GO

I chose SMTP2GO's free plan and changed Gmail's outgoing SMTP settings. That setup worked for me. I could get back to writing email instead of studying why it had not arrived.

At the time of writing, the [free plan](https://www.smtp2go.com/pricing/) includes 1,000 emails per month, with a 200-email daily limit. Check the current limits and account requirements before choosing it.

The important step was to verify my **sender domain**, not just a single email address. Domain verification lets the service configure authentication for my domain.

### 1. Verify the sender domain

Add your domain in SMTP2GO under **Sending → Verified Senders → Sender Domains**.

Publish the DNS records shown in your account, then wait for verification to complete.

Use the exact names and values provided. Do not copy someone else's DKIM selector or DNS targets.

### 2. Create SMTP credentials

Open **Sending → SMTP Users** and create SMTP credentials.

These are the credentials Gmail will use. They are not your Gmail password or your domain registrar password.

### 3. Change Gmail's outgoing server

Open **Settings → See all settings → Accounts and Import → Send mail as**.

Edit the custom-domain address and configure:

| Setting | Value |
| --- | --- |
| SMTP server | `mail.smtp2go.com` |
| Port | `587` |
| Security | TLS / STARTTLS |
| Username | Your SMTP2GO SMTP username |
| Password | Your SMTP2GO SMTP password |

Complete any confirmation Gmail requests. SMTP2GO also provides an [official Gmail setup guide](https://www.smtp2go.com/setupguide/gmail/).

This changes outgoing delivery. It does not require moving your domain registration or changing where incoming mail arrives.

## But what about SPF?

After switching providers, I had another question: surely I needed to replace the Gandi SPF record?

Not necessarily.

SPF checks the **envelope sender domain**, usually shown in the delivered message's Return-Path. It does not directly check the visible From address.

SMTP2GO's verified sender-domain setup configures its return-path authentication through the DNS records it supplies. Its [documentation](https://support.smtp2go.com/hc/en-gb/articles/115004408567-Verified-Senders) says there is no need to update the domain's existing SPF record.

That meant I could leave the existing Gandi SPF record in place while adding SMTP2GO's required DNS records.

This is specific to the provider's setup. Another SMTP service may require a different SPF change.

Two rules are worth keeping:

- Follow the chosen provider's domain-authentication instructions.
- Do not publish multiple SPF TXT records at the same DNS name. If a provider requires another `include`, update the existing record instead.

## Check the delivered message, not just the DNS dashboard

Green verification checks are encouraging. Unfortunately, the recipient does not receive a screenshot of the dashboard.

A delivered message gives better evidence of the full sending path.

To check a setup:

1. Send a new message from the custom address to a Gmail mailbox.
2. Open the received message and select **More → Show original**.
3. Check the SPF, DKIM, and DMARC results.
4. Confirm which domain signed the message and which domain SPF checked.
5. Send a separate test to Yahoo.

For this setup, the goal is SPF and DKIM passing, with DMARC also passing for the visible From domain.

DMARC requires a passing SPF or DKIM result whose domain **aligns** with the visible From domain. A DKIM pass for an unrelated Google domain does not, by itself, authenticate `From: me@basetta.bz` for DMARC.

Do not treat changing DMARC to `p=none` as an authentication fix. It is a monitoring policy, not a way to make SPF or DKIM pass.

## What I would choose next

The SMTP2GO setup solved my immediate problem. Google's announced January 2027 change limits how long personal Gmail's third-party **Send as** workflow can remain useful.

The longer-term choices are different:

- **Use Google Workspace** to keep Google's interface and custom-domain sending, with domain authentication configured there.
- **Use another mail client or interface** with an authenticated SMTP provider for the custom address.
- **Send from the Gmail address**, with the custom address in Reply-To, if displaying the Gmail address is acceptable.

SMTP2GO can still be useful outside Gmail. Its SMTP authentication does not depend on Gmail's interface.

## The lesson

The confusing part was treating three separate things as one:

- The address recipients see.
- The interface where I write a message.
- The server that delivers and signs it.

Changing one does not automatically configure the others.

In my case, keeping the Gmail interface did not require keeping `smtp.gmail.com`. And publishing a DKIM key would not help unless the sending system used its private key to sign the message.

That was the useful distinction: **authenticate the actual sending path, not just the address in the From field.**
