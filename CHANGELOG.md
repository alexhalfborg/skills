# Changelog

## 0.16.0

**Genuinely different ads, not one ad reworded.** A new contract, `schema/ad-distinctness.md`, says
when two paid-social ads are really two ads: a different reason to care **and** a different picture.
New wording, colours or crops on the same picture are versions of one ad.

- **Planning.** `write-ad-creative` compares its ideas in a table before writing copy and replaces
  near-duplicates. The number in an ad id is now the idea (`EMU-R1`, `EMU-R2`) and the letter a
  one-change test of it (`EMU-R1-a`). By default it plans up to three Reach ideas, one Trust and one
  Sell, fewer when the weekly budget cannot support them. `write-brief` asks for that budget.
- **A scene per ad.** A paid static can have its own picture, made by `prepare-reference-kit` (new
  `base` role in `campaign-structure.md`) and used by `compose-lockup`. The product, people, palette,
  signature element and locked constants stay fixed. Each scene is a render, approved like any other.
  Campaigns made before this carry on using the main picture.
- **Reading results.** `write-ad-creative` and the `analyst` agent work out why an ad is struggling
  before suggesting anything: too little data, nobody stopped, clicks without sales, a tired ad, or
  margins no ad can fix. A tired ad gets a new idea, not a reworded one.
- **Competitors.** `analyse-competitor-ads` also lists crowded angles to avoid copying whole, and
  structures worth borrowing from ads the user supplies from unrelated categories.
- **QA.** `run-qa` warns, and never fails, when two ads in a stage are the same ad twice.

The contract separates what Meta documents (creative diversity, creative fatigue, the learning phase;
checked 2026-12-23) from practitioner opinion, which skills may not state as fact.

## 0.15.0

**Nano Banana 3 for images, Muse Video 2 for video.** fal moved on from the models the engine named:
Nano Banana 3 replaces Nano Banana 2, and Seedance 2.0, the old default for video, has left fal's
catalogue.

- **Images** all run on `google/nano-banana-3`, including headlines laid onto the key visual
  (`compose-lockup`) and reference stills (`prepare-reference-kit`). It is billed by tokens, not per
  picture, so `generate-image` and `compose-lockup` now price the exact request with `estimate_cost`.
- **Video at 720p** defaults to `meta/muse-video-2`: one continuous take of up to 30 seconds, always
  with sound, at about a sixth of Seedance's price per second.
- **Video at 1080p or 4K** steps up to `bytedance/seedance-2.6`, as do silent clips and clips that need
  reference videos, an end frame or cuts inside one generation. A new optional `hires_video_model` key
  in `engine.yaml` changes that model. `write-video-ad-script` settles which one it is writing for
  first.
- **Prompt writing.** `write-generation-prompt` covers Nano Banana 3, Muse Video 2, Seedance 2.6,
  Kling 4.0 and Gemini Omni Flash 1.2, and drops Sora, which fal has retired.

**Upgrading an existing workspace:** `engine.yaml` overrides these defaults, so one written by an
earlier version still names the old models. Update the model ids under `media:` to match
`templates/engine.yaml`.

## 0.14.0

**Pictures from the script's own sources, credited on screen.** When a talking-head script links to
the pages it was researched from, `edit-talking-head` now opens them (`WebFetch`, never an image
search) and looks for a picture of the thing the speaker is talking about:

- **Only what the page licenses for reuse.** Public domain, CC0, CC BY or the UK Open Government
  Licence, as stated for that image on the page and never inferred. CC BY-SA, NC and ND, "all
  rights reserved", nothing stated, and anything credited to a picture agency are refused. A
  figure's own notice outranks its page's licence (`broll-rules.md` §3.2, reasons in §6).
- **Shown as a still with the slow zoom**, full frame or framed as in 0.12.0, ranked above stock
  for its beat, with stock options still offered beside it.
- **Credit burned in** for the whole beat, top left inside the 4:5 crop, copied from the page
  (`Fig. 2: Lee et al. 2024, PLOS ONE, CC BY 4.0, cropped`), and a full credits block with links to
  paste into the post description, which the report says is required, not a courtesy.
- **Logged as `"source":"reference"`** with a new required `licence` field
  (`campaign-structure.md`). `run-qa` fails a source image with no licence, a licence outside the
  four, or a missing or different on-screen credit.
- **Paid shorts** mark each source image `⚠️ CLAIM CHECK:`, and the face rule still applies. The
  `paid-creative` agent gains `WebFetch`, which source cards also needed.

The credit line was checked by rendering at HyperFrames 0.9.6; reading licences off real pages has
not yet been run end to end.

## 0.13.0

**Emphasis on the face, figures that land on the word, and a rhythm check.** `edit-talking-head`
borrows three ideas from huashu-motion's talking-head method
(<https://github.com/alchaincyf/huashu-motion>, MIT). These are ideas only: huashu-motion's own
renderer is not used, and the templates are ours, written for HyperFrames 0.9.6.

- **Highlights and chapter labels on the face.** A sentence that stays on the speaker can now carry
  a highlight (one to four of their words on a block of the accent) or, on a listicle headline, a
  chapter label beside the zoom cut. Both are transparent overlays below the chin, inside the 4:5
  crop and above the captions. Each lands as its word is said, with at most one about every
  4 seconds, never under the title or on the call to action. Files are
  `compositions/<id>-overlay<N>-vNN.html` (`campaign-structure.md` §3.1, `hyperframes.md` §6.5,
  `graphic-cards.md` part 2).
- **Count-up figure card.** The figure counts up from the cut and settles on the exact figure as it
  is spoken, keeping its own symbols and separators. The card is never blank while it waits.
- **Rhythm check.** The plan flags any stretch of more than about 4 seconds on the face with nothing
  new, and cutaways that are all the same length, with a suggestion for each. It never fills them on
  its own.
- **Contrast rule.** Text on brand colours (title, caption highlight, cards, highlights) is chosen by
  the WCAG ratio worked out from `design.md` (`hyperframes.md` §5.1): 4.5:1 for text on the accent,
  3:1 for the accent as large type on the dark. This replaces "when the accent is light".
- **Motion rule.** Templates animate only transforms and opacity, and never read the clock or
  random numbers, so two renders match frame for frame.

Checked by rendering at HyperFrames 0.9.6 over a synthetic take; two-line highlights and chapter
titles were not rendered.

## 0.12.0

**Stock photos with a slow zoom when stock video runs out.** In `edit-talking-head`, a b-roll beat
left with fewer than two usable clips now gets a stock photo search too, on Pexels
(`pexels_search_photos`) and Pixabay (`pixabay_search_images`), in the same order as for video:

- **Every still moves:** one slow, even zoom across its beat (a push in to 1.08 times, or a pull out),
  set in the edit file's timeline. The face and stock clips never get it, and zoom cuts stay hard
  cuts.
- **Full frame or framed, decided by size.** A photo big enough to fill 1080×1920 at the top of the
  zoom fills the frame. A smaller one zooms whole and sharp inside the 4:5 crop, over a blurred,
  darkened copy of itself. A standard Pixabay key returns photos only up to 1280px on the long side,
  so Pixabay stills are framed, which keeps them sharp. Anything under 1280px is rejected.
- **Same rules as clips:** the same rejects (text, logos, `nogos`, faces on paid shorts) plus
  illustrations and posed looks to camera, the same credit and `source_url` in the log, saved as
  `<id>-broll<N>-v<NN>.jpg`. A still is the second step of the fallback list, after a second clip
  search. Reaction moments skip it.
- **Contracts.** `campaign-structure.md` lists a `.jpg` `broll`; `hyperframes.md` gains section 6.4,
  checked by rendering at HyperFrames 0.9.6; the `content-writer` and `paid-creative` agents gain the
  four photo tools.

## 0.11.0

**Talking-head shorts get a title, a shape, graphics and zoom cuts.** `edit-talking-head` now edits
to house conventions, all checked by rendering at HyperFrames 0.9.6:

- **An opening title.** The short's hook appears from the first frame in a solid box of the brand's
  accent colour and typeface, for 3 to 5 seconds. It sits low in the middle of the frame, inside the
  part a 4:5 feed crop keeps. The line is the one picked in `content/<id>-hooks.md` or the script;
  with none picked, `write-hook` is called inline and its options go to the approval stop.
- **Sentence by sentence.** Each sentence opens on the speaker, then cuts to one or more cutaways
  until it ends. The hook, listicle headlines, the turn and the call to action stay on the face. This
  replaces the old pacing rules (a cutaway every 3 to 6 seconds, at most 40% of the runtime).
- **Graphic cards,** drawn by HyperFrames in the brand's colours at no cost: a figure, a phrase, a
  reaction emoji (Noto Color Emoji), a bar chart, a step diagram, and a source card (a mock newspaper
  or web page) for an article or study the speaker cites. A card shows only what was said or
  published. Charts are drawn to scale from zero, and source cards copy the headline exactly, never
  the publication's logo, design or a screenshot. Templates are in the new
  `skills/edit-talking-head/references/graphic-cards.md`.
- **Zoom cuts.** On a single-angle take, a hard cut in to 1.2 times on listicle headlines, key words
  and jump cuts that land on the face, and back out again.
- **Captions** are one fixed size (64px) instead of shrinking on long phrases, grouped at 14
  characters or fewer, and sit lower in the frame, below the title.
- **No meme GIFs or borrowed clips,** with the reasons in `broll-rules.md` section 6 and a fallback
  order for beats that stock cannot fill.
- **Contracts.** `campaign-structure.md` section 3.1 adds the graphic card files; `write-hook` lists
  `edit-talking-head` as an inline caller.

## 0.10.0

**Instagram and Threads posts, drafted and posted.** Three new skills, the first time the engine can
put anything live:

- **`write-instagram-post`** drafts an organic feed post, a single picture or a carousel of up to
  ten slides: the caption in the brand's voice, the opening line before "…more" (from `write-hook`),
  3 to 5 hashtags, alt text for every picture, and the pictures themselves at a feed shape (4:5 by
  default). New pictures go through `generate-image` or `compose-lockup` and their usual cost stops;
  ffmpeg then makes the JPEG copies Instagram accepts. Everything lands in `content/<id>.md`, with the
  caption in a fenced block so a line opening on a hashtag cannot turn into a heading. It never posts.
- **`write-threads-post`** drafts a Threads post: text only (with one link preview), a single
  picture, or a carousel of up to twenty. The text is counted in UTF-8 bytes against Threads' 500
  (emoji cost more than one), with at most five links and one topic tag set as the post's tag, never
  as a hashtag in the text, where the first one would silently become the tag. PNG posts as it is,
  and pictures made for the Instagram post can be reused. Same file shape, so `publish-social` reads
  both alike.
- **`publish-social`** posts a finished draft to the brand's Instagram or Threads account, after a yes for
  **that one post**: a sentence saying it goes public and cannot be undone, then the exact caption,
  the pictures in order, the alt text, the account and the AI-label setting. There is no batch
  approval. It refuses when the connected account is not the brand's own handle, when the final
  check found a FAIL on the post, or when the draft breaks a limit, and it posts the file exactly as
  written. It never deletes, schedules or cross-posts a post (the Threads option to share to
  Instagram Stories is never used). Not set up, it hands back the text and pictures to post from the
  app.
- **Posting needs a token, not a sign-in.** Meta's official MCP servers cannot post organically, so
  posting uses the `@mikusnuz/meta-mcp@2.2.2` server with four new optional settings,
  `instagram_access_token`, `instagram_user_id`, `threads_access_token` and `threads_user_id`.
  Each token lasts about 60 days;
  `skills/publish-social/references/meta-setup.md` walks through getting and renewing it, and
  `/halfborg-campaign:setup-engine` now reports which accounts posting is connected to. Meta fetches
  each picture from a web address, which comes from fal's free upload: no fal spend.
- **One home for the limits.** The new `schema/social-platforms.md` holds every organic limit
  (picture format, size and shape, caption length, hashtags, @mentions, carousel size, alt text),
  each with its source and the date it was checked. Drafting, posting and QA all read it.
- **Brand packs gain an optional `social` block**: the brand's handles (never a credential) and
  hashtag rules, `always` and `never`. `/halfborg-campaign:setup-brand` asks for them.
- **Contracts.** `campaign-structure.md` adds the `slide` role, the `4x5` ratio, JPEG format copies
  logged as `"source":"derived"`, and a `publish` log event (post id and link exactly as Instagram
  returned them) followed by `status: final` on each posted picture. `run-qa` gains platform checks
  for social posts; the campaign page shows a "posted" badge linking to the live post; `write-brief`
  maps Instagram and Threads channels to `write-instagram-post` and `write-threads-post` entries. The fal rule now reads "only
  `generate-image` and `generate-video` spend on fal", which is what it always meant: other skills
  already used the free upload.

No agent can post: none carries a publishing tool, so posting only happens in the main conversation.
Facebook, Reels, Stories, video and chains of Threads replies come later.

## 0.9.0

**Stock b-roll from Pixabay.** Pexels stopped issuing new API keys in late 2026, so new users
could no longer turn on stock search for `edit-talking-head`. Pixabay's keys are still free and
immediate, so it joins as a second library:

- A new optional `pixabay_key` setting and a `pixabay` MCP server
  (`@hanoak/pixabay-mcp-server@1.0.1`, from the same author as the Pexels server).
- With one library connected, the skill searches that one. With both, it searches Pexels first and
  tops up any beat with fewer than three usable clips from Pixabay. With neither, each cutaway still
  comes with a search link, which now points at Pixabay.
- Pixabay has no portrait filter for video, so the skill asks only for clips at least 1920 high
  (upright HD, or 4K landscape) and checks the real renditions before offering one.
- Pixabay clips are logged with `"source":"pixabay"`, the clip's page and the creator, exactly like
  Pexels clips. `run-qa` and the campaign page treat both libraries the same.
- Clips you download yourself and drop in are now checked like any other pick (resolution, length,
  a frame for the face rule) and logged with their library and creator.

Existing Pexels keys keep working. Setup, the README and `/halfborg-campaign:setup-engine` now point
new users at Pixabay and stop suggesting a Pexels key.

To use it, add a free Pixabay key under `/plugin` → **Installed** → **Halfborg Campaign Engine**:
log in at <https://pixabay.com/api/docs/> and copy the key shown there. A library without a key
shows as a failed server in `/mcp`; nothing else is affected.

## 0.8.0

**New skill: `edit-talking-head`.** Hand it a vertical talking-head take filmed on a phone and it
turns the take into a short that is ready to post:

- the pauses, ums and false starts are cut out
- stock b-roll is placed over the jump cuts and the concrete moments
- captions in the brand's typeface and accent colour light up word by word
- the 1080×1920 MP4 is rendered locally

It stops once, before anything is downloaded or rendered, to show the cut and every cutaway
(thumbnails on the campaign page). The hook, the turn and the call to action stay on the speaker's
face.

- **Free and local.** It transcribes on the user's own machine (Parakeet, a one-time download it
  asks about first) and renders with HeyGen's open-source HyperFrames, pinned to `0.9.6` and
  fetched by `npx`. Nothing is billed. HyperFrames' own paid cloud services are never used.
- **Stock from Pexels**, through a new optional `pexels_key` setting (the engine's only key, since fal is now a sign-in) and a `pexels` MCP server
  (`@hanoak/pexels-mcp-server@1.0.2`). Without a key, each cutaway comes with a search link to pick
  by hand. A stock clip is never used without its creator on record. Paid shorts never use stock
  footage of a recognisable person.
- **AI-generated cutaways** are offered only where stock cannot show the idea. They go through
  `generate-video` and its cost question, as before.
- **Without Node** it plans and fetches as normal, then hands back the cut list and the clips to
  assemble in any editor.

**The campaign record learns about media nobody generated.**

- New filename roles: `aroll` (a recorded take), `broll` (a cutaway) and `edit` (the HyperFrames
  project folder, which is a working folder and not a media file).
- Two optional log fields: `source` (`user`, `pexels`) and `credit`.
- `run-qa` now fails a stock clip logged without a creator or link, fails a recognisable stock face
  on a paid short, and checks brand names in burned-in captions.
- `build-site` shows the stock creator where a model name would go.

`content-writer` and `paid-creative` can both call the new skill. `content-writer` gains `Bash` to
do so.

No upgrade steps. To use stock b-roll, add a free Pexels key under `/plugin` → **Installed** →
**Halfborg Campaign Engine**. Until one is set, `/mcp` lists the stock-footage server as failed;
nothing else is affected.

## 0.7.0

**New skill: `write-hook`.** Hand it any organic piece and it suggests up to five ranked hooks for
the surface it is going out on: an email's subject line paired with preview text, an article's
headline, a social post's first line, a YouTube video's title, or a short's single line that works
on the first frame and as its title. Each option is a different angle, ranked with a reason, and
paid off by the content; a stronger hook the piece has not yet earned is set aside with what the
piece would need to add. It never predicts open or click rates.

- It runs with or without a brand or campaign, and says what it could not check. Inside a campaign
  a direct request writes `content/<id>-hooks.md` against the piece it was run on, and puts the
  picked line into the piece only when asked.
- It takes pasted text, a file, a campaign piece, a web link, a script or a video file. From a video
  file it samples frames with ffmpeg; it cannot hear the audio and asks for a transcript when the
  piece is carried by speech.
- **The subject-line method moved out of `write-email`** into `write-hook`, which `write-email` now
  calls for every email. `write-personal-post` and `write-customer-story` call it too, so every
  article now comes back with headline options and the top pick as its H1.
- Paid hooks are unchanged and stay with `write-ad-creative` and `write-video-ad-script`.

No upgrade steps.

## 0.6.0

**fal is now a sign-in, not a key.** The plugin's `fal-ai` server points at fal's own OAuth relay,
`https://mcp.fal.ai/mcp-relay`, instead of `https://mcp.fal.ai/mcp` with a `Bearer` header. fal's
relay takes no API key: the user runs `/mcp`, chooses **fal-ai** and signs in in the browser. The
`fal_key` plugin setting is gone, and so is every instruction to paste a key into `/plugin`. The
server keeps its name, so the tools are still `mcp__fal-ai__*` and no render logic changed.

**Upgrading.** Run `/mcp` once and authenticate **fal-ai**. A key stored under the old setting is
simply no longer used. A fal connector added to claude.ai is a separate connection; the engine uses
its own and needs its own sign-in.

- `.mcp.json`: relay URL, no `headers` (an `Authorization` header switches OAuth off).
- `plugin.json`: `userConfig.fal_key` removed.
- `setup-engine` step 5 now walks through the `/mcp` sign-in; the architecture invariant, the
  integrations reference, `generate-image`, `generate-video`, both READMEs, the `engine.yaml`
  template and the engine schema say "connect fal" where they said "set a key".

## 0.5.0

**A brand's writing voice is now a folder, split by byline.** What was one
`brands/<id>/voice-profiles.md` is now `brands/<id>/voice/`: `shared.md` for what is true of
everything the brand publishes, then one file per byline beside it. The two bylines contradict each
other on purpose — the founder opens in the first person and never with a definition, the team
writes third person about a named customer and may open definitionally — so held in one file they
loaded together and bled. Every voice skill now reads `shared.md` plus exactly one byline file, and
is told in as many words not to read the other.

**Upgrading.** Re-run `/halfborg-campaign:setup-brand` for each brand that has a voice profile. The
voice skills read `voice/` only, so an existing `voice-profiles.md` is no longer found and
`write-personal-post`, `write-customer-story` and `write-email` will route you to setup rather than
draft without a voice. Setup splits the old file for you and leaves it exactly where it is; nothing
is deleted. The version is a minor bump despite that, as 0.3.0 was for the rename — this plugin is
pre-1.0 and says what changed in this file rather than in the number.

### The corpus

```
brands/<id>/voice/
  shared.md            reading level, register, mood, rhythm, products, phrases to avoid
  personal-post.md     the founder's first-person byline
  customer-story.md    the team's third-person byline
  references/          whole published pieces, if the brand has any
```

- `shared.md` exists so that what is true of all the brand's writing is written once instead of
  twice and drifting: reading level and the jargon rule, regional register and its dose, mood and
  tense, paragraph rhythm, geography, trusted sources, the regulated-advice boundary, the product
  table.
- Each byline file holds only what changes with the byline — persona, point of view, greeting and
  sign-off, opener bank, sentence tells, and a new **annotated excerpt bank**: short real passages,
  each with a line saying what it demonstrates. A writing skill can copy a technique from a passage
  it can see; it cannot copy one from an adjective.
- `write-email` picks a byline and loads that one, rather than reading both profiles as it did.

### The avoid-list belongs to the brand now

The hardcoded "banned phrases — instant AI tells" list is gone from `write-personal-post` and
`write-customer-story`. Which words read as machine-written is a voice judgement the brand owns, not
one the engine should hold, so the list lives under **Phrases to avoid** in `shared.md` and the
skills treat it as binding. A brand that deletes an entry has decided the phrase is genuinely its
voice, and that decision stands. Where a brand has no list, the skills fall back to their own
judgement and say so on hand-back instead of pretending the check happened. `setup-brand` always
writes a starter list and a pair of rewrite examples, so no brand starts empty.

### Setup asks better questions

- **It takes a document first.** Many people arrive with a style guide, a page of rules, or the
  prompt they have been pasting into a chatbot, and that is worth more than any interview.
  `setup-brand` asks for it once, then *maps* it rather than transcribing it: each line goes to a
  field, to the excerpt bank, to `pack.yaml` if it turns out to be a fact, or nowhere at all if it
  is generic craft advice the writing skills already carry.
- **Three questions cover what a document usually misses** — who has to understand it, which English
  it is written in, and mood and sign-off. Each leads with a proposed answer built from what the
  brand has already said, so the user confirms or adjusts rather than composes.
- **It writes a core tier, and marks what it inferred.** No opener, tell, excerpt, commentary,
  rewrite pair or sign-off is ever invented. A signature under a real person's name is the worst of
  those, so where nobody has said, it writes "not set" and asks later.

### Templates

New authoring shapes at `templates/voice/` — `shared.md`, `personal-post.md`, `customer-story.md`,
written as a fictional brand called Meadowlark so the structure is copyable and the content plainly
is not. `setup-brand` reads the matching one before it writes.


## 0.4.0

**The final check now has an agent of its own.** `qa` runs the same `run-qa` pass in a separate
context, with no image generation in its tool set, so a compliance check cannot spend money and
reads the finished work rather than the conversation that produced it. Nothing changes about how
the check behaves, and it still runs perfectly well inline.

**Upgrading.** Restart your session after updating — a new agent is not picked up by
`/reload-plugins`. One thing moves: asking *"review this against the brand"* or *"is this on-brand
and compliant"* used to reach the Strategist, and now reaches QA. The Strategist sets direction and
writes the brief; it no longer reviews finished work. It never could open a video to check it, and
its review path depended on an external skill that only resolves on claude.ai.

## 0.3.0

Renamed, for room to grow. The marketplace is about to carry more than one family of skills, and
`halfborg-skills` read as though it owned all of them.

**Upgrading.** Nothing to do — the catalogue carries a `renames` entry, so Claude Code migrates the
plugin on the next session and says so once. Two follow-ups worth knowing about, both below: re-run
`setup-engine` in each existing workspace, and expect old campaigns to show old skill names in their
logs.

### Names

- Plugin `halfborg-skills` → **`halfborg-campaign`**, directory `plugins/halfborg-campaign`, display
  name "Halfborg Campaign Engine". Install is now
  `/plugin install halfborg-campaign@halfborg`. The marketplace is still `halfborg` — that suffix is
  the catalogue's name, never the repo's.
- Skills moved from `skills/campaign/<name>/` up to `skills/<name>/` and dropped the redundant
  `campaign-` prefix, so every invocation changes. A skill that does something is now verb-led; the
  one skill that is pure reference takes a noun.

  | Was | Now | | Was | Now |
  |---|---|---|---|---|
  | `campaign-brief` | `write-brief` | | `customer-story` | `write-customer-story` |
  | `campaign-message` | `write-message` | | `email-newsletter` | `write-email` |
  | `campaign-qa` | `run-qa` | | `landing-page` | `build-landing-page` |
  | `campaign-engine` | `architecture` | | `personal-post` | `write-personal-post` |
  | `campaign-site-builder` | `build-site` | | `reference-kit` | `prepare-reference-kit` |
  | `ad-creative` | `write-ad-creative` | | `video-ad-script` | `write-video-ad-script` |
  | `ai-image-video-prompt-builder` | `write-generation-prompt` | | `visual-ideas` | `explore-visual-ideas` |
  | `competitor-ads` | `analyse-competitor-ads` | | | |

  `compose-lockup`, `generate-image` and `generate-video` were already verb-led and are unchanged.

- One plugin per workflow family, slug `halfborg-<family>`, all under the single `halfborg`
  marketplace as sibling folders under `plugins/`. Never split by client brand or output type.
  Written down in [CONTRIBUTING.md](CONTRIBUTING.md) so the next family does not re-decide it.

### Packaging

- The explicit `skills` array is **gone** from `plugin.json`. That array only ever added to the
  default `skills/` scan; one level shallower, the scan finds all 18 on its own. Adding a skill is
  now adding a folder.
- Catalogue gained a `renames` map. It is append-only — entries stay forever, so a chain of renames
  still resolves for someone upgrading from far back.

### Fixed

- The `architecture` skill (formerly `campaign-engine`) had an unquoted colon-space in its
  `description`, which broke the YAML frontmatter. Claude Code loads such a skill with *empty
  metadata* rather than erroring, so it had no name and no description and was effectively
  unroutable. Now a block scalar, and validated. Its description also claimed to be "the reference
  every other engine skill assumes", which was never true — nothing reads it at runtime — and now
  describes what it actually does.

### Known effects

- **Existing workspaces keep stale commands.** `setup-engine` writes a `## Campaign engine` block
  into your workspace's `CLAUDE.md`, and older ones list `/halfborg-skills:*`. The `renames` map
  migrates the plugin, not text already written into your files. Re-run
  `/halfborg-campaign:setup-engine` in each workspace; it edits the block in place.
- **Old campaign logs carry old skill names.** `generation-log.jsonl` records the producing skill
  verbatim, so a campaign that spans the upgrade holds both vocabularies. The log is append-only
  history and is not rewritten. Nothing keys off that field, so mixed logs render fine.

## 0.2.0

Everything below landed after 0.1.0 was published and reached nobody, because a pinned `version` in
`plugin.json` is the cache key Claude Code uses to decide whether an update exists. Bumping the field
is what ships a release; pushing commits is not.

### How it talks

- New `schema/plain-language.md`, referenced by all 18 skills, the 3 commands and the 5 agents the
  way `preflight.md` is. Every gate and report-back used to be specified as a list of field names, so
  the engine's vocabulary leaked into the conversation. The rule is two columns: file vocabulary
  stays exact because other skills parse it, and chat gets none of it. A short list of strings — the
  verbatim render prompt, the model id, the money, a path you can open — is never softened.
- `/halfborg-skills:setup-engine` opens with a plain welcome before any tool call, instead of a
  silent toolchain probe, and the onboarding text it ends on is a good deal shorter.

### No runtime dependencies

- `campaign-site-builder` reads a campaign's own files and writes `site/index.html` directly rather
  than shelling out to a build script, so Node is no longer needed to preview a campaign. The page is
  one continuous scroll instead of tabs. The ffmpeg check moved into `generate-video`, where it is
  made only when video is actually used.

### Reference images

- Reference pictures are addressed as `#Image1`, `#Image2` and so on, position in the pass order
  being the only thing that binds a file to its handle. Because `#` opens a handle, a colour in a
  prompt is written `deep plum (hex 7A1F3D)`. New optional `refs` array on the `generate` log event
  records what a render actually bound to, as paths rather than ephemeral URLs.
- New `products[].photo` in the brand pack: skills now ask for a real photograph of a live SKU rather
  than synthesising one.

### The brand logo

- `/halfborg-skills:setup-brand` lifts the brand's logo off its website when it reads the site,
  verifies the downloaded bytes really are an image, and saves it to `brands/<id>/assets/`. New
  `brand.logo` in the pack schema (`path`, optional `dark_path` / `kind` / `source_url`, and
  `confirmed`, which is `false` on anything site-lifted). It asks no question and writes nothing it
  could not verify: a favicon is never recorded, and a missing logo is said out loud, not guessed at.
  The lookup order was rehearsed against live sites — a site's own JSON-LD declaration is tried
  before any scan of the header, because a press strip or customer wall is full of other people's
  logos.
- `landing-page` is the sole consumer. It embeds the file, inline SVG or a data URI under ~50KB, so
  the page stays self-contained, and falls back to the brand name set as type. The logo never reaches
  a render: generated visuals stay text-free and logo-free.

## 0.1.0

First release as an installable plugin. Previously a project-scoped `.claude/` workspace that only
worked inside its own repo; now installable into any folder.

### Packaging

- Repo `alexhalfborg/skills` is a marketplace **container**: the catalogue is
  `.claude-plugin/marketplace.json` at the root and each plugin is self-contained under
  `plugins/<name>/`. Install: `/plugin install halfborg-skills@halfborg`.
- Marketplace `halfborg`, plugin `halfborg-skills` — the plugin name prefixes every command and
  skill, so it is the one identifier a user sees constantly. Commands are `/halfborg-skills:*`.
  The `campaign-engine` **skill** keeps its name and is invoked as `halfborg-skills:campaign-engine`.
- Components moved to plugin roots: `.claude/skills` → `skills/campaign/`, `.claude/agents` →
  `agents/`, `.claude/commands` → `commands/`, `.claude/schema` → `schema/`. Skills are grouped by
  domain so a new area is a new category folder; because that is a level deeper than the default
  scan, each is listed explicitly in `plugin.json`'s `skills` array.
- All engine-internal paths rewritten to `${CLAUDE_PLUGIN_ROOT}`, which resolves inline in skill and
  agent content. Workspace paths (`brands/`, `campaigns/`, `engine.yaml`) stay relative to the
  working directory, which is the point.
- The fal.ai key is now a plugin `userConfig` setting, prompted at enable time and substituted into
  the plugin's own `.mcp.json`. It replaces the hand-edited `FAL_KEY` in
  `.claude/settings.local.json`, which remains a documented fallback for unpackaged use.
- `setup/` dissolved. Its human-facing half is this repo's README; the runtime half is
  `skills/campaign-engine/references/integrations.md`. The five components that pointed at it now
  state the one fact each needed inline — a plugin cache path is not somewhere to send a user.

### Bootstrap

- `campaign-engine` skill: the former `CLAUDE.md`, now a plugin skill. A plugin's own `CLAUDE.md` is
  not loaded as project context, so the architecture had to become a skill.
- `/halfborg-skills:setup-engine` grew from a toolchain check into a real bootstrap. It now
  scaffolds `brands/` and `campaigns/`, copies `engine.yaml` from a template, guards `.gitignore`,
  and writes a `## Campaign engine` block into the workspace's `CLAUDE.md` (or `AGENTS.md`) —
  drafting it for review first, editing the existing block in place, never clobbering surrounding
  sections, and asking which file to create when neither exists.

### Out-of-sequence handling

- New `schema/preflight.md`: the shared readiness-and-routing contract, in two tiers. Tier 1 is a
  free context check — the `## Campaign engine` block loading on every turn *is* the proof that the
  workspace is set up. Tier 2 resolves the artifact chain from the filesystem.
- Closed the systematic blind spot: every skill and agent resolved the brand from `campaign.brand`
  in `system/manifest.yaml`, and none but `campaign-brief` said what to do when it was absent. All
  of them now route.
- `campaign-qa` gained gates on the manifest, brief and pack; `competitor-ads` gained a pack gate;
  `generate-image` and `generate-video` now warn before minting a `media/` folder for an
  unregistered deliverable id; `personal-post`, `customer-story` and `email-newsletter` now name
  `/halfborg-skills:setup-brand` as the route for a missing voice profile instead of just stopping.

### Carried over

All four pipeline phases and every expander are as they were. The newest expanders
(`email-newsletter`, `landing-page`, `campaign-qa`, the refactored `compose-lockup` loop,
`competitor-ads`, `reference-kit`) still want an end-to-end run against a live campaign.
