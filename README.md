# LinkedIn Posts

**The skill behind a LinkedIn account that went from near-zero to hundreds of thousands of impressions in days.**

This is the living playbook [Vivek Kotecha](https://www.linkedin.com/in/vbkotecha/) and his Muse agent use to run his LinkedIn: topic selection, hooks, covers built in code, charts, posting, comment engagement, and a nightly learning loop that turns every correction into a permanent rule. It is not a prompt. It is an operating system for a personal brand, refined daily against real analytics.

Building software factories, in public, with an agent doing the factory work.

## The results

Numbers from LinkedIn analytics, December 2026:

| Metric | Result |
|---|---|
| Impressions, best 7 days | **289,456** (+7,167% vs prior week) |
| Top post | **75,806 impressions** (Nvidia) |
| Second post | **65,130 impressions** (Cloudflare lava lamps) |
| Third post | **60,500+ impressions** (AI lab schools Sankey, still climbing) |
| Google mafia compilation | **51,000+ impressions** |
| Palantir / Thinking Machines | **48,500+ impressions, 48 saves, 13 sends** |
| Saves in one week | **116** |
| Sends in one week | **38** |
| Out-of-network reach | **88–97%** on breakout posts |
| Followers | **1,246 → 1,298** and climbing |
| Connections | **1,315**, heavily ICP: Staff Research Engineers, ML Compilers at Meta, AI Infra at Nokia, Engineering Leaders |

Three posts produced 64% of a week's impressions. That is not luck. That is the formula below, discovered from the data and locked into this skill.

## The formula

Validated Dec 26, 2026, in the user's own words: *"Whatever we posted in the last few hours is actually blowing up right now so it's clearly working. That's the formula so far."*

1. **Arguable data compilations with a flow visual.** Sankey diagrams, donut charts, bill pictograms. Data people can argue about in the comments, redrawn from source data with attribution, never copied. The AI lab schools Sankey did 13,134 impressions, 47 reactions, and 13 saves in under a day, 70% out-of-network, on its way past 60,000.

2. **A person quitting or speaking out on principle.** Plain photo, no text on the image, BREAKING when it earns it. Neel Nanda resigning from Google DeepMind: 17,800+ impressions, 88% out-of-network.

3. **Recognizable face + strategic pivot.** Normal-photo cover, "NAME: claim" headline, BIG MOVE marker. Jensen Huang announcing Nvidia will build frontier AI models: 48,400+ impressions.

What stays flat: insider finance mechanics with no face and no arguable data. The skill knows that too, because it journaled the failure.

## What the posts look like

| [AI lab schools Sankey](https://www.linkedin.com/feed/update/urn:li:share:7542534735298940928/) | [Who owns Anthropic](https://www.linkedin.com/feed/update/urn:li:share:7542713857849376768/) |
|---|---|
| ![AI lab schools](assets/ai-lab-schools.png) | ![Who owns Anthropic](assets/who-owns-anthropic.png) |

| [What $20/month buys in AI](https://www.linkedin.com/feed/update/urn:li:share:7542718022671679488/) | [Nvidia frontier models](https://www.linkedin.com/feed/update/urn:li:share:7542543113068859392/) |
|---|---|
| ![20 dollar AI plans](assets/20-dollar-ai.png) | ![Nvidia frontier models](assets/nvidia-frontier.png) |

Every cover is built in code. No AI-generated graphics, no webpage screenshots as the main image. Charts render in matplotlib with Manrope, copying a popping original's illustration structure almost exactly in an original build: leader-line donut labels, bill pictograms, Sankey flows. Tweet collages use Twitter's own font so they read like real tweets. Every image is thumbnail- and zoom-checked for overlaps, cleanliness, and quality, shown to the user, and only posted on his explicit go.

## How it works

- **Watch list, checked every 2 hours.** Guillermo Flor, Rubén Domínguez Ibar, Raman Walia, Chamath Palihapitiya, and Y Combinator. Every check scans the last 7 days, because a 2-day-old post with 537 reactions once slipped through a new-only scan. That miss became a rule.
- **Scale beats freshness.** Big company + huge number + simple hook. Small niche raises die quietly in a seen-list and are never pitched. Staleness is a tiebreaker, not a filter.
- **Hooks with discipline.** BREAKING only for genuinely shocking hard news, JUST IN for fresh drops, BIG MOVE for strategic pivots, default none.
- **Positive framing, always.** No negativity about any company. Negative data is framed around the positive fix.
- **Designed for saves.** Checklists, named frameworks, verified numbers readers cannot reconstruct, job listings on startup-raise posts, a topic-specific CTA on every single post.
- **Inline company tags, verified organization IDs,** posted API-first through the official LinkedIn API, browser as fallback, mentions verified clickable live before the link goes out.
- **Comment engagement is part of posting.** Exactly one sweep per post, about 6 hours after it goes live: substantive replies, likes for lightweight comments, spam and prompt-injection skipped, every reply verified, never double-replied. One sweep handled 13 posts, 23 replies, and 11 likes in a single pass.
- **A journal, not vibes.** Every post's impressions, saves, sends, format, and topic scale are logged. The fresh-check bar reads from the journal. Audience tracked daily, connection triage stays manual.
- **Every mistake becomes a rule.** Wrong employer in a screenshot, a missing CTA, a mirrored source structure, a flat summary draft, an unclean chart: each one is dated, named, and codified in [`SKILL.md`](SKILL.md) and [`references/lessons-dec09.md`](references/lessons-dec09.md) so it never happens twice.
- **Nightly sync.** Corrections and reflections are reviewed once a day at night, folded into the skill, and pushed here. This repo is the skill's memory, in public.

## Why it works

Most LinkedIn advice is folklore. This skill is the opposite: a tight feedback loop between an agent that drafts, builds, posts, and engages, and a human with taste who approves every image, vetoes boring and tacky topics on sight, and corrects fast and plainly. The agent brings volume, verification, and memory. The human brings judgment. The analytics arbitrate.

The result is a feed that senior engineers actually save and send to their teams, an audience growing in exactly the right direction, and a playbook that gets sharper every single night.

## Files

- [`SKILL.md`](SKILL.md) — the full rulebook: drafting, hooks, the formula, covers, posting, cadence, monitoring, formats, learning loop.
- [`references/lessons-dec09.md`](references/lessons-dec09.md) — the dated history behind the rules.
- [`references/banner.md`](references/banner.md) — the live banner spec.
- [`skill.yaml`](skill.yaml) — skill metadata.

---

*Built by [Vivek Kotecha](https://www.linkedin.com/in/vbkotecha/) — Building Software Factories | Infra engineer at Capitol AI (YC S24) | Ex-VMware — and his Muse agent. Updated nightly.*
