# ANSWERS.md — TipSplit: Tip Calculator & Bill Splitter

---

## 1. How to Run

No build step required. This is a single vanilla HTML/CSS/JS file.

**Run locally:**
```bash
# Option A: Open directly
open index.html

# Option B: Serve with Python (recommended to avoid any CORS quirks)
python3 -m http.server 8080
# Then open http://localhost:8080 in your browser
```

**No npm install. No dependencies. No Node.js required.**

---

## 2. Stack & Design Choices

**Stack:** Vanilla HTML/CSS/JS — no framework, no build tooling. The task is a single focused UI with live-updating state; a framework would add complexity with no benefit here.

**Two specific visual/interaction decisions:**

### Decision 1 — Tip presets are a tap grid, not a slider
I made 10%, 15%, 20% preset buttons (plus 5% and a custom field) rather than a range slider because the user's most likely inputs are these exact values. A slider requires precise dragging to hit 15% exactly, while a button is one tap. The active preset button is visually distinct (green border + tinted background) so the currently selected value is always unambiguous at a glance. Choosing a custom value clears the active preset immediately — both states can't coexist.

### Decision 2 — Currency shown as a 4-button pill group, not a dropdown
I chose a horizontal button row (Rs, $, €, £) instead of a `<select>` because on mobile a native `<select>` opens a system sheet that breaks the visual flow. The pill group stays inline, responds to touch immediately, and keeps the currency symbol always visible. The active state uses the same green accent as tip presets for consistency — one accent color, one visual language.

---

## 3. Responsive & Accessibility

**360px phone:** The layout is a single column with `max-width: 480px` and `1rem` side padding. The tip preset grid uses `repeat(4, 1fr)` which fits comfortably at 360px (each button ~80px wide with gap). The per-person value uses a large 32px mono font that's immediately readable without zooming. The results panel moves directly below the inputs so the user never has to scroll far to see output.

**1440px laptop:** The card column stays centered at `max-width: 480px`. On wide screens this creates generous side whitespace — intentional; a bill splitter doesn't need to fill a 1440px canvas and the focused column keeps attention on the numbers.

**Accessibility consideration I handled:** Every interactive control has a visible focus ring (`box-shadow: 0 0 0 3px` on inputs, `border-color` change on buttons). Tab order follows DOM source order: currency → bill → tip presets → custom tip → people − / + → reset. The results region has `role="region" aria-label="Calculation results"` and the per-person value has `aria-live="polite"` so screen readers announce updates as the user types.

**One I knowingly skipped:** I didn't add a visually-hidden skip-link ("skip to results") that would let keyboard users jump past inputs to the output. For a 5-field form this is a minor omission — the tab chain is short enough that it's not a real burden — but in a longer form it would be worth adding.

---

## 4. AI Usage

**Tool used:** Claude (Anthropic)

**What I asked:** "Build a production-quality tip calculator and bill splitter in vanilla HTML/CSS/JS matching the assessment spec — live updates, inline validation, tip presets with custom input, people counter, currency switcher, rounding policy."

**What I changed and why:**

The AI initially generated the per-person rounding as `(total / n).toFixed(2)` — standard float truncation. I changed this to `Math.ceil(rawPerPerson * 100) / 100` for decimal currencies and `Math.ceil(rawPerPerson)` for PKR (rupees). The spec explicitly asks you to "pick a rounding policy and defend it" — the AI defaulted to neutral rounding which can leave the group underpaying by a few paisa. Rounding up on the per-person amount ensures the group always covers the full bill. The note visible under the per-person amount explains this to the user transparently.

I also changed the AI's color scheme from a purple-on-white palette (a very common AI-generated aesthetic) to a dark theme with a single lime-green accent (`#c8f06a`). The accent is used exactly once — as the results card background — so when a number appears, it's visually "paid off."

---

## 5. Honest Gap

The currency support is cosmetic — switching to $ or € just changes the symbol and turns off the "round to whole unit" rule. It doesn't do any actual currency conversion. A user splitting a bill in a foreign currency might expect the app to convert from their home currency. Given another day, I would add a live exchange-rate fetch (e.g. from frankfurter.app which is free and CORS-friendly) so the user could enter the bill in local currency and see the split in their home currency — while keeping the existing symbol-picker for the output format.
