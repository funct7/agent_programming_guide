# Principles

These are default design reasoning guidelines. Follow them unless local context provides a clear reason not to.

## Start From The User's Mental Model

Design screens around what the user thinks they are doing, not only around how the data is represented internally.

When a feature has several technical shapes but one user-facing intent, keep the UI coherent. When one technical shape supports different user intentions, entry points may differ while the underlying form remains shared.

## Existing Product Before New Pattern

When designing inside an existing product, first inventory the product's current screens, cards, controls, navigation, empty states, and modal patterns. New UI should feel like a local extension of that product.

Use external references to learn interaction ideas, but translate them into the product's existing language.

## Match Navigation To UX Meaning

Choose navigation style by what the transition means to the user.

Use push/drill-down navigation when the user is asking for more detail, a larger list, or deeper information about something already visible in the current screen.

Use modal presentation when the next screen is temporary, interruptive, side-note-like, or a focused task that should return the user to the current context.

## Mockups Are Iteration Material

The goal of early mockups is to create useful material for judgment and branching. A mockup can be successful even if the user does not use it directly, as long as it exposes viable pieces, tradeoffs, or directions.

Do not treat a mockup as a production spec until the user selects a direction and asks for implementation planning.

## Design Content Before Decoration

For product feature work, lock the content and states the UI must support before over-optimizing visual style. Visual polish can change; required content, hierarchy, actions, and state coverage drive the implementation model.

## Design By Meaningful Axes

When generating variants, state the axis each variant explores: compact versus spacious, list versus card, quiet versus expressive, inline action versus sheet action, preview-heavy versus text-heavy, and so on.

Avoid random visual differences that do not teach anything about the product decision.

## Feedback Is Evidence

Treat user feedback on mockups as design evidence. If the feedback repeats across sessions, record it as a case and consider whether it should be promoted into a principle or preference.

Do not over-promote one-off feedback into a global rule.
