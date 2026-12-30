# LinkedIn Posts

## Cover consistency checklist

Items 1-8 and 10-11 govern every person cover; items 9 and 12-18 gate every post. The Dario OSS Scanner cover is the reference; match it every time so covers look like one series.

1. Show a human on every post image. Data posts get the recognizable face of the company behind the data; chart alone only when no recognizable person fits, no natural artifact (tweet, real screenshot, archival photo) carries it, or for a compilation visual that passes items 16-17.
2. Smiling photo, natural emotion first. Broad smile showing teeth preferred, but never force a smile onto a stern reference: that reads uncanny and weird. Find a naturally smiling reference, or keep a softer natural expression; a weird emotion fails even when smiling. Never stern, unprofessional, or low-quality. Generate only from a real smiling reference.
3. Centered face close-up filling most of the frame, minimal shoulders; a warped or zoomed-out torso fails. Head straight and level, face to camera, whole head in frame with headroom and side space, no tilt, turn or clipped hair. Black/professional outfit, no blue; regenerate a blue/casual outfit to black/dark. Use a current photo, not a younger one; check the reference date before generating.
4. Warm beige studio background, same vibe on every cover. Not white, not really dark, no office clutter. Regenerate the background onto warm beige from the real photo when needed, keeping face, outfit and pose.
5. Real logo asset only, never typed, drawn in code, or generated/fake-looking. Download the actual file; when a product mark is weak or unavailable, use the parent company's real logo (Starlink gets the SpaceX logo). Logo directly on the photo, harmonious, never in a box or pill, proper symbol-plus-wordmark lockup. Recolor the wordmark white/black for contrast, keep brand mark colors. Clear of the head, never touching hair; if it touches, scale the logo down on the same image instead of regenerating headroom.
6. Headline: Manrope SemiBold (600), sentence case, "NAME: claim", two lines max, bottom-left over bottom gradient. Not ExtraBold, not all caps, no subhead. Split at a natural phrase break, company + action first, twist second, similar lengths.
7. High resolution source. Verify before building; small source stretched to cover size reads blurry and fails.
8. Inspect the finished cover before showing it: centering, smile, logo overlap, background, headline weight/spacing, cleanliness at thumbnail and zoom. Fix before showing, not after his catch. NEVER recycle a cover or crop a headline off an old one to reuse its portrait (Dec 29 Nemotron seam). Every cover builds fresh from the real reference, real logo no box, headline in code.
9. Marker check before posting, every post, judged on event date not discovery date: fresh drop or fresh disclosure of a days-old event = JUST IN, shocking hard news or validated breakthrough happening now = BREAKING, strategic pivot or filing = BIG MOVE, none only when none apply. A quoted claim alone never earns BREAKING. Alpha/fresh-check topics qualify the same as user-sent topics.
10. Look at the original image first when a topic comes with one: if it looks good, mimic it close; only fall back on this template when it does not. Never jump to a graph or AI-generated graphic when a real photo of the subject exists (Flor Langlands, Dec 30: real archival photo at a chalkboard, topic logo small top-left, big plain headline; Muse's clean checklist graphic read designed and AI and was deleted for Flor's). Real and slightly rough reads authentic. For a person from history or science, find a real photo of them in their world before any chart. Chart is the last resort, not the first move.
11. Interesting, not basic, never way-too-AI. Interest from the human face + big numbers in text, not dark AI-card styling. Avoid graphs as much as possible (user Dec 30): anything that looks AI-generated loses. People want to see people, a tweet, a real photo, something natural. Image priority: real person photo, then a natural artifact (tweet, screenshot of the real thing, archival photo), then a plain real photo. A graph or designed graphic only when the data itself is the fight and no person or natural artifact can carry it, and even then it must pass item 17. If a draft's image is a chart, ask first whether a face or a tweet would carry it better; usually yes.
12. One image at a time when iterating. Reviewer-PASS drafts auto-post through the 3-a-day queue below, no per-post go (Dec 30). Verify live, one link each, one comment sweep ~6h after.
13. Tag every company inline at first mention, never people, never end-of-post. Verify org IDs first; an unresolved ID blocks the go and is named as blocking in the draft. Post once via API with @[Name](urn:li:organization:ID) syntax in the text, never plain then edit tags in (helper refuses known-company posts without syntax; --allow-plain only on his explicit instruction). Untagged live post: delete and repost tagged. Verify mentions render as links live.
14. Comment sweep follows the LIVE post, never a deleted version. On delete/repost, same turn move the sweep to the new urn, exactly one ~6h after it went live. Before ending a posting turn, verify every pending sweep targets a live urn, one per live post.
15. NEVER RUSH: fast "good" approvals are topic approval, not a checklist waiver. Run marker + CTA + tag + image checks on EVERY post before it goes live, one at a time, however fast approvals arrive or however many lanes delivered at once. Every post ends with a save prompt plus a specific either/or CTA naming the actual shift, no rush exceptions; a question alone or a save prompt alone is a missed CTA.
16. Compilation people grids: real faces beside names, bigger faces and less text (names only, drop months/roles when he asks), plain verb headline ("quit" over "walked out"), readability first. Logo headers only if logos render clean at matched optical size; warped or mismatched logos lose to plain text names. Actually LOOK at the rendered image and read every word and logo before showing it; checking file dimensions is not inspection (Dec 30 squished OpenAI logo). When he says go on a version, that exact version ships and later feedback on other versions is discarded. No verifiable real photo of a named person means initials in their cell, never a guessed face or illustration avatar (Dec 30 Vie McCoy: 15 of 16 faces verified real, his was initials).
17. Compilation images must pass the obvious test: the point lands in one glance at thumbnail size, one huge number or a flow a child could read, clean flat Manrope on white/light, real logos, labels inside frame, no gradients, glow, 3D, rounded bars with grey tracks, or generic AI-chart styling. No bold display type on compilations. If the takeaway needs the caption, rebuild or drop. Clear is not viral: a compilation needs an arguable fight people will dispute in comments, not numbers that merely sum to a big number; if the reaction is "big number, ok", drop it before building. A second rejection of the same visual direction means stop iterating it, rethink the direction, or drop the topic.
18. Review gate ("I'm tired of reviewing your work"): a separate agent that did not build the draft reviews every draft from every lane before it reaches him, with only image path, draft text, primary source and this skill. It must LOOK at the image, read every word/logo full-size and thumbnail, and check marker/CTA/tags/spacing/facts/limits/warping. PASS or fix list; fix and re-review until PASS. Never deliver or enqueue unreviewed; PASS then auto-posts via the queue (Dec 30).

## Draft the post

- AUTO-APPROVED (user Dec 30, 2026: "Go on all actually. You are auto approved to post all" / "Now and moving forward"): every reviewer-PASS draft from every lane posts automatically, no per-post go, now and moving forward. Reviewer gate, marker/tag/CTA/image checks, live verification, one link, and ~6h comment sweep still apply to every post; jokes/duplicates/off-lane still skipped. This supersedes per-post approval / never auto-post rules below.
- SPACING / POST QUEUE / 3-A-DAY (user Dec 30, 2026 20:21 IST "Can we space these out"; 20:34 IST "Let's try this" on Daniel Johnson's advice: limit three a day, morning, lunch, late afternoon, each a different content focus so followers aren't flooded; Alicia Teltz 5x/day different format/focus as example): maximum 3 posts per day Pacific, one per slot — morning 7:30–9:30am PT, lunch 11:30am–1:30pm PT, late afternoon 4:00–6:00pm PT — exact minute varied randomly inside the window, never bursts. Each slot a different focus/format from the other two that day (e.g. morning fresh news/person cover, lunch compilation/data grid, late afternoon alpha/cyber or text framework); drain picks the queued item that best fits the slot and differs from earlier posts that day, BREAKING/JUST IN may take any slot. Lanes never post directly: reviewer-PASS drafts enqueue in ~/workspace/goals/linkedin-branding-and-content/hidden_files/post-queue/ (post.txt, image or NONE.txt, meta.md topic/lane/marker/format/focus/queued-at/reviewer PASS/sources). linkedin-post-queue hook polls 2 min, wakes drain only inside a slot window with queue non-empty, next_eligible_at passed, and slot unused; drain posts exactly ONE, verifies live exact, schedules one ~6h sweep, sends one link, removes item, updates state.md (last_post_at, last_slot, posts_today_pt, next_eligible_at = next slot start + random 0–75 min). Items queued over 12h stale: drop+journal. User-directed immediate post may jump queue but counts toward the 3/day unless he overrides.
- QUALITY FILTER BACK (user Dec 30, 2026 20:34 IST "Add the quality filter back"; supersedes Dec 30 repost-everything): Flor/Rubén no longer repost-everything. Draft only if it clears the bar: on-niche (software factories/infra/automation/AI agents at work, US companies, or big-institution cyber) AND (source engagement ≥50 likes or ≥10 comments, OR genuinely breaking scale-clearing news verified vs primary, OR arguable compilation fight). Below bar: skip+journal one line, revisit only if engagement crosses threshold while still fresh (<12h). Boring/tacky/joke/duplicate/non-US still out. Alpha/compilation bars unchanged: big primary/cyber only, compilation fight not sum. Fewer, stronger posts beat volume.

- Confirm the topic and subject before drafting. A screenshot or link points to a topic, not necessarily the subject: the company or product is the subject unless he says otherwise. State the topic in one line with the draft. When he narrows a sent item, draft only that slice.

- Before drafting around a person in a screenshot, verify that person's identity and employer from their profile, never from a pronoun, thread position or nearby context. When he says delete and recreate, do that instead of editing in flight.

- Write original words in the user's software factory voice and never copy another creator's post word for word, including third-party book notes: build original notes in a clean book-page style with his angle.

- Report the facts in your own structure; do not echo how the source post was written. Reorder around his angle, not the source's sequence of claims.

- End every post with a save prompt plus a specific either/or CTA naming the topic's actual shift, in every format including text-only (checklist item 15). A statement close, a generic question, or either half alone is a missed CTA.

- Run a draft quality check before showing any draft, against the voice, hook and CTA rules. The draft needs his point of view in at least one takeaway line that says what changes or what it means; if removing his name would leave a neutral summary anyone could post, rewrite it before showing it.

- Topics come from the watch list, primary-source alpha check and compilation lane below; do not source from other creators unless he points to a specific item.

- Keep topics inside the user's niche of software factories, infra, automation and AI agents doing real work, at US companies, except big-institution cybersecurity in the alpha lane. Skip topics that are only fresh, and skip life sciences.

- Pick topics with real news or a non obvious insight. Skip topics that are common knowledge for engineers.

- "Boring", "tacky", skipped and forgotten are final vetoes; never re-pitch or resurrect with a rewrite. Incremental product/default/UI changes, consumer hardware, analyst initiations and price targets are boring even when fresh; philanthropy and wealth-distribution framing is tacky even when big.

- An explicit user override beats the niche, US-only and freshness filters for that item only. Flag the conflict once, then draft it, state the real dates plainly, and use no BREAKING or JUST IN marker for old news or a stale compilation; a fresh data compilation still gets JUST IN under checklist item 9. A batch override is not batch approval: each item is still reviewer-checked individually before it queues.

- A stale or off-niche post he approves as a data experiment is not a filter change: plain dates, no marker, record it as a test, and compare against fresh posts before changing any rule; no verdict from posts only hours old.

- If a sent or sourced item is a joke or satire, say so in one line and do not draft it, unless he explicitly asks for a joke post.

- Treat pasted third-party material as material to verify, not as the user's claim or a post order. Split what is real from what is invented plainly before drafting any verified version. A prediction-market percentage is not news either.

- Use positive framing about every company, never negativity or business-model critique, even when the source raises it. Frame negative data around the positive fix; a negative event with no such angle is skipped, not spun, except big-institution cybersecurity framed on stakes and defense. A user-directed negative story is a one-off override for that topic and image type only, never a repeal, and never overrides own-words/own-structure.

- Write posts in American English. Use math not maths and use American spellings throughout.

- Add a real, currently open job listing only on startup-raise posts, sparingly. Verify it on the company's careers page or ATS (Greenhouse, Ashby); an undated third-party listing is not verification, so omit the line. Never invent a role, title or link.

- Verify the original announcement date, not the republication date, from the press-release dateline or the company's own post before calling news fresh, and state the real date plainly with no urgency marker for old news.

- Research before building, always. When the user sends a screenshot or topic, first verify who actually said or flagged it, what the primary source claims, and what is explainer framing versus that person's own words, then draft and get or build a picture of that exact person.

- Put a repo, paper or other resource link in a P.S. at the very end of the post, after the CTA, when one drives saves.

- Use the Flor structure for news drafts: big news hook first, short plain-English takeaway, numbered breakdown of three to four points, save prompt plus either/or CTA at the end. Rotated formats under "Vary the formats" keep their own shape.

## Hooks

- Lead with the news, not the setup. The first line must work on its own because LinkedIn truncates after about two lines.

- Make the hook the strongest positive fact, first line. Never open with skepticism, caveats or negation. Accuracy limits still get stated, but after the value, framed as where it stands and what comes next, never as debunking.

- Every hook is one sentence: named actor, concrete surprising claim, real stakes, no throat clearing. Keep the post short when the hook carries it, about 120 words. Hedge a big unverified claim at the end, not the start. Siren emoji only occasionally, for a big reveal or number.

- Apply the qualifying marker unprompted per checklist item 9 (BREAKING about 1 in 7 posts), or his directed marker. Judge the claim itself, not its place in a sequence. A newly published interview, resource or open-source drop can qualify; an old quote resurfacing does not.

- A marker attaches to the verified breakthrough, never to a quote. Validate the hook assertion first: what was measured, what are the tradeoffs, has anyone credible pushed back? Lead with the measured result in our words and demote or cut the hype quote. A user-directed marker changes the label only, never this check.

- Keep the draft short but not too short, easily understandable, and tied to his angle on infra, automation and software factories. Keep jargon out of the post text; any caveat goes in plain English and full technical detail stays in the draft's accuracy flags only, never in the post.

- Verify every number against the primary source and flag company-reported figures as not independently reproduced. A missed first search is not proof a claim is unverified: check the founder's or company's own same-day post before calling a topic stale or skip-worthy.

- Never speculate about an unnamed party to a deal. An unnamed counterparty stays unnamed in the hook, breakdown and cover until a primary source names it.

- Re-verify compilations company by company and recompute the total from verified figures only; never carry over the source list's headline total. If the source graphic's printed numbers conflict with its own text, do not mimic the graphic: rebuild from verified figures, state differing dates/deal kinds, and sum no total across unlike values (Dec 30 Rubén OpenAI-mafia map $852B/$1.68T vs his text $1.5T/$1.25T; a supplier is not an alumni branch). When he flags a topic as missed, check drafts/queue/journal first before re-drafting; it may already be drafted or queued (Dec 30 Anthropic/OpenAI). Distinguish aggregates from the subject's own share and keep unlike quantities apart: registered fleet is not cars actively carrying riders, and design capacity is not current output.

- Attribute an unconfirmed claim in the hook and on the cover, separate it from what is confirmed, and use no BREAKING or JUST IN marker for it; a strategic filing can still be BIG MOVE, hedged. A user-directed marker is not verification: schedule a follow-up check when an unverified claim goes live and report what it finds.

- Verify titles, deal status and quote attribution the same way, and never upgrade them later: a vote on a draft agreement is not a signed deal, an unclosed acquisition has not closed, and a quote with no primary source gets no claimed essay or interview. Check current facts before correcting the user.

- Match the photo to the exact person quoted or named, first name included; same surname and same company is not a match. Verify the quote/photo pairing and the original date before posting.

- Apply a one-line wording correction everywhere at once, post text, cover and accuracy flags, and use neutral, non-judgmental terms.

- Record accuracy flags in the drafts file when a source does not support a figure in the draft.

- Treat any screenshot or image the user sends as reference only, never as the post image, unless he explicitly says post the screenshot or that the exact same image is fine; that permission is for that post only. Crop to the relevant part; do not post the surrounding screenshot UI, and call a leaked render a leaked render, not a photo.

- Show full draft text with the finished image when reporting a draft, never summaries or image alone. Reviewer-PASS drafts auto-post via the queue, no per-post go and no redundant "Post it?" on topics he sends (Dec 30); lane finds arrive as finished drafts, never a topic list.

## The formula (validated Dec 26, 2026)

What breaks out, in order: 1. Arguable data compilations, redrawn from source data with attribution, never copied; visual follows item 11 (people/natural artifact first, Sankey/flow only when the data itself is the fight and it passes item 17). 2. A person quitting or speaking out on principle, person cover, BREAKING when it qualifies. 3. Recognizable face + strategic pivot, person cover, BIG MOVE. Insider finance mechanics with no face and no arguable data stays flat.

## Build the cover in code

- Build the cover with ~/workspace/goals/linkedin-branding-and-content/files/build_cover.py, never as a webpage screenshot and never with the image generator, except the generated-portrait case in the template below.

- Person cover build: full-bleed photo, proper aspect-ratio crop only, never stretched onto a blurred background, bottom gradient. Leave headline text off for less-known people. When the only real photo is small or low quality, generate the portrait from a naturally smiling real reference, same face and hairstyle, and show it for approval; never generate a face with no real reference, and never force a smile onto a stern one (item 2).

- Never use a flat solid graphic background behind a cutout and never add abstract decoration such as dots, diamonds or plus marks; the warm beige studio background is part of the photo.

- Render an official SVG logo with cairosvg in the rembg Python environment and recolor the wordmark white or black for contrast before you use it, keeping brand mark colors.

- Check every cover headline as a sensible plain sentence, not just for layout; read it aloud before building. A deadline, date or figure must attach to the thing it actually modifies (Dec 11 encryption deadline headline).

- Leave out any kicker line and any investor or sponsor footer, since those marks belong to other brands and not to the user.

- The reviewer inspects the exact finished image before it queues; auto-post waives his per-post go, never the image check (Dec 30). One candidate image per iteration; name and confirm an ambiguous "go" before posting or deleting a version he is judging. Only the approved template, plain real photo, generated-portrait exception, or clean chart copying a popping original; never invent a style to move faster. Exceptions: exact image he says is fine, reshare embed, link. No passing image means hold.

- State a reader-first image/link decision with every draft: cover, plain real photo, clean chart, reshare embed, link, or intentional text-only with reason (opinion/framework). Text-only is never the default for news.

- With no popping original to copy, never invent a card, timeline, tweet-collage or chart from numbers in the text, and never fabricate tweet UI. Default to the person cover, especially when the only source visual is a tweet.

- Data/research posts default to the recognizable person's cover, numbers in text; chart alone only per item 11. A research result with no original chart is person-led. Check backgrounds for wrong-brand logos and heads behind the subject; never pass a product render as a real photo.

- Vary the person photo per post, especially for repeat companies: never reuse the same founder photo across consecutive covers for one company. Keep the background vibe, logo placement and headline style consistent so covers read as one series.

- When adding an entry to the build cover script, anchor the edit on a unique surrounding block, never a bare bracket; a bare-anchor edit Dec 11 inserted the Flora entry inside another function and broke the file.

- Original first: if it looks good, mimic it close in your own build; else the standardized template. Never post the creator's exact file; rebuild with real photos/data and subject logos. A chart mimicking a popping original is Manrope ExtraBold, big and full-frame (set the 800 axis with set_variation_by_axes([800]) in PIL; matplotlib fontweight=800 renders thin), but a compilation-lane chart follows checklist item 17: not bold, obvious, no AI-slop styling. Pack colored headline segments by measured text width, never guessed positions, and zoom-check the joins. Every label and footnote stays inside the frame; clipped text fails. Omit leader lines and ticks, place labels directly. Show original and rebuild side by side at 1:1 and inspect at thumbnail and zoom before asking for a go. Tweet collages use Twitter font.

## Post through the API, browser as fallback

- Use the API for whatever it allows; browser login only for the rest. Community Management API: "Review in progress" step 1 of 2 (Dec 29), YappaCall association verified, decision by email; "Share on LI + OIDC" has Share/Sign In. Weekly Tuesday check, silent while in review; the day it flips, ping him, regenerate the token with new scopes and retest stats/comments.

- Post through the official LinkedIn API first: `python3 ~/workspace/custom-connectors/custom.linkedin-yappacall-token/bin/linkedin_post.py post <image_or_-> <text_file>` (token expires around Feb 23, 2027; regenerate then). Tag companies inline at first mention with `@[Exact Name](urn:li:organization:ID)`, verify each organization ID before posting, never plain names, escape other reserved characters like `~`, and verify mentions render clickable live before sending the link. Verified org IDs (Apify harvestapi/linkedin-company, name + website cross-checked; tag directly, no browser tagging): SpaceX 30846, Palo Alto Networks 30086, Terra Security 104627992, Harvey 89566597, Databricks 3477522, Robinhood 3254263, OpenAI 11130470, Anthropic 7936402 (74126343 was wrong, do not use), NVIDIA 3608, Google DeepMind 1594050, Microsoft 1035, Meta 10667, Google 1441, Amazon 1586, Apple 162479, Tesla 15564, CrowdStrike 2497653, Cloudflare 407222, Palantir Technologies 20708, CoreWeave 36121341, Perplexity 88007673, Mistral 94273421, Ramp 1406226, Adobe 1480, Salesforce 3185, Oracle 1028, Intel 1053, AMD 1497, Broadcom 3072, TSMC 8869, Micron Technology 3690, Stripe 2135371, Airbnb 309694, Uber 1815218, Netflix 165158, Spotify 207470, Shopify 784652, Qualcomm 2017, Hugging Face 11193683, World Labs 104959210, Applied Compute 109350370, Intercom 2491343, Modular 81739298, Citrix 2641, Alphabet Inc. 8074624, SoftBank Group Corp. 4786649 (Dec 29 additions, same Apify name + website cross-check), Clay 13018048, Instantly 79083508, Rippling 17988315 (Dec 30 additions, same Apify name + website cross-check: clay.com, instantly.ai, rippling.com). Hewlett Packard Enterprise 1025 (hpe.com), EY 1073 (ey.com), Oxford Economics 723345 (oxfordeconomics.com), GitHub 1418841 (github.com), The Apache Software Foundation 215982 (apache.org), Sony 1252 (sony.com), Oculus VR 2763277 (oculus.com), Constellation 5113 (constellationenergy.com), Kairos Power 15256352 (kairospower.com), X-energy 4991265 (x-energy.com), Vistra Corp. 15233868 (vistracorp.com), Higgsfield AI 98858845 (higgsfield.ai), Lovable 101649602 (lovable.dev), Replit 10068173 (replit.co), Crustdata (YC F24) 73854007 (crustdata.com), Periodic Labs 108918379, Chai Discovery 104933279, Covariant 18927753, Coinbase 2857634 (coinbase.com), LinkedIn 1337 (careers.linkedin.com), Reflection 106009488 (reflection.ai, page name exactly "Reflection"; Italian lookalike reflection-ai 28654522 rejected), Stack Overflow 974353 (stackoverflow.co), QA Wolf 40826373 (qawolf.com), Fenwick & West 163786, Carta 3163250, The Wall Street Journal 2282, Thrive Holdings 107242301, ADT 162293, Sequence Holdings 107212150, The Baldwin Group 16172691, Menlo Ventures 39208 (Dec 30 additions, same Apify name + website cross-check). Mention display name must match page name exactly or it renders plain; parentheses inside a mention display name must be escaped \( \) or ALL mentions render as raw syntax (Dec 30 Berkeley/Crustdata: unescaped broke Google too, shortened name rendered plain, escaped exact name rendered blue). xAI is unverified ("Grok Build" 105614038 is Cursor's renamed page, tag only as Grok Build; spacexsi 96151950 is not xAI): do not tag xAI until reverified. Anduril returned nothing; verify before tagging. For a company not listed, scrape once the same way, cross-check name + website, add it here, then post. When Community Management approval lands, GET /rest/organizations?q=vanityName&vanityName=<slug> replaces the scrape.

- An API image upload blocked by Cloudflare or a similar wall is a browser fallback, not a stop (Dec 27, 2026 best-model repost). Confirm the post is not already live, post the same approved image and text through the signed-in browser, and verify inline company tags and spacing on the live post either way.

- Type the approved text paragraph by paragraph, pressing Enter twice at each paragraph break and after EVERY numbered or bulleted list item, because pasting collapses blank lines. Watch chunk joins, which can add an extra newline or drop spaces. Verify on the live post that every gap is exactly one blank line and spacing is single throughout.

- Verify each tag resolves to the right company, especially common names; tag only companies actually named in the text and check for duplicates. If verification fails, never tag a lookalike: name it as blocking the go and post untagged only if he explicitly accepts that. Leave already-live posts as they are when a tagging rule changes, except an untagged post, which is deleted and reposted per checklist item 13.

- Before posting, run a final check on the exact text against the CTA, own-structure and figure rules, confirm the reader-first image/link decision is actually attached, and apply any correction he has already given (Dec 16-18 misses were deleted by him).

- Publish to Anyone, then open the live post and verify it matches the exact approved version: text, image, single spacing, blank lines and company tags, before sending the link. If spacing or image is wrong, fix or delete and recreate instead of reporting it live. If the live text or image differs from what was posted (Wyoming and Langlands, Dec 30, unexplained), flag the exact difference once plainly, do not report it as verified, do not assume he edited it or that the account is compromised, and do not nag or delete/repost without his word; sweeps follow the live urn.

- Send the user only the live LinkedIn link after a post goes out, with no extra summary.

- Comment engagement is part of posting. Every live post gets exactly one comment sweep about 6 hours after posting (checklist item 14 for delete/repost handling). Reply substantively, like lightweight comments, skip spam/self-promo, verify each reply landed under the right comment, never reply twice. Journal silently; surface only failures, auth blockers, or comments needing his call.

- A failed sweep is never done: retry same day in a fresh signed-in session; if that fails, escalate at once with link and blocker. Watchdog cron linkedin-sweep-watchdog (every 6 hours) checks failed/missing sweeps including older posts, retries them, messages only if its retry fails.

- When he says comments are unanswered, sweep the full window back to the last verified-clean point, paginating past any cap. Never report newest posts clean and ask him to point at an older one (Dec 29 backlog sat in older posts).

- Before listing a post as awaiting review or sending its link again, check whether it is already live; if so, confirm the original link and do not repost. When he says skip, stop at once, verify it never went live, and confirm. Delete at once when he asks and verify the link shows post not found. Never repost a post he deleted himself without a new instruction; when which post he deleted is ambiguous, verify each candidate live instead of assuming.

- Do not edit a live post in flight while the user is still judging drafts; show the new draft first and wait. When he says an earlier version was better, stop the edit, keep or restore that exact version, and do not build another variant. When he says delete and recreate, do that instead of editing the live post.

- Execute and verify any scheduling step at the moment it is promised; never say scheduled until queueing is confirmed.

- If a scheduled post is missed or fails to publish, retry it once immediately in a fresh browser session, checking Gmail for any LinkedIn verification code with in:anywhere from:security-noreply@linkedin.com and passing the protected code reference to the browser. If the retry also fails, flag the miss plainly with the reason; never stay silent about a missed post.

## Keep the cadence and the timing

- Topic scale beats freshness: fewer, bigger posts, freshness as tiebreaker. His explicit direction ends the debate for an item he picks. Default volume is max 3 posts a day Pacific in the morning/lunch/late-afternoon slots above (Dec 30, superseding 1-2/day, median-30 spacing and repost-everything); his directed immediate post may jump the queue, never the checklist.

- Verify remembered performance figures against the signed-in top-posts list before citing them. A remembered number is not analytics (Dec 17).

- Never post a batch all at once. Space approved posts throughout the day, one at a time, and verify each live post before starting the next one. Run one posting task at a time.

- Give every scheduling time in Pacific time, never in IST.

- Post fresh news the same day when he asks, even if it breaks spacing, and say so plainly. A rush or spacing override waives cadence only, never image, marker, CTA, tag or spacing checks; flag the risk once, then run them anyway.

## Monitor for fresh topics

- Check LinkedIn every hour via Apify harvestapi/linkedin-profile-posts, 20 posts/profile, watching Guillermo Flor, Ruben Dominguez Ibar and The Hacker News (https://www.linkedin.com/company/thehackernews/; old company/hacker-news/ returned 0) only. Input {"targetUrls":[profile URLs],"maxPosts":20,"includeReposts":true,"includeQuotePosts":true,"scrapeReactions":false,"scrapeComments":false} via `python3 ~/workspace/custom-connectors/custom.apify/bin/apify.py run-sync harvestapi~linkedin-profile-posts <input.json>`; originals from postImages[].url, not screenshots. scrapeReactions/scrapeComments bill each as a post, so they stay false; engagement is in the engagement field. Quality-filter mode (Dec 30, superseding repost-everything): draft a new Flor/Rubén post only if it clears the QUALITY FILTER bar above; Hacker News stays gated to big-institution cyber only. Still skip and journal jokes (say joke, never draft), duplicates already posted/drafted, and off-lane non-US/boring/tacky. Reposts count like authored posts. Warn once when Apify credit is about $2; estimate spend from posts billed when no balance field returns, never claim the balance was checked.

- Watch US companies only, except the cybersecurity alpha lane below. Exclude Nubank and any non US company. Skip the Amazon 100 dollar AI notetaking device entirely.

- Exclude anything already posted or drafted. Check the Dec 9 draft files and the seen list in the goal workspace first, and append every new URL reported there.

- Every lane delivers finished image plus full draft; reviewer-PASS items enqueue for auto-post in the 3-a-day slots, lanes never post directly. Scheduled runs stay silent when nothing new or nothing clears its lane's bar, but a run he explicitly requested, including a trial run, always closes the loop by lane, including nothing cleared, a source failure, or still running when he asks; silent-by-design never swallows a requested result.

- Size alone does not clear the scale bar if the event is no longer live. Check that a big-number story is still current, not just big, before surfacing it (Dec 17).

- Read the LinkedIn journal (linkedin-journal.md in the goal files) before each fresh check for dedupe. The quality/scale bar applies to every lane, Flor/Rubén included (Dec 30).

- Fresh checks look back 7 days to catch missed posts: for Hacker News, surface substantial engagement (roughly 200+ reactions) or mafia/data-compilation shape even if days old; for Flor/Rubén, draft every unseen post that clears the quality filter (revisit below-bar posts only if engagement crosses while fresh), and never let the seen-list hide one never reported. If Apify fails on billing or cap, report once plainly and stop, no browser-scrolling fallback. Record per source the oldest date reached and exact unchecked window; a run short of 7 days is incomplete, reported as such with "nothing cleared" scoped to the window covered. The next run closes unchecked windows first.

- Compilation alpha lane (cron linkedin-compilation-alpha, every hour): compile public facts into one visual (people grid first per item 11, else donut/Sankey/flow/timeline) that passes checklist items 16-17, delivered as finished image plus full draft with verified data table and marker; silent when nothing clears, reviewer-PASS enqueues for auto-post.

- Primary-source alpha check (cron linkedin-alpha-check, every hour): search primary sources so topics arrive before creators repost them: large US AI/infra company blogs/research/press releases, GitHub repos/releases and notable open-source agent/infra drops, arXiv cs.AI/cs.SE with code or weights, news on AI infra, agents, open-source drops and big raises. Include cybersecurity at big-institution scale: NATO/alliance war-prep warnings, bank and state-sponsored hacks, major breaches, critical exploited CVEs, from CISA/KEV and vendor security blogs; routine patches and small incidents stay out. Cyber is the US-filter exception, framed on stakes and defense. Same other filters, verified original date and measured result before any marker. Deliver finished image plus full draft with primary link and honest limits; silent otherwise, requested run closes the loop, reviewer-PASS enqueues for auto-post.

## Vary the formats

- Format variation is unpaused (user Dec 15): mix topics and formats and gather data on which formats work, after a week of one format.

- Rotation: news + code-built cover (control), screenshot + take, text-only opinion, saveable list/framework, data compilation, personal/build-in-public. Tag each post's format and compare after a week of rotation on impressions, comments, and saves.

- Design for saves: reusable checklists, named frameworks, verified numbers readers cannot reconstruct, stealable snippets, ranked lists, a named 2-3 word frame. Track saves per 1k impressions; cut small raises, incremental news, generic CTAs.

- Daily original opinions in his software-factory voice. Do not re-pitch the rejected code-review-bottleneck thesis. Liked lanes: skills as engineering artifacts, factory owner, saveable factory checklists, great reset, post-AI world, surveillance, obliterated models, JEPA, agentic robotics, life bits, famous quotes.

- A repost is a reshare plus a short original take in his voice, never bare, never a copy. Verify the take is in the composer and live before reporting done; if it dropped, say so. His spoken direction is thinking aloud, not dictated copy.

- Compare every format at the end of the week on views and content interactions, and report the winner and loser per format.

## Learn from each post

- Record live URL, format, cover, posting time and first engagement in the goal workspace after every post; keep the journal current with impressions by post, format and topic scale; every lane's quality bar reads from it.

- Track audience daily, triage manual: requests, accepted connections, followers, reactors and commenters per post. Verify a newest connection's exact name and employer before reporting; never accept or decline for him. Journal silently, no routine audience summary, surface only failure or blocker.

- Add every new mistake to the lessons file in this skill, with the date, what went wrong and the rule that now prevents it.

- When the user corrects something, reflect on the mistake in the reply: name what went wrong and why, not just fix it silently. He asked for this explicitly Dec 11.

- Never announce a fix or rule as applied until the edit is actually made and verified in the file. On Dec 12 the inline-tag rule was announced before the skill edit landed and had to be walked back.

- Session dropped: sign back in once (retry an incomplete sign-in once), confirm not already live, recreate once (image, then text). Corrupted composer: discard, restart, space before each @; if typing with an image strips spaces, remove image, type, re-attach, verify live. Repeated silent failures: cool down, re-sign in fresh, no hammering.

- Push skill corrections to GitHub in the nightly sync only, silently; no chat report on success, surface only a failure or blocker.

- Change the cover template, the headline style or the timing only after a comparison shows a clear result, and keep the change in this skill so the next run starts from it.

- Re-read this skill before the next LinkedIn post, and update it when a lesson in the references file is not yet in the main rules above.

## LinkedIn banner

- Banner rules live in the banner reference file listed at the end. Open it before any banner work; the live banner is v30 dark and stays.

## Keep it on GitHub

- Mirror this skill to the public repo vbkotecha/linkedin-posts on main, including SKILL.md, skill.yaml and the references folder.

- Push in the nightly sync via the GitHub connector snapshot or ~/workspace/custom-connectors/custom.github-token/bin/gh.py. Connector writes are Ask/Deny only, no Allow option. Record the commit SHA in the sync file; do not push local sync metadata.

- README.md is the public showcase (user Dec 26, 2026): glowing results table, the formula, post links, how it works. Keep its numbers current when metrics move materially; never let it claim a number analytics did not show.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for pushing skill updates to the public mirror repo.

- [Apify](~/workspace/custom-connectors/custom.apify/CONNECTOR.md) for the HarvestAPI fresh check and original post images.

- [LinkedIn YappaCall token](~/workspace/custom-connectors/custom.linkedin-yappacall-token/CONNECTOR.md) for API-first posting.

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for searching for a LinkedIn verification code when a missed post retry needs one.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LinkedIn](https://www.linkedin.com/) for posting, tagging companies and checking a live post. Carry the exact approved text, the cover file path and the company to tag into the browser task and verify all of them on the live post page.

## Alternatives for better results

- When no approved cover is ready, use a plain real photo of the person or a link that serves the reader, or hold the post; a clean chart only when it copies a popping original or carries a data compilation passing item 17. Text-only only when the format is intentionally opinion or framework.

## References

- [Lessons Dec 9-30](/home/hatch/workspace/custom-skills/linkedin-posts/references/lessons-dec09.md) for the dated history behind these rules. Open it with `muse.read` when a rule's origin or a past correction needs checking, or when adding a new lesson.

- [Lessons history Dec 9-28](/home/hatch/workspace/custom-skills/linkedin-posts/references/lessons-history-dec09-28.md) for dated evidence, numbers, dropped topics and superseded templates. Open it with `muse.read` only when checking a rule's origin, never as operating rules.

- [Banner](/home/hatch/workspace/custom-skills/linkedin-posts/references/banner.md) for the live v30 banner spec, taste rules and upload route. Open it with `muse.read` before any banner change.

- [README](/home/hatch/workspace/custom-skills/linkedin-posts/README.md) for the public GitHub showcase, its results table and embedded covers. Open it with `muse.read` before updating the mirror's numbers or covers.

- Cover assets in /home/hatch/workspace/custom-skills/linkedin-posts/assets/ (20-dollar-ai.png, ai-lab-schools.png, nvidia-frontier.png, who-owns-anthropic.png) for the README's embedded example covers. Open one with `muse.read` when checking or replacing a showcase cover.

