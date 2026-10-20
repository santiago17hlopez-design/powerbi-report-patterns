# Report design system

The rules behind condensing a 5,000-pixel, ten-screen report page into a
single-screen executive view, and the accessibility contract that governs it.

Generic. No client branding, palettes or figures.

---

## The question a page answers

A long page is almost always a page with no question. Sections accumulate
because someone asked for something, and nothing is ever removed.

The fix is to decide the one question the page answers, put the answer in the
first screen, and move everything else behind a drill-through.

The reframing that drove the redesign: the page had been answering *"how does
this person compare to everyone else?"* It was changed to answer *"how are you
doing against your target, and against your own past?"*

That single change cascaded:

| Consequence | What it meant |
|---|---|
| The entity filter stopped being optional | It became the anchor. With nothing selected the page says so, rather than showing aggregate numbers that mean nothing for a one-to-one conversation. |
| The comparison axis changed | From "person vs. other people" to "person vs. target" and "person vs. their own prior period". Both are personal, and neither exposes third-party data. |
| The tone changed | The page had to *explain* the numbers, not just show them, because it is read aloud in a meeting. |

That last point is worth stating plainly: **knowing who reads the page, and in
what situation, is a design input.** A page read alone at a desk and a page read
aloud in a one-to-one conversation are different products, even with identical
numbers.

---

## Layout

**First screen: the answer.** Target vs. actual, attainment %, and the gap in
currency. Nothing else competes for that space.

**Second screen: the explanation.** Period-over-period movement, composition,
and the one or two things that moved most.

**Below, or behind a drill-through: the detail.** Specialist breakdowns,
transaction-level tables, anything requiring horizontal scroll.

**Rules that keep it that way:**

- No horizontal scrolling. A table wide enough to need it belongs on a
  drill-through page.
- Nothing appears twice. Duplicated blocks showing the same data under different
  cuts were the single largest cause of the original page's length.
- A heading says what the thing is. A section called "OPPORTUNITIES" that
  contains production by category communicates nothing; worse, it actively
  misleads the reader into looking for something that is not there.
- Delete the off-canvas slicers. Copy-paste leaves stray slicers outside the
  visible area. They do not render, but they are still in the file and still
  filter.

---

## The color contract

**Status is never carried by color alone.** Every status indicator carries three
things: a color, a glyph (●, ▲, ▼), and a word ("On target", "Near target",
"Behind").

Two reasons, and the second is the one people forget:

1. Roughly 1 in 12 men has a color vision deficiency, and red/green is the
   common axis — exactly the axis a traffic light uses.
2. **These pages get printed in black and white.** A color-only status indicator
   conveys nothing at all on a monochrome printout, and executive reports get
   printed far more than anyone designing them expects.

**Semaphore colors mean status, never series identity.** If green means "on
target", green cannot also mean "this year" in the chart below it. The moment a
color carries two meanings the reader has to work out which one applies, every
time.

**Series colors are a separate, muted set.** One saturated color for the current
period, one grey for the comparison period. The eye should go to the shape of
the trend, not to the palette.

**Structure the tokens by role, not by hue.** `color-status-ok` rather than
`color-green`. When the brand changes, hue-named tokens all have to be renamed
or they become lies.

---

## Typography and density

- One font family. The default Power BI font is fine and renders consistently.
- Three sizes: the big number, the label, the micro-label. Adding a fourth
  almost always means the hierarchy is not working.
- The big number is big enough to read across a desk. These pages are read over
  someone's shoulder.
- Numbers right-aligned, labels left-aligned, always.
- Thousands separated, decimals only when the decimal changes a decision.
  Currency figures in the millions do not need cents.

---

## HTML and CSS visuals inside the report

Where a native visual could not produce the layout, the content was rendered as
HTML through a DAX measure and displayed with an HTML-content custom visual.

**When this is worth it:** composite cards mixing a number, a sentence and a
status indicator; conditional narrative text; layouts native visuals simply do
not offer.

**What it costs, stated honestly:**

- A dependency on a third-party custom visual, which is a tenant-admin and
  supply-chain consideration, not just a technical one.
- The measure is now a template engine. It needs the same care as code —
  escaping, a predictable structure, comments.
- It does not export to PowerPoint or PDF the way native visuals do.
- No cross-filtering from it.

**The practical rules:**

- Escape any text interpolated into the HTML. A client name containing `&` or
  `<` will otherwise break the rendering, and that will happen eventually.
- Keep the CSS inline and minimal. There is no stylesheet to share.
- Build the string in named variables, not as one concatenation. A
  200-character single-expression measure cannot be maintained by anyone,
  including whoever wrote it.
- Use it for *presentation* only. Business logic belongs in its own measures,
  which can be tested and reused.
- The accessibility contract applies here too — the glyph and the word go in the
  HTML alongside the color.

---

## Documentation that stays trustworthy

The specs accompanying this work follow one rule, which is what made them
usable by other people:

> Anything stated about the model was read from the live model. Anything that is
> a proposal is explicitly labelled **[PROPOSAL]**.

A reader who finds one invented column name stops believing the entire document,
and they are right to. Separating verified fact from proposal is what lets
someone else execute the work without re-deriving it — which is the only reason
to write the spec at all.

Each section of a spec follows a fixed structure, so a reader can skim to the
part they need:

- **What it is today** — the current state
- **What happens to it** — kept / redesigned / removed / new
- **How it ends up** — the visual result
- **Measures it uses** — split into *already exist* (with their exact path in
  the model) and *need creating* (with the DAX)
- **How to build it** — the visual type and the steps
