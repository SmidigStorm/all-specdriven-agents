# CLAUDE.md

## What this repo is

A research collection of spec-driven development (SDD) kits, gathered for **comparison against the user's own spec-driven kit** (the Skald workflow — see baselines below). This is not a software project: there is nothing to build, install, or run here.

## The kits (git submodules at repo root)

| Kit | Path | Upstream | What it is |
|---|---|---|---|
| GitHub Spec Kit | `spec-kit/` | `github/spec-kit` | Upstream of Skald's own workflow (Python) |
| BMAD-METHOD | `BMAD-METHOD/` | `bmad-code-org/BMAD-METHOD` | Persona agents: PM, architect, dev, QA (Node) |
| OpenSpec | `OpenSpec/` | `Fission-AI/OpenSpec` | Lightweight spec-driven change proposals (TypeScript) |
| Agent OS | `agent-os/` | `buildermethods/agent-os` | Standards + product docs + spec workflow |
| nWave | `nWave/` | `nWave-ai/nWave` | TDD-enforcing delivery execution (Python) |

They are **submodules**, not vendored copies — after a fresh clone run `git submodule update --init`.

Note: the spec (`specs/001-sdd-kit-comparison/spec.md`) says kits live under `kits/<kit>/`; in practice they were cloned at the repo root. The root layout is canonical.

## Rules for working with the kits

- **Static analysis only.** Read the kit files as-is. Do not install kits, run their CLIs, or execute their scripts.
- **Never modify kit submodules.** All writing happens in this repo's own files (`specs/`, comparison docs).
- When citing kit behavior, cite file paths into the kit (e.g. `BMAD-METHOD/src/...`) so claims are checkable.

## The research task

Defined in `specs/001-sdd-kit-comparison/spec.md`. Two comparison baselines, both from the Skald repo at `~/repositories/skald` (read-only):

- **Baseline A — Skald dev workflow**: how Skald is built — its Spec Kit fork in `.specify/`, `speckit-*` and `skald-*` skills, constitution, sub-agents.
- **Baseline B — Skald the product**: what Skald is — an AI-native PM app (requirements, backlog, goals, domains) plus its agent surfaces (Mastra `skaldAgent`, MCP tool catalogue).

Deliverables (per spec): per-kit inventories of workflow phases, artifacts, command/skill surfaces, and agent prompts (location, count, persona vs procedural style, guardrails, templating) — with file-path citations — then a comparison against both baselines.
