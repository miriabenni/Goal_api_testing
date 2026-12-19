# UI Contract — Goals App

## Design System
- Style: clean — white surfaces, subtle borders, 8px radius
- Platform: web
- Tokens: design-system/goals-app/tokens.css
- Theme Entry Point: src/style.css

On a greenfield run the application root (src/style.css) does not yet exist. The path above is the expected entry point per the TDD's technology stack (vanilla HTML/CSS/JS). The wiring is outstanding — `ralph` will create the application root during Decomposition and wire the token import as the first rule. The pipeline guard checks that the path is recorded before Decomposition and that the wiring is real before any deployment.

## Screens

| Screen | Route | Source reference |
| --- | --- | --- |
| Sign-in / Setup | #/auth | docs/design/mockup/sign-in.html |
| Goal list | #/goals | docs/design/mockup/goal-list.html |
| Create goal form | #/create | docs/design/mockup/create-goal.html |
| Edit goal form | #/edit/:id | docs/design/mockup/create-goal.html (shared component) |
| Delete confirmation | modal overlay | docs/design/mockup/delete-confirmation.html |

## Assets
None supplied.

## Standard-Rules Additions
- Empty state treatment for goal list (SCR-2)
- Loading skeleton state for goal list (SCR-2)
- Error state with retry for goal list (SCR-2)
- Goal title validation (non-empty, max 256 chars) for create and edit forms (SCR-3, SCR-4)
- PIN format validation (4–12 digits) for auth form (SCR-1)
- Username format validation (2–32 alphanumeric) for auth form (SCR-1)
- Inline error placement below input for all forms
- Keyboard focus order and tab sequence for all screens
- Touch target sizing (≥ 44px) for interactive elements
- Focus ring styling for all focusable components
- Logout affordance in app header for authenticated screens

See docs/design/ui-inventory.md for full details.

## Craft Bindings

| Section | Bound | Why |
| --- | --- | --- |
| anti-ai-slop | Yes | Always bound — P0 violations (default indigo, trust gradients, emoji icons, filler copy, invented metrics) |
| accessibility-baseline | Yes | Always bound — contrast, focus order, keyboard access, target sizes, labelling |
| state-coverage | Yes | Always bound — empty, loading, error states for data-bearing views |
| animation-discipline | Yes | Always bound — duration ceilings, easing choice, prefers-reduced-motion, interruptibility |
| form-validation | Yes | Project has forms: auth input, goal title create, goal title edit — error placement, inline validation, recovery |

## Artifacts
- docs/design/ui-inventory.md
- docs/design/ui-contract.md
- docs/design/mockup/sign-in.html
- docs/design/mockup/goal-list.html
- docs/design/mockup/create-goal.html
- docs/design/mockup/delete-confirmation.html
- design-system/goals-app/tokens.css

## Open Items
- Theme Entry Point wiring is outstanding (greenfield — `ralph` wires during Decomposition)
- No brand assets supplied (no gaps blocked; app header uses text label only)
