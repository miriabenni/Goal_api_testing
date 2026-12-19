# 011. localStorage with Wrapper Layer — Data Layer

## Status
Accepted

## Context

The requirements mandate browser localStorage as the sole data store. The app must:
- Store an array of goal objects per user
- Scope data to the authenticated user's key namespace
- Persist across browser sessions
- Support CRUD operations with reliable serialization

localStorage provides a simple string-keyed string-value API with synchronous access. For this scope (< 200 title-only goals, ~100 KB total), its 5–10 MB quota is sufficient. The raw API, however, has no concept of key namespacing, type coercion, or error handling — direct access from every call site would scatter key construction and JSON serialization throughout the codebase.

The InCode governance policy requires ADRs for persistence choices (`boundary-decision-requires-adr`).

## Decision

Use a **thin localStorage wrapper module** that centralizes:
- Key namespacing (e.g., `goals:<userKey>`)
- JSON serialization/deserialization
- Error handling (quota exceeded, localStorage unavailable)
- CRUD operations (getGoals, saveGoal, updateGoal, deleteGoal)

The wrapper is a single JavaScript module (~150 lines) that all other code calls through. It hides the raw localStorage API from the rest of the application.

## Alternatives Considered

| Option | Why not chosen |
| --- | --- |
| Direct localStorage access everywhere | Scatters key construction, serialization, and error handling across the codebase — harder to maintain, harder to test, harder to audit for data isolation |
| IndexedDB | More capable (async, larger quota, structured queries) but significantly more verbose API (~3x code for the same operations). Not needed for < 200 simple records |
| LocalForage | Abstraction library over IndexedDB/localStorage. Adds a third-party dependency for a trivially simple data model |
| sessionStorage only | Clears on tab close — data would not persist across browser sessions (violates FR-009) |
| Cookies | 4 KB per cookie, sent with every HTTP request — wrong tool for local-only storage |

## Consequences

**Easier:**
- Centralized key scheme — changes to namespacing affect one file
- Consistent error handling — quota errors, unavailable localStorage are handled once
- Testable — the wrapper can be unit-tested in isolation (Jest + mock localStorage)
- Audit trail — all data access flows through one module, simplifying code review for SEC-003 (data isolation)

**Harder:**
- Slightly more code upfront (~150 lines for the wrapper)
- One abstraction layer to understand — but the API is simple and self-documenting
- No async benefits — localStorage is synchronous, so the wrapper is too (acceptable for this scale)

The trade-off is accepted because the wrapper pays for itself in maintainability, testability, and security audibility.

## Related
- Requirement(s): FR-003, FR-008, FR-009, SEC-003, DEC-002 (goal identifier strategy)
- Supersedes: ADR-002 (SQLite data store), ADR-007 (SQLite persistence for user goals)
