# Agent Skills

A place to keep the skills I have built for AI agents, and to share them in
case they are useful to anyone else.

Each one started as something I wanted to exist while I was working, so they
tend to be opinionated rather than general purpose. I will add to this as I
make more.

## Skills

### outcome-roadmaps

Turns a roadmap, brief or backlog into an outcome-led visual roadmap —
delivery-status bands across the top, a five-row stack of Outcome, Why,
Initiative, Metrics and Key Features down the side — and renders it as a
self-contained HTML board you can open in a browser. The hard part is the
interpretation: finding the handful of changes the work is actually driving
toward, reconciling the planning doc against what the repo says really happened,
and letting the detail decay honestly the further out it goes. Built on the
Outcome Roadmap Framework Spec, which lives alongside it.

![An outcome roadmap board: delivery-status bands running across the top, and the
five-row stack of Outcome, Why, Initiative, Metrics and Key Features running down
the left](outcome_roadmaps/example-board.png)

An example board, rendered from a real project's `ROADMAP.md`. The `NOW` band is
empty on purpose — nothing was in flight when it was drawn, and a board that
hides that is lying at a glance.

### why-hole

Interrogates a feature or product request before building it. It walks you down
your own stack of "why"s until the foundational need turns up, then puts a
deeper solution against your original idea as a foil, and leaves the decision to
you. It came out of a blog post arguing that nobody really wants a 6mm hole -
[Flummadiddle Blog](https://flummadiddle.bearblog.dev/ai-6mm-holes-and-asking-why).


