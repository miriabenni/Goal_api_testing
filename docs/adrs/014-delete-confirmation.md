# 014. Confirmation Dialog for Goal Deletion

## Status
Proposed

## Context

The requirements include goal deletion as a core operation (FR-007), and the governance policy mandates: "Destructive, irreversible, privileged, or externally visible actions require confirmation established independently of model output" (`destructive-action-confirmation-independent-of-model`).

Goal deletion is destructive and irreversible (hard delete, no undo). The question is how to implement the confirmation:
- Immediate delete (no confirmation) — violates the governance policy
- Confirmation dialog — standard approach, clear user intent
- Undo button (short timeout) — more modern UX, but adds complexity

The InCode governance policy's decision register (DEC-004) recommends a confirmation dialog.

## Decision

Use a **browser confirmation dialog** (`confirm()`) before deleting a goal.

The dialog displays: "Delete goal '<title>'? This cannot be undone." with OK and Cancel buttons. The goal is deleted only if the user clicks OK. The dialog is implemented using the browser's native `confirm()` function, which is:
- Established independently of any model output (it is standard browser API)
- Clear and unambiguous in its intent
- Zero additional code or dependency overhead

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Immediate delete (no confirmation) | Violates `destructive-action-confirmation-independent-of-model` governance policy — a destructive action must have confirmation |
| Custom modal dialog | More visually polished but adds CSS/JS for a component used once. The native dialog is sufficient for this scope |
| Undo button (N seconds after delete) | Modern UX pattern, but adds state management (undo queue, timer, toast notification). The complexity is not justified for a personal app with low accidental-delete risk |
| Swipe-to-delete gesture | Mobile-friendly but adds touch handling code. The primary platform is desktop browser |
| Trash icon with two-step (move to trash, empty trash later) | Adds a new data concept (trash state) and UI screen. Overkill for < 200 goals with no history requirement |

## Consequences

**Easier:**
- One line of code (`if (!confirm(...)) return`) — minimal implementation
- Native browser dialog — no custom CSS or component code needed
- Satisfies governance policy directly
- Clear user intent — the dialog message explicitly says "This cannot be undone"

**Harder:**
- Native dialog cannot be styled — may not match the app's visual design
- Blocks the UI thread — the user cannot do anything while the dialog is open
- Not ideal on mobile (small tap targets) — but acceptable for this scope
- No keyboard shortcut to dismiss (Escape works on desktop, but no visual hint)

The trade-off is accepted because the governance policy's requirement (confirmation for destructive actions) is satisfied with minimal code, and the native dialog's limitations are acceptable for a personal app.

## Related
- Requirement(s): FR-007, DEC-004
- Related ADR: 010-vanilla-frontend-framework.md (no framework means no custom dialog component)
