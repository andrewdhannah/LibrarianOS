# Glossary

| Term | Definition |
|------|------------|
| **Acceptance Gate** | A condition that must be met before a Work Packet advances to the next stage |
| **Authority Envelope** | The set of permissions, allowed actions, and scope boundaries granted to an agent for a specific Work Packet |
| **Canonical Document** | A source-of-truth document that requires checkout before editing |
| **Context Custody** | The provenance tracking system for document references and tool calls |
| **Custody Event** | A recorded action (read, claim, transfer, release, validate, refuse) against a document |
| **Dispatch** | The act of sending an authorized Work Packet to a worker for execution |
| **Evidence Artifact** | A file or record produced during execution that supports a work result |
| **Governance Profile** | A reusable configuration declaring which modules are required, enabled, optional, or disabled |
| **Intake** | The submission of a WorkResult by a worker; marked untrusted until verified |
| **Lifecycle Cursor** | Tracks which phase (1–12) a project is in and what transitions are allowed |
| **MCP** | Model Context Protocol — the transport layer for tool access |
| **Owner** | The human authority who makes decisions; may not be automated |
| **Receipt** | A durable, timestamped, verifiable record of a lifecycle event |
| **Verification Receipt** | Output of the verification engine; contains per-check results |
| **Work Order** | A tracked unit of governed work within a project |
| **Work Packet** | A bounded work unit containing scope, authority envelope, gates, and evidence requirements |
| **Work Session** | An active execution session backed by a governed session record |
