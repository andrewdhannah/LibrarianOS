# Agent Lifecycle

## Work Session Lifecycle

Every agent work session in LibrarianOS follows a structured lifecycle from start to closure.

```
┌──────────────────────────────────────────────────┐
│                 1. STARTUP                        │
│   Verify workspace, select project, load          │
│   governance context, run health checks           │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 2. AUTHORIZATION                   │
│   Draft Work Packet → Owner authorizes             │
│   Authority envelope established                   │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 3. DISPATCH                        │
│   Packet dispatched to worker (model/agent)        │
│   Scope, boundaries, gates communicated            │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 4. EXECUTION                       │
│   Agent works within bounded scope                 │
│   Produces WorkResult with evidence                │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 5. VERIFICATION                    │
│   12 structural/policy checks                     │
│   Produces verification receipt                    │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 6. DECISION                        │
│   Owner reviews receipt → approve / reject /       │
│   request revision / defer                         │
└─────────────────────┬────────────────────────────┘
                      │
┌─────────────────────▼────────────────────────────┐
│                 7. CLOSURE                         │
│   Work Order sealed or returned for revision       │
│   Receipts archived for audit                      │
└──────────────────────────────────────────────────┘
```

## Session States

| State | Description |
|-------|-------------|
| `pending` | Work Order created but not started |
| `active` | Agent session in progress |
| `blocked` | Waiting on Owner action or external dependency |
| `validation_failed` | Verification checks rejected the output |
| `pending_owner_review` | Waiting for Owner decision on verification receipt |
| `completed` | Owner approved, Work Order sealed |
| `abandoned` | Session terminated without completion |

## Key Principles

- **Bounded scope:** Agents never expand scope without explicit re-authorization
- **Gated progression:** Each step requires the previous step's receipt to proceed
- **Human authority:** Only the Owner can make decisions; agents recommend
- **Evidence first:** No work is accepted without supporting evidence artifacts
