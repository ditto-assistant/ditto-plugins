# Shared skill releases

The common memory and music-curation workflows come from the private `ditto-assistant/ditto-skills` source repo. Edit common behavior there. Edit this repository's `adapters/ditto-memory.md` for host-specific guidance (one labelled section per host, because every host reads the same generated skill); MCP configuration and host-managed sign-in guidance remain owned here. This hosted-MCP package ships no CLI helpers or shell commands; its only runtime files are the hash-pinned Claude Code lifecycle hooks described in [hooks.md](hooks.md).

The generated SKILL.md, offline verifier and shared-skills.lock.json are materialized files, not symlinks. The lock records the immutable source revision and content hashes. Run `python3 scripts/shared_skills.py verify --host plugins --repo .` without private repo access. A maintainer with a clean source clone can run its generator with `build --source <clone> --repo . --host plugins --bump-version`.

Source main changes open distribution PRs through the source workflow. They do not merge, submit to a store or change hosted MCP behavior. A patch version is raised in every host manifest of the plugin when skill text changes. Each source SHA has one proposal per host; a rejected/edited proposal requires maintainer attention rather than an automatic overwrite.

A plugin can also carry a host-only tree, `claude-skills/`, listed only in the
Claude manifest's `skills` field. It comes from the ditto-skills `host_skills`
flag, which is off, and is recorded under `host_files_sha256` in the lock. Its
design, the skills it holds and the check to run before turning it on are in
[claude-projects-research.md](claude-projects-research.md).

Offline hashes detect drift, not publisher identity. Verify the source commit and review host behavior before merging a generated PR. Directory approval and installed-host behavior remain separate from these checks.
