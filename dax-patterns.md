# Reusable DAX patterns

Generic measure patterns with the reasoning. No client names, figures or model
structures.

Table and column names below are placeholders: `Fact`, `DimDate`, `DimType`,
`Budget`.

---

## Always divide with DIVIDE

```dax
Attainment = DIVIDE( [Actual], [Target] )
```

Not `[Actual] / [Target]`. `DIVIDE` returns blank on a zero denominator instead
of an error, and a blank card is a correct statement of "no basis to compute
this". An error is a broken report.

The third argument sets an explicit alternate result, and it is worth being
deliberate about:

```dax
-- 0% and "no target set" are different statements. Only use 0
-- where zero is genuinely the right answer.
Attainment = DIVIDE( [Actual], [Target], BLANK() )
```

---

## Blank versus zero

They are different, and conflating them is how a report starts lying quietly.

- **Blank** — no data. The entity does not sell this category, the period has
  not happened, the target was never set.
- **Zero** — there is data, and it says zero. They sold nothing this month.

A blank renders as an empty cell and is excluded from averages. A zero renders
as `0` and drags an average down. Choosing wrongly is how a category nobody
sells silently halves the average attainment across a portfolio.

```dax
-- Deliberate: no rows at all means no statement, not a statement of zero.
Volume =
IF( ISEMPTY( Fact ), BLANK(), SUM( Fact[Amount] ) )
```

---

## Filtering to a subset: KEEPFILTERS

```dax
Cancelled Volume =
CALCULATE(
    [Volume],
    KEEPFILTERS( DimType[Type] = "Cancelled" )
)
```

`KEEPFILTERS` intersects with the existing filter context instead of replacing
it. Without it, `CALCULATE` *overwrites* the filter on that column — so a page
already sliced to one type silently shows a different one, and the card
contradicts its own page header.

**This is also the audit signal.** A measure whose name implies a subset, with a
body containing no `CALCULATE`, `FILTER` or `KEEPFILTERS`, does not filter
anything. See [model-auditing.md](model-auditing.md).

---

## Period over period

```dax
Volume PY =
CALCULATE( [Volume], SAMEPERIODLASTYEAR( DimDate[Date] ) )

Volume PY Growth % =
VAR Current = [Volume]
VAR Prior   = [Volume PY]
RETURN
    IF(
        -- Growth from a zero or negative base is not a percentage anyone can
        -- act on. A blank says "not meaningful", which is the truth.
        Prior > 0,
        DIVIDE( Current - Prior, Prior ),
        BLANK()
    )
```

Requires a proper date table marked as such. Without one the time-intelligence
functions return results that look plausible and are wrong at period boundaries
— the worst combination.

The guard on `Prior > 0` matters more than it looks. Percentage growth from a
near-zero base produces figures in the thousands of percent, and those numbers
end up on executive cards where they destroy trust in the whole page.

---

## Budget attainment and variance

```dax
Target = SUM( Budget[Amount] )

Variance = [Volume] - [Target]

Attainment % = DIVIDE( [Volume], [Target] )

Attainment Status =
VAR Pct = [Attainment %]
RETURN
    SWITCH(
        TRUE(),
        ISBLANK( Pct ),  "No target set",
        Pct >= 1,        "On target",
        Pct >= 0.9,      "Near target",
        "Behind"
    )
```

`SWITCH(TRUE(), ...)` reads top to bottom and stops at the first match, so the
thresholds must be ordered from most to least favourable.

The `ISBLANK` branch comes first deliberately. "No target set" is a real state
and it is not the same as "behind" — showing a missing target as failure is a
factual error about someone's performance.

**Return the word, not just a color.** The status measure returns text precisely
so the visual can show a word alongside the color. See
[design-system.md](design-system.md).

---

## Effectiveness ratios

```dax
Collected       = SUM( Fact[AmountCollected] )
Expected        = SUM( Fact[AmountExpected] )
Effectiveness % = DIVIDE( [Collected], [Expected] )
```

The idea in one sentence, which is how it should be explained on the page:
*of every 100 that should have been collected this period, how many actually
came in?*

Writing the plain-language sentence next to the measure is worth the two
minutes. It is what stops the measure being reused somewhere it does not apply.

---

## Safe single-value lookup

```dax
Selected Attribute =
SELECTEDVALUE( DimTable[Attribute], "multiple values" )
```

The fallback fires when more than one value is in context. Two traps:

1. **If the relationship is inactive, the fallback fires always.** A fallback
   that fires unconditionally is a bug wearing a friendly label. See
   [model-auditing.md](model-auditing.md).
2. **A column named `<Something>Code` may hold a display name**, or the reverse.
   Column names drift exactly as measure names do. Read the values.

```dax
-- When the relationship is intentionally inactive elsewhere:
Selected Attribute =
CALCULATE(
    SELECTEDVALUE( DimTable[Attribute], "multiple values" ),
    USERELATIONSHIP( Fact[Key], DimTable[Key] )
)
```

---

## Require a selection before showing numbers

```dax
Page Guard =
IF(
    NOT HASONEVALUE( DimEntity[EntityKey] ),
    "Select one entity to see this page.",
    BLANK()
)
```

For a page built around a single entity, aggregate numbers shown with nothing
selected are not a neutral default — they are a wrong answer to the question the
page asks. Say so instead.

---

## Composition that sums to the whole

```dax
Share of Total =
DIVIDE(
    [Volume],
    CALCULATE( [Volume], REMOVEFILTERS( DimType[Type] ) )
)
```

`REMOVEFILTERS` on **only** the dimension being decomposed. Using `ALL()` across
the whole table removes the page's other filters too, and the shares then total
something other than 100% — which is the kind of defect that gets noticed by a
client rather than by you.

---

## HTML rendered from a measure

```dax
Status Card HTML =
VAR Status    = [Attainment Status]
VAR Pct       = [Attainment %]
VAR Color     =
    SWITCH( Status,
        "On target",   "#1a7f37",
        "Near target", "#9a6700",
        "Behind",      "#b42318",
        "#57606a" )
VAR Glyph     =
    SWITCH( Status, "On target", "▲", "Near target", "●", "Behind", "▼", "–" )
VAR PctText   = IF( ISBLANK( Pct ), "—", FORMAT( Pct, "0.0%" ) )
RETURN
    "<div style='font-family:Segoe UI;padding:8px'>" &
        "<div style='font-size:28px;font-weight:600'>" & PctText & "</div>" &
        "<div style='font-size:13px;color:" & Color & "'>" &
            Glyph & " " & Status &
        "</div>" &
    "</div>"
```

Notes:

- Named `VAR`s, not one long concatenation. A single-expression HTML measure is
  unmaintainable within a week.
- The glyph and the word travel with the color. Accessibility contract.
- **Escape any text that comes from data.** A name containing `&` or `<` breaks
  the render, and sooner or later one will.
- Presentation only. The business logic lives in `[Attainment Status]` and
  `[Attainment %]`, which are testable and reusable.
