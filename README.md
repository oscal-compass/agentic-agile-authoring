# Agentic Agile Authoring

An **ecosystem of portable authoring skills** for OSCAL-based compliance work — from framework
onboarding (compliance PDF → catalog, catalog ↔ catalog mapping) through catalog customization,
component definition, and assessment to POA&M generation — installable into multiple agent
harnesses (**Claude Code**, **OpenCode**, **IBM Bob**, custom harnesses, …).

The OSCAL Compass project is hosted by the [Cloud Native Computing Foundation (CNCF)](https://cncf.io).

## What's here

- **Skills** (`skills/`) — the payload. Each is a portable `SKILL.md` plus an
  [`apm.yml`](docs/design-spec.md#23-mcp-dependency-declaration-dependenciesmcp) package manifest
  and optional `scripts/`/`references/`/`assets/`. A skill that needs an MCP server declares it in
  `apm.yml` (`dependencies.mcp`).
- **Demos** (`demos/`) — end-to-end walkthroughs that exercise N skills, each a single
  `demos/<name>/README.md` (prompts + install/uninstall + a demo video).
- **`tools/`** — `compliance-authoring-skills`, a thin installer CLI. It is a small wrapper over
  [**OpenAPM**](https://github.com/microsoft/apm) (`apm-cli`), which does the heavy lifting:
  copy the skill into each harness's native dir **and** wire its declared MCP servers into that
  harness's native MCP config, with a lockfile and non-destructive uninstall/prune. See
  [tools/README.md](tools/README.md) and [docs/design-spec.md](docs/design-spec.md).

A short walkthrough on YouTube — *OSCAL Compass (CNCF Project) Advances Compliance-as-Code with Agentic Authoring*:

[![OSCAL Compass (CNCF Project) Advances Compliance-as-Code with Agentic Authoring](https://img.youtube.com/vi/9jawO1whtdk/maxresdefault.jpg)](https://youtu.be/9jawO1whtdk)

▶ [Watch on YouTube](https://youtu.be/9jawO1whtdk)

## Skills

Seven portable skills. The **authoring lifecycle** composes left-to-right
(`catalog-authoring → component-definition-authoring → assessments-authoring → poam-authoring`); the
**framework-onboarding** skills sit upstream, turning source documents into the OSCAL Catalogs the
lifecycle consumes. Each is invoked directly by the harness — there is no orchestrator persona; a
demo carries any ordering.

### Authoring lifecycle

| Skill | Description | MCP dep |
|-------|-------------|---------|
| `catalog-authoring` | Import NIST OSCAL assets, edit parameters, generate CSV templates, deploy Markdown catalogs | `trestle` |
| `component-definition-authoring` | Map abstract controls to component-specific rules and validation checks; generate `component-definition.json` | `trestle` |
| `assessments-authoring` | Evaluate control compliance from component definitions and validation scan results | — |
| `poam-authoring` | Author an OSCAL POA&M — reactively from an assessment's failed findings, from a FedRAMP xlsx, pre-defined from a `component-definition` then linked to an assessment, or from a scan tool's remediation export (reference-driven, mapped onto pass-through `risk.remediations[]`); generates `risks[]`, defaults to a standalone file (workspace optional) | — |

### Framework onboarding

| Skill | Description | MCP dep |
|-------|-------------|---------|
| `compliance-catalog` | Convert a compliance-document PDF (law, regulation, standard) into a validated OSCAL Catalog | — |
| `compliance-mapping` | Map controls between two OSCAL Catalogs into an OSCAL Mapping Collection + browsable HTML report | — |

### Cross-cutting

| Skill | Description | MCP dep |
|-------|-------------|---------|
| `git-workflow` | Two-branch Git strategy for change tracking and PR review of compliance documents (opt-in) | — |

`compliance-catalog` / `compliance-mapping` use `trestle` as a local CLI/library for validation
rather than the MCP server, so they wire no MCP dependency. See the [Skills reference](docs/skills.md)
for per-skill detail.

## Install

Prerequisite: **[`uv`](https://docs.astral.sh/uv/)** (provides `uvx`, which also runs `uvx`-based
MCP servers like trestle). That is the only baseline runtime — no Node required.

Not published to a package index yet — install **git-direct** with `uvx --from`. The
`--from` points at the `tools/` subdirectory and tracks **`@main`** (the latest). To pin a specific
release instead, swap `@main` for a tag — see [Pinning a version](#pinning-a-version) below.

```bash
# 1) pick specific skills → install (skill files + MCP wiring, one step)
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --skill catalog-authoring,assessment --target claude

# 2) install ALL skills (omit any selector) — or all-but-some with --exclude
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --target claude
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --exclude git-workflow --target opencode
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --exclude git-workflow --target bob

# 3) install a demo's skill set (the skills its demos/<name>/README.md declares)
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --demo catalog-to-assessment --target opencode
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills install --demo catalog-to-assessment --target bob
```

Each install copies the selected skills into the harness's native skill dir and wires the
`trestle` MCP server — declared by `catalog-authoring` / `component-definition-authoring` — into the
harness's native MCP config (`.mcp.json` for Claude, `opencode.json` for OpenCode, `<project>/.bob/mcp.json` for Bob). User-authored
skills and user-defined MCP servers are never touched.

Uninstall is non-destructive; a shared MCP server is pruned only once no remaining installed
skill needs it:

```bash
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills uninstall --skill assessments-authoring --target claude
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@main#subdirectory=tools" \
  compliance-authoring-skills uninstall --skill assessments-authoring --target bob
```

### Pinning a version

The commands above track `@main`. To install a specific, reproducible release instead, replace
`@main` with a Git tag (or commit SHA) in the `--from` URL — everything else stays the same:

```bash
# a release tag
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@v0.1.0#subdirectory=tools" \
  compliance-authoring-skills install --demo catalog-to-assessment --target claude

# or an exact commit
uvx \
  --from "git+https://github.com/oscal-compass/agentic-agile-authoring.git@<commit-sha>#subdirectory=tools" \
  compliance-authoring-skills install --demo catalog-to-assessment --target claude
```

> **Status:** the `compliance-authoring-skills` wrapper is being built on top of `apm-cli` (see
> [docs/design-spec.md](docs/design-spec.md), §8). The underlying APM flow — skill placement +
> MCP wiring + prune, for Claude Code and OpenCode — is verified working.

## Demos

Each demo is a runnable walkthrough — install steps, the prompts to give the agent in order,
uninstall, and a demo video:

- **[`demos/pdf-to-catalog/`](demos/pdf-to-catalog/README.md)** — convert a compliance PDF
  into a validated OSCAL Catalog (`compliance-catalog`).
- **[`demos/catalogs-to-mapping/`](demos/catalogs-to-mapping/README.md)** — map controls
  between two OSCAL Catalogs (`compliance-mapping`).
- **[`demos/catalog-to-assessment/`](demos/catalog-to-assessment/README.md)** — the full authoring
  lifecycle end-to-end: tailor a NIST SP 800-53 catalog, map its controls to a Kubernetes
  component, and generate an assessment result (`catalog-authoring → component-definition-authoring →
  assessments-authoring`).
- **[`demos/poam-authoring/`](demos/poam-authoring/README.md)** — author a valid OSCAL Plan of
  Action and Milestones, in three scenarios: `01-component-definition` (pre-define from a
  component-definition, then link an assessment — also shows the tasks-bearing, reference-driven
  remediation shape a scan tool's export maps onto), `02-trestle-workspace` (same path run inside a
  trestle workspace with remediation/risk consolidated onto the component-definition), and
  `03-fedramp-xlsx` (convert a FedRAMP spreadsheet). Each scenario lists expected-result invariants,
  so the demo doubles as validation.
- **[`demos/pdf-to-catalog-and-mapping/`](demos/pdf-to-catalog-and-mapping/README.md)** — framework
  onboarding end-to-end: convert a compliance PDF into a validated OSCAL Catalog, then map it
  against an existing framework catalog. Two scenarios driven by `make`: `catalog` converts NIST SP
  800-171 Rev 3 into `catalog.json` (`compliance-catalog`); `mapping` maps the result against NIST
  SP 800-53 Rev 5 High baseline to produce `mapping_collection.json` + a browsable `report.html`
  (`compliance-mapping`). Includes a progress monitor, cost reporting, and hard timeout.
  Reference outputs from a real run:
  [`expected-output/800-171-catalog/catalog.json`](demos/pdf-to-catalog-and-mapping/expected-output/800-171-catalog/catalog.json) ·
  [`expected-output/800-171-to-800-53/mapping_collection.json`](demos/pdf-to-catalog-and-mapping/expected-output/800-171-to-800-53/mapping_collection.json)

  <details>
  <summary><code>$ make all</code> — example run</summary>

  ```
  Select harness:
    1) bob      (IBM Bob Shell)
    2) claude   (Claude Code)
    3) opencode (OpenCode)
  Choice [1]: 1

  Enter BOB_API_KEY:

  === Scenario 1: Building OSCAL Catalog from PDF ===
    task    : Convert NIST SP 800-171r3 PDF → validated OSCAL catalog.json
    skill   : compliance-catalog  (skills/compliance-catalog/SKILL.md)
    harness : bob
    input   : ../../demos/resources/pdfs/NIST.SP.800-171r3.pdf
    output  : ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog/

    command : bob run --trust --accept-license --format stream-json \
                "Follow `skills/compliance-catalog/SKILL.md` to build an OSCAL Catalog from a PDF. - input_pdf: ../../demos/resources/pdfs/NIST.SP.800-171r3.pdf - output_dir: ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog"

    started : 16:09:16
    log     : ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog/agent.jsonl
    timeout : 45 min  (deadline 16:54:16)

    [catalog] 1m00s  | 44 min left | Now proceeding to Phase 2.
    [catalog] 2m00s  | 43 min left | Now proceeding to Phase 2.
    [catalog] 3m00s  | 42 min left | Now proceeding to Phase 2.
    [catalog] 4m00s  | 41 min left | Now proceeding to Phase 3.
    [catalog] 5m00s  | 40 min left | Empty control titles in groups 4 and 17
    [catalog] 6m00s  | 39 min left | Empty control titles in groups 4 and 17
    [catalog] 7m00s  | 38 min left | Empty control titles in groups 4 and 17
    [catalog] 8m00s  | 37 min left | Building fix prompt 2.
    [catalog] 9m00s  | 36 min left | Building fix prompt 2.
    [catalog] 10m00s | 35 min left | Retry iteration 2 with a fresh subagent.
    [catalog] 11m00s | 34 min left | Retry iteration 2 with a fresh subagent.
    [catalog] 12m00s | 33 min left | Retry iteration 2 with a fresh subagent.
    [catalog] 13m00s | 32 min left | Let me check what the validate_config.py says:
    [catalog] 14m00s | 31 min left | Now proceeding to Phase 5 — spot-check.

    [catalog] finished in 15m0s
    [catalog] cost: $14.0791  (bob session_costs; 14m37s)

    OK: ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog/catalog.json written.

  === Scenario 2: Mapping NIST SP 800-171 → NIST SP 800-53 ===
    task    : Map 800-171 controls against 800-53 High baseline → mapping_collection.json + report.html
    skill   : compliance-mapping  (skills/compliance-mapping/SKILL.md)
    harness : bob
    source  : ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog/catalog.json
    target  : ../../demos/resources/oscal/NIST_SP-800-53_rev5_HIGH-baseline-resolved-profile_catalog.json
    output  : ../../demos/pdf-to-catalog-and-mapping/output/800-171-to-800-53/

    command : bob run --trust --accept-license --format stream-json \
                "Follow `skills/compliance-mapping/SKILL.md` to map two OSCAL Catalogs. - source_catalog: ../../demos/pdf-to-catalog-and-mapping/output/800-171-catalog/catalog.json - target_catalog: ../../demos/resources/oscal/NIST_SP-800-53_rev5_HIGH-baseline-resolved-profile_catalog.json - output_dir: ../../demos/pdf-to-catalog-and-mapping/output/800-171-to-800-53"

    started : 16:24:16
    log     : ../../demos/pdf-to-catalog-and-mapping/output/800-171-to-800-53/agent.jsonl
    timeout : 30 min  (deadline 16:54:16)

    [mapping] 1m00s  | 29 min left | Now Stage 3 — blocking:
    [mapping] 2m00s  | 28 min left | Starting batch 1 — chunks 0–19 in parallel:
    [mapping] 3m00s  | 27 min left | Starting batch 1 — chunks 0–19 in parallel:
    [mapping] 4m00s  | 26 min left | Starting batch 1 — chunks 0–19 in parallel:
    [mapping] 5m00s  | 25 min left | Starting batch 1 — chunks 0–19 in parallel:
    [mapping] 6m00s  | 24 min left | Now batch 2 — chunks 20–39:
    [mapping] 7m00s  | 23 min left | Now batch 2 — chunks 20–39:
    [mapping] 8m00s  | 22 min left | Now batch 2 — chunks 20–39:
    [mapping] 9m00s  | 21 min left | Let me verify and re-spawn it, then continue with batch 3 (chunks 40–59):
    [mapping] 10m00s | 20 min left | Let me verify and re-spawn it, then continue with batch 3 (chunks 40–59):Chunk 29 is missing — re-sp
    [mapping] 11m00s | 19 min left | Let me verify and re-spawn it, then continue with batch 3 (chunks 40–59):Chunk 29 is missing — re-sp
    [mapping] 12m00s | 18 min left | Let me verify and re-spawn it, then continue with batch 3 (chunks 40–59):Chunk 29 is missing — re-sp
    [mapping] 13m00s | 17 min left | Let me verify and re-spawn it, then continue with batch 3 (chunks 40–59):Chunk 29 is missing — re-sp
    [mapping] 14m01s | 15 min left | Now batch 4 (chunks 60–73) plus retry of chunk 40:
    [mapping] 15m01s | 14 min left | Now batch 4 (chunks 60–73) plus retry of chunk 40:
    [mapping] 16m01s | 13 min left | Now batch 4 (chunks 60–73) plus retry of chunk 40:
    [mapping] 17m01s | 12 min left | Now batch 4 (chunks 60–73) plus retry of chunk 40:

    [mapping] finished in 18m1s
    [mapping] cost: $18.5980  (bob session_costs; 17m32s)

    OK: mapping_collection.json and report.html written.
    Open: ../../demos/pdf-to-catalog-and-mapping/output/800-171-to-800-53/report.html
  ```

  </details>

## Contributing a skill

1. Add `skills/<name>/SKILL.md` (frontmatter: `name` = directory name, `description`).
2. Add `skills/<name>/apm.yml` with `name`/`version`, and — if the skill needs an MCP server —
   `dependencies.mcp` (see the existing manifests). Do **not** put `target:` in it.
3. Consider adding or extending a demo in `demos/` that exercises the skill.

See [docs/development.md](docs/development.md) and [docs/design-spec.md](docs/design-spec.md).

## License

Unless otherwise noted, files in this repository are licensed under the root LICENSE. Some skill
directories include their own LICENSE.txt, which governs files in that directory.

---

We are a Cloud Native Computing Foundation sandbox project.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://www.cncf.io/wp-content/uploads/2022/07/cncf-white-logo.svg">
  <img src="https://www.cncf.io/wp-content/uploads/2022/07/cncf-color-bg.svg" width=300 />
</picture>

The Linux Foundation® (TLF) has registered trademarks and uses trademarks. For a list of TLF trademarks, see [Trademark Usage](https://www.linuxfoundation.org/legal/trademark-usage).

*OSCAL Compass is an independent open source project. It is not affiliated with, endorsed by, or sponsored by the National Institute of Standards and Technology (NIST) or any other government agency.*
