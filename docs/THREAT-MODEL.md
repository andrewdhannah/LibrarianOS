# Threat Model

## Trust Boundaries

LibrarianOS defines the following trust boundaries:

```
[Human Owner] ←→ [LibrarianOS Runtime] ←→ [AI Agent]
     ↑                    ↑                     ↑
  Trusted            Partially trusted       Untrusted
```

- **Human Owner** — fully trusted; the decision authority
- **LibrarianOS Runtime** — partially trusted; must enforce invariants but could have bugs
- **AI Agent** — untrusted; may produce incorrect, malicious, or out-of-scope output

## Threats

### T1: Agent Scope Escalation
An agent attempts to exceed its authorized scope by modifying files outside the Work Packet's write paths.
**Mitigation:** Path boundary enforcement at the dispatch and custody layers. All file operations are validated against the permitted scope.

### T2: Cross-Context Contamination
An agent uses context from one project to influence work in another project.
**Mitigation:** Cross-project access is denied unless explicitly authorized. Custody events are validated against project boundaries.

### T3: Verification Evasion
An agent submits a WorkResult that appears valid but circumvents verification checks.
**Mitigation:** 12 structural/policy checks run against every intake. Receipts are durable and independently verifiable.

### T4: Receipt Tampering
An attacker modifies a verification or decision receipt after it has been recorded.
**Mitigation:** Receipts are sealed with SHA-256 hashes. Custody mode prevents modification of canonical records.

### T5: Self-Promotion by Agent
An agent attempts to change its own authority level or scope.
**Mitigation:** Authority envelopes are issued by the Owner. Self-promotion is detected and refused by the authority enforcement system.

### T6: Replay Attack
An attacker replays an old receipt to authorize a new action.
**Mitigation:** Receipts are time-bound and linked to specific session and work packet IDs. Stale receipts are refused.

### T7: Unauthorized Closure
An agent attempts to close a Work Order without Owner approval.
**Mitigation:** Closure requires an approved Owner decision with `application_authorized=true`. Agents cannot self-verify.

## Security Model

See [SECURITY-MODEL.md](SECURITY-MODEL.md) for the complete security architecture, including node identity, authority enforcement, and egress controls.
