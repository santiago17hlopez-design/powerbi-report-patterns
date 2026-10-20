# Auditing a Power BI semantic model you did not build

Notes from maintaining a single parameter-driven report template deployed across
many tenants, where one change has to hold for all of them.

No client names, measure names, figures or file paths appear here. The bug
classes are what transfer; the specifics do not.

---

## The rule that generated all of this

> **Open the measure and read the DAX before you use it by name.**

A measure name is a comment written by whoever created it, under whatever
pressure they were under at the time. It is not a contract, nothing validates
it, and it does not change when the formula underneath it does.

In a model that several people have maintained over a few years, a meaningful
minority of measure names no longer describe what the measure returns. You find
this out either by auditing, or by publishing.

---

## Read the live model, not the file

Connect to the running Analysis Services instance (Power BI Desktop exposes a
local endpoint; the Service exposes XMLA) and query the model's own metadata.
You get the actual DAX of every measure, the actual column list, the actual
relationships and — critically — their **active/inactive state**.

This matters because the alternative is reading the report in the UI, which
shows you what a measure is *called* and what it *returns for the current
filter context*. Neither of those is the definition.

A practical discipline that came out of this, applied to the documentation as
well as the code:

- Anything read from the live model is stated as fact.
- Anything not read from the live model is explicitly labelled a **proposal**.

Mixing the two is how a spec becomes untrustworthy. A reader who finds one
invented column name stops believing the whole document, correctly.

---

## Bug class 1: the measure whose name is a lie

**Symptom.** Two cards on the same page, both nominally about the same quantity,
showing contradictory figures. One of them showed a loss roughly eleven times
larger than reality — reported as 100% of volume, which should itself have been
the tell.

**Cause.** A measure named as though it returned a specific subset actually
returned the unfiltered total. Its real formula was a null-guard helper:

```dax
-- Named as if it filters to a subset. It does not.
Subset Helper = IF( [Total] = 0 || [Total] = BLANK(), BLANK(), [Total] )
```

A perfectly reasonable helper measure, badly named. The measure that *did* apply
the filter was the one the other card used:

```dax
Actual Subset =
CALCULATE(
    [Total],
    KEEPFILTERS( DimType[Type] = "<the subset>" )
)
```

**Why it survived.** The helper returns a plausible number in every filter
context. It never errors, never blanks unexpectedly, and on a page where nobody
cross-checks two cards against each other, it reads as correct.

**What finds it.** Two cards on the same page disagreeing. That disagreement is
the most valuable diagnostic a report offers, and it only appears if you put
related figures where they can be compared — which is an argument for the layout,
not just for the audit.

**The check.** For any measure whose name implies a filter, confirm the DAX
actually contains one. A name containing a qualifier and a body with no
`CALCULATE`, no `FILTER` and no `KEEPFILTERS` is suspect by construction.

---

## Bug class 2: the inactive relationship

**Symptom.** An attribute that should resolve to a single value collapses to its
fallback — "multiple values", "various", whatever the second argument of
`SELECTEDVALUE` says — across an entire page, under every filter combination.

**Cause.** The relationship between the fact table and that dimension is
**inactive**. Filtering the fact table therefore does not propagate to the
dimension, every member stays in context, and `SELECTEDVALUE` correctly returns
its fallback:

```dax
-- Returns the fallback whenever the relationship is inactive.
Attribute = SELECTEDVALUE( DimTable[Attribute], "multiple values" )
```

**Why it survived.** `SELECTEDVALUE` with a fallback is *designed* to degrade
quietly. It is doing exactly what it was asked to. There is no error, no blank,
no warning — just a label that reads like a legitimate state.

**Two fixes, and when to choose which:**

```dax
-- Activate the relationship for this measure only.
-- Correct when the relationship is intentionally inactive because another
-- active path is needed elsewhere.
Attribute =
CALCULATE(
    SELECTEDVALUE( DimTable[Attribute], "multiple values" ),
    USERELATIONSHIP( Fact[Key], DimTable[Key] )
)
```

```dax
-- Or read an equivalent column that already travels with the fact rows,
-- so no relationship is involved at all.
Attribute = SELECTEDVALUE( Fact[DenormalizedAttribute], "multiple values" )
```

The second is often the pragmatic choice in a model you do not own: it changes
no relationships, so it cannot break a page you have not looked at.

**The check.** List every relationship with its active flag. Then, for every
`SELECTEDVALUE` with a fallback, confirm a filter path actually exists from the
filtering table to the one being read. A fallback that fires *always* is not a
fallback, it is a bug with a friendly label.

**Related trap.** A column named `<Something>Code` holding a display name, or
vice versa. Column names drift from their contents exactly as measure names do.
Read the values, not the name.

---

## Bug class 3: multi-tenant assumptions

When one template serves many tenants, every change is a change to all of them
at once. The failure mode is specific: a measure that is correct for the tenant
whose file happens to be open, and wrong for one you will not look at.

**Test against the most irregular tenant, not the convenient one.** The useful
list to keep is: smallest, largest, newest, the one missing a data category
entirely, and the one with the oddest organizational structure. If a change holds
for all five it will generally hold for the rest.

**Absent data must degrade, not break.** A tenant with no rows in some category
should produce a blank card, not a broken visual or an error. Model logic
assuming a category always has rows will fail on the tenant that does not sell
it — and that tenant's report is the one nobody opens until a client does.

**A parameter-driven source path is the whole multi-tenant mechanism.** Source
location is a parameter; everything else is identical. The moment a tenant needs
a forked copy of the template, the model has stopped being multi-tenant and
every future change costs N times as much.

---

## Bug class 4: the report that disagrees with itself

**Symptom.** A total at company level that does not equal the sum of the same
measure broken down by some dimension.

**Usual causes, roughly in order of frequency:**

1. A measure that does not respect the filter context it is placed in — often an
   `ALL()` or `REMOVEFILTERS()` left in from solving a different problem.
2. Rows in the fact table with no matching dimension member. They land in the
   total but belong to no category, so every breakdown loses them. This is the
   same unknown-entity problem that sentinel codes cause upstream, surfacing
   downstream — which is an argument for handling it in the pipeline, visibly,
   rather than in the model.
3. A bi-directional relationship creating an ambiguous filter path.
4. Sign conventions applied at the wrong layer, so negatives are subtracted twice
   or not at all.

**The check worth automating.** For each key measure, compare the grand total
against the sum of the breakdown by each dimension it is ever sliced by. Any
discrepancy outside rounding is a real defect. This is cheap to run and it is
the single highest-value structural test a reporting model can have.

---

## A short audit checklist

Before trusting a model somebody else built:

1. Read the DAX of every measure the page actually uses. Not the names — the DAX.
2. List all relationships with their active flag. Confirm each `SELECTEDVALUE`
   fallback has a live filter path to the column it reads.
3. Check the grand total against the sum of each breakdown, for each key measure.
4. Spot-check two or three figures against a source the business already
   published and trusts. This is the only check that catches a model that is
   internally consistent and externally wrong.
5. Look for near-duplicate measures. Two measures with similar names and
   different formulas means at least one page is using the wrong one.
6. Find orphaned visuals and stray slicers left off-canvas. They do not render,
   but they still sit in the file and still filter.

Steps 3 and 4 are the ones most often skipped, and between them they catch most
of what actually reaches a client.
