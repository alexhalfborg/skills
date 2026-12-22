---
name: architecture
description: >-
  How the campaign engine fits together, as one reference document. Covers what the four phases are
  and which of them are human-gated, where brand facts live versus campaign work, the artifact chain
  each phase reads and writes, how deliverables are named and logged, and the invariants that are
  never relaxed (never render without approval, never post without a yes for that post, never
  hardcode a brand fact into a skill, never fabricate a generated-media link). Two moments call for it. Read it to orient before picking up
  campaign work in an unfamiliar workspace, where the files are the only state and nothing is
  carried over in conversation. Read it also when the question is about the engine rather than about
  a campaign: how the pieces connect, why a phase is shaped the way it is, where something belongs,
  what a contract requires, or when extending or debugging the engine itself. Trigger on "how does
  the engine work", "how do the phases connect", "where should this live", "what does the manifest
  contract require", "explain the campaign pipeline". Do NOT use it to run a phase or produce
  anything: write-brief, write-message, the expander skills and run-qa each own their own procedure,
  and the binding contracts live in schema/ (preflight.md, campaign-structure.md, plain-language.md),
  which the skills read directly rather than through this document.
---

# Campaign engine

A brand-agnostic marketing campaign engine. It turns a fuzzy goal into a full set of campaign
deliverables through a fixed pipeline of skills, reading everything brand-specific from a per-brand
pack. Nothing in the engine names a specific brand; swap the pack, get a different brand, same
pipeline.

## The one principle that governs everything

**Engine vs brand pack.** The pipeline (commands, skills, schemas) is reusable IP and stays free of
any one brand's facts. All brand-specific content lives in `brands/<id>/` and all campaign work
lives in `campaigns/<slug>/`, in the user's working directory. The engine itself ships as a plugin
and is read-only. So never hardcode a brand name, claim, or asset into an engine skill. If a skill
needs a brand fact, it reads the pack.

**State lives in files, not the conversation.** Each phase writes a durable artifact the next phase
reads. A campaign can be picked up in a fresh conversation because the workspace holds the state. Do
not rely on chat history to carry context between phases.

## The pipeline

Four phases. The first two are human-gated: a person approves before the phase writes its artifact.
Do not automate past a gate, and do not collapse gates. Expansion is where work fans out; QA guards
the seams.

1. **Brief** (`write-brief`, human-gated) reads the pack, runs the intake interview to elicit and
   pressure-test the campaign decisions, and writes `docs/brief.md` (the strategy the whole campaign
   hangs off) plus `system/manifest.yaml` (the deliverable list).
2. **Message** (`write-message`, human-gated) reads the pack and brief, and writes
   `docs/message.md`: the key message, chosen tagline, and master visual concept. It also renders
   2-3 candidate directions, locks the chosen one as a **text-free key visual** in
   `media/key-visual/`, and records a paste-able render prompt in `message.md`. The coupling point
   every image and video deliverable depends on is that rendered, locked still plus one
   `master_visual` spec, so downstream anti-drift binds to a real image, not only prose. The anchor
   carries the subject and look but **no headline, logo, or baked text** — typography is a
   downstream lockup layer (`compose-lockup` for statics, burned-in captions for video), so the
   clean key visual can be re-laid per ratio and animated without warping type. Multiplicity exists
   only at the pick; message commits to exactly one concept and one still.
3. **Expansion** reads the pack, brief, and message, and turns each manifest entry into
   deliverables: text into `content/`, generated media into `media/<deliverable-id>/`. Two shapes
   (see below).
4. **QA** (`run-qa`) checks every artifact against `message.md` and the pack for drift and
   compliance — including generated visuals against `design.md` tokens and the locked master visual
   — reconciles the inline claim/policy flags, and writes `docs/qa-report.md` with a per-artifact
   PASS/WARN/FAIL and a proposed fix per finding. It runs full-campaign or scoped to one
   deliverable, and no expander invokes it: producers feed it, QA reads.

Every skill that produces a campaign artifact appends one line to the campaign's append-only
generation log (`system/generation-log.jsonl`) and then, once per invocation, rebuilds the campaign
page itself, per the `build-site` skill, so `site/index.html` — the whole campaign as one
scrolling page, chronology included — stays current.

## How to operate

- **Before anything else, run the preflight.** `${CLAUDE_PLUGIN_ROOT}/schema/preflight.md` is the
  shared contract for deciding whether this workspace and this campaign are ready, and where to
  route when they are not. Every engine skill defers to it rather than restating the checks.
- Asked to start, plan, or scope a campaign: run `/halfborg-campaign:new-campaign <brand-id> [name]`.
  It validates the pack, scaffolds the workspace, and hands to the brief.
- If the brand is not set up (no `brands/<id>/pack.yaml`): run `/halfborg-campaign:setup-brand` first.
  It captures the brand by conversation and writes a valid pack — plus, when the brand wants a look
  and a founder voice, its `design.md` and its `voice/` files; the user never edits YAML.
- If the workspace itself is fresh (no `engine.yaml` and no `## Campaign engine` block in
  `CLAUDE.md`, or the user asks about setup, connecting fal, or why images will not render): run
  `/halfborg-campaign:setup-engine`. It reports what is wired, scaffolds the workspace, writes the
  engine defaults and the project instructions block, and says how to sign in to fal. It is
  optional and gates nothing — never make it a prerequisite for anything.
- Move one phase at a time and respect the gates. After each gated phase, get sign-off, write the
  artifact, and offer the next phase rather than running ahead.

## Expansion: two entry shapes

The manifest distinguishes these, and picking the right one matters.

- **Asset entries** (`kind: asset`): one entry, one artifact, one expander. Used for standalone
  deliverables via the voice skills `write-personal-post` / `write-customer-story` (blog copy) and
  `write-email` (emails and newsletters), plus `build-landing-page` (a self-contained HTML page,
  written into `media/<id>/`), `explore-visual-ideas` (rough visual idea variations for a deliverable),
  `compose-lockup` (production typographic lockup: headline set onto the clean key visual for a
  static/banner/poster), `edit-talking-head` (a recorded talking-head take cut into a finished
  vertical short: pauses out, stock cutaways in, captions burned on, rendered locally with
  HyperFrames), `write-instagram-post` (an organic Instagram feed post, single image or
  carousel: caption, slide plan, alt text and publish-ready JPEGs, drafted to the limits in
  `schema/social-platforms.md`), and `write-threads-post` (an organic Threads post: text only, a single
  image or a carousel, counted in bytes, one topic tag). A running series of shorts lives in one long-running campaign, one asset entry per
  short. Written deliverables name the concrete voice skill in the manifest `skill:`
  field; `content-writer` is the agent that routes such a request to the right voice skill.
- **Pipeline entries** (`kind: pipeline`): one entry a multi-step pipeline fans out into many
  artifacts. Paid-social ads is the case: `pipeline: ads` runs `write-ad-creative` (campaign mode), then
  `write-video-ad-script`, then `prepare-reference-kit` for any identity-reference gaps, then `generate-video`. It
  owns the Reach / Trust / Sell fan-out. `write-brief` must not enumerate individual ads; the
  pipeline decides the concrete assets. Its statics skip the script: `prepare-reference-kit` makes an
  ad's own scene when the concept calls for one, and `compose-lockup` sets the headline.

One helper sits alongside both shapes rather than being one: `write-hook`, which owns the line that
earns attention for organic content (an email's subject and preview, an article's headline, a
video's title, a short's first-frame line). It is never a manifest entry. `write-email` and the two
blog voice skills call it inline and keep its options in their own doc; a direct request writes
`content/<id>-hooks.md` against the deliverable it was run on. Paid hooks stay inside the ads
pipeline.

One skill sits past expansion, at the edge of the pipeline: `publish-social`, which puts a finished
social draft live on the brand's own account. It is the only skill that publishes anything, it is
never a manifest entry, and no expander calls it. The drafting skills (`write-instagram-post`,
`write-threads-post`, and later one for Facebook) write everything a post needs into `content/<id>.md`;
`publish-social` reads that file cold, re-checks it, and posts only after its own per-post gate
(see Invariants).

## Layout: the plugin versus the workspace

The engine ships as a plugin, installed read-only into a cache directory. Everything the user owns
lives in their working directory. Keep the two straight: never write into the plugin, never expect
brand or campaign files inside it.

**The plugin** (`${CLAUDE_PLUGIN_ROOT}/`, read-only):

```
commands/                     setup-engine, setup-brand, new-campaign
skills/                       every engine skill, including this one
agents/                       six specialists the main thread dispatches: strategist, researcher,
                              content-writer, paid-creative, analyst, qa
schema/                       the contracts (below), plus preflight.md
templates/                    seeds copied into a workspace: engine.yaml, claude-md-block.md, design.md
.mcp.json                     the fal-ai server (fal's OAuth relay, signed in to through /mcp),
                              the pixabay and pexels stock-footage servers (pixabay_key and
                              pexels_key settings), and the meta server for Instagram and Threads posting
                              (instagram_access_token, instagram_user_id, threads_access_token and
                              threads_user_id settings)
```

An agent is a context of its own, not a fifth kind of skill: it either spans several skills and
picks between them, or it fences the tools and the reading a job is allowed. Both shapes invoke the
skills; neither replaces one.

**The workspace** (the working directory, user-owned):

```
CLAUDE.md                     holds the `## Campaign engine` block written by /halfborg-campaign:setup-engine
engine.yaml                   engine-level defaults (model ids, cost). Committed; NEVER secrets.
brands/<id>/
  pack.yaml                   ALL brand facts, including the `ads` block (validated)
  design.md                   design tokens (typeface, colour hex); written by /halfborg-campaign:setup-brand
  voice/                      voice corpus, one file per output type; written by /halfborg-campaign:setup-brand
    shared.md                 rules true of everything the brand publishes (reading level, register,
                              mood, rhythm, product table, phrases to avoid)
    personal-post.md          the founder's first-person byline (persona, opener bank, tells, excerpts)
    customer-story.md         the team's third-person byline
    references/               whole published pieces, if the brand has any
  assets/                     the brand's own real files: logo.svg (embedded by build-landing-page only),
                              product photographs referenced by products[].photo. Not versioned.
campaigns/<brand>-<YYYY-MM-DD>-<slug>/
  docs/                       approved gate artifacts: brief.md, message.md, qa-report.md
  content/                    text deliverables (.md): blogs, concepts, scripts, prompt docs
  media/<deliverable-id>/     ALL generated media, iterations side by side, versioned, never overwritten
  system/                     manifest.yaml, generation-log.jsonl (append-only), README.md
  site/                       generated index.html (gitignored; rebuilt by build-site)
```

**One home per deliverable, status in the log.** Every generated media file lives in
`media/<deliverable-id>/` under a versioned name (`<id>[-<role>][-<seq>][-<ratio>]-v<NN>.<ext>`),
so a deliverable's whole iteration history sits in one folder. Whether a file is a candidate, a
working iteration, the locked anchor, or the shipped final is a **status in the generation log**,
not a folder location; re-renders take the next `v<NN>` and never overwrite. Text deliverables live
in `content/`, edited in place (git carries their history). The full contract — tree, deliverable-id
registration, filename grammar, log schema, and the log step every render skill follows — is
`${CLAUDE_PLUGIN_ROOT}/schema/campaign-structure.md`; skills reference it rather than restating paths.

## Contracts

Validate against the schema, silently fix failures, and never show a user a validation error.

- `engine.yaml` (workspace root) against `${CLAUDE_PLUGIN_ROOT}/schema/engine.schema.json`. Only
  `engine` is required; a file with just `engine: {version: 1}` is valid. Like the pack, it is a
  dial, not a gate: a missing or invalid file is not an error, because every value it holds has a
  literal fallback in the skill that reads it (precedence: invocation argument -> `engine.yaml` ->
  skill default). It is committed and holds **no secrets** — fal is connected by signing in, not by a key.
- `brands/<id>/pack.yaml` against `${CLAUDE_PLUGIN_ROOT}/schema/brand-pack.schema.json`. Only the
  brand skeleton (id, name, positioning) is required; everything else is optional. A thin pack is
  valid: the more it holds, the fewer questions the brief phase asks. Pack richness is a dial, not a
  gate. The one exception is the optional `ads` block: if it is present at all, `ads.presenter` is
  **required**, because the ads pipeline reads the block's presence as proof that a human decided
  who may appear in an ad. Richness is a dial; that guardrail is a gate.
- `campaigns/<slug>/system/manifest.yaml` against
  `${CLAUDE_PLUGIN_ROOT}/schema/manifest.schema.json`.
- Campaign paths, filenames, and the generation log against
  `${CLAUDE_PLUGIN_ROOT}/schema/campaign-structure.md` (prose contract, not JSON Schema; the build
  script lints the log on every run).
- Organic social posts (picture shape and format, caption length, hashtag and @mention counts,
  carousel size, alt text) against `${CLAUDE_PLUGIN_ROOT}/schema/social-platforms.md`, the one home
  for those numbers.
- Whether two paid ads are genuinely different, how many to make, what an ad's own scene may change,
  and how to read ad results against `${CLAUDE_PLUGIN_ROOT}/schema/ad-distinctness.md`. It also
  records which claims about Meta are documented and which are only practitioner opinion.
- Phase readiness and routing against `${CLAUDE_PLUGIN_ROOT}/schema/preflight.md`.
- Everything said to the user against `${CLAUDE_PLUGIN_ROOT}/schema/plain-language.md`. The engine's
  words are for its files; the person reading them is a marketer. The contract carries the
  translation table, the sentence-and-receipt shape every gate uses, and the list of strings that are
  never softened — the verbatim prompt, the model id, the money, a path they can open.
- `message.md` and the `voice/` files are structured but not schema-validated. They are the
  least-guarded seam; `run-qa` is where pack-to-profile and message-to-asset consistency
  should be checked.

**Why ads facts live in the pack but voice does not.** An ads profile holds brand facts: who fronts
an ad, which products are impulse buys, which moments and framings a hook can draw on. Facts belong
in the validated pack, where a schema can guard them. The `voice/` files hold something different:
a writing corpus (persona, opener banks of the founder's real sentences, annotated excerpts,
sample-post pointers). That is prose evidence, not brand data, so it keeps its own markdown.

**Why the corpus is split by output type.** The two bylines contradict each other by design: the
founder opens in the first person and never with a definition, the team writes third person about a
named customer and may open definitionally. Held in one file they would load together and bleed, so
each byline gets its own file and every skill reads `shared.md` plus exactly one of them. What is
true of all the brand's writing — reading level, regional register, mood, rhythm, the product table,
the phrases it avoids — lives in `shared.md` once rather than being restated twice and drifting.
A brand's phrase list lives there too rather than in a skill, because which words read as
machine-written is a voice judgement the brand owns, not one the engine should hold.

Both delta sets — the `voice/` files and `design.md` — are authored by `/halfborg-campaign:setup-brand`: the quick
interview writes what it can from the conversation, and the optional site-read enrichment tier fills
the corpus-only parts (the real opener lines, sentence tells, and sample-post pointers) that only a
brand's published writing can supply. If a would-be delta file's content turns out to be facts the
pack could hold, it belongs in the pack.

The artifact chain is the interface between phases: `docs/brief.md` + `system/manifest.yaml` ->
`docs/message.md` -> `content/` + `media/`. Treat these shapes as fixed; changing one means updating
the phase that writes it and the phases that read it.

## Invariants

- The pack is the source of truth for brand facts. Read, do not ask: anything the pack answers is
  not a question for the user.
- **"The active brand" means `campaign.brand` in the campaign's `system/manifest.yaml`.** That field
  is the authoritative brand link and resolves the pack to `brands/<brand-id>/pack.yaml`. Read it
  rather than asking the user or relying on context carried from `/halfborg-campaign:new-campaign`, so
  a cold-started skill can find its pack in a fresh conversation. The `<brand>` prefix on the
  campaign folder is a human affordance for browsing, never parsed; if prefix and field disagree,
  the field wins. See `${CLAUDE_PLUGIN_ROOT}/schema/campaign-structure.md` section 1.1.
- `mandatories` absent means unconfirmed, not none. Always confirm compliance rather than assuming
  a brand has no rules. Regulated categories (health, beauty, finance, food) usually carry claim
  restrictions and a human approval step before publishing; ask rather than assume.
- Recurring subjects (people, characters) inherit from `message.md` `master_visual.subjects`, and
  `write-message` renders and locks the canonical still they bind to (`master_visual.locked_still`,
  an **exact versioned path** such as `media/key-visual/key-visual-v02.png`; a re-lock renders the
  next version and updates the pointer, never overwrites). That locked still is a **text-free key
  visual**: the headline is not baked in, so the anchor animates and re-lays cleanly. Expanders bind
  to that image and definition rather than reinventing the subject per asset, so a character matches
  across a reel, a static, and everything else, and add the headline themselves — `compose-lockup`
  for statics, edit-burned captions for video. For video, the identity references the model binds to
  are prepared by `prepare-reference-kit` off that same locked still (reuse-first; it generates only
  ad-scoped props/settings, never a recurring subject the master visual never locked — that is
  re-locked in `write-message`). A paid static may sit in its **own scene** (role `base`), derived
  from the locked still: the subjects, palette, motif and `constants` hold, the setting moves.
- Brand design tokens (typeface, colour hex) live in `brands/<id>/design.md`, written by
  `/halfborg-campaign:setup-brand`, not baked into the anchor or hardcoded in an engine skill.
  `compose-lockup` and `explore-visual-ideas` read the typeface name and hexes from there; `build-landing-page`
  reads the whole file.
- Voice is a reference, not a redraft. `pack.voice.skills` names the voice skill(s) expanders
  invoke; the pack does not restate the voice.
- **fal is a sign-in, not a key.** The plugin's `.mcp.json` declares one server, `fal-ai`, pointed at
  fal's OAuth relay (`https://mcp.fal.ai/mcp-relay`). The user connects it once by running `/mcp`,
  choosing the `fal-ai` server and signing in to fal in the browser; Claude Code keeps the token. There
  is no fal key anywhere in the engine, so no skill asks for one, reads one or stores one. To test
  whether rendering is available, check for live `mcp__fal-ai__*` tools, not for a file. Secrets never
  go in `engine.yaml`, a brand pack, a campaign, or the conversation. Never ask the user for a key or
  credentials in chat; point them at `/mcp` or at `/halfborg-campaign:setup-engine`.
- **Everything that is not fal is a plugin setting, never a conversation.** Pixabay and Pexels have
  no sign-in, so their keys are the plugin's `pixabay_key` and `pexels_key` user config; the
  Instagram and Threads tokens and account numbers for posting are `instagram_access_token`,
  `instagram_user_id`, `threads_access_token` and `threads_user_id`. All are stored in secure storage and substituted into their server's
  environment by the harness. No skill reads them. Test for a live `pixabay_search_videos` or
  `pexels_search_videos`, not for a key. Test posting with one `ig_get_profile` or `threads_get_profile` read, because the
  `meta` server starts even with no token entered. Point the user at `/plugin` → **Installed** →
  **Halfborg Campaign Engine**. Point new users at the Pixabay key: Pexels stopped issuing new keys
  in late 2026.
- Not connecting fal is a supported way to run this workspace, not a degraded one. `generate-image` and
  `generate-video` render when the fal MCP is live and otherwise hand back the prompt, model id, and
  settings to run by hand at fal.ai — writing no file, no log line, and no invented URL or cost.
  This is the same "never fabricate a generated-image link" rule seen from the offline side.
- **Never render without human approval.** Every fal call — image and video alike — stops first, in
  two parts: a plain sentence saying what is about to be made and what it costs, then a literal
  receipt carrying the **verbatim prompt**, the exact model id, the resolved settings and the
  estimate. The sentence is what they decide on; the receipt is what they are agreeing to, and it
  never shrinks to read better. It then offers two routes: the engine renders it, or the user renders
  it by hand at fal.ai. This gate lives
  in `generate-image` (step 4) and `generate-video` (step 5), which are the only skills that
  **spend** on fal, so every caller inherits it and no expander may bypass it. Other skills may call
  fal's free `upload_file` (to hand a model a reference picture, or Meta a picture to fetch), never
  a render. It is unconditional: no
  `engine.yaml` value relaxes it, and an earlier "make the visuals" is not standing approval for a
  specific render. A caller with a bounded reroll loop (`compose-lockup`, `prepare-reference-kit`) gates once
  by declaring the reroll cap and worst-case spend up front; work inside that envelope does not
  re-ask, anything beyond it does. The by-hand route is the offline hand-back block, so the two paths
  produce the same artifact — offline it is the only option, online it is the user's choice.
- **Never publish without a yes for that post.** `publish-social` is the only skill that posts to a
  live account, and it stops before every post, in the same two parts: a sentence saying what goes
  out, to which account, and that it cannot be undone; then a literal receipt with the **verbatim
  caption**, the pictures in order with their alt text, the account handle and the AI-label setting.
  One yes covers one post: there is no batch approval, and an earlier "post them all" is not one.
  It is unconditional like the render gate. Around it, three refusals that no instruction overrides:
  the connected account must match the active brand's handle for that platform, `social.instagram` or `social.threads` (so one brand's campaign
  never reaches another's feed); a QA FAIL on the post blocks it; and the post goes out exactly as the
  file holds it, never edited, converted or re-cropped on the way. Not connected is a supported mode:
  it hands back the caption, pictures and alt text to post by hand, and logs nothing. No skill deletes
  or schedules a post, and none of the `meta` server's other tools (comments, messages, deletes,
  token tools) is ever called. No agent's tool list carries a `meta` tool, so posting only ever
  happens in the main conversation, where the person can answer the gate.

## Content house rules

British spelling. Reduce em dashes. Avoid clichéd phrasing that reads as AI-generated. Keep
first-person brand-voice copy in the brand voice and product-fact copy plain. Honour every mandatory
and no-go in the pack.

The same discipline applies to what a skill *says*, not only what it writes: engine vocabulary is for
the files, and the conversation gets plain English. `${CLAUDE_PLUGIN_ROOT}/schema/plain-language.md`
is the contract, and every skill defers to it.

## Local tooling and external skills

See `references/integrations.md` beside this file for what ffmpeg, Node with HyperFrames, the fal
MCP, the two stock-footage MCPs (Pixabay, Pexels) and the meta MCP for Instagram and Threads posting each unlock, and exactly how the engine behaves when any is absent. The short
version: all are optional and none blocks a phase. `edit-talking-head` needs ffmpeg to cut at all
and HyperFrames to render, and hands back a cut list when it cannot render.

Generation prompts are written by `write-generation-prompt`, bundled here (one skill, an image
track for Nano Banana and a video track for Veo / Gemini Omni etc.). Image prompts call it directly;
video prompts reach it through `write-video-ad-script`, which feeds it the script's shot grammar and appends
the result to the script doc. Brand packs reference the generic `write-personal-post` and `write-customer-story`
skills by name (`pack.voice.skills`), also bundled; each reads its brand's writing corpus from
`brands/<id>/voice/`. The remaining externals are the generic `marketing:*` skills and
`xlsx`, which resolve only on claude.ai and degrade gracefully when absent (the agent does the task
directly).
