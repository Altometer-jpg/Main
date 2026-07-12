# Main

This repository vendors three Claude Code integrations:

## 1. UI/UX Pro Max (Claude Code skills)

Source: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill (MIT)

Seven design-intelligence skills are installed under [`.claude/skills/`](.claude/skills):

- `ui-ux-pro-max` — searchable database of UI styles, color palettes, typography, UX guidelines, and stack-specific patterns
- `design-system` — design token architecture (primitive/semantic/component tokens, Tailwind integration)
- `design` — logo and visual design guidance
- `brand` — brand guidelines, voice, visual identity, asset management
- `banner-design` — banner sizing and style reference
- `slides` — presentation/slide design
- `ui-styling` — UI styling patterns

Claude Code loads these automatically from `.claude/skills/` and activates them when a task involves UI/UX work — no extra setup required. Some skills include Python/Node scripts (`scripts/`) used for searching the bundled CSV databases; no external services or API keys are needed.

## 2. Magic MCP (21st.dev)

Source: https://github.com/21st-dev/magic-mcp

Configured in [`.mcp.json`](.mcp.json) as a project-scoped MCP server (`@21st-dev/magic`), which lets Claude generate UI components from natural-language prompts (`/ui <description>`) using 21st.dev's component library.

### Setup

1. Get an API key from https://21st.dev/magic
2. Export it before starting Claude Code:
   ```bash
   export TWENTY_FIRST_API_KEY="your-api-key"
   ```
3. Approve the `@21st-dev/magic` MCP server when Claude Code prompts for it (project-scoped servers require one-time approval).

No API key is committed to this repository — `.mcp.json` reads it from the `TWENTY_FIRST_API_KEY` environment variable at launch.

## 3. Matt Pocock's Skills (Claude Code skills)

Source: https://github.com/mattpocock/skills (MIT — © 2026 Matt Pocock)

The 21 skills from Matt Pocock's [`mattpocock-skills`](https://github.com/mattpocock/skills) plugin are installed under [`.claude/skills/`](.claude/skills). They are small, composable engineering and productivity skills — not an all-in-one process framework.

**Engineering:**

- `ask-matt` — router that suggests which skill/flow fits your situation
- `wayfinder` — orient yourself in an unfamiliar codebase
- `research` — investigate a question and write up findings
- `grill-with-docs` — get grilled with detailed questions before building (adds docs)
- `to-spec` — turn a grilling/idea into a spec
- `to-tickets` — break a spec into tickets
- `triage` — triage tickets/issues using your labels
- `domain-modeling` — model the domain, ADRs, ubiquitous language
- `codebase-design` — design the shape of the code before writing it
- `implement` — implement a ticket/spec end-to-end
- `prototype` — quickly prototype UI and logic
- `tdd` — test-driven development workflow
- `diagnosing-bugs` — systematic bug diagnosis
- `code-review` — review a diff (note: shares a name with the built-in `/code-review`)
- `improve-codebase-architecture` — architecture improvement pass with an HTML report
- `setup-matt-pocock-skills` — one-time setup (issue tracker, triage labels, docs location)

**Productivity:**

- `grill-me` — get grilled with detailed questions (non-code)
- `grilling` — the shared grilling vocabulary/technique
- `handoff` — write a handoff for the next agent/session
- `teach` — learn a topic with the agent as tutor
- `writing-great-skills` — guidance for authoring your own skills

Claude Code loads these automatically from `.claude/skills/`. **First-time setup:** run `/setup-matt-pocock-skills`, which asks which issue tracker you use (GitHub/GitLab/Linear/local files), your triage labels, and where to save docs. Some skills bundle reference `.md` files and `scripts/`; no external services or API keys are required.
