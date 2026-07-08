# LibrarianOS

**The operating layer for trustworthy AI-assisted work.**

LibrarianOS is not a prompt collection, skill bundle, or MCP wrapper. It is a **control layer** for AI-augmented work — a governance runtime that ensures every model-generated artifact has verifiable provenance, every decision is recorded, and every output can be traced back to intent.

```
Intent → Context Custody → Work Package → Execution → Validation → Evidence → Decision → Durable State
```

Models generate. Agents execute. **LibrarianOS preserves and verifies.**

---

## Why LibrarianOS

Current AI-assisted workflows share a critical gap: **no trustworthy record of what happened.** Prompts are ephemeral, agent sessions are stateless, and decisions vanish when the chat closes. LibrarianOS fixes this by introducing:

- **Context Custody** — provenance tracking from intent to evidence
- **Work Packages** — bounded, verifiable units of agent work
- **Verification receipts** — cryptographic-grade audit trails
- **Governance profiles** — per-project rulesets for safety and compliance

## Quick Start

```bash
# Install the Librarian bootstrap
git clone https://github.com/andrewdhannah/LibrarianOS.git
cd LibrarianOS

# See architecture overview
open architecture/SYSTEM-ARCHITECTURE.md

# Explore agent lifecycle
open architecture/AGENT-LIFECYCLE.md
```

## Repository Structure

```
LibrarianOS/
├── README.md               ← You are here
├── LICENSE                 ← Apache 2.0
├── VISION.md               ← Long-term vision
├── WHY.md                  ← Problem statement
├── FAQ.md                  ← Frequently asked questions
├── NON-GOALS.md            ← What LibrarianOS explicitly does not do
├── COMPETITIVE-LANDSCAPE.md ← How we compare
├── architecture/           ← System design documents
├── branding/               ← Logo, palette, brand guidelines
├── diagrams/               ← Mermaid workflow / architecture diagrams
├── dashboards/             ← Dashboard concept docs
├── community/              ← Social posts, contribution guide
├── prompts/                ← Agent setup / reviewer prompts
└── docs/                   ← Supplementary reference docs
```

## License

Apache 2.0 — see [LICENSE](LICENSE).
