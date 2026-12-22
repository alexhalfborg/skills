# Ad distinctness: when two ads are really two ads

The shared contract for telling a genuinely different paid ad from another version of the same one,
for deciding how many to make, and for reading results without rewording a tired ad. Skills reference
this document instead of restating it; where a skill's own wording disagrees, **this spec wins**.

**Read by:** `write-ad-creative` (planning and iteration), `write-video-ad-script` (opening shots),
`prepare-reference-kit` and `compose-lockup` (a scene per ad), `run-qa` (the check), and the
`analyst` agent (reading results).

**Scope: paid social.** The platform facts below are Meta's. On TikTok and LinkedIn the rules are a
working default, not a sourced one. They do **not** apply to Google search ads, where many
interchangeable headlines are the format. They do not apply to organic posts.

**Path note.** `${CLAUDE_PLUGIN_ROOT}` below means the plugin's install directory. This file is read
as plain content, so the placeholder is **not** substituted for you: use the resolved absolute path
the skill that sent you here already had.

---

## 1. Concept and variant

- A **concept** is a different idea: a different reason to care, shown in a different picture. The
  **number** in an ad id is the concept: `EMU-R1`, `EMU-R2`, `EMU-R3`.
- A **variant** is a test of one concept, with exactly **one** thing changed (hook, CTA or format) so
  the result can be read. The **letter** is the variant: `EMU-R1-a`, `EMU-R1-b`.

Both are useful and they answer different questions. Concepts find new buyers. Variants say which
wording of one idea works better. **Variants never count towards the number of different ads.** Six
letters under one number is one idea, tested six ways.

Comparing two concepts tells you which idea won, not why. Say so in the test note; never credit the
hook, the picture or the audience alone for a win between concepts.

## 2. The test

Two ads in the same funnel stage are different concepts only when they differ on **both** sides:

| Side | What has to differ |
|---|---|
| **Why they care** | at least one of the audience, the trigger moment, or the argument being made |
| **What they see first** | for a static, the scene **and** the layout template (a type-only ad has no scene, so the template alone). For a carousel, the same on its first card. For video, the opening shot. A static against a video passes this side |

One side alone is not enough. The same argument in a new template is one idea in two layouts. A new
argument over the same photograph is two headlines on one picture.

**Never enough, alone or together:** new colours, a new crop or ratio, a new caption, new opening
words, a swapped headline on the same picture, a different button, music, or a reworded line.

**Across stages** the job itself is different, so two ads in different stages pass the first side
automatically. Prefer a different picture anyway: Meta counts recent exposures of an image across
all of a page's campaigns when it judges fatigue.

**One person, one reason.** Each concept names one kind of person and one reason. If the honest
answer to "who is this for?" is "everyone", split it or sharpen it before writing copy.

### The comparison table

Build this before writing any concept, one row per concept, and put it at the top of the concepts
doc:

```
## How these ads differ

| Concept | Stage | For | Why now | Argument | Scene | Format / template |
|---|---|---|---|---|---|---|
| EMU-R1 | Reach | ... | ... | ... | ... | ... |

Closest pair: EMU-R1 and EMU-R3. Different because: <why they care> and <what they see first>.
```

Naming the closest pair is the check. If you cannot complete that sentence with something from each
side of the test, replace one of the two. Do not reword it until it seems to pass.

## 3. How many

More is not better on its own. Meta advises against high ad volumes because the system learns less
about each ad, and says an ad set usually settles after about 50 results in a week. That advice is
about the **number** of ads, not how alike they are. Keep the two reasons apart when you explain them:
too many ads spreads the learning thin; near-identical ads show the same people the same picture.

- **Engine default per product:** up to three Reach concepts, one Trust, one Sell, plus the
  compression-test concept when the pack marks the product `buying_mode: acute`. This is our default,
  not a platform figure.
- **Check it against the money.** For each stage, weekly budget ÷ expected cost per result is the
  results it can expect in a week. Under about 50, plan fewer concepts for that stage, down to one.
  The 50 is per **ad set**, so it is a floor for the group, not a quota for each ad.
- **If the budget or the cost per result is unknown, say so.** Keep to the default, state that it has
  not been checked against a budget, and never invent a cost per result.
- Variants spend from the same budget. Test one concept at a time when results are scarce.

**When someone asks for a pile of versions** ("give me 20 versions of this ad"), say plainly that
twenty edits of one ad mostly reach the same people, offer the number of genuinely different ideas the
budget supports, and produce those. If they still want the edits after hearing that, make them,
described as versions of one ad.

## 4. What may change between ads, and what may not

A campaign still has one concept and one locked main picture (`docs/message.md` `master_visual`). A
paid ad may be set in its own scene, derived from that picture:

| Fixed in every ad | May change per ad |
|---|---|
| `subjects`: the product and any recurring person, exactly as defined | setting and background |
| `palette` | framing, distance and angle |
| `motif`, the campaign's signature element | `composition`, including where the headline sits |
| **everything named in `constants`** | `lighting`, to suit the scene |

`constants` always wins. If it names the setting, the light or the composition, that is fixed too. If
the constants leave no room for a second scene, do not quietly break them: say that the campaign's
look allows only one picture, and that loosening it is a change to the message (`write-message`).

### The base scene

A static's own scene is a **text-free** picture with the role `base`, for example
`media/EMU-T1/EMU-T1-base-v01.png`. `prepare-reference-kit` makes it, `compose-lockup` sets the
headline on it. It is optional.

**Which picture an ad uses**, first match wins:

1. the latest `locked` `base` file in the ad's own folder
2. for a lettered variant, the latest `locked` `base` in its `-a` sibling's folder, so variants of
   one concept share one scene and one render
3. `master_visual.locked_still`

When several bases exist for different ratios, match the ad's ratio first.

At most one concept per stage uses the main picture itself. A video needs no `base` file: its scene
is written into the prompt.

## 5. Reading results: diagnose before writing

Work only from numbers the user supplied. Settle which row fits before producing anything new, and
compare an ad with the account's own past ads rather than with an invented benchmark.

| What the numbers show | Likely cause | What to do |
|---|---|---|
| Too few results to judge; the ad set has had well under about 50 in the week | Not enough data | Wait, or combine similar ad sets. Never call it a loser |
| Weak early views or click rate from the start | Nobody stopped | A new opening **and** a new picture |
| Healthy clicks, few sales | The promise, the page or the audience is wrong | Check the landing page, price and offer against the ad before touching the hook |
| It used to work; now frequency is up, click rate down, cost per result up | A tired ad | A new **concept** that passes section 2. Keep the original running while it still pays |
| Every concept costs more per sale than the margin allows | The economics | Say so. More ads will not fix it; price, order value or offer might |

- **Meta's own labels**, when the export carries the delivery status: *Creative limited* means the
  cost per result is above the ads run in the past but under twice as much; *Creative fatigue* means
  twice as much or more. Use the label when it is there; never assign one yourself.
- **If the columns that separate two rows are missing** (frequency, or a second period to compare),
  name both possibilities and the column that would settle it.
- **A tired ad is never fixed by rewording it.** New opening words, colours or crops are the same
  picture to the people who have already seen it too often.

## 6. Handing the ads over

These are engine defaults for whoever sets the ads up. The engine does not create or change ads in an
ad account.

- Run different concepts as **separate ads**. Group several pictures or texts inside one ad only when
  they make the same argument to the same person. Meta promotes mixing assets inside one ad, so
  present this as our working default, not a platform rule.
- Keep new concepts in a testing budget apart from proven ads, and move a winner across once it has
  enough results to trust.
- Avoid editing an ad while it is still learning; a significant edit restarts that.

## 7. What we know and how

Checked 2026-12-23 against Meta's Business Help Center.

| Statement | Status | Source |
|---|---|---|
| Creative diversity is scored high, medium or low by comparing the images and video thumbnails in an ad set | **Documented**, and described by Meta as in development | <https://www.facebook.com/business/help/2371176336684086> |
| For a tired ad, add one with a "materially different" image or video; keeping the original active may maximise results | **Documented** | <https://www.facebook.com/business/help/1346816142327858> |
| Definitions of *Creative limited* and *Creative fatigue* | **Documented** | same page |
| About 50 results in a week to leave the learning phase; avoid high ad volumes; significant edits restart learning | **Documented** | <https://www.facebook.com/business/help/112167992830700> |
| Near-identical ads are merged behind the scenes and treated as one | **Unconfirmed.** Practitioner accounts only | none found |
| Echoing a competitor's hook, pacing and structure puts you in the same crowded auction | **Unconfirmed.** Practitioner accounts only | none found |
| Mixing different arguments in one ad blurs who it is shown to | **Unconfirmed.** Practitioner accounts only | none found |

**Say only what the row supports.** An unconfirmed row can justify a working default ("we keep these
apart to be safe"), never a claim about how Meta works. No skill can see how Meta groups or scores an
ad before it runs, so never promise that two ads will be treated as different, only that they are.

## 8. Saying it out loud

Per `${CLAUDE_PLUGIN_ROOT}/schema/plain-language.md`: "a genuinely different ad", "another version of
the same ad", "this ad's own scene". Never "concept id", "distinctness test", "matrix", "embedding"
or "base still".
