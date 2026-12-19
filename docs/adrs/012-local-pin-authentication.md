# 012. Local PIN or Username — Client-Side Authentication

## Status
Proposed

## Context

The requirements mandate local device-level authentication via PIN or username (FR-001, FR-002). The user sets their identifier on first use, then enters it on every new tab session. The decision covers:
- Which mechanism to offer (PIN, username, or both)
- How to store credentials securely
- How to verify credentials on login

The InCode governance policy requires:
- `no-hardcoded-secrets` — credentials must be user-provided, never in source
- `auth-check-required` — every protected operation must check auth
- `SEC-002` — stored PINs should not be recoverable in plain text

The app has no server, so authentication is entirely client-side. A "second user on the same device" test (FR-008, Journey 4) requires that different users see isolated data.

## Decision

Offer **both PIN and username modes**, letting the user choose once at account creation. The choice is stored and used consistently for that account.

**PIN mode:**
- 4–12 digits, validated at entry
- Stored as SHA-256 hash (via Web Crypto API) in `auth:<hash>`
- Login hashes the input and compares against stored hash
- The hash itself becomes the userKey for goal data: `goals:<hash>`
- This prevents PIN values from being identifiable in the localStorage key listing

**Username mode:**
- 2–32 alphanumeric characters, validated at entry
- Stored as plain text in `auth:<username>`
- Login compares input directly against stored value
- The username itself is the userKey: `goals:<username>`
- Acceptable because usernames are not secrets (they identify the account holder)

**Session management:**
- Active session stored in sessionStorage (cleared on tab close)
- User must re-authenticate on each new tab
- Session set after successful login; cleared on logout
- No timeout — the app is personal and single-user per device

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| PIN only | Username is more human-readable for shared devices; users who share a device with family may prefer named accounts |
| Username only | PIN is faster to enter on mobile; username requires keyboard switch for numeric PINs |
| Password (with strength requirements) | Adds unnecessary complexity for a personal app; "password" implies more security than the model provides |
| Biometric (WebAuthn) | Requires compatible hardware; overkill for this scope; not mandated by requirements |
| No auth (open access) | Violates FR-001, FR-002, FR-008 — the requirements mandate local authentication |
| PIN stored in plain text | Violates SEC-002 — PIN must not be recoverable in plain text |

## Consequences

**Easier:**
- User has flexibility — choose PIN for speed, username for readability
- PIN hashing provides reasonable protection against shoulder surfing or localStorage inspection
- Simple login flow — one field, one button, no password recovery

**Harder:**
- Two authentication modes to implement and test
- No PIN recovery is possible (by design) — user must be warned at setup time (SEC-006)
- Security is device-level only — anyone with access to the device and browser DevTools can inspect localStorage keys (known limitation, accepted trade-off)
- No brute-force protection — client-side only, so rate limiting is not possible (acceptable for personal use)

The trade-off is accepted because the security model is device-level access control, not cryptographic security. The PIN hash provides defense-in-depth for the specific threat of casual localStorage inspection, while the overall model assumes the device itself is the trust boundary.

## Related
- Requirement(s): FR-001, FR-002, FR-008, BR-002, SEC-001, SEC-002, SEC-006, DEC-003
- Supersedes: ADR-005 (open access security), ADR-009 (user goals runtime topology and external boundary)
