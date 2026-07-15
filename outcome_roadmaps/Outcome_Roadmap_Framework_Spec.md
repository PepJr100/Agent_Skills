# The Outcome Roadmap — Framework Spec

A reusable specification for building lean, outcome-led visual roadmaps in the attached format. Written so it can double as an instruction set for an LLM: feed it raw context (a goal, some initiatives, a backlog) and have it emit cards that drop straight onto the board.

---

## 1. Overall layout & structure

The board is a **matrix with two axes**.

**Horizontal axis = delivery-status bands** (left → right): `NOW / In Progress` · `NEXT` · `LATER` · `DONE`.

The bands set the coarse left-to-right order — read them as *what you're working on now → next → later*. **`DONE` is parked at the far right** as a delivered-work archive, keeping the prime top-left real estate for active work. (It can sit far-left instead if you prefer a past→future timeline — pick one and keep it consistent.)

**Within the `LATER` band, order the columns left → right by value × confidence** — leftmost = the thing you're most confident is most valuable, getting fuzzier rightward. `NOW` and `NEXT` are usually only a column or two each, so their internal order matters less (rank them the same way if it helps).

This is a deliberate refinement of a "pure value × confidence rank." The band and the rank correlate anyway — you've usually delivered the high-value/high-confidence work, and the least-refined bets sit furthest out — so we promote the **band to the primary organiser** and let value × confidence rank *within* `LATER`. Status is still also carried at card level (Outcome status text + Feature colours); the band banner is the coarse, at-a-glance version. **Don't let the two fight: band = when, card colour = state.**

**Vertical axis = a fixed stack of rows**, same for the whole board, increasing in granularity top → bottom:

1. **Outcome** — what change we're driving
2. **Why** — the problem that justifies it
3. **Initiative** (Epic Theme + Epic Story) — the epic that moves it
4. **Metrics** ("When are we done?") — how we'll know it's real
5. **Key Features** — the tasks that get us there

**Only the bottom three rows are split into lanes.** The top two — **Outcome** and **Why** — are single cards spanning the full width of the Outcome column. From **Initiative** down, the column divides into one *lane* per Initiative, and each Initiative's Metrics and Features stack vertically inside its lane. So "swim lane" describes the Initiative → Metrics → Features sub-columns, not the Outcome/Why band above them (see Nesting rules).

The stack is designed to be read at **three altitudes** by the three audiences it serves: execs scan **Outcome + Why**, delivery teams live in **Metrics + Features**, and the PM works the whole column. One board, three reading depths — which is why each row must stand on its own.

### The structural unit is the Outcome column

Each Outcome owns a vertical column. Everything beneath it (its Why, its Initiatives, their Metrics, their Features) belongs to that Outcome and is read top-down.

**Nesting rules**

- An **Outcome** contains **1..n Initiatives**, placed side by side as sub-columns. The Outcome's width = the number of its Initiatives.
- The **Why** is a single card spanning the Outcome.
- Each **Initiative** is a narrow lane. Directly beneath it sit *its own* Metrics (stacked vertically), then *its own* Features (stacked vertically).
- **Vertical alignment is load-bearing**: a Metric or Feature card means "this serves the Initiative directly above it." Don't break the column.

**Ranking rule**

Place each Outcome column in its **delivery-status band** (`NOW` / `NEXT` / `LATER` / `DONE`) first; **within `LATER`, order by value × confidence** (highest to the left). Re-band and re-rank as work progresses; because Outcomes carry stable IDs (below), a column can move between bands without losing its reference. A band may be empty or hold a single column — that's fine.

**Left margin = the key**

The far-left column holds the row labels (neutral grey blocks with readable dark text) and — conceptually — the card-state colour legend. It is not part of the content — it's the reading instructions. (On the canvas renderer the legend moves to its own right-hand panel; see §5E.)

```
            status bands (primary order) ── value × confidence ranks within LATER ──▶
            ┌─ NOW / In Progress ─┬─ NEXT ─┬─ LATER (ranked) ─┬─ DONE (archive) ─┐
  OUTCOME   │ [O 1.1]│ [O 2.1]   [O 3.1]   │  [O 5.1]            │ [O 3.5] [O 3.6]│
  WHY       │  why   │  why       why      │   why               │  why     why   │
  INITIATIVE│ [E][E] │ [E][E][E]  [E]      │  [E]                │ [E]      [E]   │
  METRICS   │  □ □   │  □  □  □    □        │   □                 │  □       □     │
            │  ✓ ✓   │  ✓  □ +1            │                     │                │
  FEATURES  │  ▢ ▢   │  ▢  ▢  ▢    ▢        │   ▢                 │  ▢       ▢     │
            └────────┴─────────────────────┴─────────────────────┴────────────────┘
```

---

## 2. What populates each row (definitions + rules)

### Row 1 — Outcome
- **Is:** the user/business change you're driving toward — the shift in the world, *not* the feature. A themed bucket of related work.
- **Card:** colour-coded; each Outcome gets its own distinct pastel so the eye can trace its column downward.
- **Title format:** `<Name> <ID>` with an optional scope qualifier in brackets — e.g. `Optimise Automation 1.1`, `Monitoring 3.2 (Logs)`, `Monitoring 3.1 (Dashboards)`.
- **ID scheme:** `<stream>.<iteration>`. The stream number groups siblings (`3.1`, `3.2`, `3.3` are all *Monitoring*); the decimal is the version/sub-release. IDs are permanent and travel with the card across horizons.
- **Count:** exactly one per column.

### Row 2 — Why
- **Is:** the rationale. The pain, gap, or risk this Outcome removes. Context, not work.
- **Card:** neutral grey (deliberately — it's the only row that isn't "doing").
- **Format:** 1–3 plain sentences, **present tense, problem-framed**. Typically: *"`<Persona>` do not have / cannot `<X>`, which makes `<Y>` hard."*
- **Count:** exactly one per Outcome.

### Row 3 — Initiative (Epic Theme + Epic Story)
- **Is:** a concrete epic that moves the Outcome. The "what we'll actually do," at epic altitude.
- **Card = two parts:**
  - **Epic Theme** (yellow/orange header): short imperative title — `Resolve current "Drift"`, `Troubleshoot certificate rotation pipelines`.
  - **Epic Story** (pink body): user-story framing in the persona's own voice. **Format:** `FOR: <persona>  OUTCOME: <first-person achieved-state statement>` — e.g. *"FOR: Platform Engineers · OUTCOME: I know when the concourse pipeline has failed."*
- **Count:** 1..n per Outcome, side by side.

### Row 4 — Metrics ("When are we done?")
- **Is:** the acceptance signals / definition-of-done for the Initiative above. Testable completion statements — *not* vanity metrics.
- **Card:** light blue, stacked vertically under their Initiative.
- **Format:** short **declarative done-state** statements — *"Sandbox environment 'deployed' and 'declared' configurations match."* / *"If one tile fails, the pipeline completes the other tiles."*
- **State badges:**
  - plain blue = **not met yet**
  - green ✓ = **DONE / met** — the "green ✓" is a green tick *sticker/icon overlaid on the card*, not the whole card turning green
  - purple **+1** (YKB) = **completing / in flight**, one step from done
- Each metric is independently checkable; together they define "done" for the Initiative.
- **Canvas note (limited palette):** give metrics their own **TO DO / DONE colour pair that is distinct from the feature colours** (and put a `✓` in the done card's text too). The trap to avoid: reusing the *same* green for a done-metric and a done-feature — then the two rows look identical at a glance. See §5C.

### Row 5 — Key Features
- **Is:** the actual work items that deliver the Metrics above. *"Key things we need to do to get to the metrics."*
- **Card:** stacked vertically under each Initiative, in rough priority/sequence order. **State by colour:**

  | Colour | State |
  |---|---|
  | Yellow | FEATURE — TO DO |
  | Orange | FEATURE — NEXT |
  | Blue | FEATURE — IN PROGRESS |
  | Green + ✓ | FEATURE — DONE |
  | Purple | TECH DECISION (a spike/decision, not a build) |
  | Pink | FEATURE — BLOCKED |
  | Mauve | FEATURE — DE-PRIORITISED |

- **Format:** short **imperative, verb-first** task phrase — *"Compare Test pipeline and deployed configuration"*, *"Look at issues with Certs and Maestro."*
- **Annotations:** loose grey sticky-notes (e.g. *"Also — can we add this to the Outception doc?"*) are allowed as working comments but kept visually distinct from real Feature cards.

---

## 3. Content formats & standards

**Global standards**

- **One idea per card.** If a card needs "and," consider splitting it.
- **Persona-led and consistent.** Name the persona (Platform Engineers, Operations) the same way every time.
- **Tense discipline by row:**
  - Why → present-tense *problem* ("…do not have…")
  - Epic Story OUTCOME → first-person *achieved state* ("I know…", "I'm confident…", "I can…")
  - Metrics → declarative *done-state* ("…configurations match")
  - Features → *imperative*, verb-first ("Compare…", "Build…", "Review…")
- **Colour means state, not category** — with one exception: the Outcome card's colour is its *identity* (for tracing the column). Everywhere else, colour = status.
- **Stable IDs** on Outcomes so cards move horizons without losing reference.
- **Lean by default.** The board must be skimmable. Aim for one line per card; hard-cap at a few. If you're writing a paragraph, it belongs in a linked doc, not on the card.

**Per-card cheat-sheet**

| Row | Voice | Skeleton |
|---|---|---|
| Outcome | Noun-phrase, themed | `<Name> <stream.iteration> (<scope>)` |
| Why | Present-tense problem | `<Persona> cannot <X>, making <Y> hard.` |
| Epic Theme | Imperative title | `<Verb> <object>` |
| Epic Story | Persona's first person | `FOR: <persona> OUTCOME: I <can/know/am> <state>` |
| Metric | Declarative done-state | `<thing> <is in target state>` (+ ✓ / +1 badge) |
| Feature | Imperative task | `<Verb> <object> <qualifier>` (colour = status) |

---

## 4. Driving this with an LLM

**Generate top-down, one Outcome column at a time:** Outcome → Why → Initiatives → (per initiative) Metrics → Features. Each lower row must trace to the row above it; reject any Metric that doesn't test its Initiative's OUTCOME, and any Feature that doesn't advance a Metric. Once columns exist, **assign each to a delivery-status band** (`NOW` / `NEXT` / `LATER` / `DONE`, from its `status`) and then **rank within the `LATER` band by value × confidence**, left-to-right — see §1.

**Keep the output medium-agnostic for now.** Until the destination is settled (Miro, Mermaid, a slide, or hand-placed), have the LLM emit the structured spec below as the canonical artefact — it's a clean intermediate you can transform into any of those later without re-running the thinking. One concrete, tested renderer — the **EnsembleWorks tldraw canvas** — is specified in §5; when that's the target, generate the structured spec first, then map it onto the canvas using §5's mechanics, palette and grid recipe.

**Suggested structured output** (one Outcome), so the LLM emits data you can map onto cards rather than prose:

```yaml
outcome:
  id: "3.2"
  name: "Monitoring"
  scope: "Logs"
  rank: 4                       # left-to-right order WITHIN its band (esp. LATER); 1 = highest value × confidence
  value: "high"                 # your read on value
  confidence: "med"             # your confidence in that value read
  status: "in_progress"         # done | in_progress | blocked | not_started — drives the band (DONE / NOW / NEXT / LATER)
  colour: "blue"
  why: "Platform Engineers cannot diagnose issues without centralised logs, slowing root-cause analysis."
  initiatives:
    - theme: "Document details of available Platform Logs"
      story:
        for: "Platform Engineers"
        outcome: "I can go to one place and see all dashboards and the platform's health."
      metrics:
        - text: "An overview of the logs is documented in Confluence"
          state: "in_flight"     # not_met | done | in_flight(+1)
        - text: "Which logs are sent, and where, is documented"
          state: "not_met"
      features:
        - text: "OPiKO: Discover dashboards platform engineers currently use"
          status: "in_progress"  # to_do | next | in_progress | done | tech_decision | blocked | deprioritised
        - text: "Dashboard based on TAS Key Scale Indicators"
          status: "to_do"
```

**Prompt-time guardrails worth giving the model:** enforce one idea per card; enforce the per-row voice/tense; forbid metrics that aren't binary-checkable; flag any Feature with no parent Metric; keep every string under ~12 words.

---

## 5. Rendering on a canvas (EnsembleWorks / tldraw) — reference implementation

The first concrete renderer for this framework. The structured spec from §4 maps onto canvas shapes via the `canvas` CLI (`~/current/bin/canvas`, a thin wrapper over the EnsembleWorks HTTP API). Everything below was learned building a real six-Outcome board; treat it as the default recipe and deviate deliberately.

### 5A. Tooling & mechanics

- **You cannot create the frame.** The shape API allowlist is `geo | text | note | arrow` only — `frame` is rejected. A human creates a large frame in tldraw first (≈6200×3000+; it auto-grows downward as cards land) and names it for the roadmap. Cards target it by **case-insensitive name-substring** match.
- **Place every card with `canvas shape '{…}'` using explicit `x`,`y` plus a `"frame"` key.** Do **not** use `canvas sticky` for the grid — it auto-tiles and you lose positional control.
- **Coordinates are frame-relative.** When a shape is parented to the frame, `(0,0)` is the frame's top-left. Lay the whole grid out from there.
- **Card → primitive:**
  - row-label key blocks, Outcome, Why, Epic Theme → **`geo`** rectangles (you control `w`/`h`; `fill` = `solid` for headers, `semi` for Why)
  - Epic Story, Metric, Feature → **`note`** (sticky; fixed ~200×200, height auto-grows with text — width is **not** settable)
  - connectors → **`arrow`** with bindings (optional; vertical alignment usually carries nesting, so arrows are rarely needed)
- **The read API returns no geometry.** `canvas frames` / `canvas read <frame>` give text, colour and child counts but **not** `x`/`y`/`w`/`h`. You cannot detect overlaps programmatically — reason about the grid by hand.
- **Keep a manifest of shape IDs** (`label → shape:id`) as you create. Re-running a build **duplicates** (there is no upsert). To revise, use `op:update` / `op:delete` by id. An `op:update` that omits `x`/`y` **preserves** any manual repositioning a human has done.
- **`op:update` never re-parents.** Setting a shape's `x`/`y` moves it but does **not** change its `parentId` — tldraw only re-parents on an interactive drag. So a shape can end up **orphaned to the page**: it floats free of the frame (and stops showing in `canvas read <frame>`) even while sitting geometrically inside the frame's bounds. To move a shape into a frame, or to rescue an orphan, **delete it and recreate it with the `frame` param** — updating coordinates alone won't re-attach it. Symptom: a "floating" card you can see on the board but that the frame's read/child-count doesn't report.
- **`geo` label text is hardcoded black — so use light key blocks.** The create endpoint always sets a `geo`'s `labelColor` to black, so a `color:black, fill:solid` block renders **black-on-black, invisible** text (the block looks empty; short blocks read as "missing"). Make the row-label key blocks a **light fill** (`color:grey, fill:semi`) so the default black text is legible. If you specifically want dark blocks, override the text via the raw `props` merge — `"props": {"labelColor": "white"}` — which is the only way to reach `labelColor`.
- **Keep the key blocks identically sized & x-aligned.** Give every row label the same `x` and `w` so their left edges line up into a clean vertical stack; only `y`/`h` vary per band. If a label is created or recreated separately, re-assert its `x`/`w` to match the others.
- **The left-margin key has all five row labels**, even though only the bottom three rows are laned (§1). Outcome and Why each get their own label block in the key — don't drop them just because their rows aren't subdivided.

### 5B. Colour-palette mapping

The 13 fixed tldraw colours are: `black grey light-violet violet blue light-blue yellow orange green light-green light-red red white`. Map the framework's states onto them:

| Framework element / state | Canvas colour |
|---|---|
| Outcome (identity) | any distinct pastel — `light-green`, `blue`, `violet`, `light-red`, `white`, `light-violet` (identity only, lives in the labelled OUTCOME row) |
| Why / annotation | `grey` |
| Epic Theme | `orange` |
| Epic Story | `light-red` (≈ pink) |
| Metric — TO DO / not met | `light-blue` (see §5C) |
| Metric — DONE / met | `light-green` — a *different* green from Feature DONE (see §5C) |
| Feature — TO DO | `yellow` |
| Feature — NEXT | `orange` |
| Feature — IN PROGRESS | `blue` |
| Feature / Metric — DONE | `green` |
| Tech decision (spike/ADR) | `violet` (≈ purple) |
| Blocked | `light-red` (≈ pink) |
| De-prioritised | `light-violet` (≈ mauve) |
| Row-label key blocks | `grey` (`fill:semi`) with black label text |

There is **no true pink / purple / mauve** — `light-red` / `violet` / `light-violet` substitute, and **row position + the left-margin labels disambiguate** the reuse (e.g. `light-red` is both Epic Story and Blocked; you tell them apart by which row they're in).

### 5C. Metric cards: their own colour pair, distinct from features

Give metrics a **TO DO / DONE colour pair that is different from the feature colours**, so the Metrics row never blurs into the Features row: **`light-blue` = to-do / not-met**, **`light-green` = done / met** — a *different green* from `Feature: DONE` (`green`). Also keep a **`✓` in the done card's text** as a secondary cue (the framework's "green ✓" is an overlaid sticker, which a flat card can't reproduce).

The trap to avoid: recolouring a met metric to the **same** `green` as a done feature — then a done-metric and a done-feature look identical and you can't tell which row a card is in. Keep the metric pair (`light-blue` / `light-green`) reading as a distinct family from the feature states. For an in-flight ("+1") metric, keep it `light-blue` and put `+1` / partial wording in the text rather than adding a third colour.

### 5D. Spacing & collisions

- tldraw notes render **~200×200px**. Use a **~220px pitch for both** vertical stacks *and* side-by-side cards (≈200 card + ~20 gap). Anything tighter overlaps — this is the single most common mistake.
- **Lane pitch ~280px** (a 240-wide Epic-Theme header + gap). Inset notes **~+20px** within their lane so they sit centred under the header.
- Leave a **clear ~200px gap between the left-margin row-label key and the first column.** The labels sit at the frame's left edge and **can't move further left** (negative coords get clipped by the frame), so open the gap by **starting the columns further right**, not by moving the labels.

### 5E. Legend placement

Put the colour legend in its **own panel to the right of the last column** (or another clearly empty area) — **not** in the left margin. The row-label key blocks span the full grid height, so a legend stacked there collides with them. Space legend swatches at the same ~220px pitch; each swatch is a `note` whose **colour is the swatch** and whose **text is the meaning**.

Three rules keep the legend honest:

- **Don't duplicate the row labels.** Outcome and Why are already named by the left-margin key, so they need no legend swatch. (Epic Theme / Epic Story / Metric *do* belong in the legend — they're card types within a column, not row labels.)
- **Legend the structural card types by their format, not just their name.** The Epic Theme / Epic Story / Metric swatches should state the row's voice/format so the legend doubles as a format reminder — e.g. `Epic Theme = imperative title (e.g. "Keep a human in the loop")` and `Epic Story = FOR: <persona>  OUTCOME: I <achieved state>`.
- **Reused colours get one swatch per meaning.** The palette is small, so a colour does double duty (`orange` = Epic Theme *and* Feature NEXT; `light-red` = Epic Story *and* Feature BLOCKED). List each meaning as its **own** swatch — the same colour appearing twice with different text — rather than cramming two meanings onto one label.

### 5F. Concrete grid recipe (starting template)

Frame-relative coordinates that produced a clean board:

- **Row-label key column:** `x=20`, `w=200` (so it occupies x 20–220).
- **Columns** start at `x≈440`, **lane pitch 280**. A K-initiative Outcome spans K lanes; its Outcome and Why `geo` cards span the **full column width**.
- **Y bands:** Outcome `y=70 h=90` · Why `y=180 h=110` · Epic Theme `y=320 h=80` · Epic Story (note) `y=420` · Metrics `y=660, 880, 1100` · Features `y=1380, 1600, 1820, 2040` (all 220 pitch).
- **Row-label blocks** span their band's full height: OUTCOME 70–160 · WHY 180–290 · INITIATIVE 320–620 · METRICS 660–1300 · FEATURES 1380–2240.
- **Legend panel:** to the right of the last column, top-aligned, 220 pitch.

### 5G. Status overlay

Carry status at **card level via colour** (per the framework). The optional `Done / In Progress / Next / Future` banner is dropped. Write **Outcome-level status** (`DONE` / `IN PROGRESS` / `FUTURE`) into the **Outcome card's text**, leaving its colour free to act as the column's identity.

**The Outcome card's colour is decorative, not load-bearing.** On this canvas the cards below an Outcome are coloured by their *own* state, so the identity colour never propagates down the column — position and the left-margin row-label key carry the structure, not hue. So don't agonise over Outcome palette choices or clashes with the state colours used in lower rows (e.g. an outcome that happens to be `light-green` next to `light-green` metric-done cards is fine — they're in different, labelled rows). Pick any distinct-enough pastel, or reuse freely.

### 5H. Status bands & banners

The horizontal axis is organised into delivery-status bands (§1): `NOW / In Progress` · `NEXT` · `LATER` · `DONE`, with `DONE` parked far-right and value × confidence ranking *within* `LATER`.

- **Group the columns by band, in band order**, left → right. A band can be empty or hold one column.
- **Render a banner per band:** a `geo` bar across the **top** of the grid (above the Outcome row — e.g. `y≈10, h≈55`), each banner spanning the **full pixel width of its band's columns** (from the first column's `x` to the last column's right edge). The `DONE` banner spans all the done columns at once.
- **Style banners like the key:** `color:grey, fill:semi` with **black** label text. A dark/solid banner hides the hardcoded-black label text (the §5A trap) — so keep them light, or override `labelColor`.
- The left-margin row-label key gets **no banner** (it's not a band).
- Because banners and columns are positioned independently (no grouping primitive), **re-derive each banner's `x`/`w` whenever you reorder or re-band** the columns, or it will drift out of alignment.
