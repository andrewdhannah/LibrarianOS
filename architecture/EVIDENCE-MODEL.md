# Evidence Model

## Overview

LibrarianOS produces evidence at every stage of the work lifecycle. Evidence is structured, typed, and verifiable. It is the foundation of the audit trail.

## Evidence Types

| Type | Description | Stage |
|------|-------------|-------|
| `test_output` | Test run results (pass/fail, coverage) | Execution |
| `command_log` | Shell command output | Execution |
| `diff` | File changes produced by work | Execution |
| `fixtures_validated` | Test fixtures that passed validation | Verification |
| `screenshots` | Visual evidence of UI/system state | Execution |
| `logs` | Runtime logs from execution | Execution |

## Receipt Types

### Checkout Receipt
Created when documents are checked out for editing. Contains SHA-256 hashes for later integrity verification.

### Work Result Intake
Records the worker's submission: changed files, commands run, self-review, evidence artifacts. Marked as **untrusted** until verified.

### Verification Receipt
Produced by the verification engine after running all structural and policy checks. Contains per-check results and an overall finding.

### Owner Decision Receipt
Records the Owner's decision: approve, reject, request revision, or defer. Bound to the verification receipt it responds to.

### Closure Receipt
Seals the Work Order. Can only be created from an approved Owner decision with `application_authorized=true`.

### Dispatch Receipt
Records that an authorized Work Packet was dispatched to a worker lane.

## Verification Flow

```
WorkResult Intake (untrusted)
    │
    ▼
Verification Engine (12 checks)
    │
    ├── Structural checks ──→ schema validity, required fields,
    │                           path boundaries, file existence
    │
    ├── Policy checks ──────→ scope compliance, non-goal compliance,
    │                           drift detection, evidence sufficiency
    │
    └── Security checks ────→ secret scanning, path traversal,
                                authority boundary compliance
    │
    ▼
Verification Receipt (pass / fail / partial)
    │
    ▼
Owner Decision (approve / reject / revise / defer)
```

## Evidence Chain of Custody

Every evidence artifact is linked to:
- The Work Packet that authorized the work
- The session that produced the artifact
- The node/agent that created it
- The verification checks that validated it
- The Owner decision that accepted or rejected it

This creates a complete provenance chain: **Intent → Authorization → Execution → Verification → Decision**.
