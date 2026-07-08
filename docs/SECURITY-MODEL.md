# Security Model

## Principles

1. **Least privilege** — agents receive only the permissions required for their Work Packet
2. **Explicit authorization** — every action requires an authority check
3. **Separation of duties** — the verifier is different from the executor
4. **No self-promotion** — agents cannot modify their own authority
5. **Audit by design** — all security-relevant events produce receipts

## Node Identity

Every node (agent, runtime, verifier) has a registered identity in the node registry:

- `node_id` — unique identifier
- `node_role` — worker, verifier, runtime, librarian_authority, etc.
- `trust_posture` — the node's trust classification
- `allowed_operations` — what the node is permitted to do

## Authority Enforcement

Operations are checked against:

1. **Node identity** — is the node registered and valid?
2. **Node role** — does the role permit this operation?
3. **Authority envelope** — is the operation within the granted envelope?
4. **Custody mode** — does the document's custody mode allow this operation?
5. **Governance mode** — does the project's governance profile allow this?

### Governance Modes

| Mode | Description |
|------|-------------|
| `OWNER_SUPERVISED` | Every action requires Owner oversight |
| `DELEGATED_DISPATCH` | Authorized packets may be dispatched without per-action Owner approval |
| `DELEGATED_SEAL_WITH_ESCALATION` | Most actions delegated; controversial actions escalate |
| `ADVISORY_ONLY` | Agent may only advise; all mutations require Owner |

## Egress Controls

Data leaving the governed context is subject to egress policy checks:

- **Network requests** — allowed destinations only; classified content requires higher authority
- **Local filesystem writes** — limited to authorized write paths
- **External tool calls** — must be within the authority envelope

## Secret Scanning

All text passing through the verification layer is scanned for:

- API keys and tokens
- Private keys and certificates
- Credentials and passwords
- Other sensitive patterns (PII, financial data)

RED-tier secrets are blocked from transmission. YELLOW-tier secrets are flagged for Owner review.
