# {project_name}

<!-- TODO: one paragraph on what this is. -->

## Development

Run the project in the devcontainer or use `uv` on the host. `uv` manages Python
and project dependencies. The devcontainer includes Claude Code, Codex, and
CodeGraph.

### Agent setup

Claude Code imports the project instructions from `AGENTS.md` through `CLAUDE.md`.
It loads CodeGraph settings from `.mcp.json`. Restart Claude Code after you set
up CodeGraph.

Open the repo in Codex and trust it to load the CodeGraph settings from
`.codex/config.toml`. Codex finds project skills through `.agents/skills`, a
relative symlink to `../.claude/skills`. `AGENTS.md` tells it how to start
subagents with the role instructions in `.claude/agents/`.

Keep `codegraph` on the `PATH` of the process running Claude Code or Codex.
`make init` indexes the repo with CodeGraph inside the container. If you work
on the host, install CodeGraph there and run `codegraph init` from the repo.
Compose mounts your Claude Code settings. If you run Codex inside the
container, set up Codex sign-in there.

### Container credentials

`~/.ssh` and `~/.config/gh` in the container are **external Docker volumes**, `dev-ssh`
and `dev-gh`, shared by every project on the machine rather than scoped to this one.

They are not bind mounts of your host dotfiles on purpose. A host ssh config is often a
symlink to a path that does not exist inside the container, and a bind mount would hand
the container every key you own rather than the one you meant to give it.

Run these commands on the host to build the image and set up the container.

```bash
make build
make init KEY=~/.ssh/your-github-key
```

It creates both volumes, installs the key as `id_github`, proves it against GitHub, runs
`gh auth login` if needed, and builds the code graph. Every step is skipped if it is
already done, so re-running is safe and `KEY` is only read the first time. On a machine
that has already been set up, `make init` just confirms everything and indexes the new
repo.

Being external, the volumes survive `docker compose down -v`. The one wrinkle: a volume
is seeded from the image **only while it is empty**, so once credentials are in place,
changing the starter ssh config in `dev.Dockerfile` will not reach them. Edit the file
inside the container, or remove the volume and set it up again.

### Updating tools

Run these commands inside the container to update the tools without sudo.

```bash
npm update -g @colbymchenry/codegraph @openai/codex
claude update
```

Those updates live in the container layer. Recreating the container restores
the versions from the image. To update `uv`, change its image tag in
`dev.Dockerfile` and rebuild.

### Commands

For a fresh host checkout, run `uv sync`. Run `make views` before `make check`
when you change a governance decision.

```bash
make views       # regenerate governance/views/RULES.md + registry.json
make check       # controls, view freshness, governance, ledger entries, and tests
make governance  # integrity + drift check
make controls    # every controls/fitness/*.py, plus ruff and ty
make test        # pytest
```

## How work gets done

Add a GitHub remote named `origin` and push `develop` before running the planner
from `develop`.

| Step | Claude Code | Codex |
|---|---|---|
| Plan | `/planner` | `$planner` |
| Build and review tasks | `/orchestrate tasks/<slug>` | `$orchestrate tasks/<slug>` |
| Handle PR feedback | `/pr-feedback` | `$pr-feedback` |

The planner writes a spec in `docs/specs/` and task files in `tasks/<slug>/`.
It opens a PR to `develop` with the spec and any design decision record, then
gives you the link for review. The task files stay local. After you approve and
merge the spec PR, the orchestrator creates `epic-<slug>` from `develop`.
It builds each task in its own worktree, starts with acceptance tests, sends
the changes to two reviewers, and logs findings in the ledger.

Each task PR has one squashed commit. Task PRs target the epic or stack on an
open dependency. The orchestrator merges them into the epic once review, CI,
and Copilot feedback are complete. You approve the landing PR from the epic
to `develop`. You also own the PR from `develop` to `main`.

See `tasks/README.md` for the task format and `AGENTS.md` for the full workflow.

## Governance

This repo runs a ledger governance harness. Architectural rules live as decisions under
`governance/decisions/`, each backed by an executable control under `controls/`, and CI
fails on any drift between them.

- **Agents read `governance/views/RULES.md`** — generated, live rules only. Never read
  `governance/decisions/` for rules; it retains superseded records on purpose.
- **`AGENTS.md`** is the hand-written contract: architecture, working context, and how
  work gets done here.
- **`docs/governance-harness.md`** explains why the harness exists and how to tell
  whether it is earning its keep.
- **`docs/ledger/`** is the experiment log, one file per finding or triage run; `make ledger`
  builds it into one page. **`docs/preferences/`** holds the standing preferences.

Change a rule by supersession, never by edit. See the `ledger-ops` skill.
