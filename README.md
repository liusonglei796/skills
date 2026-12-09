# Agent Skills

Curated AI agent skills for [Antigravity](https://github.com), Claude Code, and other AI coding assistants.

## 📦 Included Skills

### 1. `tdd` (Test-Driven Development)
* **Source**: Adapted from [Matt Pocock](https://github.com/mattpocock/skills) with custom Go testing integrations.
* **Location**: [`skills/tdd`](./skills/tdd)
* **Key Principles**:
  * **Red-Green Loop**: Write exactly one failing test first, then write the minimal implementation to pass it.
  * **Vertical Slices (Tracer Bullets)**: One seam, one test, one minimal implementation per cycle. Avoid bulk tests before code.
  * **Seam-Oriented Testing**: Test through public interfaces / seams rather than internal implementation details.
  * **Go Integration**: Explicitly links with `golang-testing` for table-driven tests, subtests, and concurrency-safe assertions in Go codebases.

### 2. `golang-testing` (Production-Ready Go Testing)
* **Source**: Samber Go engineering best practices.
* **Location**: [`skills/golang-testing`](./skills/golang-testing)
* **Key Principles**:
  * Table-driven tests with named subtests (`t.Run`).
  * Parallel test execution (`t.Parallel()`).
  * `testify/require` and `testify/assert` idioms.
  * Goroutine leak detection with `uber-go/goleak`.
  * Integration tests separated by `//go:build integration`.
  * Mocking interfaces at system boundaries, not concrete structs.

### 3. `golang-lint` (Production-Grade Go Linting & Static Analysis)
* **Source**: Samber Go engineering best practices.
* **Location**: [`skills/golang-lint`](./skills/golang-lint)
* **Key Principles**:
  * Production-ready `.golangci.yml` configuration template with 40+ enabled linters.
  * Catches unclosed resources (`bodyclose`, `sqlclosecheck`), unhandled errors (`errcheck`, `nilerr`), and security flaws (`gosec`).
  * Enforces proper `//nolint:linter // justification` suppression rules (`nolintlint`).
  * Supports automated fixing with `golangci-lint run --fix` and formatting via `gofumpt`/`goimports`.
  * Multi-agent legacy codebase incremental cleanup strategy.

### 4. `golang-benchmark` (Performance Measurement & Statistical Profiling)
* **Source**: Samber Go engineering best practices.
* **Location**: [`skills/golang-benchmark`](./skills/golang-benchmark)
* **Key Principles**:
  * Micro-benchmarking with Go 1.24+ `b.Loop()` and `b.ReportAllocs()`.
  * Statistical rigor using `benchstat` with confidence intervals & p-value testing.
  * Direct profiling integration (`pprof` CPU/memory profiles, execution `trace`).
  * Compiler optimization analysis (escape analysis, inlining decisions).
  * CI regression detection to prevent performance degradation on pull requests.

### 5. `codebase-design` (Deep Module & Seam Architecture)
* **Source**: Adapted from Matt Pocock (Michael Feathers / John Ousterhout principles).
* **Location**: [`skills/codebase-design`](./skills/codebase-design)
* **Key Principles**:
  * Defines the shared vocabulary for deep modules (large capability behind small interface).
  * Seam placement and adapter design.

### 6. `docx` (Word Document Editing & Analysis)
* **Source**: Anthropic Official Agent Skills (`anthropics/skills`) refactored with `writing-for-agents` progressive disclosure and Custom Academic Template Guidelines.
* **Location**: [`skills/docx`](./skills/docx)
* **Key Principles**:
  * **Progressive Disclosure**: Lean top-level `SKILL.md` router for read/edit flows; branch-specific playbooks live in [`references/academic-template.md`](./skills/docx/references/academic-template.md) (Chinese coursework/lab report templates), [`references/terminal-capture.md`](./skills/docx/references/terminal-capture.md) (cross-platform native terminal screenshots), [`references/toc-refresh.md`](./skills/docx/references/toc-refresh.md) (TOC snapshot restoration & Windows PowerShell encoding), and [`references/redlining-and-comments.md`](./skills/docx/references/redlining-and-comments.md) (tracked changes & comments).
  * **Lossless XML Editing & Run Coalescing**: Edits unpacked OOXML parts in-place after `merge_runs.py` to preserve styles, headers/footers, and page layouts.
  * **3-Tier Template Resolution**: Explicit in-doc/comment rules → DOM `<w:pPr>`/`<w:rPr>` style cloning (zero format pollution) → academic defaults.
  * **Schema & Visual Validation**: Automated OOXML XSD validation (`validate.py`) plus PNG rendered page visual verification.

### 7. `writing-for-agents` (Authoring & Auditing Agent Skills & Docs)
* **Source**: [Matt Pocock](https://github.com/mattpocock/skills) (`skills/productivity/writing-for-agents`).
* **Location**: [`skills/writing-for-agents`](./skills/writing-for-agents)
* **Key Principles**:
  * **Context Pointers & Two Loads**: Prunes always-loaded descriptions (context load) while balancing human cognitive load.
  * **Information Hierarchy & Progressive Disclosure**: Keeps universal steps inline and discloses branch-specific reference behind crisp pointers.
  * **Leading Words & Positive Steering**: Replaces negation-heavy prohibitions and verbose restatements with compact, behavior-anchoring terms.
  * **Pruning & Skill Mechanics**: Removes no-ops, duplication, and stale environment caches; includes [`SKILL-MECHANICS.md`](./skills/writing-for-agents/SKILL-MECHANICS.md) for invocation choice and router skills.

---

## 🚀 Installation & Usage

### Global Installation (Antigravity)
Copy the skills to your global Antigravity configuration directory:

```bash
mkdir -p ~/.gemini/config/skills
cp -r skills/* ~/.gemini/config/skills/
```

### Workspace Installation
To enable these skills for a specific repository:

```bash
mkdir -p .agents/skills
cp -r skills/* .agents/skills/
```
