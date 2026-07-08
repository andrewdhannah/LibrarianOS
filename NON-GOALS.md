# Non-Goals

LibrarianOS is explicitly **not** designed to do the following:

## What LibrarianOS Is Not

- **Not an AI model** — no inference, no generation, no model training
- **Not a prompt library** — no curated prompt collections or prompt engineering tools
- **Not a chat interface** — no end-user chat UI for AI interaction
- **Not a vector database** — no embedding storage, no similarity search
- **Not a CI/CD system** — no build pipelines, no deployment orchestration
- **Not an MCP server registry** — though it uses MCP for tool surfaces
- **Not a project management tool** — no sprint boards, no issue tracking
- **Not a replacement for Git** — file versioning is Git's job; intent provenance is LibrarianOS's

## Out of Scope

- Automatic code generation or code review
- Model fine-tuning or prompt optimization
- User authentication and access control (delegated to the host environment)
- Real-time collaboration features
- Multi-tenant SaaS hosting
- Natural language understanding of arbitrary input
- Replacement of human judgment in verification decisions

## Design Boundaries

LibrarianOS stops at the governance boundary. It defines:

- **What** constitutes valid provenance
- **How** work packets are structured and verified
- **When** gates are satisfied

It does **not** define:

- What AI model to use
- What code style to enforce
- What project methodology to follow
- What review process to implement (only that one exists)
