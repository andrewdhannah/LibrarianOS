# Competitive Landscape

LibrarianOS occupies a **specific niche** — the governance and provenance layer for AI-assisted work. Here's how it relates to existing tools and categories.

## Adjacent Categories

| Category | Examples | How LibrarianOS Differs |
|----------|----------|------------------------|
| Prompt management | LangSmith, PromptLayer | These manage prompts. LibrarianOS manages **intent-to-evidence provenance** — the full workflow, not just the input. |
| Agent frameworks | LangChain, CrewAI, AutoGen | Frameworks for *building* agents. LibrarianOS is a governance protocol for *governing* agents regardless of framework. |
| MCP servers | Filesystem, GitHub, Slack | MCP is the transport. LibrarianOS is the **governance and custody layer** that wraps MCP tool use. |
| CI/CD | GitHub Actions, Jenkins | CI/CD automates build/test/deploy. LibrarianOS automates **verification and evidence collection** for AI work. |
| Knowledge bases | Notion, Confluence | These store content. LibrarianOS stores **decisions, receipts, and provenance chains** — the metadata about how content was produced. |
| Audit tools | Splunk, Datadog | Operational monitoring. LibrarianOS is **governance-native** — audit trails are a first-class output of every work cycle. |

## What Makes LibrarianOS Unique

1. **Context Custody** — provenance tracking that follows artifacts through their entire lifecycle
2. **Work Package protocol** — bounded, verifiable units of work with acceptance gates
3. **Verification-first design** — every output produces a verification receipt before it can advance
4. **Model-agnostic governance** — works with any AI model or agent system
5. **Human-authority model** — agents recommend, humans decide; the protocol enforces this boundary

## Why No Direct Competitors

No existing tool provides **governance-native provenance tracking for AI agent work**. The space is new. Prompt tools focus on input management. Agent frameworks focus on agent construction. MCP tools focus on tool access. LibrarianOS fills the gap between them — the accountability layer that makes AI work auditable and trustworthy.
