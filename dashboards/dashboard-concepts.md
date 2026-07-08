# Dashboard Concepts

LibrarianOS generates structured data at every stage of the work lifecycle. This document describes the key dashboard views that can be built from that data.

## 1. Project Overview

Displays the current state of a governed project:

- **Lifecycle phase** — current phase and available transitions
- **Active Work Orders** — count and status breakdown
- **Recent verification pass rate** — chart of pass/fail over time
- **Pending Owner decisions** — queue of items awaiting review
- **Open custody events** — documents currently under active custody

## 2. Work Item Detail

Deep view into a single Work Packet or Work Order:

- **Scope and gates** — what was requested and how success is measured
- **Authority envelope** — what the agent was permitted to do
- **Execution timeline** — session start, activity, completion
- **Evidence artifacts** — linked files, test output, screenshots
- **Verification results** — per-check pass/fail breakdown
- **Decision history** — Owner decisions with rationales

## 3. Evidence Ledger

Searchable, filterable view of all evidence artifacts:

- **By type** — test_output, command_log, diff, screenshots, fixtures_validated
- **By Work Order** — grouped by originating work
- **By date** — timeline view of evidence production
- **Verification status** — verified, pending, failed

## 4. Agent Activity Timeline

Session-level view of agent actions:

- **Tool calls** — what tools were invoked and when
- **Files accessed** — reads and writes with custody event markers
- **Decision points** — where the agent requested Owner input
- **Duration** — per-action and total session time

## 5. Decision Approval Screen

Review queue for pending Owner decisions:

- **Work result summary** — what the agent produced
- **Verification receipt** — pass/fail with per-check details
- **Evidence attachments** — linked artifacts for review
- **Decision options** — approve, reject, request revision, defer
- **Rationale** — free-text field for the Owner's reasoning

## 6. System Health Dashboard

Operational view of the LibrarianOS runtime:

- **MCP bridge status** — connected, degraded, offline
- **Node registry health** — registered nodes and their status
- **Recent errors** — failed verifications, custody conflicts
- **Storage utilization** — receipt and evidence archive size
- **Verification queue depth** — pending verification requests

## Implementation Note

These dashboards consume data from LibrarianOS receipts and custody events. Each concept can be implemented as a web UI, CLI tool, or embedded panel depending on the deployment context.
