# Derived Values

Supporting audit questions for the linked authoritative guidance. Apply its qualifications; these questions do not establish additional rules.

- **Question ID:** question.derived-values
- **Source:** [principle.derived-values — Derived Values](/Users/josh/.agent-guides/programming/principles.md#derived-values), principle tier.
- **Apply when:** Stored values summarize or signal facts that may already be represented by richer data in the same model or owned state, such as a status, count, availability value, or flag.

**Primary question:** Does each stored value contribute independent information, or does it duplicate a fact that could be derived reliably from richer data already present?

**Focused follow-ups:**

1. What does each candidate summary describe? Is the richer source data actually available, and does it cover the same scope and point in time?
2. If the summary were absent, could its value be computed reliably from that data? Would anything meaningful be lost?
3. Which construction and update paths write either representation? Can one change while the other remains unchanged, and which representation do consumers trust when they disagree?
4. If both representations are retained, what contextual reason supports that choice, and what keeps them consistent? Does that reason fit the principle, or merely preserve convenient duplicated state?

**Code to inspect:** Stored fields and computed projections; mapping and construction paths; writes to both the summary and underlying data; state transitions; consumers that read competing representations. Inspect related code only as needed to resolve the assigned unit's question.

**Qualifications:** This principle is not a ban on every stored count, status, or summary. Similar-looking values can describe different facts; a historical snapshot or a total over data not present locally is not automatically derivable from the current local data. The judgment concerns reliable derivation and possible contradictory state.

**Result basis:** For a violation, identify the duplicated fact and a concrete way the stored representations could contradict each other. An observed production inconsistency is not required. For supported, identify the independent meaning or the contextual justification and consistency guarantee for retaining both. Leave unclear semantics or update behavior unresolved.

**Existing example:** [Derived Authentication State](/Users/josh/.agent-guides/programming/examples/principles.md#derived-authentication-state). Apply the source-of-truth reasoning beyond authentication. If the same occurrence also violates state-shape guidance, link the finding to both rules rather than reporting the same defect twice.
