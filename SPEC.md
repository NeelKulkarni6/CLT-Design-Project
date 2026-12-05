# Level 1 build spec: The Four Traits

Everything a developer needs to build Level 1 without making design decisions. The [live prototype](index.html) follows this spec exactly, and the screens in [`screens/`](screens/) show each state.

**Skill (Phase 1, beginner #2):** name a card's color, number, shading and shape, then say which traits match on two cards.
**Mastered when:** 3 two-card comparisons in a row, all 4 traits right on the first check.

## 1. Flow

| Step | Stage pill | What happens | Moves on when |
|---|---|---|---|
| 1 | Learn | One card. Each column highlights its answer in turn with a reason. Player watches. | Player taps "Your turn" (enabled after all 4 are shown) |
| 2 | One card | Player names one trait at a time. Only the open column is clickable. | 3 cards finished |
| 3 | One card | Wrong answer state of step 2 | Player picks the right answer |
| 4 | One card | Right answer state of step 2. Next column unlocks. | Automatic, 600 ms |
| 5 | Two cards | Same or Different, one trait at a time, same feedback as 3 and 4 | 3 pairs finished |
| 6 | On your own | All 4 columns open. Pick all 4, then Check answers. | 3 pairs in a row right on the first check |
| Done | all green | Recap of all 12 values, stats, next level preview | Practice more or Next level |

## 2. Content

Answer order is always Color · Number · Shading · Shape.

| Step | Card A | Card B | Correct answers |
|---|---|---|---|
| 1 Learn | 2 purple solid ovals | none | Purple · Two · Solid · Oval |
| 2 Card 1 | 3 purple striped squiggles | none | Purple · Three · Striped · Squiggle |
| 2 Card 2 | 1 green solid oval | none | Green · One · Solid · Oval |
| 2 Card 3 | 2 red open diamonds | none | Red · Two · Open · Diamond |
| 5 Pair 1 | 1 red open diamond | 1 green open oval | Different · Same · Same · Different |
| 5 Pair 2 | 2 green striped squiggles | 2 purple striped squiggles | Different · Same · Same · Same |
| 5 Pair 3 | 3 red solid ovals | 1 red open oval | Same · Different · Different · Same |
| 6 Pair 1 | 2 purple striped squiggles | 3 purple solid squiggles | Same · Different · Different · Same |
| 6 Pair 2+ | Random: any two different cards from the 81-card deck, never the same pair twice in a session | | Computed per trait |

The three step 2 cards cover all 12 values between them.

## 3. Copy

### Step 1 reasons
- Color: "Every shape is [color]."
- Number: "Count the shapes: [two]."
- Shading: "The inside is filled in: solid."
- Shape: "Rounded ends, like a pill: oval."

### One card (steps 2 to 4)

| Trait | Prompt | Hint 1 (first miss) | Hint 2 (second miss) | Correct |
|---|---|---|---|---|
| Color | What color are the shapes? | Compare the shapes to each color dot. | Look at the outline of one shape. Which dot matches it? | Yes! Every shape is [color]. |
| Number | How many shapes are on the card? | Count the shapes, not the lines inside them. | Point at each shape as you count: 1, 2, 3. | Yes! [N] shape(s). |
| Shading | What's inside the shapes? | Look at the inside of the shape. | Filled in = solid. Thin lines = striped. Empty = open. | Yes! [Value] means [definition]. |
| Shape | What shape is it? | Look at the edges of the shape. | Pointy corners = diamond. Rounded ends = oval. Wavy = squiggle. | Yes! [Definition] mean [value]. |

Every hint is shown as "Not quite. **[hint]** Try again." Definitions: solid = filled in, striped = thin lines inside, open = empty inside, diamond = pointy corners, oval = rounded ends, squiggle = wavy edges.

### Two cards (steps 5 and 6)

| Trait | Prompt (step 5) | Hint 1 | Hint 2 |
|---|---|---|---|
| Color | Is the color the same or different? | Check the color on Card A, then on Card B. | Card A is [color]. What color is Card B? |
| Number | Is the number the same or different? | Count Card A, then count Card B. | Card A has [N]. How many does Card B have? |
| Shading | Is the shading the same or different? | Look at the inside of each shape. Are they filled the same way? | Card A is [shading]. What's inside Card B? |
| Shape | Is the shape the same or different? | Look at the edges on each card. | Card A is a [shape]. What shape is Card B? |

- Correct, step 5: "Right. Both [value]: same." or "Right. [A] vs. [B]: different."
- Step 6 column reasons: "Both [value]." or "[A] vs. [B]."
- Step 6 heading after a check with misses: "[k] of 4 right. Fix the red one(s)."
- Step 6 heading after a clean check: "All 4 correct", then "[n] traits match ([list]). [m] traits differ ([list])."

### Other strings
- Bottom bar: "Card [x] of 3", "Pair [x] of 3", "Trait [x] of 4: [Trait]", "Streak [x] of 3", "Back to 0 · this pair won't count"
- Buttons: Replay · Your turn → · Next card → · Next pair → · Check answers · Check again · Review two-card practice · Practice more · Next level →
- Leave dialog: "Leave Level 1?" / "You'll restart this stage next time." / Stay · Leave

## 4. Visual

| Token | Hex | Use |
|---|---|---|
| Background | `#F6F4EF` | Screen |
| Surface | `#FFFFFF` | Cards, buttons, bars |
| Ink | `#1F2430` | Text, revealed state |
| Muted | `#5F6673` | Secondary text |
| Line | `#DDD8CC` | Borders |
| Active | `#2F6FED` / tint `#EAF1FE` | Open column, selected, primary button |
| Correct | `#2E9E5B` / tint `#E3F4EA` / text `#1C6B3D` | Right answers |
| Incorrect | `#D64545` / tint `#FBE6E6` / text `#A12F2F` | Wrong answers |
| Card colors | red `#D7263D`, green `#1E9E5A`, purple `#6A3FA0` | Cards and color dots only |

**Type:** Inter. Heading 30/700. Subhead 17/500 muted. Column label 15/700, caps, +1 px tracking. Option and button 17/600 to 700. Feedback 15/500.

**Layout (1440 × 900):** top bar 64 high, heading at y 88, cards at y 168, columns at y 462, bottom bar 100 high. Columns are 4 × 280 wide with 24 gap, centered. Options are 56 high, 8 apart, radius 12. Card 180 × 270, radius 16. Shapes 114 × 54, stroke 3.5, 14 apart, stripes 2.2 wide every 7. Two-card screens scale cards to 92%.

### Option button states

| State | Look |
|---|---|
| Default | White, 1.5 px `#DDD8CC` border |
| Active column | Column gets a 2 px blue outline and blue tint |
| Locked | Grey fill, text `#A3A09A`, icon at 35%, lock in the header, not clickable |
| Revealed (step 1) | Ink fill, white text, soft halo |
| Selected (step 6) | Blue fill, white text |
| Correct | Green tint, 2 px green border, check badge |
| Incorrect | Red tint, 2 px red border, X badge, one shake |
| Dimmed | A wrong pick after the right one is found, 55% opacity |

Every option has an icon to the left of its label: a color dot, 1 to 3 bars, a mini oval in each shading, a mini outline of each shape, or = / ≠ for Same / Different.

## 5. Behavior

- **Step 1 animation:** one trait every 1.2 s, a 300 ms fade to revealed, then the reason fades in. "Your turn" enables after the fourth. Replay restarts.
- **Wrong:** red plus one shake (300 ms, 6 px left and right, 3 times). Hint fades in over 150 ms. Red stays until the right answer is picked, then dims.
- **Right:** green in 150 ms plus the reason. 600 ms later the next column unlocks. Nothing auto-advances to the next card.
- **Attempts per trait:** miss 1 shows hint 1, miss 2 shows hint 2, miss 3 gives the right option a pulsing green outline and the player taps it.
- **Step 6:** Check is disabled until all 4 columns have a pick. Misses turn red with a hint; the player fixes only those and checks again. Any miss resets the streak to 0.
- **Escape hatch:** after 5 step 6 pairs without a full streak, show "Review two-card practice", which goes back to step 5 with 3 random pairs.

## 6. Input and accessibility

- Keys 1, 2, 3 pick options in the open column (1 = Same, 2 = Different). Enter presses the blue button. Tab moves between columns in step 6.
- 3 px blue focus ring, 3 px offset. Focus moves to the newly opened column after a right answer.
- Color is never the only signal: right and wrong always show ✓ or ✕ plus words.
- Hints and confirmations go to a polite live region for screen readers. A card's spoken label ("Card: three purple striped squiggles") is held back until that card is solved.
- Stage pills are status only, not navigation.
