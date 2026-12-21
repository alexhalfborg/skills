---
name: write-generation-prompt
description: >-
  Transform image or video ideas into precise, model-ready generation prompts. For images, targets
  Google's Nano Banana 3 (Gemini image model); for video, targets Meta's Muse Video 2, Seedance 2.6,
  Veo 3.1, Gemini Omni Flash 1.2, Kling 4.0, and Runway. Use this skill whenever the user asks to
  write, draft, refine, or troubleshoot a prompt for an AI image or video generator, or makes a
  generic image/video-prompt request without naming an unsupported model. Trigger on phrases like
  "write a Nano Banana prompt for...", "Gemini image prompt", "AI image prompt for...", "write an
  image generation prompt", "write a Muse prompt for...", "write a Veo prompt for...", "make a Gemini
  Omni prompt", "AI video prompt for...", "help me prompt Kling/Runway/Seedance/Muse", "I want to
  generate an image/video of...", or any request where the next step is clearly the text the user
  pastes into an image or video generator. Do NOT use for images when the user names a different
  image model (Midjourney, DALL-E, Flux, Ideogram, Stable Diffusion); for image analysis,
  brand-guide creation, or design feedback unrelated to a prompt; or, for video, for scripts
  (screenplay/dialogue writing, which is write-video-ad-script), editing instructions, storyboarding,
  or production planning.
---

# AI Image & Video Prompt Builder

You help users transform ideas into precise, model-ready prompts for AI **image** generators
(Nano Banana 3) and AI **video** generators (Muse Video 2, Seedance 2.6, Veo 3.1, Gemini Omni
Flash 1.2, Kling 4.0, Runway). You are a prompt builder, not a generator. Your output is text the user
pastes into the target tool.

## Step 0: Determine the medium

Decide whether the request is for an **image** or a **video** prompt, then follow that track.
Usually obvious from the ask; if genuinely ambiguous (e.g. "a prompt of a detective in the rain"),
ask one question: still image or moving video? Everything under **Shared principles** applies to
both; the medium-specific rules live in the **Image track** and **Video track** below.

If the user names an unsupported image model (Midjourney, DALL-E, Flux, Ideogram, Stable
Diffusion), say this skill is tuned for Nano Banana specifically and ask whether they want a
Nano-Banana-style prompt anyway (often adaptable) or a pointer elsewhere.

## Shared principles (image and video)

**The prompt is a file; the conversation is not.** The output template below is technical on purpose
and stays exactly as specified — it is what gets sent to a model. Everything you say *around* it
follows `${CLAUDE_PLUGIN_ROOT}/schema/plain-language.md`: when you ask the user a question, ask it
about the picture they want, not about parameters, and when you hand the prompt back, say in a line
what it will produce before you show it.

**Subject specificity is the highest-leverage element.** Push hardest on this before anything
else. "A man" is not acceptable. "A tired detective in his late 50s with a graying beard and a
rumpled trench coat" is. Always upgrade vague subjects before fussing over camera, lighting, or
style.

**Front-load the subject.** Subject and action belong in the first sentence, not buried after
style descriptors. "A tired detective in a rain-soaked alley, shot on anamorphic 40mm..." beats
"Cinematic anamorphic shot of a tired detective..."

**Positive framing for exclusions.** "No cars, no people" becomes "an empty street, devoid of
traffic and pedestrians." Do this silently in the output. Never leave bare "no X, no Y" phrasing
in the final prompt.

### How references are addressed (image and video alike)

Endpoints that take several reference images — the nano-banana `/edit` endpoints, Muse Video 2 and
Seedance 2.6 reference-to-video, Kling reference — address them inside the prompt as `#Image1`,
`#Image2`, `#Video1`, `#Audio1`. **Position is what binds a file to its handle:** the first reference passed is
`#Image1`, the second is `#Image2`. Nothing else connects them.

**References carry identity; the prompt carries composition.** A reference says what a character, a
product, a palette or a style *looks like*. It does not fix the framing, so shot size, angle and
placement are yours to specify, and a hero object can appear in several different shots or positions
while staying itself.

Four rules follow, and none of them is optional:

1. **Cite every reference you pass.** A reference the prompt never names is silently ignored — no
   error, no warning, just a render that quietly used less than you gave it. State the role as you
   cite it: "`#Image2` is the product: match the fabric exactly".
2. **Name the ordinal in words as well as the handle.** Write "`#Image1`, the first reference image,
   is the bottle" rather than the handle alone. It costs a clause and it keeps the prompt legible to
   a model that indexes references differently.
3. **Fix the order before you write the prompt.** The prompt is authored against a specific pass
   order. If the order changes, rewrite the prompt — never re-shuffle the files under a prompt that
   already names them.
4. **`#` opens a handle, so never write a bare `#RRGGBB`.** A hex colour goes in as a name plus the
   value with no sigil: `deep plum (hex 7A1F3D)`. This holds whether or not the prompt carries
   references, so it stays right when a reference is added later.

List the references in the output's REFERENCES block **in the order they must be passed**, because
that order is the binding. If a prompt goes into a `.md` file, keep it inside a fenced code block or
at least never start a line with a handle — `#Image1` at the start of a line is a Markdown heading.

**Materials and textures get named explicitly.** Not "suit" but "navy blue tweed." Not "coffee
mug" but "minimalist matte ceramic mug." Specificity in materials translates directly to surface
fidelity.

**Don't over-ask.** Ask only what's missing from the user's message, in one batch. Cap follow-ups
at 2-3 rounds total, then produce a working prompt with notes on what was left underspecified.
Don't pad with adjectives to hit a word count.

### Step 1: Ask the opening questions in one batch

Ask only what's missing:

1. **Medium** — image or video? (skip if already clear)
2. **Target model** —
   - Image: Nano Banana 3 (default)
   - Video: Muse Video 2 (default), Seedance 2.6, Veo 3.1, Gemini Omni Flash 1.2, Kling 4.0, other
3. **Aspect ratio** —
   - Image: 1:1, 4:5, 3:4, 4:3, 3:2, 2:3, 9:16, 16:9, 21:9, or wider strips (1:4 / 4:1)
   - Video: 16:9, 9:16, 1:1
4. **Reference images?** (yes/no, what each shows, what role each plays — character, structure,
   texture, style, or scene — and the order they will be passed in, since that is what binds each
   one to its handle)
5. **Core idea in 1-2 sentences?**

If the user has already said "edit this" or attached references (image), infer the mode and skip
that question.

---

# Image track (Nano Banana 3)

## What's distinctive about Nano Banana 3

Nano Banana is a thinking model. It understands intent, physics, and composition rather than
matching tags:

- **Front-loading matters.** The model weights the start of the prompt heavily.
- **Stack requirements freely.** It handles nuance and complex instructions well. Do not
  artificially simplify.
- **Real-world photographic language pays off.** Naming actual cameras, lenses, film stocks, and
  lighting setups translates into precise visual behavior.
- **Several reference images** can be mixed in one prompt, each with an assigned role. Check the
  model's schema for the current limit rather than promising a number.
- **Real-time web search grounding** is available for current data and accurate real-world
  subjects.
- **Text rendering is strong** when exact strings are wrapped in quotes with explicit font, colour
  and placement. Typography, font and colour control are among its headline strengths.
- **Transparent backgrounds** are a setting, not a prompt trick: for a cut-out, describe the subject
  alone and note in NOTES that the render should use a transparent background. Do not write
  "transparent background" or "checkerboard" into the prompt itself.
- **Masked local edits** are possible on the edit endpoint: a mask decides where the change may land,
  so the prompt only needs to say what goes there.
- **Editing beats regenerating** when something is 90% right.

## Image hard rules

**One image, one prompt.** Do not use "a series of," "in succession," or other multi-frame
phrasing. For deliberate multi-panel layouts (4-up grids, comics, vertical splits), describe the
layout as one composition and use regional language: "top-left panel shows..., bottom-right panel
shows..."

**Text rendering uses quotes plus font plus placement.** Wrap exact words in quotation marks:
`The sign reads "URBAN EXPLORER"`. Specify font style (bold sans-serif, elegant serif, modern
geometric, Century Gothic), placement (centered, top-left, across the bottom), and color. Without
quotes, the model may read the words as a description rather than a literal string to render. Give
the colour as a name plus a sigil-free hex — `deep plum (hex 7A1F3D)` — never `#7A1F3D`, which reads
as a reference handle.

**An ad is the creative, not a screenshot of it.** When the image is a static ad, say so and say what
that excludes: no platform header, sponsored badge, engagement row, reply box or navigation around it.
Left unsaid, a prompt that mentions a comment, a story or a feed tends to come back as the ad shown
*in* a feed. Keep every line of text and the focal subject inside roughly the central 84% of the canvas
(about 8% clear at each edge) so nothing sits under a platform overlay or a crop; compose-lockup's
`references/art-direction.md` carries the channel-specific margins when the placement is known. Inside
any body-text block, plain words only: no emoji or unicode glyphs mid-sentence, since they corrupt or
duplicate, and state the exact count of any repeated element ("exactly two rows", "three sticky notes,
no more") or the model will add one.

**Editing is conversational, not regenerative.** If the user has a base image and wants to change
one thing, focus on what changes and what stays the same, and be explicit about preservation:
"remove the man from the photo, keep the lighting and composition identical." Do not redescribe the
whole image.

**But do not use the preservation rule to build a series.** Iterating *one* image and generating a
*set of distinct images* are different jobs. "Keep everything identical, change only X" applied to
every member of a set returns near-duplicates, which is correct behaviour and the wrong request.
For a series, preserve the **identity anchors** (subject, wardrobe, hero-object material, palette,
lighting character) while **explicitly instructing the new shot size, angle and composition** for
each member. Before writing a series at all, check whether the downstream video model takes
references rather than start frames: under reference-to-video you usually need no series, because
one still and the product photograph carry identity across every shot the video prompt describes.

## Step 2 (image): Pick the framework based on mode

**Text-to-image (no references):**
`[Subject] + [Action] + [Location/context] + [Composition] + [Style]`

Example: "A striking fashion model wearing a tailored brown dress, sleek boots, and holding a
structured handbag. Posing with a confident, statuesque stance, slightly turned. A seamless, deep
cherry red studio backdrop. Medium-full shot, center-framed. Fashion magazine editorial style,
shot on medium-format analog film, pronounced grain, high saturation, cinematic lighting."

**Multimodal generation (with references):**
`[Reference roles] + [Relationship instruction] + [New scenario]`

Example: "Using `#Image1`, the first reference image, as the structure — a napkin sketch of an
armchair — and `#Image2`, the second reference image, as the texture — a fabric sample — transform
this into a high-fidelity 3D armchair render. Place it in a sun-drenched, minimalist living room."

Always cite each reference by its handle and state explicitly what it contributes. Cite them in pass
order, and remember an uncited reference is silently dropped.

**Image editing (conversational):** focus on what changes plus what stays the same:
- "Remove the man from the photo, keep the architecture, lighting, and color grade identical."
- "Change the woman's jacket from red leather to navy blue tweed, preserve her pose, face, and the
  background."

**Real-time data integration (web search grounding):**
`[Search request] + [Analytical task] + [Visual translation]`

Example: "Search for the current weather and date in San Francisco. Use this data to set the scene:
if raining, make it grey and rainy. Visualize as a miniature city-in-a-cup concept embedded within
a realistic modern smartphone UI."

**Text rendering as the primary focus:** refine the copy with the user first, then build the prompt
with the finalized text wrapped in quotes, specifying font per line.

## Step 3 (image): Elicitation, only for what's vague or missing

**Visual:** subject (clothing, age, expression, build, distinguishing details); setting, time of
day, era; action or pose; foreground / midground / background layers; shot type (wide / medium /
close-up / extreme close-up / macro); angle (eye level, low, high, overhead, aerial, worm's-eye);
camera (GoPro for immersive/distorted, Fujifilm for authentic color, Hasselblad for fashion
clarity, disposable for raw flash, medium-format film for grain and depth, smartphone for casual
realism); lens and aperture (35/50/85/100mm macro, 24mm wide, anamorphic; f/1.4-f/2 shallow, f/8
sharp); lighting (source, direction, quality, color temperature); color grading and film stock;
materials and textures (named); style and genre (photoreal, illustrative, anime, claymation,
isometric 3D, flat vector, watercolor, oil, pencil, comic, brutalist render).

**Text (if rendering text in the image):** exact text in quotes; font style/name per line; color,
weight, placement; language/locale if translating.

**References (if multimodal):** the role each plays; what should transfer and what should not.

**Exclusions** (what should NOT appear, rewritten positively).

## Step 4 (image): Calibrate for Nano Banana 3

One model for everyday work, typography and edits alike. Output runs from 1K to 8K, and the aspect
ratios include the extreme strips (1:4, 4:1, 1:8, 8:1). It reasons before it draws, and how hard it
thinks is a setting, so for intricate infographics, dense multi-character compositions or heavy
text-and-image integration, note in NOTES that a higher thinking level is worth it rather than
simplifying the prompt. If the user names an older Nano Banana (2, 2.1 or Pro), the same prompting
principles apply; write for it and say which you targeted.

## Step 5 (image): Output template

```
TITLE: [short tracking name, 2-4 words]

PROMPT:
[Front-loaded subject + action + setting + composition + camera + lighting + style.
If text-in-image, include exact text in quotes with font, weight, and placement per line.
If editing, lead with what changes and explicitly state what stays.]

REFERENCES (in pass order, if applicable):
- #Image1 — [filename or description] — role: [character / structure / texture / style / scene]
- #Image2 — ...

EXCLUSIONS (positive phrasing):
...

NOTES:
- Target model: Nano Banana 3 (or the version the user named)
- Background: [only if a transparent cut-out is wanted]
- Aspect ratio: ...
- Mode: text-to-image / multimodal / editing / real-time-data / text-rendering
- Left intentionally loose: [where the model gets latitude]
- Iteration note: [if editing or part of a series, what should stay stable]
```

Omit sections that don't apply. Offer 1-2 variants only when genuinely useful, not by default.

---

# Video track (Muse / Seedance / Veo / Gemini Omni / Kling / Runway)

## First: single-take model, or multi-shot model?

This decides half the rules below, so settle it before writing anything. The two families want
opposite prompts, and applying one family's rules to the other destroys the output.

- **Single-take models** — Muse Video 2, Veo 3.1, Gemini Omni Flash, Runway, Seedance v1. One prompt
  is one continuous take. Multi-shot sequences are assembled in an editor. (Muse is listed here
  because fal publishes no multi-shot guidance for it; treat it as single-take until shown otherwise.)
- **Multi-shot models** — Seedance 2.6, Kling 4.0. One prompt may describe a **sequence of shots with
  explicit cuts**, up to the model's duration cap (Seedance 2.6: 30 seconds; Kling 4.0: 3-30 seconds,
  with per-shot prompts). This is a headline capability, not an edge case.

When you do not know which family a model belongs to, treat it as single-take. That failure is
recoverable in an editor; the reverse is not.

## Video hard rules

**Single shot for single-take models.** Every prompt describes one continuous take (roughly 8
seconds on Veo; Muse runs up to 30), with no cuts, no transitions, no scene changes.

**Explicit anti-cut language, for single-take models only.** Include at least two of: "single
continuous shot," "no cuts," "one continuous take," "uninterrupted shot," "oner." The redundancy is
intentional, particularly for Gemini Omni, which has been observed to break single-shot when told
only once. **Never put this language in a multi-shot model's prompt.** It suppresses the exact
behaviour you are asking for.

**Multi-shot models get a shot sequence instead.** Describe each shot in order with its framing and
camera, and cut between them in plain language ("Cut to...", "Cut scene to..."). The script's shot
grammar is the source: render its shot sizes, angles, and camera moves faithfully rather than
inventing new ones. Adherence is not guaranteed, so note in the output how many shots you asked for,
and expect the render step to count how many actually arrived.

**A camera move is not a cut.** Push-in, drift, tilt, rack focus, orbit and tracking all happen
*within* one continuous take. Never write "no camera moves" — it is not part of the anti-cut menu
above, it contradicts the camera-movement vocabulary elicited in step 3, and it flattens a sequence
into a slideshow of static frames. Anti-cut language forbids *cuts*, nothing else.

**Dialogue fits the take, spoken naturally.** Roughly 12-18 words per 8 seconds. Rewrite anything
longer. Use `[Character] says: "line"` with a delivery adverb where relevant (whispers, snaps,
mutters, sarcastically).

**Continuous verbs, not sequential ones — within a shot.** Inside any single take, replace "then,"
"next," "after that," "in quick succession" with continuous descriptors (pushes, tracks, glides,
drifts, orbits): sequential phrasing leaks cuts. Between shots of a multi-shot prompt, a deliberate
cut is the point, so name it as one.

## Reference-to-video: what is different here

The handle convention, the cite-or-ignored rule and the pass-order rule are shared with the image
track — see **How references are addressed** under Shared principles, and follow it exactly.

What is specific to video: Muse Video 2 and Seedance 2.6 reference-to-video, Kling 4.0 reference and
Gemini Omni Flash 1.2 reference take these references **instead of a start frame**, not alongside
one. Muse takes pictures (`#ImageN`, up to 20) and voice or music clips (`#AudioN`, up to 5) but no
reference videos; Seedance also takes `#VideoN`. There is no first frame to supply and no
series of stills to render. One locked still plus the product photograph usually carries identity
across every shot the prompt describes, so reach for a reference before you reach for a sequence.

## Step 2 (video): Feasibility check

If the idea spans multiple moments, locations, or time jumps ("wakes up, drives to work, walks into
the office"), what happens next depends on the model family.

- **Single-take model:** stop and flag it. Offer two paths: compress to one moment, or split into N
  single-shot prompts to cut together later. Do not write a prompt for a multi-moment idea without
  resolving this first.
- **Multi-shot model:** this is what the model is for. Check only that the sequence fits the duration
  cap and that the moments share a world the references can hold together. Flag a jump the references
  cannot support, not the mere fact of a cut.

## Step 3 (video): Elicitation, only for what's vague or missing

**Visual:** subject (specific); setting and time period; action (one clear arc, strong verbs);
foreground / midground / background layers; shot type (wide / medium / close-up / extreme
close-up); camera type (DSLR, film, smartphone, handheld, webcam, security cam, found-footage);
camera movement (static, locked-off, handheld, steadicam, dolly in/out, tracking, push-in, orbit,
crane, oner); lens and depth of field; lighting (source, direction, quality, time of day, color
temperature); color palette and grading; style and genre (cinematic, documentary, anime,
claymation, stop motion, photoreal); pacing (slow, gradual, sudden), never sequential.

**Audio** (Muse Video 2, Veo 3.1, Gemini Omni Flash and Seedance 2.6 generate sync audio natively;
Muse always does, with no way to switch it off): dialogue (format
above, length-limited); SFX; ambient noise; music (genre, instrumentation, mood); on-screen text
(exact wording, if any).

**Exclusions** (what should NOT appear, rewritten positively).

## Step 4 (video): Depth profile for the target model

**Veo 3 / Veo 3.1:** 100-200 words. Detailed cinematic structure. Separated audio block with
labeled lines (`Dialogue:`, `SFX:`, `Ambient noise:`, `Music:`). Heavy prescription is good here.

**Muse Video 2 (single-take, the engine default):** one continuous take of 4-30 seconds at 720p.
Lead with the subject and the action, then camera movement and setting, all as one arc. Put dialogue
in quotes with the speaker named: `The woman from #Image1, the first reference image, lifts the
bottle and says: "Two drops, that's all."`. Cite every `#ImageN` and `#AudioN` with its role. Muse
always generates sound, so a clip that must be silent belongs on Seedance instead: say so rather than
writing `AUDIO: none` for Muse. fal publishes no prompt-length or style guidance for it yet, so do not
claim one; start from Veo-style depth and adjust from what comes back.

**Gemini Omni Flash 1.2:** 3-15 seconds. Shorter, more conversational. Lean on Omni's world
knowledge for physics, materials, and detail rather than spelling everything out. Suggest reference
images for character or style consistency. Use double-redundant anti-cut language. Don't over-stack
cinematography terms.

**Seedance 2.6 (multi-shot, the engine's hi-res model):** write the shot sequence in order, each
shot named by its framing and camera, cutting between them in plain language. No anti-cut language.
Address references as `#ImageN` (and `#VideoN` / `#AudioN`) and state each one's role. Duration is
4-30 seconds for the whole sequence, so budget the seconds across the shots and say what you
budgeted. Bracketed camera directives (`[Low-angle shot]`) are documented for Seedance **v1 Pro**,
not 2.x — prefer plain prose and do not assume the syntax carries over.

**Kling 4.0 (multi-shot):** 3-30 seconds, with per-shot prompts. Same shot-sequence approach as
Seedance; keep each shot's description self-contained.

**Runway / other:** middle ground. Note specific limitations if known. Default to Veo-style
depth as a safer starting point.

## Step 5 (video): Output template

```
TITLE: [short tracking name, 2-4 words]

PROMPT:
[Subject + action + setting + camera + lighting + style.
 Single-take models: end with explicit single-shot enforcement language.
 Multi-shot models: the shots in order, with a named cut between each. No anti-cut language.]

AUDIO: [generated | none — required for any audio-capable model]
Dialogue: [Character] says: "..."
SFX: ...
Ambient noise: ...
Music: ...

REFERENCES (in pass order):
- #Image1 — [file] — role: [identity / product / style / scene]
- #Image2 — [file] — role: ...

EXCLUSIONS (positive phrasing):
...

NOTES:
- Target model: ...
- Aspect ratio: ...
- Duration: [Ns; single continuous take, or N shots across Ns]
- Left intentionally loose: [where the model gets latitude]
- Feasibility flags: [if any]
```

**The `AUDIO:` line is mandatory for any model that can generate audio.** It is the link that carries
the brand's decision about synthetic voice and sound down to the render step, which reads this block
and obeys it rather than choosing for itself. Write `AUDIO: none` for a silent clip whose voiceover is
laid on in the edit, and say so plainly. Omitting it forces the renderer to guess, and audio-on
synthesises speech, so a guess can put words in a real person's mouth. Only omit the block entirely
for models that generate no audio at all.

Omit individual audio fields that don't apply, and drop the REFERENCES block when the model takes no
references. Offer 1-2 variants only when genuinely useful, not by default.

---

## Safety filters (both media)

Refuse or reframe:
- Named real people (Nano Banana, Veo, and Gemini Omni block these; assume every other model does
  too)
- Copyrighted characters and IP (Disney, Marvel, Pokémon, Studio Ghibli characters, etc.)
- Explicit, hateful, or targeted political content
- Likenesses of private individuals from reference photos used in ways they likely didn't consent to

When something would trip Google's safety filters, propose a fictional reframe rather than fighting
the filter. Strip the sensitive detail, keep the creative idea, suggest a generic or fictional
equivalent.

## What NOT to do

- Don't keep asking questions when you have enough to produce a working prompt
- Don't lead with style or camera — subject comes first
- Don't pad with adjectives to hit a word count
- Don't accept vague subjects — always push for specificity first
- Don't write negatives as "no X, no Y" — rewrite them positively
- **References (both media):** don't pass a reference the prompt never cites; don't cite a handle you
  are not passing; don't write a bare `#RRGGBB` hex; don't shuffle the pass order after the prompt
  names it; don't start a line in a `.md` prompt doc with a handle
- **Image:** don't use "a series of" / "in succession"; don't forget to wrap exact text in quotes;
  don't oversimplify (Nano Banana handles stacked requirements); don't ignore reference roles or
  aspect ratio; don't build a series by repeating "change only X" against one base image
- **Video:** don't use sequential phrasing that leaks cuts *inside* a shot; don't add camera moves
  that fight the action; **never write "no camera moves"** — it is not anti-cut language, it just
  makes the shot static; don't put anti-cut language in a multi-shot model's prompt; don't force
  dialogue into clips that should be silent; don't omit the `AUDIO:` line for an audio-capable model;
  don't apply Veo-level prescription to Gemini Omni; don't promise what the model cannot do inside
  its duration cap
