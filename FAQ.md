# Frequently Asked Questions

## What is LibrarianOS?

LibrarianOS is a governance runtime for AI-assisted work. It tracks the provenance of every artifact from intent through execution to evidence, ensuring that AI-generated outputs are verifiable, auditable, and accountable.

## Is LibrarianOS an AI model?

No. LibrarianOS does not generate content, run inference, or replace AI models. It is a **control layer** that orchestrates and verifies work done by AI agents.

## Do I need to install anything?

LibrarianOS is a protocol and document specification. The reference implementation uses MCP (Model Context Protocol) tools and shell scripts. See the [architecture docs](architecture/SYSTEM-ARCHITECTURE.md) for details.

## What problem does it solve?

The lack of provenance in AI-assisted work. Without LibrarianOS, there is no durable record of what was asked, what context was provided, what the agent produced, or how it was verified.

## Can I use LibrarianOS with any AI model?

Yes. The governance protocol is model-agnostic. It works with Claude, GPT, Gemini, open-source models, or any system that can produce and consume structured work packets.

## Is LibrarianOS open source?

Yes. Licensed under Apache 2.0.

## What's a "Work Packet"?

A Work Packet is a bounded, verifiable unit of agent work. It contains scope, authority envelope, verification plan, acceptance gates, and space for evidence artifacts. See [EVIDENCE-MODEL.md](architecture/EVIDENCE-MODEL.md).

## Does LibrarianOS replace version control?

No. LibrarianOS works alongside Git. Git tracks file history; LibrarianOS tracks **intent and decision history** — the *why* behind the changes.

## How does verification work?

Every agent output is checked against acceptance gates defined in the Work Packet. Verification produces a durable receipt. Only verified outputs advance to the next stage. See [the evidence model](architecture/EVIDENCE-MODEL.md).
