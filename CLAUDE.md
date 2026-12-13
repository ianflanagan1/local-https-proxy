# local-https-proxy

One HTTPS reverse proxy, Caddy in Docker Compose, that serves every local Compose stack on `127.0.0.1:443` by hostname, with routes taken from container labels.

## Checks

The git pre-commit hook, `.githooks/pre-commit`, which `task setup` turns on, runs `task pre-commit`. That task refuses to run while the working tree has unstaged changes or untracked files, so commit with `git add -A && git commit -m "…"`. No Claude Code hook checks this project: static-checks leaves alone a project with a `pre-commit` task.

Run each as `devbox run -- task <name>`:

| Task | Runs |
|---|---|
| `fix`, `fix:check` | Nothing: there are no fixers yet |
| `lint` | Nothing: the project has no rules of its own yet |
| `analyze` | Nothing: there are no analyzers yet |
| `test:unit`, `test:all` (alias `test`) | Nothing: there are no tests yet |
| `pre-commit` | Refuses unless everything is staged, then `fix`, `lint`, `analyze`, `test:unit`, then `git add -A`; the hook and `task agent:land` run it |
| `check` | `fix:check`, `lint`, `analyze`, `test:all`; for CI |
| `up`, `down`, `logs`, `config` | The proxy's own commands, in the README; no check runs them |

Parallel agent sessions each work in a slot of the agent worktree pool (`task agent:start`; see `~/projects/agent-worktrees/README.md`), configured by `.agent-worktrees.toml`. A slot is at `~/agent-worktrees/local-https-proxy/slot-NN`, so a path to anything outside the repository must not be relative. A slot has no `.env`, so run `up` only from the main checkout.

@~/projects/agent-worktrees/AGENT.md
