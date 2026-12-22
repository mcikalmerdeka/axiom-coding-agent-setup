# AXIOM Coding Agent Setup

CLI tool to quickly set up AXIOM coding agent instructions in your projects.

## Usage

Run the CLI using npx (no installation required):

```bash
npx axiom-coding-agent-setup
```

Or use the shorter alias:

```bash
npx axiom-setup
```

## Interactive Setup

During installation you will be asked:

> **Do you want to install Mattpocock skill collection?**

- **Yes** — installs all skills, including the Mattpocock skill collection
  (`domain-modeling`, `grill-with-docs`, `grilling`,
  `to-spec`, `to-tickets`, `triage`, `wayfinder`).
- **No** — installs everything except the Mattpocock skill collection skills.

Use the arrow keys (or `Y`/`N`) to select and press Enter to confirm.

## What It Does

This command downloads the following files from the [axiom-coding-agent-setup](https://github.com/mcikalmerdeka/axiom-coding-agent-setup) repository into your current project directory:

- `AGENTS.md` — Main agent instructions
- `opencode.json` — OpenCode IDE configuration (MCP servers, plugins)
- `.env.axiom` — Environment variables template for AXIOM credentials
- `.agents/STACK.md` — Technology stack knowledge (loaded on demand)
- `.agents/SECURITY.md` — Security-first principles & attack vector checklist (loaded on demand)
- `.agents/DEBUGGING.md` — Systematic debugging methodology & anti-patterns (loaded on demand)
- `.agents/PERFORMANCE.md` — Performance awareness & optimization hierarchy (loaded on demand)
- `.agents/skills/` — Domain-specific skills for specialized tasks

## Files Included

### AGENTS.md
The main instruction file that coding agents (Claude, Cursor, OpenCode, etc.) read first when working on your project. Includes subagent delegation guidance: recommended for sufficiently large, parallelizable work, with a 10-concurrent-subagent cap, exclusive file ownership, structured briefs, and main-session model parity for every subagent.

### opencode.json
OpenCode V2 configuration (native `mcp.servers` format) including:
- MCP server definitions (remote docs/tools plus local servers such as Power BI modeling)
- Plugin configuration
- Environment variable references for secure credential management

### .agents/STACK.md
Reference catalog loaded on demand: languages, frameworks, databases, AI/ML stack, infra & DevOps recommendations.

### .agents/SECURITY.md
Loaded on demand: checklist, common attack vectors, defensive patterns, escalation rules.

### .agents/DEBUGGING.md
Loaded on demand: the 4-phase debugging protocol, techniques (git bisect, binary search), anti-patterns.

### .agents/PERFORMANCE.md
Loaded on demand: performance hierarchy, caching strategy, database & frontend tuning, profiling tools.

*(Engineering principles, workflow, subagent delegation, git discipline, and communication guidelines are merged directly into AGENTS.md.)*

### .agents/skills/
Domain-specific skills that can be loaded on-demand:
- `building-metabase-dashboards/` — Metabase dashboards from SQL (PostgreSQL/BigQuery): KPI cards, Field Filters, API seeding, dashboard filter mapping, JSON export, and app-database backup/restore
- `data-science-utils/` — Bundled pandas/scikit-learn utilities: EDA reports, eval & tuning, clustering, dimensionality reduction, A/B tests, and time series
- `developing-with-streamlit/` — Streamlit app development guides
- `domain-modeling/` — Domain model, glossary & ADR documentation
- `fastapi/` — FastAPI best practices and patterns
- `fastapi-templates/` — FastAPI project templates
- `frontend-design/` — Frontend UI/UX design patterns
- `gradio/` — Gradio UI framework guides
- `grill-with-docs/` — Design interview that sharpens plans into ADRs & glossary
- `grilling/` — Stress-test plans with relentless questioning
- `huggingface-deployment/` — Deploy apps to Hugging Face Spaces
- `installing-powerbi-skills/` — Install Power BI modeling and report skills into a project on demand
- `mcp-builder/` — MCP server development guide
- `project-design/` — Project planning & architecture documentation
- `prompt-creation/` — Generate implementation prompts for AI handoff
- `running-notebooks/` — Build, execute, and verify Jupyter notebooks end-to-end
- `to-spec/` — Turn a conversation into a published spec
- `to-tickets/` — Break plans/specs into tracer-bullet tickets
- `triage/` — Issue & PR triage workflow
- `using-word-mcp/` — Build and edit Word .docx reports through the Word MCP server
- `wayfinder/` — Plan large work as a map of decision tickets

## Development

To test the CLI locally:

```bash
node bin/cli.js
```

## Publishing to npm

1. Bump the version in `package.json` (npm rejects a version that already exists).
2. Commit and push to `main` — the CLI downloads files from GitHub, not from the npm tarball.
3. Login to npm:
   ```bash
   npm login
   ```

4. Publish the package:
   ```bash
   npm publish
   ```

`npm publish` runs `prepublishOnly`, which syntax-checks `bin/cli.js` and verifies
that `FILES_TO_DOWNLOAD` matches the files on disk and the README skill list.
Run it on its own with `npm run check`.

## License

MIT
