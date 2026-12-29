---
type: Service
id: https://w3id.org/lmodel/d3fend/knowledge/workflows/knowledge-librarian
genre: reference
title: Knowledge librarian (knowledge-librarian.yaml)
description: The sidecar's scheduled agent run that keeps the bundle in step with the repository and opens a pull request for a person to review. It is inert until `KNOWLEDGE_LIBRARIAN_ENABLED` is `true`.
resource: .github/workflows/knowledge-librarian.yaml
references:
  - https://w3id.org/lmodel/d3fend/knowledge/playbooks/knowledge-sources
sources:
  - id: knowledge-librarian.yaml
    resource: .github/workflows/knowledge-librarian.yaml
    title: the header comment and the "Install the pinned ktl-librarian skill" step
    excerpt: Install ktl-librarian fresh on every run, from the ktl package that
  - id: lokf-pyproject.toml
    resource: .lokf/pyproject.toml
    title: the ktl dependency pin
    excerpt: '"ktl==0.80.0",'
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:44:12Z"
status: draft
---

# Knowledge librarian (knowledge-librarian.yaml)

The agent's job holds no write token. A separate `publish` job confines the patch to the bundle and opens the pull request. The workflow installs `ktl-librarian` fresh on every run, from the `ktl` package `.lokf/pyproject.toml` pins and `.lokf/uv.lock` holds by hash, currently `ktl==0.80.0`; the weekly sync moves the pin.[^knowledge-librarian.yaml][^lokf-pyproject.toml]

[^knowledge-librarian.yaml]: .github/workflows/knowledge-librarian.yaml, the header comment and the "Install the pinned ktl-librarian skill" step

[^lokf-pyproject.toml]: .lokf/pyproject.toml, the ktl dependency pin
