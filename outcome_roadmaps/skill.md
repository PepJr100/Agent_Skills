---
name: outcome-roadmaps
description: >-
  Turn a roadmap, brief, backlog, or planning doc into a lean outcome-led visual
  roadmap — a matrix of delivery-status bands (Now / Next / Later / Done) crossed
  with a fixed five-row stack (Outcome, Why, Initiative, Metrics, Key Features) —
  and render it as a self-contained, browser-verified HTML board. Use this skill
  whenever someone asks to visualise, draw, render, or build a roadmap; to turn a
  ROADMAP.md or planning doc into something visual or shareable; for a roadmap on
  a page, a board, a wall, or "something I can show the exec"; or when they name
  the outcome roadmap format directly. Also use it to restructure a feature list
  or backlog into outcomes when the request is "what are we actually driving
  toward here". Do not trigger for Gantt charts, sprint boards, burndowns, or
  ticket-tracker views — those are delivery-tracking artefacts and this is not
  one. Do not trigger to write roadmap prose or edit a ROADMAP.md in place.
---

# Outcome Roadmaps

## The idea

Most roadmaps are a list of things someone intends to build, arranged by date.
They answer "what is coming" and quietly dodge "why", which is the only question
that would let anyone disagree with them usefully. By the time a feature is a bar
on a timeline, the reasoning that put it there has evaporated, and all anyone can
argue about is the date.

The outcome roadmap inverts that. The unit is not a feature but an **Outcome** —
a change in the world you are driving toward — and every card beneath it has to
earn its place by tracing upward. A Metric that doesn't test its Initiative's
outcome is noise. A Feature with no parent Metric is someone's pet. Because the
structure forces that trace, the board is legible at three altitudes at once: an
exec reads the top two rows and stops, a delivery team lives in the bottom two,
and the PM works the whole column. One board, three reading depths.

Your job is to do the interpretation that makes that possible, then render it so
it can be read. The rendering is the easy half.

The framework itself lives in **`Outcome_Roadmap_Framework_Spec.md`**, next to
this file. Read it before you start. It is the contract for what goes on a card;
this file is about the two things it doesn't cover — how to get from a messy
source document to a board, and how to render one in HTML.

## What you are optimising for

A board someone will actually read, that is honest about how much you know.

The failure mode is not an ugly board. It is a board that launders guesses into
confidence — 30 evenly-detailed columns marching to the horizon, every one
specified as if it were next week's work. Roadmaps get fuzzier the further out
they go, and the board must show that, or it is lying at a glance.

The second failure mode is a board that is really a backlog wearing a hat. If
your Outcome row reads "Notifications", "Search", "Admin panel", you have drawn
a feature list in a nicer grid. Outcomes are changes, not components.

## The workflow

### 1. Read the spec, then the source

Read `Outcome_Roadmap_Framework_Spec.md` first — you need the card grammar in
your head before you read the source, or you will take notes in the wrong shape.

Then read the source document whole. Roadmaps, briefs and backlogs bury the good
material in different places: milestone ladders, known-gaps or risk sections,
sprint plans, open questions. The gaps section is usually the most honest thing
in the document and the most under-used — it is where someone wrote down what
they are afraid of. That is Why-row material.

### 2. Reconcile the document against reality

**This is the step people skip and it is the one that earns trust.** A planning
doc is a snapshot of intent at the moment someone wrote it. The repo is what
actually happened. When they disagree, the repo wins, and you say so.

Check `git log`, branches, and the tree for work the document hasn't caught up
with — accepted decision records, merged spikes, a branch that is visibly
underway. A column the doc calls "not started" may deserve to sit in **Now**
with three of its features already green.

Do not silently "fix" the document's claims. Render what is true, and tell the
person which columns you re-banded and why. They may know something you don't.

### 3. Derive the Outcome columns

The hard, interpretive step. You are looking for the handful of changes the work
is driving toward — typically 5–12 columns. Sources, in rough order of yield:

- **Milestones** are often outcomes already, one level up. A milestone ladder
  (MVP → V1 → V2) frequently maps near one-to-one.
- **Near-term sprints** are usually a single Outcome each; they are specified
  enough to fill a column properly.
- **Risk / gap / open-question sections** name outcomes nobody has scheduled yet.
  These are the columns most likely to be missing entirely.
- **Feature areas** are the *trap*. They are components, not changes. Use them to
  populate Features, not to name Outcomes.

Give every Outcome a stable `<stream>.<iteration>` ID, and use the stream number
to group siblings — `3.1 Monitoring (Dashboards)` and `3.2 Monitoring (Logs)` are
one stream at two iterations. IDs are permanent; they let a column move bands
later without losing its reference.

Name personas once and reuse them exactly. Drifting between "Platform Engineers",
"the platform team" and "engineers" across three columns reads as three different
audiences and quietly destroys the persona-led framing.

### 4. Band it, then rank within Later

Assign each column to a band from its real status — **Done parks far right** as
an archive, keeping the prime top-left real estate for live work. Then rank
**within Later** by value × confidence, highest to the left. Now and Next are
usually a column or two; their internal order matters less.

Ranking is a judgement call and you should say so out loud when you hand the
board over. "Rank 3 vs rank 4 here is my read, not the document's" is the sort of
sentence that gets a roadmap corrected instead of nodded at.

### 5. Let detail decay with distance

Near columns earn three or four initiatives and full metric and feature stacks.
Far columns get one or two and a thinner stack. This is not laziness — the board
should *look* fuzzier at the right-hand edge, because it is. A V2 column
specified as precisely as next sprint's is a lie about how much you know.

If the source says its far milestones are skeletons, honour that. Do not
manufacture six features for a column nobody has thought about yet.

### 6. Write the cards to the spec's voice

Voice per row is the spec's §3 contract, not decoration — it is what keeps the
altitudes separate:

| Row | Voice | Skeleton |
|---|---|---|
| Outcome | noun-phrase, themed | `<Name> <stream.iteration> (<scope>)` |
| Why | present-tense **problem** | `<Persona> cannot <X>, making <Y> hard.` |
| Epic Theme | imperative title | `<Verb> <object>` |
| Epic Story | persona's first person | `FOR: <persona> OUTCOME: I <achieved state>` |
| Metric | declarative **done-state** | `<thing> <is in target state>` |
| Feature | imperative, verb-first | `<Verb> <object> <qualifier>` |

One idea per card; if it needs an "and", split it. Under ~12 words. Reject any
Metric that isn't binary-checkable — "improve reliability" is not a metric, it is
a wish. Reject any Feature with no parent Metric.

Use **Blocked** honestly. It is for real external dependencies — hardware that
hasn't shipped, practitioner time nobody has booked, sample data you don't have.
A board where nothing is blocked is usually a board that hasn't been checked.

### 7. Render, then verify in a browser

Copy `assets/board-template.html` and make three edits, in order: **palette**,
**META**, **BOARD**. Edit the data, never the DOM.

Before you invent a palette, **look for the project's own design tokens** — a
`theme.css`, a design-tokens file, a brand handoff. Map the framework's states
onto them. A board in the house palette reads as part of the project; a board in
colours you made up reads as a visitor. Keep the seven state hues semantically
where they are: colour means state, and the legend names them.

Then **open it in a browser and look at it.** Not optional. This is a layout
built on CSS grid, sticky positioning and a JS renderer; the failure modes are
silent and invisible in source. Both bugs found while building the first one
would have shipped unnoticed:

- `align-items:start` on the grid stopped cards filling their row band, so the
  five rows read ragged — and vertical alignment is what carries nesting.
- Assigning `undefined` to an inline `grid-row` stringifies to `"undefined"`,
  clobbers the stylesheet rule, and silently auto-places the legend into a
  phantom row *below* the board. Board height was 56% larger than it should be.

The template has both fixed by construction, but you will write new bugs.

Serving matters: `file://` URLs are blocked from a browser's new-tab page, so
serve the directory (`python -m http.server`) and navigate to it. Check the board
dimensions and card counts against what you expect, check for overflowing cells,
check light **and** dark, scroll to the far right to confirm the Done band and
the legend panel landed, and read the console.

## Handing it over

Say what you interpreted, not just what you built. The person can see the board;
what they cannot see is the reasoning that put a column in Later rather than
Next, or the fact that you re-banded something because the git log contradicted
the doc. Name the judgement calls, especially the ranking, and name the one you
are least sure about. A roadmap you can argue with is worth more than one that
looks finished.

## Files

- **`Outcome_Roadmap_Framework_Spec.md`** — the framework. Layout, the five rows,
  card formats, the ranking rule, and a tldraw canvas renderer in §5.
- **`assets/board-template.html`** — the HTML renderer. Self-contained, no build,
  no dependencies; placeholder palette and a worked example to delete.

## On the two renderers

The spec's §5 renders to a tldraw canvas. This skill renders to HTML. They are
siblings, and §1–§4 — the framework proper — is what they share.

Do not port §5's workarounds into HTML. Most of that section is about surviving
tldraw's limits: 200px fixed-size notes, 13 fixed colours, label text hardcoded
to black, no overlays, no upsert. None of it applies to a page you control.

The clearest case is metric cards. §5C says give metrics their own done/not-done
*colour pair*, distinct from the feature colours — but only because a flat canvas
card cannot carry a sticker, and the real risk it is defending against is a
done-metric and a done-feature looking identical. The framework proper (§2 Row 4)
asks for a light-blue card with a green ✓ or purple **+1** badge *on* it. HTML can
do the real thing, so it does, and it satisfies §5C's intent by construction.

Where §5 and the framework disagree, follow the framework, and know why.
