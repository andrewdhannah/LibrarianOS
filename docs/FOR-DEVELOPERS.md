# For Developers

## Integrating with LibrarianOS

LibrarianOS provides several integration points for developers:

### MCP Tools

If you're building an MCP-compatible agent or tool:

```
project_get_profile          → Load governance profile
project_get_cursor           → Check lifecycle phase
project_work_packet_draft    → Create a Work Packet
project_work_result_intake   → Submit work results
project_work_result_verify   → Run verification checks
```

### Custody Events

Track document provenance with custody events:

```json
{
  "mcp_session_id": "session-001",
  "node_id": "my-agent",
  "tool_name": "filesystem_read",
  "authority_role": "worker",
  "document_reference": "docs/design.md",
  "custody_action": "read"
}
```

### Verification Integration

When submitting work results, include:

1. Changed files with diff summaries
2. Commands run with exit codes and output
3. Self-review: scope compliance, non-goal compliance, drift detection
4. Evidence artifacts (test output, screenshots, logs)

## Building with LibrarianOS

The recommended approach:

1. **Start with the startup protocol** — use `startup-contract.json` to define your project
2. **Define governance profile** — choose `full`, `lightweight`, or `audit`
3. **Draft Work Packets** — bounded, verifiable units of work
4. **Implement verification** — acceptance gates and evidence collection
5. **Track custody** — record every document access

## Example: Minimal Work Packet

```json
{
  "work_id": "WP-001",
  "work_type": "implementation",
  "agent_role": "patch_worker",
  "scope": ["Fix login bug in auth module"],
  "read_paths": ["Sources/Auth/"],
  "write_paths": ["Sources/Auth/"],
  "acceptance_gates": [
    {"id": "gate-1", "description": "Tests pass", "pass_criteria": "all tests green"}
  ]
}
```
