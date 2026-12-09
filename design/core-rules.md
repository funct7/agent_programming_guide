# Core Rules

These are high-priority design rules. They should almost never be broken. If a tradeoff seems to require breaking one, stop and make the compromise explicit.

## Use Visual Evidence

- Do not produce high-fidelity UI from text-only style descriptions when visual references are available or expected.
- Use screenshots, Figma frames, existing app screens, design systems, or user-provided references as the primary source of truth for look and feel.
- If high-fidelity output is requested and visual references are missing, ask for them or state that the result will be low-confidence exploration.

## Preserve Product Language

- Do not replace an existing app's visual language with generic app patterns unless the user explicitly asks for a new direction.
- Match the product's established information architecture, component hierarchy, spacing rhythm, density, and interaction conventions before adding new ideas.
- Avoid mockups that look plausible in isolation but cannot fit into the current product.

## Create Real Variants

- Do not label copies of the same design as variants.
- Variants must change meaningful design axes such as hierarchy, layout, component treatment, density, interaction model, or visual emphasis.
- When the user asks for alternatives, provide usable source material for iteration, not only one polished best guess.

## Verify Visual Artifacts

- Before reporting visual mockups as complete, inspect the rendered artifact when tools allow it.
- Do not claim parity with an HTML mockup, screenshot, or Figma source unless the rendered result has been visually checked.
- If a tool cannot render or inspect the artifact, say so explicitly and treat the artifact as unverified.
