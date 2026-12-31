---
type: Policy
id: https://w3id.org/lmodel/d3fend/knowledge/policies/security-policy
genre: reference
title: Security policy
description: How to report a vulnerability in this repository, by GitHub's private reporting, what executes here and what holds each surface. A problem in D3FEND itself belongs with the D3FEND project.
resource: SECURITY.md
references:
  - https://w3id.org/lmodel/d3fend/knowledge/workflows/upstream-watch
sources:
  - id: security.md
    resource: SECURITY.md
  - id: security-md-release-assets
    resource: SECURITY.md
    title: What this repository releases
    excerpt: "`knowledge-release.yaml` attaches two assets to the release, each with its `.sha256` and a build-provenance attestation: the schema's `lokf adapt` copy and the knowledge bundle as a zip."
  - id: security-md-watch
    resource: SECURITY.md
    title: What this repository releases
    excerpt: It reads MITRE's public files on `d3fend.mitre.org` and one licence file on `raw.githubusercontent.com`, follows a redirect only over https to those hosts, sends no token
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:44:12Z"
status: draft
---

# Security policy

Report a vulnerability through GitHub's private vulnerability reporting. Only the latest release receives fixes.[^security.md]

The release carries the schema's `lokf adapt` copy and the knowledge bundle as a zip, each with a checksum and a build-provenance attestation.[^security-md-release-assets]

A catalogue entry holds Markdown, command lines and attack descriptions as text, and this repository treats it all as data. Tests validate entries, and nothing executes or renders them.[^security.md]

The watch reads MITRE's public files on `d3fend.mitre.org` and one licence file on `raw.githubusercontent.com`, and sends no token.[^security-md-watch]

[^security.md]: SECURITY.md

[^security-md-release-assets]: SECURITY.md, What this repository releases

[^security-md-watch]: SECURITY.md, What this repository releases

## Open questions

- 2026-12-29, process:ktl-librarian: SECURITY.md's "What this repository releases" section names two release assets (the schema's adapt copy and the bundle zip), but `knowledge-release.yaml`'s own header comment says it also packs an evidence table on every run, and a Copilot skill zip when KNOWLEDGE_M365_ENABLED is true. SECURITY.md may need updating to name all of them.
