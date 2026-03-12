# 001 — Use Raw Anthropic SDK Instead of an Agent Framework

**Date:** 2026-03-12
**Status:** Accepted
**Slice:** 1

## Context

CrateDigger needs an agent loop that calls tools, processes results, and iterates until it has a final answer. Several frameworks (LangChain, LangGraph, CrewAI) exist specifically to handle this pattern. However, the primary goal of this project is to deeply understand how agentic tool use works at the protocol level — not to ship a product as fast as possible.

## Options considered

**Option A — Raw Anthropic Python SDK**
Implement the tool-use loop manually: send messages, inspect `stop_reason`, dispatch tool calls, append results, loop. More code to write, but every behavior is explicit and visible.

**Option B — LangChain / LangGraph**
Use an abstraction layer that handles the loop, tool dispatch, and message management. Faster to scaffold, but the important mechanics are hidden behind framework conventions, defeating the learning goal.

## Decision

We chose **Option A** because the explicit goal of this project is to learn the raw Anthropic tool-use primitives. Reaching for a framework before understanding what it abstracts would undermine that goal. Once the mental model is solid, adopting a framework is a trivial decision; the reverse is not true.

## Consequences

- The tool loop, message formatting, and stop-reason handling are all visible and must be written by hand — good for learning, slightly more code
- No framework-imposed patterns or conventions to work around
- Future slices may encounter complexity (parallel tool calls, error recovery) that frameworks handle for free — we'll solve those explicitly
- If this project ever grows into a team codebase, adopting a framework later is straightforward

## Revisit if...

The agent loop complexity grows to the point where managing it manually creates more bugs than insight. Specifically: if we find ourselves reimplementing non-trivial framework features (retry logic, complex tool routing, state management across sessions) and it's slowing down feature work rather than teaching anything new.
