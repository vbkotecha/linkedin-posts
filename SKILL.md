# LinkedIn Posts

## Cover consistency checklist

Every person cover must pass ALL of these before it is shown. The Dario OSS Scanner cover is the reference; match it every time so covers look like one series.

1. Show a human on every post image. Data posts get the recognizable face of the company behind the data; chart alone only when no recognizable person fits or for a compilation visual.
2. Smiling photo. Broad smile showing teeth preferred. Never a stern, unprofessional, or low-quality face. Generate from a real smiling reference when no suitable photo exists.
3. Centered face close-up, face filling most of the frame, minimal shoulders (user Dec 28, 2026 Starlink: "just show his face instead of his shoulders and all that"; a warped/zoomed-out torso fails). Head straight and level, face straight into camera, whole head neatly inside frame with headroom and side space, no tilt, turn or clipped hair. Black/professional outfit, no blue, no zoomed-out framing; regenerate a blue/casual outfit to black/dark. Use a current photo of the person, not a younger one (Dec 28: "that just looks like the younger Elon, not the current Elon"); check the reference photo's date before generating.
4. Warm beige studio background, same vibe on every cover. Not white, not really dark, no office clutter. Regenerate the background onto warm beige from the real photo when needed, keeping face, outfit and pose.
5. Real logo asset only, never typed text, never drawn in code, never a generated/fake-looking mark (Dec 28 Starlink logo: "not real. Doesn't look like it"). Download the actual logo file; when a product brand's mark is weak or unavailable, use the parent company's real logo instead (Starlink is SpaceX, use the SpaceX logo). Logo directly on the photo, harmonious with it, never in a box or pill. Recolor wordmark white/black for contrast, keep brand mark colors. Clear of the person's head, never touching hair/head; if it touches, scale the logo down on the same image instead of regenerating extra headroom. Proper lockup, symbol plus official wordmark asset.
6. Headline: Manrope SemiBold (600), sentence case, "NAME: claim", two lines max, bottom-left over bottom gradient. Not ExtraBold, not all caps, no subhead. Split at a natural phrase break, company + action first, twist second, similar lengths.
7. High resolution source. Verify before building; small source stretched to cover size reads blurry and fails.
8. Look at the finished cover before showing it: centering, smile, logo overlap, background tone, headline weight/spacing, cleanliness at thumbnail and zoom. Fix before showing, not after his catch. NEVER recycle a previous cover or crop a headline off an old cover to reuse its portrait (user Dec 29, 2026 NVIDIA Nemotron cover v1: "Image is not up to standard" — it was the NOCA cover cropped, with a visible seam and boxed logo). Every cover builds fresh from the real reference photo: regenerate background/outfit from that photo when needed, place the real logo asset with no box, headline in code. A reused cover is below standard even when the portrait itself was approved before.
9. Marker check before posting, every post: fresh drop ~1 week = JUST IN, shocking breakthrough = BREAKING, strategic pivot = BIG MOVE, none only when none apply. Alpha/fresh-check topics qualify the same as user-sent topics.
10. Look at the original image first when a topic comes with one: if it looks good, mimic it as close as possible; only fall back on this standardized template when it does not. Never invent a clean version over a popping original.
11. Interesting, not basic, never way-too-AI. Interest from the human face + big numbers in text, not dark AI-card styling.
12. One image at a time when iterating. Show it, wait for go, then post. Space approved posts, verify live, one link each, one comment sweep ~6h after.
13. Tag every company inline at first mention, never people, never end-of-post. Verify the org ID before posting; if unverified, verify it (browser mention search) instead of leaving the name plain. An unresolved org ID is a blocker, not a note to fix after posting: the draft shown for approval carries verified mention syntax for every company, or names the unresolved tag as blocking the go. Never post plain and edit tags in after (user Dec 28, 2026 Starlink: "Delete and repost. Update the skill to know about this."; same day: "why were you editing the fucking posts, and why weren't you just using the API?" / "Make sure that this doesn't occur again."). Post once via API with mention syntax already in the text. The posting helper enforces this: it refuses any post naming a known company without @[Name](urn:li:organization:ID) syntax (--allow-plain only on his explicit instruction). If a post goes live untagged anyway, delete and repost it correctly tagged instead of editing tags in. Verify the mention renders as a tagged link on the live post before sending the link.
14. Comment sweep follows the LIVE post, never a deleted version. When a post is deleted and reposted for any reason (marker, image, tag), in the same turn: update the sweep cron body to the new live urn or remove the old sweep and schedule exactly one for the repost ~6h after it went live. Before ending any posting turn, list sweep crons and verify every pending sweep targets a live urn, exactly one per live post.
15. NEVER RUSH (user Dec 29, 2026 IST, after a rushed post-all shipped wrong markers and weak CTAs): fast "good" approvals are topic approval, not a checklist waiver. Run marker + CTA + tag + image checks on EVERY post before it goes live, one at a time, however fast approvals arrive. Marker judged on event date, not discovery date: a day-old disclosure is JUST IN at most, never BREAKING; a strategic filing/pivot is BIG MOVE even when unconfirmed, hedged in text. Every post ends with save prompt + specific either/or CTA, no rush exceptions.
16. Compilation images must pass the obvious test (user Dec 29, 2026 IST on capex chart: "Not obvious. Also looks like ai slop"; same day CaravanCrawler cover: "Looks too AI, ai slop"): the point lands in one glance at thumbnail size — one huge number, bars/flow a child could read, no decorative gradients, glow, 3D, or generic AI-chart styling. If the takeaway needs the caption to explain it, rebuild or drop. Clean flat Manrope on white/light, real logos, labels inside frame. When in doubt, simpler and bigger numbers. Clear is not viral (user Dec 29 killed capex compilation after 5 versions: "how's it viral? I'm reading 730 billion oh ok"): a compilation needs an arguable fight people will dispute in comments (schools Sankey, who-owns-Anthropic donut, gov-hires grid), not numbers that merely sum to a big number. If the reaction is "big number, ok", drop it before building. No bold display type on compilations (user Dec 29: "make it not bold"); rounded bars + grey tracks + brand-color fills = AI slop tell. When an image reads as slop, rethink the visual direction instead of shipping a bolder/cleaner variant of the same chart (user Dec 29 capex v1-v5, killed: "Can we rethink what the image needs to look like? think it out with multiple sub agents"); a second rejection of the same direction means stop iterating it and rethink or drop.

## Draft the post

- Confirm the topic and subject before drafting. A screenshot or link points to a topic, not necessarily the subject: the company or product is the subject unless he says otherwise. State the topic in one line with the draft. When he narrows a sent item, draft only that slice.

- Before drafting around a person in a screenshot, verify that person's identity and employer from their profile, never from a pronoun, thread position or nearby context. When he says delete and recreate, do that instead of editing in flight.

- Write original words in the user's software factory voice and never copy another creator's post word for word, including third-party book notes: build original notes in a clean book-page style with his angle.

- Report the facts in your own structure; do not echo how the source post was written. Reorder around his angle, not the source's sequence of claims.

- End every post with a CTA: a real question readers can answer, or a save prompt on saveable formats, in every format including text-only. A statement close is not a CTA. The CTA must name the topic's or company's actual shift, never generic.

- Run a draft quality check before showing any draft, against the voice, hook and CTA rules. The draft needs his point of view in at least one takeaway line that says what changes or what it means; if removing his name would leave a neutral summary anyone could post, rewrite it before showing it.

- Topics come from the watch list, primary-source alpha check and compilation lane below; do not source from other creators unless he points to a specific item.

- Keep topics inside the user's niche of software factories, infra, automation and AI agents doing real work, except big-institution cybersecurity in the alpha lane. Skip topics that are only fresh, and skip life sciences.

- Pick topics with real news or a non obvious insight. Skip topics that are common knowledge for engineers.

- Treat "boring" as a final veto and never re-pitch a skipped topic: incremental product or default changes and consumer hardware are boring even when fresh.

- Treat "tacky" as a final veto too, and do not resurrect the topic with a rewrite: philanthropy and wealth-distribution framing is off-lane even when fresh and big.

- When he tells you to forget a topic, drop it from the queue entirely and do not re-pitch it.

- Analyst initiations and price targets are not news, and an incremental UI merge is boring even from a frontier lab. Do not re-pitch either without a new angle.

- An explicit user override beats the niche, US-only and freshness filters for that item only. Flag the conflict once, then draft it, state the real dates plainly, and use no BREAKING or JUST IN marker for old news or a stale compilation; a fresh data compilation still gets JUST IN under the marker check below. A batch override is not batch approval: each item is still shown individually for review before posting in order.

- The user may approve a stale or off-niche post explicitly as a data experiment, not as a filter change (Dec 13: "Do it for just for the data, do stale posts still work?"). Draft it with plain dates and no marker, record it as a stale/compilation test, and compare its numbers later against fresh posts before changing any rule; do not call a verdict from posts only hours old.

- If a sent or sourced item is a joke or satire, say so in one line and do not draft it, unless he explicitly asks for a joke post (Dec 28, 2026 regression joke: "If it's a joke then why did you draft it").

- Treat pasted third-party material as material to verify, not as the user's claim or a post order. Split what is real from what is invented plainly before drafting any verified version. A prediction-market percentage is not news either.

- Use positive framing about every company and never write negativity about a company. Drop any business model critique, tension or question about whether it is a good business, even when the source raises it. Negative data is framed around the positive fix, not the failing company; a negative event with no such angle is skipped, not spun, except big-institution cybersecurity framed on stakes and defense.

- A user-directed negative story is a one-off override, not a repeal of positive-only framing. That direction covers the topic and a similar image type; it does not override the own-words/own-structure rule, so report the facts in his structure with a similar image, not the source's exact text or image. The next negative event still needs its own direction or a positive-fix angle.

- Write posts in American English. Use math not maths and use American spellings throughout.

- Add a real and currently open job listing only for startup raising posts, and sparingly; people save those posts. Verify the role is open on the company's own careers page or its ATS (Greenhouse, Ashby); an undated third-party listing is not verification, so omit the job line instead. Never invent a role, title or link.

- Verify the original announcement date, not the republication date, from the press-release dateline or the company's own post before calling news fresh, and state the real date plainly with no urgency marker for old news.

- Research before building, always. When the user sends a screenshot or topic, first verify who actually said or flagged it, what the primary source claims, and what is explainer framing versus that person's own words, then draft and get or build a picture of that exact person.

- Put a repo, paper or other resource link in a P.S. at the very end of the post, after the CTA, when one drives saves.

- Use the Flor structure for news drafts, with a big news hook first, a short plain English takeaway, a numbered breakdown of three to four points, and a question at the end. Rotated formats under "Vary the formats" keep their own shape.

## Hooks

- Lead with the news, not the setup. The first line must work on its own because LinkedIn truncates after about two lines.

- Make the hook the strongest positive fact, first line. Never open with skepticism, caveats or negation. Accuracy limits still get stated, but after the value, framed as where it stands and what comes next, never as debunking.

- Model the hook on the Dec 8 abc conjecture post: BREAKING, a named actor, a surprising concrete claim and real stakes.

- Use BREAKING only for genuinely shocking hard news, about 1 in 7 posts. Follow a user-directed marker; otherwise decide yourself and apply it unprompted when the post qualifies instead of defaulting to none. A newly published trending interview or resource and an open-source drop qualify for JUST IN or BREAKING as the claim fits; an old quote merely resurfacing does not. Sparing means strict criteria, not plain qualifying posts. Judge the claim itself, not its place in a sequence.

- A marker attaches to the verified breakthrough, never to a quote. Validate the hook assertion before drafting: what was measured, what are the tradeoffs, has anyone credible pushed back? Lead with the measured result in our words; demote a hype quote below the evidence or cut it. A user-directed marker changes the label only, never this check: if the hook is a quote, rewrite it to the verified result before showing or posting, instead of swapping the marker on the same draft.

- Use the siren emoji only occasionally, for a big reveal or number.

- Pre-post marker check, every post, no exceptions, answered in the draft before posting (checklist item 9). Alpha-check and fresh-check topics qualify the same as user-sent topics; a week-old primary-source data drop and a fresh data compilation are JUST IN, and a week-old strategic-pivot story is BIG MOVE, not plain.

- Make every hook one sentence with a named actor, a concrete surprising claim and the stakes. Use no throat clearing and no generic setup.

- Keep the whole post short when the hook carries it, about 120 words.

- Hedge a big unverified claim at the end, not the start.

- Keep the draft short but not too short, easily understandable, and tied to his angle on infra, automation and software factories. Keep jargon out of the post text; any caveat goes in plain English and full technical detail stays in the draft's accuracy flags only, never in the post.

- Verify every number against the primary source before quoting it, and flag company-reported figures as not independently reproduced. Browser-read and fresh-check figures can be wrong, and a missed first search is not proof a claim is unverified: check the founder's or company's own same-day post before calling a topic stale or skip-worthy.

- Never speculate about an unnamed party to a deal. An unnamed counterparty stays unnamed in the hook, breakdown and cover until a primary source names it.

- Re-verify compilations company by company and recompute the total from verified figures only; never carry over the source list's headline total. Distinguish aggregates from the subject's own share and keep unlike quantities apart: registered fleet is not cars actively carrying riders, and design capacity is not current output.

- Attribute an unconfirmed claim in the hook and on the cover, not just in the flags, separate it from what is confirmed, and use no BREAKING or JUST IN marker for it. An unconfirmed single-source claim the user overrides in still posts hedged.

- Schedule a follow-up check when an unverified claim goes live on the user's marker direction, and report what that check finds. A user directed marker is not verification; never present it as verification or upgrade the claim later without the check.

- Verify titles, deal status and quote attribution the same way, and never upgrade them later: a vote on a draft agreement is not a signed deal, an unclosed acquisition has not closed, and a quote with no primary source gets no claimed essay or interview. Check current facts before correcting the user.

- Match the photo to the exact person quoted or named, first name included; same surname and same company is not a match. Verify the quote/photo pairing and the original date before posting.

- Apply a one-line wording correction everywhere at once, post text, cover and accuracy flags, and use neutral, non-judgmental terms.

- Record accuracy flags in the drafts file when a source does not support a figure in the draft.

- Treat any screenshot or image the user sends as reference only, never as the post image, unless he explicitly says post the screenshot or that the exact same image is fine; that permission is for that post only. Crop to the relevant part; do not post the surrounding screenshot UI, and call a leaked render a leaked render, not a photo.

- Show the exact draft text in full for every draft, never as one-line summaries, with the finished image, never image alone. Get per-post approval before posting or scheduling; approval is never a batch, so a "post them all" yes means post the already-reviewed item now and show the rest as drafts. Never auto post from a scheduled run without that review. For a topic or screenshot he sends, do not add a redundant "Post it?"; fresh-check/alpha/compilation finds arrive as finished drafts ready to approve, never a topic list asking which to draft.

## The formula (validated Dec 26, 2026)

What breaks out, in order: 1. Arguable data compilations with a Sankey/flow visual, redrawn from source data with attribution, never copied. 2. A person quitting or speaking out on principle, person cover, BREAKING when it qualifies. 3. Recognizable face + strategic pivot, person cover, BIG MOVE. Insider finance mechanics with no face and no arguable data stays flat.

## Build the cover in code

- Build the cover with ~/workspace/goals/linkedin-branding-and-content/files/build_cover.py, never as a webpage screenshot and never with the image generator, except the generated-portrait case in the template below.

- Person cover build: full-bleed photo, proper aspect-ratio crop only, never stretched onto a blurred background, bottom gradient. Leave headline text off for less-known people. When no suitable smiling photo exists, or the only real photo is small or low quality, generate the portrait from a real reference photo, same face and hairstyle, and show it for approval; never generate a face with no real reference.

- Never use a flat solid graphic background behind a cutout and never add abstract decoration such as dots, diamonds or plus marks; the warm beige studio background is part of the photo.

- Render an official SVG logo with cairosvg in the rembg Python environment and recolor the wordmark white or black for contrast before you use it, keeping brand mark colors.

- Check every cover headline as a sensible plain sentence, not just for layout; read it aloud before building. A deadline, date or figure must attach to the thing it actually modifies (Dec 11 encryption deadline headline).

- Leave out any kicker line and any investor or sponsor footer, since those marks belong to other brands and not to the user.

- Show the exact finished image to the user and wait for his explicit go before starting to post, for every image-bearing post whatever the format. Topic or draft approval is not image approval, asking "And image?" is a request to see it, not a go, and a topic or screenshot he sent himself still needs this separate image gate. Show candidate covers for only one post per message; a "go" that could mean either of two shown posts is ambiguous, so name the post and confirm before posting or deleting anything. Use only the approved template, plain real photo, generated-portrait exception, or clean chart copying a popping original; never invent a style to move faster. Exceptions: exact image he says is fine, reshare embed, or link. Thumbnail-check, show, wait, then post; no approved image ready means hold.

- Every draft gets an explicit reader-first image/link decision, stated with the draft: code-built cover, plain real photo, clean chart, reshare embed, or link, or intentional text-only with the reason (opinion/framework). Text-only is a choice with a stated reason, never the default for news.

- When there is no popping original visual to copy, do not invent a card, timeline, tweet-collage graphic or data chart built from numbers in the text and never fabricate a tweet avatar, link card or UI that was not in the original. Default to the person cover template above, especially for breaking news whose only source visual is a tweet.

- Data and research posts default to the recognizable person's cover with the numbers in the text; a chart alone only when no recognizable person fits, when mimicking a popping original, or for a compilation visual. A research result with numbers but no original chart to copy is person-led, not a data post. Check the background photo for a wrong-brand wall logo and heads behind the subject. Never use a product render as a real photo.

- Vary the person photo per post, especially for repeat companies: never reuse the same founder photo across consecutive covers for one company. Keep the background vibe, logo placement and headline style consistent so covers read as one series.

- When adding an entry to the build cover script, anchor the edit on a unique surrounding block, never a bare bracket; a bare-anchor edit Dec 11 inserted the Flora entry inside another function and broke the file.

- Original first: if it looks good, mimic it close in your own build; else standardized template. Never post the creator's exact file or logo; rebuild with real photos/data and subject logos where the original has them. Charts are Manrope ExtraBold, big, bold and full-frame with large labels; set the 800 variation axis explicitly with set_variation_by_axes([800]) in PIL, since matplotlib fontweight=800 renders thin. Pack colored headline segments by measured text width with one normal space, never guessed x positions, and zoom-check the joins. Every label and footnote stays inside the frame, wrapped if needed; clipped text is a failed image. Omit leader lines and ticks even when the original has them, and place labels directly. Show original and rebuild side by side at the same 1:1 size and inspect that comparison at thumbnail and zoom for weight, overlaps, clipping, logo placement and cleanliness before asking for a go. Tweet collages use Twitter font. Interest from face, data shape and big numbers, not dark AI-card styling.

## Post through the API, browser as fallback

- Use the current API access for whatever the API allows; for everything else use his signed-in browser login (Dec 25, 2026). Community Management API was still "Review in progress" (step 1 of 2, Access Form Review) at the Dec 29, 2026 portal check, company association with YappaCall verified Dec 25, no action items; decision comes by email. Weekly Tuesday portal check (user approved Dec 29): stay silent while in review, ping him the day it flips, then regenerate token with new scopes the same day and retest stats/comments. "Share on LI + OIDC" has Share/Sign In.

- Post through the official LinkedIn API first: `python3 ~/workspace/custom-connectors/custom.linkedin-yappacall-token/bin/linkedin_post.py post <image_or_-> <text_file>` (token expires around Feb 23, 2027; regenerate then). Tag companies inline at first mention with `@[Exact Name](urn:li:organization:ID)`, verify each organization ID before posting, never plain names, escape other reserved characters like `~`, and verify mentions render clickable live before sending the link. Verified organization ID mapping (scraped once via Apify harvestapi/linkedin-company Dec 29, 2026 IST, cross-checked name + website; use @[Name](urn:li:organization:ID) directly, no browser tagging): SpaceX 30846, Palo Alto Networks 30086, Terra Security 104627992, Harvey 89566597, Databricks 3477522, Robinhood 3254263, OpenAI 11130470, Anthropic 7936402 (note: earlier 74126343 in this file was wrong/unverified, do not use), NVIDIA 3608, Google DeepMind 1594050, Microsoft 1035, Meta 10667, Google 1441, Amazon 1586, Apple 162479, Tesla 15564, CrowdStrike 2497653, Cloudflare 407222, Palantir Technologies 20708, CoreWeave 36121341, Perplexity 88007673, Mistral 94273421, Ramp 1406226, Adobe 1480, Salesforce 3185, Oracle 1028, Intel 1053, AMD 1497, Broadcom 3072, TSMC 8869, Micron Technology 3690, Stripe 2135371, Airbnb 309694, Uber 1815218, Netflix 165158, Spotify 207470, Shopify 784652, Qualcomm 2017, Hugging Face 11193683, World Labs 104959210, Applied Compute 109350370, Intercom 2491343, Modular 81739298, Citrix 2641, Alphabet Inc. 8074624, SoftBank Group Corp. 4786649 (Dec 29 additions, same Apify name + website cross-check). xAI slug returned "Grok Build" 105614038 (Cursor's renamed page; tag it only as Grok Build, never as xAI) and spacexsi returned "SpaceX Super Intelligence" 96151950 (the old bad xAI ID); neither is a verified xAI page, do not tag xAI until reverified. Anduril slug returned nothing; verify before tagging. For any company not in this mapping, scrape it once the same way (harvestapi/linkedin-company on its linkedin.com/company/<slug> URL, cross-check name + website), add it here, then post. Official Organization Lookup API needs rw_organization_admin (Community Management approval still in review Dec 29); when approved, GET /rest/organizations?q=vanityName&vanityName=<slug> replaces the scrape.

- An API image upload blocked by Cloudflare or a similar wall is a browser fallback, not a stop (Dec 27, 2026 best-model repost). Confirm the post is not already live, post the same approved image and text through the signed-in browser, and verify inline company tags and spacing on the live post either way.

- Type the approved text paragraph by paragraph, pressing Enter twice at each paragraph break and after EVERY numbered or bulleted list item, because pasting collapses blank lines. Watch chunk joins, which can add an extra newline or drop spaces. Verify on the live post that every gap is exactly one blank line and spacing is single throughout.

- Tag companies mentioned in the post as linked company mentions, ALL of them INLINE at first mention, never an end-of-post tag line (Dec 12, final: "ensure in line tags are occurring. Not after"). Never tag a person. If the inline mention picker is finicky, retry and verify the org ID through browser mention search instead of leaving a verifiable company plain or moving tags to the end. Leave already-live posts as they are when this rule changes.

- Verify a tag resolves to the right company before publishing, especially for common names. Only after that verification fails, leave the company untagged rather than tagging a lookalike, name it as blocking the go, and post untagged only if he explicitly accepts that. Only tag companies actually named in the post text, and check for duplicate tags before publishing (Dec 12).

- Before posting, run a final check on the exact text against the CTA, own-structure and figure rules, confirm the reader-first image/link decision is actually attached, and apply any correction he has already given (Dec 16-18 misses were deleted by him).

- Publish to Anyone for global visibility, then open the live post page and verify the text, single spacing throughout including after mentions, the blank lines, the company tag and the image before sending the link. If spacing or the image is wrong, fix or delete and recreate first instead of reporting it live.

- Send the user only the live LinkedIn link after a post goes out, with no extra summary.

- Comment engagement is part of posting. Every live post gets exactly one comment sweep about 6 hours after posting, tied to that post, not a standing cron (checklist item 14 for delete/repost handling). Reply to substantive comments with a real point or follow-up question, like lightweight comments without replying, skip spam/self-promo, verify each reply landed under the right comment, and never reply twice. Journal replies silently; surface only failures, auth blockers, or a comment needing his personal call. Never make him remind you. A failed sweep is never done (user Dec 29, 2026, after acquisitions sweep died on sign-in and comments sat unanswered: "Make sure these are caught and rectified or escalate. Or retry or whatever"): on any sweep failure, retry it in a fresh signed-in browser session the same day; if the retry also fails, escalate to the user immediately with the post link and what is blocked. A sweep that journaled a failure and stopped is a defect, not a completed sweep. A watchdog runs every 6 hours checking for failed or missing sweeps, retries them itself in a signed-in session, and messages the user only if the retry also fails (user Dec 29: "Make sure these are caught and rectified or escalate"); missing includes older posts whose sweep never ran, not just the newest post — Dec 29 catch-up found unanswered comments across Dec 27-29 posts.

- Before you list a post as awaiting review, or send its link again, check once whether it is already live (Exa, Dec 10). When a post is already live, confirm the original link and do not post it again.

- When the user says skip a post, stop at once, check that it never went live, and confirm that to the user (Valkai and AssemblyAI, Dec 10).

- Delete a post at once when the user asks, verify the link then shows post not found, and do not repost it with the same wrong image. Never repost a post he deleted himself without a new instruction; when which post he deleted is ambiguous, verify each candidate's live status instead of assuming (Dec 18).

- Do not edit a live post in flight while the user is still judging drafts; show the new draft first and wait. When he says an earlier version was better, stop the edit, keep or restore that exact version, and do not build another variant. When he says delete and recreate, do that instead of editing the live post.

- Execute and verify any scheduling step at the moment it is promised; never say a post is scheduled until the queueing is confirmed (Palantir, Dec 10).

- If a scheduled post is missed or fails to publish, retry it once immediately in a fresh browser session, checking Gmail for any LinkedIn verification code with in:anywhere from:security-noreply@linkedin.com and passing the protected code reference to the browser. If the retry also fails, flag the miss plainly with the reason; never stay silent about a missed post.

## Keep the cadence and the timing

- Topic scale beats freshness for fresh-check selection: fewer, bigger posts. Small or niche topics stay skipped, and freshness is the tiebreaker, not the filter (Dec 16 data in the journal). His per-post "go" still ends the debate for an item he picks.

- Cap volume at 1-2 posts a day unless he directs more that day, spaced in the US morning, and hold approved drafts for that window instead of posting on IST time (Dec 17). Broad ownership/money hooks and numbered save lists; high volume cannibalizes.

- Verify remembered performance figures against the signed-in top-posts list before citing them. A remembered number is not analytics (Dec 17).

- Never post a batch all at once. Space approved posts throughout the day, one at a time, and verify each live post before starting the next one. Run one posting task at a time.

- Give every scheduling time in Pacific time, never in IST.

- Post fresh news the same day when the user asks for it, even if that breaks the normal spacing, and say plainly that it does. A rush or spacing override waives cadence only, never the image decision, spacing or final checks; flag the quality risk once, then run the checks anyway (Dec 17).

## Monitor for fresh topics

- Check LinkedIn every 3 hours via Apify (user Dec 29, 2026 IST: "Run the cycles every 3 hours actually. We need more content") harvestapi/linkedin-profile-posts, 20 posts/profile, watching Guillermo Flor, Ruben Dominguez Ibar and The Hacker News (https://www.linkedin.com/company/thehackernews/, cybersecurity outlet, verified Dec 29 PST returning posts; user confirmed the swap) only. Run input {"targetUrls":[profile URLs],"maxPosts":20,"includeReposts":true,"includeQuotePosts":true,"scrapeReactions":false,"scrapeComments":false} through `python3 ~/workspace/custom-connectors/custom.apify/bin/apify.py run-sync harvestapi~linkedin-profile-posts <input.json>`, and get originals from postImages[].url, not browser screenshots. Engagement counts come back in the engagement field; scrapeReactions/scrapeComments bill each as a post, so they stay false. Reposts count as candidates like authored posts, judged by engagement; check both associated/reposted and authored shapes. Aging posts are re-evaluated each check with updated engagement and can surface when they cross the bar. Topics clearing the bar arrive as finished image plus full draft ready to approve (original-vs-ours 1:1 when recreating a visual), never a topic list asking which to draft. The old company/hacker-news/ URL returned 0 posts; thehackernews is the verified page. Warn the user once when Apify credit is about $2 to top up; estimate spend from posts billed in the run log when no balance field returns, instead of claiming the balance was checked.

- Watch US companies only, except the cybersecurity alpha lane below. Exclude Nubank and any non US company. Skip the Amazon 100 dollar AI notetaking device entirely.

- Exclude anything already posted or drafted. Check the Dec 9 draft files and the seen list in the goal workspace first, and append every new URL reported there.

- Every lane delivers finished image plus full draft ready for per-post approval and never posts automatically. Scheduled runs stay silent when nothing clears the bar, but a run he explicitly requested, including a trial run, always closes the loop by lane, including nothing cleared, a source failure, or still running when he asks; silent-by-design never swallows a requested result.

- Size alone does not clear the scale bar if the event is no longer live. Check that a big-number story is still current, not just big, before surfacing it (Dec 17).

- Read the LinkedIn journal (linkedin-journal.md in the goal files) before each fresh check and surface only scale-clearing topics; stay silent on small niche raises instead of pitching skip lists.

- Fresh checks look back over each source's last 7 days, not only at new posts: surface any post with substantial engagement (roughly 200+ reactions) or mafia/data-compilation shape even if days old, and never let the seen-list hide a high-engagement post that was never reported. A scheduled check stays silent when a complete check finds nothing new; a requested run closes the loop above. If an Apify run fails on billing or cap, report that once plainly and stop, with no browser-scrolling fallback. Record per source the oldest date reached and the exact unchecked window; a run short of 7 days is incomplete, reported as incomplete with "nothing cleared the bar" scoped to the window covered, never as silent no-news. The next run closes unchecked windows first.

- Compilation alpha lane (cron linkedin-compilation-alpha, every 3 hours, user Dec 29, 2026 IST "On all fronts"): compile public facts into one visual (grid/donut/Sankey/flow/timeline) and deliver it as finished image plus full draft ready to approve, with verified data table and marker applied; scheduled run silent when nothing clears, never post before his per-post go.

- Primary-source alpha check (cron linkedin-alpha-check, every 3 hours, same cadence as the watch list): search primary sources directly so topics arrive before LinkedIn creators repost them: company blogs, research and press releases from large US AI/infra companies, GitHub repos and releases from those orgs and notable open-source agent/infra drops, arXiv cs.AI/cs.SE papers with code or weights, and news search for AI infra, agents, open-source drops and big raises. Also cover cybersecurity at big-institution scale: NATO/alliance war-prep warnings, bank and state-sponsored hacks, major breaches and critical exploited CVEs from primary sources such as CISA/KEV and vendor security blogs; routine patches and small incidents stay out. Cyber is the exception to the US-company filter, framed on stakes and defense, not negativity about a company. Otherwise same filters: niche, US companies, scale-clearing, boring/tacky vetoes, positive framing, verified original date and measured result before any marker. Deliver finished image plus full draft ready to approve when something clears, with primary link and honest limits in the flags; scheduled run silent otherwise, requested run closes the loop; never post automatically.

## Vary the formats

- Format variation is unpaused (user Dec 15): mix topics and formats and gather data on which formats work, after a week of one format.

- Rotation: news + code-built cover (control), screenshot + take, text-only opinion, saveable list/framework, data compilation, personal/build-in-public. Tag each post's format and compare after a week of rotation on impressions, comments, and saves.

- Design for saves (Dan Johnson tip relayed Dec 15, 2026): checklists people will use later, named frameworks, verified numbers worth referencing, stealable config snippets, job listings on startup-raise posts, ranked lists, "steal this" templates. Explicit save prompts only sparingly.

- Daily original opinions (Dec 16): research every day, then draft original opinions in his software-factory voice, drawing on what past posts taught. Do not re-pitch the rejected code-review-is-the-bottleneck thesis. Liked lanes: skills as engineering artifacts, the job becoming factory owner, saveable factory checklists, great reset, post-AI world, surveillance, obliterated models, JEPA, agentic robotics, and bits about life or quotes from famous people.

- Build deliberately for saves and sends: big-company or huge-number hook, a named 2-3 word frame, a list of 3-5 verified numbers readers cannot reconstruct, a frame-specific CTA, and an occasional manager-forward send trigger. Track saves per 1k impressions in the journal; cut small raises, incremental product news and generic CTAs.

- Make a repost a repost plus a short original take in the user's voice, never a bare reshare and never a copy of the original. Verify the take is present in the composer and on the live post before reporting it done; if it dropped, say so plainly (Dec 17). His rough spoken direction for a take is thinking aloud, not dictated copy: write it cleanly in his voice.

- Compare every format at the end of the week on views and content interactions, and report the winner and loser per format.

## Learn from each post

- Record the live URL, format, cover, posting time and first engagement numbers in the goal workspace after every post, and keep the journal current with impressions by post, format and topic scale (Dec 16: "Make sure to have a journal where you're noting these things down"); the fresh-check bar reads from it.

- Track audience daily, triage stays manual: connection requests, accepted connections, new followers, and who reacts to and comments on each post. Recheck reactor lists fresh and verify a newest connection's exact name and employer from their profile or a connections search before reporting. Never accept or decline requests for him. Journal the daily check silently and send no routine audience summary; surface only a failure or blocker.

- Add every new mistake to the lessons file in this skill, with the date, what went wrong and the rule that now prevents it.

- When the user corrects something, reflect on the mistake in the reply: name what went wrong and why, not just fix it silently. He asked for this explicitly Dec 11.

- Never announce a fix or rule as applied until the edit is actually made and verified in the file. On Dec 12 the inline-tag rule was announced before the skill edit landed and had to be walked back.

- If LinkedIn drops the session, errors mid-post, or the browser is lost, sign back in once with the saved login, confirm the post is not already live, then recreate it once: re-upload the image first, then type the text. Retry an incomplete sign-in once before giving up. If the composer is corrupted, discard the draft and restart fresh, typing with a space before each @ so the mention picker triggers cleanly; if typing with an image attached strips every space, remove the image, type with inline mentions, then re-attach and verify spacing live. On repeated silent publish failures, cool down and re-sign in fresh instead of hammering retries, confirming the post is not already live before recreating it.

- Push corrections and reflections to this skill and to GitHub once a day at night, not continuously (Dec 11: "You should be doing it once a day at night"). The nightly sync reviews the day, updates the skill, and pushes silently; no chat report on success, including when something was pushed. Surface only a failure or blocker that stops the sync.

- Change the cover template, the headline style or the timing only after a comparison shows a clear result, and keep the change in this skill so the next run starts from it.

- Re-read this skill before the next LinkedIn post, and update it when a lesson in the references file is not yet in the main rules above.

## LinkedIn banner

- Banner rules live in the banner reference file listed at the end. Open it before any banner work; the live banner is v30 dark and stays.

## Keep it on GitHub

- Mirror this skill to the public repo vbkotecha/linkedin-posts on main, including SKILL.md, skill.yaml and the references folder.

- Push skill updates to GitHub in the nightly sync, using the GitHub connector snapshot push or the helper at ~/workspace/custom-connectors/custom.github-token/bin/gh.py. Connector writes are Ask/Deny only, with no Allow option; never tell the user otherwise. Record the commit SHA in the adjacent sync file. Do not push local sync metadata.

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

- When no approved cover is ready, use a plain real photo of the person or a link that serves the reader, or hold the post; a clean chart only when it copies a popping original or carries a data compilation. Text-only only when the format is intentionally opinion or framework.

## References

- [Lessons Dec 9-29](/home/hatch/workspace/custom-skills/linkedin-posts/references/lessons-dec09.md) for the dated history behind these rules. Open it with `muse.read` when a rule's origin or a past correction needs checking, or when adding a new lesson.

- [Lessons history Dec 9-28](/home/hatch/workspace/custom-skills/linkedin-posts/references/lessons-history-dec09-28.md) for dated evidence, numbers, dropped topics and superseded templates. Open it with `muse.read` only when checking a rule's origin, never as operating rules.

- [Banner](/home/hatch/workspace/custom-skills/linkedin-posts/references/banner.md) for the live v30 banner spec, taste rules and upload route. Open it with `muse.read` before any banner change.

- [README](/home/hatch/workspace/custom-skills/linkedin-posts/README.md) for the public GitHub showcase, its results table and embedded covers. Open it with `muse.read` before updating the mirror's numbers or covers.

- Cover assets in /home/hatch/workspace/custom-skills/linkedin-posts/assets/ (20-dollar-ai.png, ai-lab-schools.png, nvidia-frontier.png, who-owns-anthropic.png) for the README's embedded example covers. Open one with `muse.read` when checking or replacing a showcase cover.

