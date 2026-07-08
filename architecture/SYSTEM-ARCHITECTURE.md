# System Architecture

## Overview

LibrarianOS is a layered governance runtime. Each layer has a distinct responsibility, and data flows through them in a controlled sequence.

```
┌─────────────────────────────────────────────────────────┐
│                   DECISION LAYER                         │
│              (Human Authority / Owner)                    │
│  Approves, rejects, requests revision, defers            │
├─────────────────────────────────────────────────────────┤
│                   VERIFICATION LAYER                      │
│    12 structural/policy checks on work results            │
│    Produces verification receipts                         │
├─────────────────────────────────────────────────────────┤
│                   EXECUTION LAYER                          │
│    Agent runs work within bounded Work Packet scope        │
│    Produces WorkResult intake                             │
├─────────────────────────────────────────────────────────┤
│                   DISPATCH LAYER                           │
│    Authorized packets dispatched to workers                │
│    Creates dispatch receipts                               │
├─────────────────────────────────────────────────────────┤
│                   AUTHORIZATION LAYER                      │
│    Work Packets drafted and authorized by Owner            │
│    Authority envelopes define agent permissions            │
├─────────────────────────────────────────────────────────┤
│                   CONTEXT CUSTODY LAYER                    │
│    Provenance tracking for every document reference        │
│    MCP custody events recorded and verified                │
├─────────────────────────────────────────────────────────┤
│                   PROTOCOL LAYER                           │
│    Startup protocol, project selection,                   │
│    governance profiles, lifecycle cursor                   │
└─────────────────────────────────────────────────────────┘
```

## Key Components

### Project Registry
Canonical workspace-level registry of all governed projects. Each project has an identity, governance profile, lifecycle cursor, and startup contract.

### Governance Profiles
Reusable configuration bundles that declare which modules are required, enabled, optional, or disabled for a project. Standard profiles: `full`, `lightweight`, `audit`.

### Lifecycle Cursor
Tracks where a project is in its lifecycle (Phase 1–12, optional branch letters). Controls what transitions are allowed and enforces phase gating.

### Work Packet System
The core work unit: scope, authority envelope, acceptance gates, verification plan, and evidence requirements.

### Verification Engine
12 structural/policy checks against work results. Produces durable verification receipts that feed into the decision layer.

## Data Flow

```
Intent → [Context Custody] → Work Packet → [Authorization] → 
Dispatch → [Execution] → WorkResult → [Verification] → 
Receipt → [Owner Decision] → Closure / Revision
```

Every arrow produces a **receipt** — a durable, timestamped record that can be independently verified.
