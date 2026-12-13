# Spam triggers

Phrases and structures that trip filters.

## Phrases to avoid

- act now
- limited time
- 100% free
- risk-free
- guarantee
- guaranteed
- make money
- earn money fast
- no obligation
- click here
- click below
- buy now
- order now
- special promotion
- exclusive deal
- winner
- congratulations
- urgent
- final notice
- last chance
- don't miss
- increase your revenue
- boost your sales
- double your
- 10x your
- this is not spam
- no strings attached
- free trial
- cheap
- discount
- $$$
- !!!
- dear friend
- dear sir

## Structural checks

- **Id:** all_caps_words
  - **Detail:** ALL-CAPS words trip content filters and read as shouting.
- **Id:** excessive_exclamations
  - **Detail:** More than one exclamation mark in a cold email raises spam scoring.
- **Id:** excessive_links
  - **Detail:** Multiple links in a cold send is a classic bulk-mail signature. Zero or one.
- **Id:** image_or_attachment_refs
  - **Detail:** First-touch attachments/images hurt inbox placement. Plain text wins cold.
- **Id:** money_symbols
  - **Detail:** Currency amounts in cold email raise both spam score and method violations (no money in the cold message).
- **Id:** spammy_subject_shape
  - **Detail:** Fake 'Re:'/'Fwd:' subjects are deceptive (CAN-SPAM issue) and pattern-matched by filters.

---

Source: https://github.com/closermethod/outreach-deliverability-mcp (content last reviewed 2026-Q3). CAN-SPAM / GDPR / PECR / CASL notes are orientation only, not legal advice. B2C cold email is heavily restricted in many regions; check your jurisdiction.
