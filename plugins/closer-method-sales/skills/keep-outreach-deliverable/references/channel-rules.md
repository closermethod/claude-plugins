# Safe sending rules per channel

Volume, account setup, warm-up, stop signals and the legal basics for email, LinkedIn, Instagram DM and X DM.

## Email

- **Safe daily volume:** 20-40 cold sends/day per mailbox once warmed. New mailboxes: start at 5-10/day, ramp over 3-4 weeks.
- **Account setup:** NEVER send cold from your main domain. Use 1-2 lookalike domains (yourbrand-hq.com), 2-3 mailboxes each, all with SPF/DKIM/DMARC configured.
- **Warmup:** 2-4 weeks of warmup (peer-to-peer sends, replies, marked-important) before any cold volume. Keep warmup running at low volume alongside campaigns.
- **Kill signals:** Bounce rate >3% (list quality problem, stop and re-verify), spam-complaint rate >0.1%, open rate falling off a cliff mid-campaign (you've been foldered).
- **Personalization floor:** First line must be target-specific. Identical bodies across hundreds of sends pattern-match to bulk filters even with rotated openers.
- **Legal basics:** CAN-SPAM (US B2B): physical address + working unsubscribe. GDPR/PECR (EU/UK): legitimate-interest B2B outreach is arguable but narrow, B2C cold email is effectively off-limits. CASL (Canada): consent-based, strictest of the three.

## Linkedin

- **Safe daily volume:** Connection requests: ~15-20/day (under 100/week hard ceiling). Messages to existing connections: ~30-50/day. New/low-SSI accounts: half that.
- **Account setup:** Warm accounts only, aged profile, real activity, completed profile, 500+ connections before automation-scale outreach. One account per human; parallel fake profiles get banned in clusters.
- **Warmup:** 2 weeks of manual-feeling activity (viewing, commenting, accepting) before ramping connection volume on a fresh or dormant account.
- **Kill signals:** Connection acceptance rate <25% (targeting problem, pause and re-segment), 'we've restricted your account' warning (STOP for 1-2 weeks, halve volume on return).
- **Personalization floor:** Blank connection requests often out-perform pitchy notes. If you add a note: hook only, no pitch, no link.
- **Legal basics:** Automation violates LinkedIn ToS, account risk, not legal risk. Weigh tooling against the cost of losing the account.

## Instagram dm

- **Safe daily volume:** Cold DMs to non-followers: ~20-30/day on aged accounts, 5-10 on newer ones. DMs land in Requests, assume most are never seen.
- **Account setup:** Real, active creator account. Engagement (story replies, comment threads) before the DM lifts land rate, the DM after a real interaction is 'warm', not cold.
- **Warmup:** Comment/engage with targets for days before the DM. Cold DM to total stranger = Requests folder purgatory.
- **Kill signals:** 'Action blocked' warnings, DMs silently undelivered, sudden follow/unfollow restrictions. Any of these: stop all outbound for 5-7 days.
- **Personalization floor:** Reference their specific post/story in line one. Voice notes and video DMs (where appropriate) massively out-perform text walls.
- **Legal basics:** Meta ToS prohibits automation outside approved API partners. Business messaging via API only applies after the user initiates.

## X dm

- **Safe daily volume:** Open-DM accounts only, ~20-30/day. Non-mutuals without open DMs are unreachable, engage publicly instead.
- **Account setup:** Active account with real posting history. Blue-check status affects DM access tiers and reply visibility.
- **Warmup:** Public engagement first (replies to their posts that add value). A DM after two good public interactions is warm.
- **Kill signals:** DM restrictions, shadow-throttled replies. X's spam heuristics weight account age and follower/following ratio heavily.
- **Personalization floor:** Reference their specific post. X culture tolerates directness more than other channels, get to the point in 2 sentences.
- **Legal basics:** ToS restricts bulk automated DMs. Same account-risk calculus as LinkedIn.

---

Source: https://github.com/closermethod/outreach-deliverability-mcp (content last reviewed 2026-Q3). CAN-SPAM / GDPR / PECR / CASL notes are orientation only, not legal advice. B2C cold email is heavily restricted in many regions; check your jurisdiction.
