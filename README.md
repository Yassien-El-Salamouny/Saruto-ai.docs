# Saruto AI Workspace — Documentation

Public documentation for **Saruto AI Workspace**, a private, family-oriented AI workspace project.

- **Current documentation:** Version 2.0.0
- **Main portal:** https://saruto-ai.opik.net/
- **Documentation homepage:** `index.html`
- **Editable source:** `Saruto-AI-Workspace-Manual-v2.0.md`

## What this repository contains

This repository contains the public-facing documentation site and its Markdown source. The interactive HTML includes a searchable, collapsible table of contents, active-section tracking, light/dark themes, wrapped code blocks, and copy buttons.

The private deployment repository, real environment files, API credentials, OCI configuration, and service data are **not** included. Deployment steps in the manual describe the maintainer's architecture and workflow; this repository is not a turnkey installer or a distribution of the private infrastructure source.


## Publication and security notes

This is a public repository. Never commit `.env` files, provider keys, gateway tokens, private SSH keys, OCI credentials, unredacted logs, personal data, or private server identifiers. The manual intentionally describes the deployment source at a high level without publishing its private repository contents.

Version 2.0.0 documents the state recorded on 2026-12-07. It explicitly distinguishes static validation from runtime verification; Oracle deployment and end-to-end service tests remain pending.
