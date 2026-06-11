# Feature Specification: SDD Kit Comparison Research

**Feature Branch**: `001-sdd-kit-comparison` (research repo: `all-specdriven-agents`)
**Created**: 2026-06-11
**Status**: Draft
**Input**: User description: "Download 3-5 spec driven development kits into one folder (outside the Skald repo) and compare their features and agent prompts with the features and agent prompts of Skald, the app we are in."

## Context

Research task, not a Skald product feature. Lives in `~/repositories/all-specdriven-agents` (SmidigStorm/all-specdriven-agents). The Skald repo at `~/repositories/skald` (worktree `032-resizable-table-columns`) is the read-only comparison baseline.

**Two comparison baselines** (user chose "Both"):

- **Baseline A — Skald dev workflow**: how Skald is *built*. The Spec Kit fork in `.specify/` (templates, extensions), the `speckit-*` skills in `.claude/skills/`, the `skald-*` delivery/coaching skills, the constitution, and the sub-agents (`speckit-phase-executor`, reviewers).
- **Baseline B — Skald the product**: what Skald *is*. An AI-native PM app: requirements (rules/examples/open questions), backlog items, goals/OKRs, domains/glossary, vision/users — plus its agent surfaces: the Mastra `skaldAgent` instructions/tools and the MCP server tool catalogue with its workflow discipline (read-before-write, confirm-before-write, no deletes).

**Kits under study** (5, user-selected):

1. **GitHub Spec Kit** — `github/spec-kit` (upstream of Skald's own workflow)
2. **BMAD-METHOD** — `bmad-code-org/BMAD-METHOD` (persona agents: PM, architect, dev, QA)
3. **OpenSpec** — `Fission-AI/OpenSpec` (lightweight spec-driven change proposals)
4. **Agent OS** — `buildermethods/agent-os` (standards + product docs + spec workflow)
5. **nWave** — the `nwave-ai` DES tooling (TDD-enforcing delivery execution; user has v2.3.0 via pipx — source = its repo if public, else PyPI sdist or the pipx site-packages copy)

**Sourcing model**: kits are **cloned for static analysis only** — no installs, no running their CLIs. The user clones them into `kits/<kit>/`; analysis reads the files as-is.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Clone all five kits (Priority: P1)

The researcher clones each kit's source into `~/repositories/all-specdriven-agents/kits/<kit>/` so the templates, prompts, and commands are inspectable as plain files. One sourcing note records where each kit came from (URL/version), especially for nWave if no public repo exists.

**Why this priority**: Nothing can be compared until the kit sources exist on disk.

**Independent Test**: After this story alone, all five kits are browsable under `kits/` — valuable even with no comparison written yet.

**Acceptance Scenarios**:

1. **Given** an empty `kits/` folder, **When** cloning is done, **Then** each kit's files (templates, prompts, commands) are present under `kits/<kit>/`.
2. **Given** the sourcing note, **When** read later, **Then** the origin (URL + commit/version) of every kit is unambiguous.
3. **Given** a kit with no clonable public repo (possibly nWave), **When** that is discovered, **Then** the fallback source (PyPI sdist or local pipx copy) is used and flagged in the sourcing note.

---

### User Story 2 - Per-kit inventory of features and agent prompts (Priority: P2)

For each cloned kit, the researcher gets a structured inventory: workflow phases, artifacts produced, command/skill surface, and — centrally — its **agent prompts** (where they live, how many, persona vs procedural style, guardrails, templating mechanics), with file-path citations into the downloaded kit.

**Why this priority**: The inventory is the raw material for both comparison axes; without it the comparison would be vibes, not evidence.

**Independent Test**: Pick any single kit's inventory document; every claim in it can be verified by opening the cited file in `kits/<kit>/`.

**Acceptance Scenarios**:

1. **Given** a cloned kit, **When** its inventory is written, **Then** it covers: workflow phases, artifact types, prompt/command files (count + locations), prompt style, guardrails/constitution mechanism, extensibility.
2. **Given** any statement about a kit's prompt, **When** challenged, **Then** the inventory cites the exact file path (and the relevant excerpt) inside the downloaded kit.

---

### User Story 3 - Comparison report against both Skald baselines (Priority: P3)

The researcher gets one comparison report with two axes: (A) each kit vs Skald's dev workflow (the Spec Kit fork + skills actually used to build Skald), and (B) each kit vs Skald the product (its PM feature set and its Mastra/MCP agent prompts). The report ends with concrete "worth stealing" recommendations for both baselines.

**Why this priority**: This is the deliverable the research exists for — but it depends entirely on Stories 1–2.

**Independent Test**: A reader who has never opened any of the kits can, from the report alone, explain how each kit differs from Skald's workflow and product, and name the top adoption candidates.

**Acceptance Scenarios**:

1. **Given** the five inventories, **When** the report is written, **Then** it contains a feature matrix (kits × dimensions) for axis A and a separate treatment for axis B, with no unexplained empty cells.
2. **Given** the report's recommendation section, **When** read, **Then** it lists at least 5 concrete, attributable ideas ("kit X does Y; Skald could adopt it in Z") spanning both baselines.
3. **Given** the agent-prompt comparison, **When** Skald's prompts are characterized, **Then** the characterization cites actual files in the Skald repo (skills, `.specify/` templates, Mastra agent instructions, MCP descriptions) the same way kit claims cite kit files.

---

### Edge Cases

- Kit has no discrete "agent prompts" (pure CLI/templates): inventory says so explicitly and describes what fills that role instead.
- Kit generates its prompts at install/init time (templates only materialize on `init`): inventory analyzes the template sources and notes the generation mechanism, without running it.
- Upstream GitHub Spec Kit has drifted from Skald's vendored `.specify/` copy: the report treats "upstream Spec Kit" and "Skald's fork" as distinct columns where they differ.
- nWave distribution may be pipx-only (no public template repo): sourcing path documented; whatever is inspectable (Python module's embedded prompts/templates) is what gets inventoried.
- Two kits use the same name for different concepts ("spec", "story", "constitution"): report includes a terminology mapping table to prevent false equivalences.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: All five kits MUST end up inspectable as source under `~/repositories/all-specdriven-agents/kits/<kit>/`.
- **FR-002**: A sourcing note MUST record each kit's origin (URL, commit/version, fallback path if not clonable). No kit is installed or executed — static analysis only.
- **FR-003**: Each kit MUST get an inventory document covering: workflow phases, artifacts, command/skill surface, agent-prompt locations + style + guardrails, extensibility mechanism.
- **FR-004**: Every claim about a kit's or Skald's prompts MUST cite a concrete file path (kit repo or Skald repo respectively).
- **FR-005**: The comparison report MUST cover axis A (kits vs Skald dev workflow: `.specify/`, `speckit-*` + `skald-*` skills, constitution, sub-agents) and axis B (kits vs Skald product: PM feature set, Mastra agent prompt, MCP tool catalogue + discipline rules).
- **FR-006**: The report MUST include a terminology mapping across kits and Skald.
- **FR-007**: The report MUST close with at least 5 concrete adoption recommendations, each attributed to a specific kit mechanism and targeted at a specific Skald baseline (workflow or product).
- **FR-008**: All research artifacts (spec, install logs, inventories, report) live in the `all-specdriven-agents` repo; the Skald repo is touched read-only.

### Key Entities

- **Kit**: one cloned SDD framework; has a sourcing entry, an inventory, and rows/columns in the comparison.
- **Inventory**: per-kit structured description (features, workflow, prompts, guardrails) with file citations.
- **Baseline**: one of the two Skald reference points (dev workflow / product) each kit is compared against.
- **Comparison report**: the single deliverable synthesizing inventories against both baselines, ending in recommendations.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 5 of 5 kits are on disk and inspectable as source; non-clonable kits have a documented fallback source.
- **SC-002**: Every kit's origin (URL + commit/version) is recorded and unambiguous.
- **SC-003**: 100% of prompt/feature claims in inventories and report carry file-path citations; spot-checking any 5 citations finds the cited content.
- **SC-004**: The comparison matrix has a value (or explicit justified "N/A") for every kit × dimension cell on both axes.
- **SC-005**: The report names ≥5 adoption recommendations, each specific enough to become a backlog item or workflow change without further research.

## Assumptions

- "Nwav" = nWave (`nwave-ai`), the DES tooling the user already knows via pipx; fresh sourcing path to be discovered during Story 1 (pipx download, PyPI sdist, or repo if public).
- The Skald baseline is read from the existing worktree `~/repositories/skald` / `032-resizable-table-columns` as-is; no Skald changes are part of this research.
- Lightweight flow (user's choice): this spec → execute. No plan.md/tasks.md unless the work later proves to need them.
- Latest publicly available version of each kit is the study target; exact versions get pinned in the install logs.
- Report language: English. Single report file (e.g. `comparison.md` at repo root), inventories per kit alongside the kits or under `specs/001-sdd-kit-comparison/`.
- Skald's `.specify/feature.json` is left untouched (still points at feature 032); this research deliberately does not register as a Skald feature.
