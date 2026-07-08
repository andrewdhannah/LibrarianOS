# Context Custody Model

## What Is Context Custody?

Context Custody is the provenance tracking system that records **who touched what, when, and under what authority**. Every document reference, tool call, and data access generates a custody event.

## Why Custody Matters

Without custody tracking, multi-agent workflows lose context at every handoff. Custody ensures:

- **Traceability:** Every artifact has a known origin and modification history
- **Accountability:** Every access is attributed to a specific node and authority role
- **Auditability:** Full provenance chain can be reconstructed from custody records
- **Conflict prevention:** Cross-session and cross-project access is detected and refused

## Custody Events

| Event | Description |
|-------|-------------|
| `read` | Document was read by a node |
| `claim` | Node took custody of a document for modification |
| `transfer` | Custody transferred from one node to another |
| `release` | Custody released without modification |
| `validate` | Document was validated/verified |
| `refuse` | Custody request was denied (cross-project, expired, etc.) |

## Custody Modes

| Mode | Description |
|------|-------------|
| `OWNER_HELD` | Only the project Owner may modify |
| `LOCAL_CANONICAL` | Document is canonical source of truth |
| `LOCAL_WORKING_COPY` | Working copy under active modification |
| `DELEGATED_WORKER` | Custody delegated to a specific worker node |
| `DELEGATED_READ_ONLY` | Read-only access delegated |
| `ADVISORY_CONTEXT_ONLY` | Context provided for advisory purposes only |

## Cross-Context Rules

Custody events are validated against cross-context rules:

1. **Missing session provenance** — events must reference an active MCP session
2. **Cross-project access** — denied unless explicitly authorized
3. **Cross-session mutation** — denied; custody must be transferred
4. **Advisory-only mutation** — refused; advisory nodes cannot modify
5. **Stale claims** — expired custody claims are refused
6. **Unapproved transfers** — transfers require explicit Owner authorization
