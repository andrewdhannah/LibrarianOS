# For Builders

## Building on LibrarianOS

LibrarianOS is designed as a **platform** — the governance layer that other tools, agents, and workflows can build on top of.

## What You Can Build

### Custom Dashboards
The evidence and receipt model provides structured data for building monitors, dashboards, and reporting tools. Track:

- Work throughput and cycle time
- Verification pass/fail rates
- Owner decision patterns
- Custody event timelines
- Governance profile effectiveness

### Agent Orchestrators
Build multi-agent systems where LibrarianOS handles:

- Context handoff between agents
- Scope enforcement across agent boundaries
- Consolidated verification across distributed work
- Unified evidence and receipt archives

### Compliance Tooling
For regulated environments, extend LibrarianOS with:

- Custom verification checks for regulatory requirements
- Retention policies for evidence artifacts
- Integration with external audit systems
- Compliance report generation from receipt data

### Integration Adapters

Build adapters to bridge LibrarianOS with:

- **CI/CD pipelines** — trigger verification on PR, gate deployments on receipts
- **Project management tools** — sync Work Orders with issue trackers
- **Communication platforms** — notify teams of verification results and Owner decisions
- **Cloud services** — custody tracking for cloud-based resources

## Extension Points

| Extension Point | Description |
|-----------------|-------------|
| Verification checks | Add custom checks to the verification engine |
| Evidence collectors | Define new evidence types and collection methods |
| Custory event handlers | React to custody events with custom logic |
| Receipt exporters | Export receipts to external systems |
| Governance profiles | Create custom profiles for specific project types |
| Acceptance gates | Define domain-specific gate conditions |

## Getting Started

1. Fork the repository
2. Read the [architecture docs](../architecture/SYSTEM-ARCHITECTURE.md)
3. Define a governance profile for your use case
4. Create your first Work Packet
5. Write a custom verification check
6. Build a dashboard that consumes receipt data
