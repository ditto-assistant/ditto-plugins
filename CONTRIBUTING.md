# Contributing

This repository is a multi-plugin, multi-host marketplace. Each plugin lives in
`plugins/<name>/` with one shared `skills/` folder and a native manifest for each
host. Every root marketplace lists the same plugins, and
`scripts/validate_package.py` enforces that.

## Add a plugin

1. **Skills source.** In `ditto-assistant/ditto-skills`, add the skills and a
   catalog in `scripts/catalogs.json`. Register the plugin in `scripts/plugins.json`,
   e.g. `"ditto-partner": {"catalog": "partners"}`. Add `"adapted_skill"` only if one
   skill needs this repository's host-connection adapter appended to it.
2. **Scaffold `plugins/<name>/`** here by copying `plugins/ditto/` without
   `skills/` and `shared-skills.lock.json`. Then:
   - set `name` to `<name>` in all eight host manifests (`.claude-plugin`,
     `.cursor-plugin`, `.grok-plugin`, `.codex-plugin`, `.github/plugin`,
     `.antigravity-plugin`, `.kimi-plugin`, `.openai-plugin`), and give them
     one shared `version`.
   - write host-tailored descriptions, keywords and display names. For example,
     "Sign in through Cursor" goes in the Cursor manifest, and Grok keywords must be
     brand-scoped because the Grok catalog uses them for its call-to-action.
   - put assets in `assets/` and reference them with relative `./assets/...` paths.
   - keep the Agent Plugins `$schema` in `.antigravity-plugin/plugin.json` and leave
     out its `skills` field; `agy plugin validate --strict` needs both.
   - rename the MCP server key to `<name>` in `.mcp.json`, `mcp.json`,
     `mcp_config.json` and the inline Copilot and Kimi entries.
   - Kimi Code installs a GitHub URL only from the repository root, and the root
     `.kimi-plugin/plugin.json` serves the `ditto` plugin. Other plugins install in
     Kimi from a clone of `plugins/<name>`.
   - point `repository` in `.openai-plugin/plugin.json` at this repository and give it its own
     `extensions["com.openai"]` listing and review cases.
3. **Allow its endpoint.** Add `<name>: <https MCP URL>` to `HOSTED_MCP` in
   `scripts/validate_package.py`. Only hosted HTTP servers are allowed: no
   commands, headers, env or credentials. A new plugin starts without hooks;
   delete the copied `hooks/` folder and the `hooks` field in
   `.claude-plugin/plugin.json`. Hook files must be pinned in
   `scripts/hook-allowlist.json` (see [docs/hooks.md](docs/hooks.md)).
4. **List it in every root marketplace**: `.claude-plugin`, `.cursor-plugin`,
   `.grok-plugin`, `.agents/plugins` and `.github/plugin`. Use the source
   `./plugins/<name>`, and set category and description in each host's own vocabulary.
5. **Generate skills** from a clean ditto-skills checkout:
   `python3 scripts/shared_skills.py build --host plugins --source <clone> --repo . --bump-version`.
   After that, the ditto-skills distribution workflow proposes updates as PRs.
6. Add a row to the README plugin table. Then run the validation commands in the README.

## Host-specific content

All hosts load the same `skills/` folder from a plugin directory. Claude and Grok
always scan `skills/`, so no host can be given a *different* shared tree. Put host
differences in:

- **manifests**: display name, logo, category, prompts, brand color
- **MCP config files**: each host's transport field names
- **host-labelled sections** of an adapter such as `adapters/ditto-memory.md`
- **a host-only skill tree**, for skills that only make sense on one host.
  Claude's `plugin.json` `skills` field adds folders to its default `skills/`
  scan, so `plugins/<name>/claude-skills/` reaches Claude and no other host. It
  is generated from the ditto-skills `host_skills` flag, which ships off; the
  generator adds the tree and the manifest entry together, and
  `scripts/validate_package.py` rejects one without the other, any other
  manifest that lists it, and a name that repeats a shared skill. Do not create
  or edit it by hand. See [docs/claude-projects-research.md](docs/claude-projects-research.md).

Edit an adapter here, then regenerate. Common and host-only skill text is edited
only in ditto-skills.

## Releases

Pushes to `main` update every marketplace that tracks this repository, and may
trigger Claude directory scans. Work on a branch and open a PR. Merge only with
authorization. See [RELEASING.md](RELEASING.md).
