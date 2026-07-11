# Main

This repository vendors two Claude Code integrations:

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
