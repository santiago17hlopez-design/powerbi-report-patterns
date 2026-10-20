# Power BI Report Patterns

Notes from building and auditing a single parameter-driven report template
deployed across many tenants, where every change has to hold for all of them.

No client names, measure names, figures, palettes or file paths. The bug classes
and patterns are what transfer; the specifics do not.

---

## Contents

**[model-auditing.md](model-auditing.md)** — Auditing a semantic model you did
not build. Reading the live model over XMLA instead of trusting names, and four
bug classes that reach production because they fail quietly:

- **The measure whose name is a lie.** A measure named as though it filters to a
  subset that actually returns the unfiltered total — producing a figure ~11×
  too large, on a card contradicting another card on the same page.
- **The inactive relationship.** `SELECTEDVALUE` returning its fallback *always*,
  because the filter path does not exist. There is no error; the fallback is
  doing exactly what it was asked to.
- **Multi-tenant assumptions.** Logic correct for the tenant whose file is open
  and wrong for one you will not look at.
- **The report that disagrees with itself.** Grand total ≠ sum of the breakdown,
  and the four usual causes.

Ends with a six-step audit checklist for a model somebody else built.

**[dax-patterns.md](dax-patterns.md)** — Reusable measure patterns with the
reasoning: `DIVIDE` over `/`, blank versus zero and why conflating them makes a
report lie quietly, `KEEPFILTERS` for subsets, period-over-period with a guard
against growth from a zero base, budget attainment returning a *word* and not
just a color, safe single-value lookup, composition that actually sums to 100%,
and HTML rendered from a measure.

**[design-system.md](design-system.md)** — Condensing a 5,000-pixel, ten-screen
page into a single-screen executive view, and the accessibility contract that
governs it: status is never carried by color alone — always a color, a glyph and
a word — because roughly 1 in 12 men has a color vision deficiency on the
red/green axis, and because **these pages get printed in black and white far
more often than anyone designing them expects.**

---

## The one idea underneath all three

> **A measure name is a comment written by whoever created it. It is not a
> contract, nothing validates it, and it does not change when the formula
> underneath it does.**

In a model several people have maintained over a few years, a meaningful
minority of names no longer describe what the measure returns. You find that out
either by auditing, or by publishing.

The same principle extends to the documentation. Every spec written for this
work separates what was **read from the live model** from what is explicitly
labelled a **[PROPOSAL]**. A reader who finds one invented column name stops
believing the whole document — correctly.

---

## Why no .pbix here

A `.pbix` contains the data, not just the report definition. Publishing one from
client work would publish the client's data, so none is included and none ever
will be. Every pattern here is written to be reproduced against your own model.
