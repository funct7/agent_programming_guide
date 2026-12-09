# State Shape

Supporting audit questions for the linked authoritative guidance. Apply its qualifications; these questions do not establish additional rules.

- **Question ID:** question.state-shape
- **Source:** [core.state-shape — State Shape](/Users/josh/.agent-guides/programming/core-rules.md#state-shape), core-rule tier.
- **Apply when:** A type or related group of values represents domain or feature state, especially through combinations of flags, optionals, or mutually exclusive values.

**Primary question:** Does this representation express the legitimate states directly, or does it permit combinations that are impossible, invalid, or ambiguous in the domain?

**Focused follow-ups:**

1. What states can legitimately exist, and which requirements or contracts establish that? Which facts belong only to a particular state?
2. Which combinations do the current fields permit? Can a flag disagree with a value, or can values belonging to mutually exclusive states coexist?
3. Do construction and mutation paths prevent those combinations, or must callers remember unwritten rules? Assess the representation's permitted states even when current callers happen to use it correctly.
4. Would a sum type express the alternatives directly, with state-specific values inside the corresponding case? If a feature always requires a value, should that value instead be non-optional in its context?

**Code to inspect:** Type declarations; associated values, stored fields, and optionals; constructors and factories; state transitions and mutation paths; consumers that repeatedly reconstruct the state through flags, nil checks, or defensive guards. Queue questions about other units through the follow-up ledger.

**Qualifications:** A struct, Boolean, or optional is not itself a violation. Establish which combinations are invalid or ambiguous rather than inventing a domain restriction. Independent facts may remain independent. A runtime failure is not required to identify a representable invalid state.

**Result basis:** For a violation, identify the concrete invalid or ambiguous combination, the declarations permitting it, and the domain reason it should not exist. For supported, explain how the shape represents the legitimate alternatives or independent facts. Leave uncertain domain constraints unresolved.

**Existing examples:** [Product Type vs Sum Type](/Users/josh/.agent-guides/programming/examples/core-rules.md#product-type-vs-sum-type) and [Derived Authentication State](/Users/josh/.agent-guides/programming/examples/principles.md#derived-authentication-state). Their privacy and authentication scenarios illustrate the rule without limiting its scope.
