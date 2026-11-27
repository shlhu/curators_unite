# Curators Unite

An open-source (Apache 2.0), Folding@home-style network of personalized AI playtesters—configured to represent your own gaming preferences and shareable with others—to amplify human curation with Steam-style reviews backed by verifiable video receipts. Currently an early-stage prototype built to share and test with friends.

## The Problem

- **Creation scaled, review didn't:** AI lowers the cost of making games, enabling far more low-effort releases. That becomes a discovery bottleneck because Steam's curation still depends on human purchases, human playtime, and human reviews.
- **Broken filters:** Binary "uses AI" tags are useless when AI assists legitimate devs at every budget.
- **Storefront limits:** Platforms avoid automated quality gating due to compute costs, subjective taste liability, and anti-censorship stances.
- **Broken B2C economics:** Paid third-party AI critics fail the "loser compute tax" (testing thousands of weak games loses money) and erode user trust.

## Solution Components

1. **Personalized Playtester Agent** — A visual VLM / computer-use harness configured to represent your personal preferences and taste. It plays games on your behalf, generates Steam-style reviews with verifiable video receipts, and can be shared with friends or the community.
2. **Token Sharing Deployment** — A distributed, opt-in runner where gamers contribute spare tokens/compute with zero consumer monetization.
3. **Result Aggregation** — A shared backend/index that collects playtest outcomes, receipts, and quality signals across contributors.
4. **Discoverability Feedback Loop** — Feeding aggregated, taste-aligned signal back into discovery so players can surface worthwhile games without wasting time or money.

## Project Phases

1. **Phase 1 — Playtester Feasibility & Optimization:** Find and benchmark viable VLM/computer-use playtester approaches, verify gameplay feasibility, and optimize token/compute cost.
2. **Phase 2 — Basic Personalized Curation:** Define shareable preference profiles and generate taste-aligned, Steam-style reviews with verifiable video receipts.
3. **Phase 3 — Sharing Network & Aggregation:** Stand up the basic distributed sharing setup so friends and collaborators can contribute tokens/compute and aggregate results.
4. **Phase 4 — Polish:** Harden reliability, UX, and discovery feeds into a usable product.

## Unsolved Bottlenecks

- **Pre-play signals don't measure creative value:** Store copy, tags, screenshots, and trailers are cheap to polish, and compiled binaries don't reveal game feel or originality—meaning actual gameplay is the only reliable signal.
- **Setup & sandbox overhead vs. release volume:** Downloading, safely sandboxing (malware risk), and VLM-playtesting dozens of daily releases doesn't scale for a small group without either zero-install cloud/browser streaming or a large existing contributor network.
- **Implicit signals still lag:** Non-review metrics (SteamDB concurrent players, wishlist velocity, Next Fest charts) still depend on humans finding the game first.
