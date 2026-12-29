# Elixir Skills

Collection of Elixir and general engineering skills for AI coding agents (Cursor, Claude, Codex, Antigravity, Grok, and other Agent Skills-compatible tools).

## Skills

### Elixir

- [diode-drive-live-review](diode-drive-live-review/SKILL.md) — Deep empirical live review of a running Diode Drive instance (`scripts/live_audit`, `scripts/remote_rpc`, logs, SQLite, ETS/LiveView, sync & chain health).
- [elixir-cyclic-dependencies](elixir-cyclic-dependencies/SKILL.md) — Detects and removes cyclic compile-time dependencies using `mix xref` with minimal code changes (Elixir 1.19+).
- [elixir-live-rpc-debug](elixir-live-rpc-debug/SKILL.md) — Investigates issues on a running Elixir/Erlang node using read-only live RPC checks (`run rpc`, `remsh rpc`, `scripts/rpc`, or `bin/app rpc`).
- [elixir-mix-lint](elixir-mix-lint/SKILL.md) — Adds Credo, Dialyxir, Dialyzer PLT layout, and `mix lint` / `mix lint:quick` aliases to an Elixir project.
- [elixir-run-rpc](elixir-run-rpc/SKILL.md) — Creates or extends `run` scripts with `run rpc <expression>` and `scripts/rpc` for remote Elixir/Erlang RPC on dev or release nodes.
- [elixir-update-deps](elixir-update-deps/SKILL.md) — Updates outdated Hex dependencies safely, reviewing changelogs and handling breaking changes with `mix hex.outdated`.
- [setup-elixir-logging](setup-elixir-logging/SKILL.md) — Configures rotated and compressed file logging for Elixir/Phoenix projects using `:logger_std_h`.

### Workflow & Engineering

- [adversarial-pr-review](adversarial-pr-review/SKILL.md) — Runs fresh-context adversarial subagent PR reviews (dual-lens for high-risk PRs, proof-of-audit ledger), empirically validates findings, and fixes them with tests.
- [autoresearch](autoresearch/SKILL.md) — Constraint-driven autonomous iteration loop (modify, verify, keep/discard, repeat).
- [babysit](babysit/SKILL.md) — Autonomously babysits a PR until CI is green and review/Bugbot findings are validated and resolved.
- [branch-code-review](branch-code-review/SKILL.md) — Reviews branch/PR changes for correctness and alignment against project guidelines.
- [create-spec](create-spec/SKILL.md) — Guides creation of implementation specifications for libraries, features, and API changes.
- [grill-me](grill-me/SKILL.md) — Stress-tests a plan or design through relentless Q&A until every decision branch is resolved.

## Installation

### Option 1: Install via `skills` CLI

```sh
npx skills add dominicletz/elixir-skills -g
```

### Option 2: Git clone + symlinks (recommended for easy `git pull` updates)

Clone the repository to a dedicated folder and symlink each skill into your AI tools' user-level skill directories:

```sh
git clone git@github.com:dominicletz/elixir-skills.git ~/projects/elixir-skills

for target in \
  ~/.agents/skills \
  ~/.cursor/skills \
  ~/.claude/skills \
  ~/.codex/skills \
  ~/.gemini/config/skills
do
  mkdir -p "$target"
  for skill in ~/projects/elixir-skills/*/SKILL.md; do
    dir="$(dirname "$skill")"
    ln -sfn "$dir" "$target/$(basename "$dir")"
  done
done
```

For Antigravity, you can also register the checkout directory directly in `~/.gemini/config/skills.json` so newly pulled skills are discovered automatically across all projects:

```json
{
  "entries": [
    { "path": "~/projects/elixir-skills" },
    { "path": "~/.agents/skills" }
  ]
}
```

### Skill Locations by Tool

| Location | Scope | Tool |
| --- | --- | --- |
| `.agents/skills/` | Project-level | Cross-agent (Antigravity, Codex, Cursor, Grok, etc.) |
| `.cursor/skills/` | Project-level | Cursor |
| `.claude/skills/` | Project-level | Claude |
| `.codex/skills/` | Project-level | Codex |
| `.grok/skills/` | Project-level | Grok |
| `~/.agents/skills/` | User-level | Cross-agent (Codex, Cursor, Grok, `npx skills`) |
| `~/.cursor/skills/` | User-level | Cursor (and Grok via Cursor compat) |
| `~/.claude/skills/` | User-level | Claude (and Grok via Claude compat) |
| `~/.codex/skills/` | User-level | Codex |
| `~/.gemini/config/skills/` | User-level | Antigravity (or `~/.gemini/config/skills.json`) |
| `~/.grok/skills/` | User-level | Grok |
