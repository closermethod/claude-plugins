# Cold email sender setup

Ten steps to set up sending domains and mailboxes.

## Steps

- **Step:** 1
  - **Item:** Lookalike domain(s)
  - **Detail:** Buy 1-2 variants of your brand domain for cold sends. Your main domain's reputation is not a gambling chip.
- **Step:** 2
  - **Item:** SPF record
  - **Detail:** Authorize your sending service in DNS. One SPF record per domain (multiple records = auto-fail).
- **Step:** 3
  - **Item:** DKIM signing
  - **Detail:** Enable in your email provider; verify the selector in DNS. Unsigned mail is presumed guilty in 2026.
- **Step:** 4
  - **Item:** DMARC policy
  - **Detail:** Start p=none with reporting; move to p=quarantine once reports are clean. No DMARC = major providers throttle you.
- **Step:** 5
  - **Item:** Mailbox provisioning
  - **Detail:** 2-3 mailboxes per sending domain, human names, real photos, signatures. Google/Microsoft-hosted inboxes inherit provider trust.
- **Step:** 6
  - **Item:** Warmup
  - **Detail:** 2-4 weeks automated warmup before cold volume. Keep it running at reduced volume during campaigns.
- **Step:** 7
  - **Item:** List verification
  - **Detail:** Verify every list before sending (bounce risk <3%). Catch-all addresses are lower-confidence; send to them from your most disposable mailbox.
- **Step:** 8
  - **Item:** Custom tracking domain
  - **Detail:** If you must track opens/clicks, use a custom tracking domain, shared tracking domains carry other senders' sins. Better: skip open tracking entirely, measure replies.
- **Step:** 9
  - **Item:** Unsubscribe + address
  - **Detail:** Working opt-out and a physical address in footer (CAN-SPAM). For plain-text one-to-one style sends, an 'if not relevant, tell me and I'll stop' line works and reads human.
- **Step:** 10
  - **Item:** Monitoring
  - **Detail:** Weekly: check DMARC reports, blacklist status (MXToolbox-class tools), reply rate vs open rate divergence. Deliverability dies quietly; look at it on purpose.

---

Source: https://github.com/closermethod/outreach-deliverability-mcp (content last reviewed 2026-Q3). CAN-SPAM / GDPR / PECR / CASL notes are orientation only, not legal advice. B2C cold email is heavily restricted in many regions; check your jurisdiction.
