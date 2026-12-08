# Upstream Provenance

This extension packages unmodified and lightly adapted skills authored by **Matt Pocock** for M31A.

- **Upstream Repository**: https://github.com/mattpocock/skills
- **Upstream Commit SHA**: `b2fb44151ea2afdfc7a15b5928eff495285e2dc4`
- **Upstream License**: MIT License (`Copyright (c) 2026 Matt Pocock`)

## Included Skills & Source Paths

| Skill | Upstream Path | Skills.sh Page |
| --- | --- | --- |
| `diagnosing-bugs` | `skills/engineering/diagnosing-bugs` | https://www.skills.sh/mattpocock/skills/diagnosing-bugs |
| `tdd` | `skills/engineering/tdd` | https://www.skills.sh/mattpocock/skills/tdd |
| `codebase-design` | `skills/engineering/codebase-design` | https://www.skills.sh/mattpocock/skills/codebase-design |
| `grilling` | `skills/productivity/grilling` | https://www.skills.sh/mattpocock/skills/grill-me |

## Adaptations Made for M31A

1. Removed `agents/openai.yaml` metadata files from each skill directory (OpenAI Codex-specific UI metadata unused by M31A).
2. Updated `skills/tdd/SKILL.md`:
   - Changed `call the Skill tool with "codebase-design"` to `activate the "codebase-design" skill (via M31A's activate_skill tool)`.
   - Updated the reference to the unbundled `code-review` skill to refer generically to the review stage after tests pass.
3. Added M31A extension packaging files (`m31a-extension.json`, `README.md`, `UPSTREAM.md`) while preserving the upstream `LICENSE` verbatim.
