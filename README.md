# m31a-engineering-workflow

An M31A extension packaging core software engineering workflow skills from [Matt Pocock's skills repository](https://github.com/mattpocock/skills): structured bug diagnosis, vertical-slice test-driven development, deep-module codebase design, and decision-tree plan grilling.

## What This Extension Provides

- **4 Agent Skills** discovered automatically by M31A under `skills/`:
  - `diagnosing-bugs` — Six-phase debugging discipline centered on tight red/green reproduction loops, secret redaction, falsifiable hypotheses, tagged instrumentation, and regression tests (includes `scripts/hitl-loop.template.sh`).
  - `tdd` — Vertical-slice, seam-oriented test-driven development with `tests.md` and `mocking.md` reference guides.
  - `codebase-design` — Deep-module, interface, seam, adapter, leverage, and locality design vocabulary with `DEEPENING.md` and `DESIGN-IT-TWICE.md`.
  - `grilling` — Interactive decision-tree stress-testing interview to resolve ambiguities before implementation.

## Installation

```bash
m31a extensions install https://github.com/eshanized/m31a-engineering-workflow
```

View on the [M31A Extension Catalogue](https://m31a.tonmoyinfrastructure.org/extensions/m31a-engineering-workflow) or browse interactively inside M31A via `/extensions explore`.

Manage the installed extension with:

```bash
m31a extensions list
m31a extensions update m31a-engineering-workflow
m31a extensions uninstall m31a-engineering-workflow
```

## Usage Examples

Once installed, M31A exposes these skills for on-demand activation via `activate_skill`:

- `"Diagnose why the webhook handler is dropping retries"` → activates `diagnosing-bugs`
- `"Implement invoice tax calculation using TDD"` → activates `tdd`
- `"Review this module interface and suggest how to deepen it"` → activates `codebase-design`
- `"Grill me on the migration plan before we start"` → activates `grilling`

Inspect loaded skills with:

```bash
m31a skills list
```

## Prerequisites & Configuration

- **Prerequisites**: M31A (`>=0.2.4`). Optional `bash` if you choose to copy and run `skills/diagnosing-bugs/scripts/hitl-loop.template.sh` for manual human-in-the-loop bug reproduction.
- **Configuration**: None required.

## Compatibility

- Tested with M31A (`m31a extensions validate`, `m31a extensions install`, `loadSkillsFromDir`, and `activate_skill`).
- `DESIGN-IT-TWICE.md` uses parallel subagent exploration where supported.

## Upstream Attribution

All skill instructions and references are authored by **Matt Pocock** and redistributed from:

- Repository: https://github.com/mattpocock/skills
- Upstream commit: `b2fb44151ea2afdfc7a15b5928eff495285e2dc4`
- See [`UPSTREAM.md`](./UPSTREAM.md) for per-file provenance and M31A compatibility adaptations.

## License

MIT License — Copyright (c) 2026 Matt Pocock. See [`LICENSE`](./LICENSE).

## Security Considerations

- Skills are Markdown prompt/reference packages plus one optional interactive bash template (`skills/diagnosing-bugs/scripts/hitl-loop.template.sh`) that uses `printf` and `read` only (no network requests or external downloads).
- M31A enforces workspace trust, installation consent, and `activate_skill` confirmation prompts before sharing skill resources with the model. Review extension contents before installing.
