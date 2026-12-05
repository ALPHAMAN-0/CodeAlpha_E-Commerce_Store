# CodeAlpha E-Commerce Store: documentation index

This folder holds the project documentation. It is written from the code as it stood on 2026-12-05.

## What is here

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/README.md](architecture/README.md) | arc42 architecture documentation, in 12 numbered sections |
| [adr/README.md](adr/README.md) | Architecture Decision Records (ADRs), with an index table and a blank template |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): each requirement linked to its design, code and tests |

Existing project notes at the repository root are kept as they are:

- [../README.md](../README.md): project overview and local setup
- [../DEPLOY.md](../DEPLOY.md): step-by-step hosting guide (MongoDB Atlas, Render, Vercel)
- [../ARCHITECTURE.md](../ARCHITECTURE.md): short architecture note
- [../CLAUDE.md](../CLAUDE.md): short command and rule notes

## Docs as code

These rules apply to this folder:

1. Docs live in the repository next to the code.
2. Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
3. A change to the code that changes its design is made in the same pull request as the docs that describe it.
4. A new architectural decision gets a new ADR. An accepted ADR is never rewritten. To change a decision, write a new ADR that supersedes the old one.
5. Every new requirement gets a row in the RTM, with an ID in the form FR-nn (functional) or NFR-nn (non-functional).
6. Dates in ADRs are `unknown` unless a repository file shows the date.
