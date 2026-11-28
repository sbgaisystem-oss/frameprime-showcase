# Evidence-first Video Intelligence and Private Learning

FramePrime treats **evidence authority** as a separate problem from AI-generated explanation.

## Evidence Contract

The public model can be summarized as:

```text
Video Identity
  ↓
Time Window / Structural Region
  ↓
Observed Feature
  ↓
Observed Outcome
  ↓
Source Pointer / Provenance
  ↓
Permission / Consent
```

The important rule is:

**AI-written insight text is not itself the factual evidence authority.**

Evidence should be able to point back to the relevant video identity, time range, analyzer/version, source observation, and observed KPI evidence where applicable.

## Private Learning first

FramePrime uses a **private-first / global-hold** learning strategy.

```text
User A videos
  + User A observed KPI
  + User A structural evidence
      ↓
Personal baseline
      ↓
Evidence-linked comparison
      ↓
Growth / Studio recommendation
```

The deployed Private Learning path is owner-scoped. Global cross-user learning, a global video corpus, vector search, or knowledge-graph style aggregation is not implied by this public repository. This describes FramePrime's personal-improvement data boundary; it is not a blanket promise about every external AI provider's model-training or data-retention terms. The existence of the path also does not establish that a particular user has sufficient data for learning.

## Sample-size restraint

FramePrime requires sufficient comparable user observations before presenting patterns or exploratory relationships. Small samples are not statistical proof; comparisons should communicate their scope and limitations. Correlation does not establish causation.

## Missing data is not zero

Observed outcomes preserve distinct states rather than collapsing everything into a number:

- MEASURED_VALUE
- NOT_FETCHED
- UNSUPPORTED
- PROVIDER_MISSING
- PERMISSION_FAILURE
- ACQUISITION_FAILURE
- NOT_APPLICABLE

This prevents a missing KPI from becoming a false zero.

## Causality boundary

Allowed language is descriptive or associative.

FramePrime does not treat:

> “Feature X appeared in videos with higher observed KPI Y”

as equivalent to:

> “Feature X caused KPI Y.”

Causal claims require a separate experimental basis.

## Global learning boundary

FramePrime intentionally does **not** present raw customer media as a shared learning corpus by default.

Global aggregation remains a separate future gate with consent, privacy, comparability, and re-identification constraints.
