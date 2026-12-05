# CLT Design Project: Teaching SET

CSE 2506, Problem Solving Group 2 (Hrudy, Jake, Karthika, Neel)

Two learning experiences for the card game [SET](https://en.wikipedia.org/wiki/Set_(card_game)), designed around cognitive load theory (intrinsic, extraneous and germane load).

- **Level 1, beginner:** read the four traits of a card and compare two cards. Built to high fidelity.
- **Level 3, advanced:** find every SET on a 12-card board. Rough storyboard.

## Try it

**Live prototype:** https://neelkulkarni6.github.io/CLT-Design-Project/

The whole beginner level is clickable: the intro animation, locked columns, both hint levels, the pulse after a third miss, the step 6 streak and random pairs. Keys 1, 2, 3 pick an option and Enter presses the blue button.

A quick demo path: watch the intro, miss shading on the first card twice to see both hints, then miss one trait in step 6 to see the streak reset.

## What's here

| File | What it is |
|---|---|
| [`index.html`](index.html) | The prototype. One file, no build step. |
| [`SPEC.md`](SPEC.md) | Full build spec: flow, every card, all copy, colors, sizes, button states, timing and accessibility |
| [`screens/`](screens/) | High-fidelity screens for each step |
| [`sketches/`](sketches/) | Rough storyboard sketches for the advanced level |
| [`slides/`](slides/) | The class presentation (PowerPoint) |

## How Level 1 handles cognitive load

| Load | Approach |
|---|---|
| Intrinsic | The skill is split into steps: watch, then one trait on one card, then one trait on two cards, then all four at once. |
| Extraneous | One layout for the whole level. Only the open column is clickable, feedback appears under the column it's about, and there are no timers. |
| Germane | A worked example first. Hints show how to check instead of giving the answer, right answers explain why, and summaries turn four answers into one pattern. |

## Run it locally

Open `index.html` in any browser. That's it.
