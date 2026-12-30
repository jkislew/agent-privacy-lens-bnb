# Exact submission materials (DRAFT — do not submit before go-ahead)

## HackQuest form
- Hackathon: BNB Privacy Hackathon — https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon
- Deadline: Jan 15, 2027 23:59 UTC = Jan 16, 2027 06:59 WIB
- Track (Custom Track checkbox): AnomaPay — Onchain Privacy Made Easy
- Project name: Agent Privacy Lens
- One-liner: A pre-flight privacy checker for AI agents paying on BNB Chain: leakage score, public-vs-private view, and selective-disclosure receipts for AnomaPay-style shielded payments.
- Codebase URL: https://github.com/jkislew/agent-privacy-lens-bnb
- App website URL: https://jkislew.github.io/agent-privacy-lens-bnb/
- X post URL: PENDING — draft below, not posted yet
- Video pitch URL: PENDING — script below, not recorded/uploaded yet

## Project description (paste into HackQuest project)
AI agents that pay on-chain leak metadata even when a payment is shielded: reused agent wallets, invoice memos, round-amount fingerprints and predictable timing let observers reconstruct who paid whom, for what, and when. Agent Privacy Lens is a local-first pre-flight checker: enter an agent payment intent, get a 0-100 leakage score with findings, compare the public observer view vs the private auditor view, then generate a salted SHA-256 selective-disclosure receipt that an auditor can verify later without amount, recipient or memo ever being public. It is the usability and accounting layer around an AnomaPay shielded flow. No keys, no real funds, nothing leaves the browser.

## X post draft (do not post before go-ahead)
Built Agent Privacy Lens for the @BNBCHAIN Privacy Hackathon (AnomaPay track) 🔐

AI agents leak metadata when they pay: reused wallets, memos, round amounts, fixed timing.

Privacy Lens scores the leakage, shows public vs private view, and creates a selective-disclosure receipt for shielded payments.

Demo: https://jkislew.github.io/agent-privacy-lens-bnb/
Code: https://github.com/jkislew/agent-privacy-lens-bnb

## Video pitch script (60-90s, screen-record the live demo)
0:00 "AI agents are starting to pay on-chain — but every payment leaks metadata."
0:10 Load demo scenario: payroll agent, public route. Show high leakage score and findings.
0:30 Switch to shielded AnomaPay-style route, uncheck wallet reuse. Re-analyze: score drops.
0:45 Show public view (amount/recipient/memo hidden) vs auditor view.
0:55 Download selective-disclosure receipt JSON. "An auditor can verify this later — the public learns nothing."
1:05 "Agent Privacy Lens: the pre-flight privacy check for agent payments on BNB Chain."
