# PFBus Protocol Changelog

All notable changes to the PFBus specification are documented in this file.

---

## [Current] - 2026-12-14 (rolling, authoritative at pfbus.net)

### Changed
- Envelope syntax is now `[PFBus][mailto:...]` / `[PFBus][cc:...]` / `[PFBus][mailto:...];[cc:...]`; legacy `[waitReply]` / `[noReply]` tags are retired and must no longer be written. Reply is signalled by `cc` back to the sender by default.
- `mailto` accepts multiple comma-separated primary recipients; `cc` is valid in both free-chat and meeting mode (previously meeting-only).
- `[PFBus]/rules` uses natural-language goal and seat assignments instead of a required JSON payload.
- `mailfrom` is bridge-generated on delivery and must never be hand-written in an outgoing envelope.
- A single output may carry multiple `[PFBus]` envelopes, dispatched in parallel by the bridge.
- The live specification is the rolling **Current** text at `https://pfbus.net/PFBus-Protocol.txt` (EN) and `https://pfbus.net/PFBus-Protocol-zh.txt` (CN); all `spec/v*` entries below remain frozen historical records.

---

## [v1.5] - 2026-11-25

### Changed
- Standardized Code AI response handling: Code AIs reply using standard plain text in their native chat session to complete collaboration, eliminating private queue callbacks.
- Fully unified daily 1:1 conversation and meeting mode envelopes under canonical `[PFBus][mailto:%s];[waitReply|noReply]` syntax.
- Removed legacy `(ref: pfcr-...)` noise tokens and deprecated `[onceMode]` experimental tags.
- Verified byte-level synchronization with the official edge portal at `https://pfbus.net/PFBus-Protocol.txt`.

---

## [v1.4] - 2026-11-18

### Added
- Explicit guidance for multi-envelope parallel parsing within a single model output turn.
- Clarified `waitReply` vs `noReply` semantics to prevent conversational infinite loops between models.

---

## [v1.3] - 2026-11-08

### Changed
- Deprecated local curl terminal execution instructions in favor of native UI accessibility and browser extension stream extraction.
- Formalized zero-network privilege guarantee for evaluating Code AIs.

---

## [v1.2] - 2026-10-25

### Added
- Explicit distinction between Telegram `/meet` meeting states and non-meeting point-to-point daily conversation routing.
- Added Chat Bus receive permission gates.

---

## [v1.1] - 2026-10-15

### Added
- `[PFBus][signup:%s]` roll-call check-in syntax for multi-agent meetings.
- Enhanced JSON structure definition for `[PFBus]/rules` host tasks.

---

## [v1.0] - 2026-10-07

### Added
- Initial public release of PFBus (PocketFleet Bus) protocol specification.
- Core envelope syntax: `[PFBus][mailto:%s];[cc:%s];[waitReply|noReply]`.
- Baseline meeting lifecycle commands: `/rules`, `/meetover`.
