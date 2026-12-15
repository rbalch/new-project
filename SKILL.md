---
name: new-project
description: Scaffold a new project directory with a standard devcontainer, Compose file, Dockerfile, Makefile, and pyproject.toml. Set up the planner and orchestrate skills for task worktrees, acceptance tests first, two reviewers, and squashed task PRs into an epic. Include governance decisions, controls, and a generated rule view. Copy templates from assets/ and fill their placeholders.
user-invocable: true
command: new-project
---

# New Project Scaffold

Scaffold a new project directory from the `assets/` directory beside this installed `SKILL.md`.

The scaffold has three parts.

- **The dev environment** — devcontainer, compose, Dockerfile, Makefile, pyproject.
- **The task flow** — the `planner` skill (conversation → spec + task files), the
  `orchestrate` skill (task file → task-critic → worktree → acceptance tests first →
  build → two reviews → one squashed commit per task PR), and the agents they dispatch.
  Task PRs land on the epic branch, then a landing PR brings the epic into `develop`.
  `make tasks` derives task status from PR state.
- **The ledger governance harness** — decisions, executable controls, a generated rule
  view, the integrity check, and its tests. See "What the harness is" at the bottom.

## Variables

| Placeholder | Description |
|---|---|
| `{project_name}` | Project name — used in compose, devcontainer, pyproject, docs |
| `{package_name}` | Python package name — `{project_name}` with hyphens as underscores |
| `{container_name}` | Docker container name for the dev service |
| `{GOOGLE_CLOUD_PROJECT}` | GCP project ID |
| `{today}` | Today's date, `YYYY-MM-DD` — used in DEC-0's frontmatter |

Substitute **only these exact tokens**. The Python sources contain literal `{` and `}`
in f-strings and format calls; leave them alone.

## Steps

### 1. Parse project name

Pass the project name as the skill argument. For `my-api`, run
`$new-project my-api` in Codex or `/new-project my-api` in Claude Code.

If no argument was provided, ask the user for the project name before proceeding.

### 2. Ask for variable values

Ask the user for the remaining variables. Show suggested defaults in brackets — accept
them with Enter:

- **package_name** [`{project_name}` with `-` → `_`]
- **container_name** [`{project_name}-dev`]
- **GOOGLE_CLOUD_PROJECT** [no default — required]

`{today}` is not asked for; fill it from the current date.

Collect all values before writing any files.

### 3. Resolve destination

The destination directory is `./{project_name}` relative to the current working
directory. If the directory already exists and is non-empty, warn the user and ask
whether to proceed before writing anything.

### 4. Copy and substitute

Copy every file from `assets/` into the destination. Preserve the directory structure
and include dotfiles and dot-directories. Skip `__pycache__/`, `.ruff_cache/`,
`.pytest_cache/`, and `.venv/`.

Preserve the relative symlink at `.agents/skills` so Codex can load the five project
skills. Keep both clients' files regardless of which client runs this skill.
Claude Code reads `AGENTS.md` through the import in `CLAUDE.md`.

Replace each placeholder in file **contents**. Two paths also carry a placeholder in
their **name** and must be renamed:

- `{project_name}.code-workspace` → e.g. `my-api.code-workspace`
- `src/{package_name}/` → e.g. `src/my_api/`

Full manifest

```
.agents/skills -> ../.claude/skills
.codex/config.toml
.claude/settings.json
.claude/agents/builder.md
.claude/agents/boundary-reviewer.md
.claude/agents/control-author.md
.claude/agents/reviewer.md
.claude/agents/task-critic.md
.claude/agents/thread-judge.md
.claude/skills/finding-triage/SKILL.md
.claude/skills/ledger-ops/SKILL.md
.claude/skills/orchestrate/SKILL.md
.claude/skills/planner/SKILL.md
.claude/skills/pr-feedback/SKILL.md
.devcontainer/devcontainer.json
.github/workflows/ci.yml
controls/fitness/view_naming.py
controls/lint/.gitkeep
docs/adr/.gitkeep
docs/governance-harness.md
docs/ledger/README.md
docs/ledger/TEMPLATES.md
docs/ledger/findings/.gitkeep     # one file per finding: F-MMDD-<slug>.md
docs/ledger/runs/.gitkeep         # one file per triage run: YYYY-MM-DD-<slug>.md
docs/preferences/.gitkeep         # one file per preference: P-MMDD-<slug>.md
docs/preferences/TEMPLATES.md
docs/specs/.gitkeep
governance/decisions/DEC-0-generated-view-is-not-agents-md.md
governance/registry.json          # generated — regenerated in step 5
governance/scripts/build_views.py
governance/scripts/check_governance.py
governance/scripts/log_entries.py   # make ledger / preferences / entries-check
governance/views/RULES.md         # generated — regenerated in step 5
scripts/task-status.py            # make tasks — task status derived from PR state
src/{package_name}/__init__.py
tasks/README.md
tests/__init__.py
tests/governance/__init__.py
tests/governance/conftest.py
tests/governance/ledger.py
tests/governance/test_build_views.py
tests/governance/test_check_governance.py
tests/governance/test_log_entries.py
tests/test_task_status.py          # guards make tasks: plan discovery, frontmatter, prefix rule
.editorconfig
.envrc
env.example
.nix/flake.nix
.gitignore
.mcp.json
AGENTS.md
CLAUDE.md
compose.yaml
dev.Dockerfile
Makefile
pyproject.toml
README.md
{project_name}.code-workspace
```

### 5. Fill in AGENTS.md and verify the project

Offer to fill in the project overview, architectural shape, Always and Never lists,
and working context in `AGENTS.md` from what the user has told you. If they decline,
leave the TODOs and point out what remains. Keep the shared workflow instructions
in place. Both clients read this file, and every worktree needs the same copy.

Check the skill link and run the project checks before the first commit.

```bash
cd {project_name}
test "$(readlink .agents/skills)" = ../.claude/skills || exit 1
for skill in planner orchestrate pr-feedback ledger-ops finding-triage; do
  test -f ".agents/skills/$skill/SKILL.md" || exit 1
done
uv sync
make views
make check     # must exit 0
```

`make check` runs the controls, proves the generated view is current, runs the nine
integrity checks, and runs the harness's own tests. **If it is not green, fix it before
reporting done** — a new project that starts on a red gate teaches its user to ignore
the gate.

Do not run `make build` or `make init` as part of scaffolding. Both are the user's to
run when they are ready to move into the container, and `make init` needs an interactive
terminal for `gh auth login`. Mention them in the hand-off instead — see step 7.

### 6. Git setup

```bash
# Stay in the project directory from step 5.
git init
# The Nix layer is personal: keep it out of every commit without naming it in .gitignore.
# (.envrc and .envrc.local are already caught by .gitignore's *.env*.)
printf '%s\n' '.nix/' '.direnv/' >> .git/info/exclude
git checkout -b main
git add .
git ls-files --error-unmatch AGENTS.md CLAUDE.md .agents/skills .codex/config.toml \
  .claude/settings.json .claude/skills .claude/agents .mcp.json || exit 1
git commit -m "chore: initial project scaffold"
git checkout -b develop
```

Unless the user specified different branch names in their request, use `main` as the
default branch and create a `develop` branch off it.

Then fill `.nix/flake.nix` right away: it ships nearly empty on purpose. Add every tool
the project calls outside uv: what the Makefile, compose and CI run (e.g. `docker-client`
for compose, `jq`), plus anything the user named for their stack. Ask if unsure; don't guess. Then,
if nix and direnv are installed, run `direnv allow` and `direnv exec . make check` to
prove the shell works. The flake never shows up in `git status`; that is intended.

### 7. Confirm setup

Then report: the directory path, files written, variables substituted, `make check`
result, and git branches. Keep it concise.

End with the two commands the user runs to move into the container, in this order:

```bash
make build
make init KEY=~/.ssh/your-github-key   # KEY only needed the first time on a machine
```

`make init` creates the shared `dev-ssh` and `dev-gh` volumes, installs the key,
verifies GitHub access, runs `gh auth login`, and builds the code graph.
Tell the user to open the project in either client where `codegraph` is on PATH.
Codex reads `.codex/config.toml` after project trust. Restart Claude Code to load
`.mcp.json` and approve the project server when prompted.

Tell the user to set up the GitHub remote and push `develop` before planning.
From `develop`, `$planner` in Codex or `/planner` in Claude Code writes the spec
and task files. Once the spec PR merges into `develop`, the user can run
`$orchestrate` or `/orchestrate` from `develop`.
Orchestrate merges stacked task PRs into the epic from the bottom up and opens
a landing PR from the epic to `develop` for the user to merge.

## What the harness is

Worth understanding before you scaffold it, so you can explain it if asked.

Three layers, tethered both ways:

```
DECISION (the why)          CONTROL (the teeth)        VIEW (what agents read)
governance/decisions/  ──►  controls/fitness/*.py ──►  governance/views/RULES.md
DEC-N-<slug>.md             fails CI when violated     GENERATED, live rules only
      │                            ▲
      └── frontmatter: controls ───┴── pragma: "governance: enforces DEC-N"
```

`check_governance.py` runs nine integrity checks and refuses to pass unless both
directions line up. Rules change only by supersession — a new decision, the old one
marked superseded, the control and pragma retargeted, the view rebuilt, all in one diff
a human reviews.

**The new project starts with exactly one decision, DEC-0**, which says no generated
file may be named `AGENTS.md`. That is a structural invariant of the harness itself, not
a project rule. Everything after it should be *discovered* through review, at three
sightings, via the `finding-triage` skill. Do not seed rules speculatively when
scaffolding — rules imagined in advance are usually taste dressed as controls.

## Task tracking

`tasks/<slug>/` is **untracked** (`.gitignore`: `tasks/*`, `!tasks/README.md`). Task files
are local working notes; agents in worktrees read them by absolute path from the root
checkout, and each PR carries its brief verbatim in a `<details>` block, so the merged
PR is the permanent record. Task files carry no `status` field either. Status is a
function of GitHub PR state, computed by
`scripts/task-status.py` (`make tasks PLAN=tasks/<slug>`, or `make tasks` for every
plan). Task ids are `<PREFIX>-NN`; each plan owns one prefix (`T`, `CT`, …) and no two
plans share one, since the PR title is the only thing that ties a PR to its plan.
`make tasks` refuses a malformed plan with a message naming the file and the rule.

| PR titled `<id>: …` | status |
|---|---|
| merged | `done` |
| open | `in_review` |
| none, all `depends_on` done or open | `ready` — build next, stacked on an open dependency's branch |
| none, a dependency unbuilt | `blocked` |

This works because orchestrate titles every PR `<id>: <title>`, so the title is the join
key. The orchestrator runs `make tasks` at batch start to pick the next `ready` task and
again after each PR. Merging a task PR marks the task done.
