# Agent Privacy Lens — BNB Chain

**Live demo:** https://jkislew.github.io/agent-privacy-lens-bnb/
**Track:** AnomaPay — Onchain Privacy Made Easy ($10,000), BNB Chain Privacy Hackathon
**Hackathon:** https://www.hackquest.io/hackathons/BNB-Privacy-Hackathon

## Problem
AI agents that pay on-chain leak metadata even when a payment itself is shielded: reused agent wallets, invoice memos, round-amount fingerprints and predictable timing let observers reconstruct who paid whom, for what, and when.

## What it does
1. Enter an agent payment intent (agent, recipient, amount, memo, route).
2. Get a 0–100 metadata-leakage score with concrete findings.
3. Compare the public observer view vs the private auditor view.
4. Generate a selective-disclosure receipt: a SHA-256 commitment (WebCrypto, salted) that can be shared with an auditor and verified later by revealing the fields + salt — without exposing amount, recipient or memo publicly.
5. Download the receipt as JSON for accounting.

## Privacy model
- Everything runs locally in the browser. No keys, no real funds, no server, no tracking.
- The recommended route is a shielded AnomaPay-style flow; Privacy Lens is the pre-flight check and receipt layer around it.
- This is an honest prototype: it does not move funds. Production integration would call the AnomaApp SDK to execute the shielded payment after the leakage check passes.

## Run locally
Open `index.html` in any browser, or serve the folder: `python3 -m http.server 8000`

## Demo script (60 seconds)
1. Click **Load demo scenario** — a payroll agent on a public route scores high leakage.
2. Switch the route to **Shielded via AnomaPay-style flow**, uncheck wallet reuse, shorten the memo.
3. Re-analyze: score drops, public view hides amount/recipient/memo.
4. Download the selective-disclosure receipt JSON.

## Resources
- AnomaPay documentation: https://docs.anoma.net/anoma-pay-introduction
- AnomaApp SDK: https://docs.anoma.net/sdk-overview
- Official announcement: https://www.bnbchain.org/en/blog/introducing-the-bnb-chain-privacy-hackathon-with-65-000-in-base-prizes

See `SUBMISSION.md` for the exact HackQuest materials, X post draft and video pitch script.
