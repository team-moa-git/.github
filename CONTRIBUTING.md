# Contributing to MOA

MOA is an independent product development team. The active application repositories are private and accessible to authorized collaborators.

## Where work belongs

- **moa-ios** — iOS application, native capture, app-side persistence, and client tests.
- **moa-backend** — API, authentication, database, integrations, deployment, and backend tests.
- **moa-macos** — planned macOS client and desktop workflow exploration.
- **moa-vision** — planned visual/multimodal AI research and evaluation.

The iOS MVP2 Product Contract and the backend OpenAPI specification remain authoritative for their respective domains. This guide does **not** override product contracts, existing ADRs, release gates, or repository-specific instructions.

## Before opening a pull request

1. Link a relevant Issue or describe the scope and motivation.
2. Keep changes focused; explain behavior changes and tradeoffs.
3. Run the repository's documented tests and checks, or state clearly what was not run and why.
4. For cross-repository API changes, update the authoritative backend OpenAPI contract, tests, changelog, and coordinated client integration.
5. For changes that conflict with a locked product contract, propose an ADR and obtain a decision **before** implementation.
6. Do not include secrets, production user data, private capture content, or credentials in code, Issues, or logs.
7. Document migration, rollback, and operational effects when relevant.

## Review expectations

- Prefer a reviewed PR over direct changes to the default branch for product code.
- Describe verification evidence and any remaining risks.
- Request review from the affected component owners; do not assume a change is approved merely because CI passes.
- Treat public-release, branding, privacy, and deployment decisions as separate approval gates.

## Issue guidelines

A useful Issue states the **problem**, **expected outcome**, **scope/non-goals**, **acceptance criteria**, **dependencies**, and **verification approach**. Research Issues should distinguish hypotheses from validated findings.

## Project principles

**Capture first, organize later.** AI or metadata processing must never block durable capture. Preserve user-authored content, source provenance, and recoverability. Keep experimental AI separate from production guarantees.

## Naming and organization

MOA is a **working product name** and has not passed its wordmark clearance gate. This GitHub organization represents a development team, not an incorporated company. The existing engineering name *Idea Capture* may remain in source code and historical documentation until a separately approved rename.
