# Default Values

Supporting audit questions for the linked authoritative guidance. Apply its qualifications; these questions do not establish additional rules.

- **Question ID:** question.default-values
- **Source:** [principle.default-values — Default Values](/Users/josh/.agent-guides/programming/principles.md#default-values), principle tier.
- **Related authoritative guidance:** [repeated.overusing-default-arguments — Overusing Default Arguments](/Users/josh/.agent-guides/programming/repeated-mistakes.md#overusing-default-arguments).
- **Apply when:** A parameter, property, initializer, factory, form, or state definition supplies a default that allows a caller or construction path to omit a value.

**Primary question:** Does omitting this value communicate a normal, dominant, or semantically safe choice for the owning contract, or does the default conceal a decision that should remain explicit?

**Focused follow-ups:**

1. What meaning does the default communicate for this type or operation? What domain or use-case evidence makes it normal, dominant, or safe?
2. Which callers omit the value, and which pass it explicitly? Does the default express the shared contract, or only one caller's startup state, fallback, or preferred value?
3. Does the default hide incomplete data, uncertainty, an API gap, or a mapping decision owned by another layer?
4. If multiple values are equally valid in the domain, what justifies omission? Should the caller provide its choice explicitly, with UI initial-state choices kept at UI setup?

**Code to inspect:** Defaulted parameter declarations and stored initial values; initializer and factory signatures; representative omitted and explicit call sites; mapping/fallback paths; the layer responsible for choosing the value. Caller frequency alone does not establish domain meaning.

**Qualifications:** Defaults are permitted when normal, dominant, or semantically safe; the guide does not require all three. A literal such as an empty string, empty collection, zero, or nil is not automatically wrong. Judge its meaning and ownership. A UI's legitimate initial value does not by itself justify a default on a domain-facing API.

**Result basis:** For a violation, identify the default and the concealed uncertainty, caller-specific choice, or layer-owned mapping decision. For supported, state the meaning that justifies omission and the contract or usage evidence for it. Leave unresolved whether a choice is semantically normal or safe when the relevant requirements are unavailable.

**Example status:** No dedicated example is currently linked for this principle. Use its source section and the related repeated-mistake guidance; do not manufacture an example as new authority.
