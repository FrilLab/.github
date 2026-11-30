# FrilLab Design Principles

## Philosophy

FrilLab follows a philosophy of functional minimalism.

Design exists to support functionality, communicate information, and improve the user experience. Visual simplicity should be achieved through intentional decisions rather than the removal of necessary functionality.

## Design Principles

### Function First

- Every interface element must have a meaningful purpose.
- Function determines form.
- Prioritize usability, clarity, and information hierarchy over decoration.
- Remove redundant controls, not necessary functionality.

### Visual Restraint

- Prefer neutral surfaces and restrained visual styling.
- Use typography, alignment, spacing, and contrast to establish hierarchy.
- Avoid unnecessary containers, nested cards, shadows, gradients, and decorative elements.
- Use brand colors intentionally rather than excessively.

### Contextual Interaction

- Place controls close to the content they affect.
- Avoid duplicate controls for the same action.
- Minimize unnecessary clicks and navigation.
- Use motion when it communicates state, provides feedback, or contributes to an intentional experience.

### Consistency

- Maintain consistent visual meanings and interaction patterns.
- Reuse common UI components.
- Preserve information hierarchy across light and dark themes.
- Treat accessibility as a fundamental design requirement.

### Adaptability

- Adapt layouts and component density to each product's purpose and environment.
- Do not enforce universal dimensions, spacing, typography sizes, or component heights.
- Allow product-specific creative expression.
- Maintain a shared design identity without making every product visually identical.

## Brand Colors

- Fril Blue: #1186CE
- Fril Yellow: #FFCD49

Blue represents interaction, activation, selection, and brand identity.

Yellow provides selective emphasis and brand expression.

Brand colors should complement neutral interfaces rather than dominate them. Color must not be the sole means of communicating important states.

## Neutral Palette

### Light

- Background: #FFFFFF
- Foreground: #171717
- Muted foreground: #737373
- Border: #E5E5E5
- Secondary surface: #F5F5F5

### Dark

- Background: #171717
- Foreground: #F5F5F5
- Muted foreground: #A3A3A3
- Border: #404040
- Secondary surface: #262626

These palettes serve as shared foundations and may be extended according to product requirements and accessibility needs.

## UI Foundation

For compatible web interfaces, prefer:

- Tailwind CSS
- shadcn/ui
- Radix UI
- Lucide
- Semantic CSS variables

Use these tools to maintain consistency, not to impose a particular layout or visual template.

## Reference

FrilSub is the primary reference for FrilLab's functional minimalism, restrained use of color, and contextual interaction patterns.

https://github.com/FrilLab/frilsub

Its design philosophy should be inherited. Its extension-specific dimensions and layout should not be treated as universal requirements.

## Core Statement

Share the philosophy, not the layout.

Share the identity, not the dimensions.

Design each product around its purpose.
