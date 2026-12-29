---
type: Service
id: https://w3id.org/lmodel/d3fend/knowledge/workflows/main
genre: reference
title: Build and test (main.yaml)
description: "The Build and test workflow: on every pull request and push to `main`, it runs `just test` on Python 3.11 to 3.14, and lints the schema and checks the adapt copy on 3.13."
resource: .github/workflows/main.yaml
references:
  - https://w3id.org/lmodel/d3fend/knowledge/playbooks/regenerate-and-test
sources:
  - id: main.yaml
    resource: .github/workflows/main.yaml
  - id: main.yaml-install
    resource: .github/workflows/main.yaml
    title: the "Install project" step
    excerpt: uv sync --locked --group dev
generated:
  by: process:ktl-librarian
  at: "2026-12-29T13:44:12Z"
status: draft
---

# Build and test (main.yaml)

The `test` job runs on Python 3.11 to 3.14. It installs with `uv sync --locked --group dev`, and runs `just test`.[^main.yaml-install] On Python 3.13 it also runs `just lint` and `just lokf-adapt-check`.[^main.yaml]

[^main.yaml]: .github/workflows/main.yaml

[^main.yaml-install]: .github/workflows/main.yaml, the "Install project" step
