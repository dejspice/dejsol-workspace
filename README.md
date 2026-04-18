# dejsol-workspace

This is a **Cursor Cloud workspace repo**. It exists solely so a single Cursor
Cloud agent can see both halves of the product at the same time for
cross-repo reasoning, navigation, and review. It is **not** a monorepo.

## What lives here

| Path            | Repo                                           | Role              |
| --------------- | ---------------------------------------------- | ----------------- |
| `candidateos/`  | [`dejspice/dejdash`](https://github.com/dejspice/dejdash)         | Operator system   |
| `autopilot/`    | [`dejspice/agentic-job`](https://github.com/dejspice/agentic-job) | Execution engine  |
| `docs/`         | (lives in this repo)                            | Cross-repo docs   |

- **`candidateos` (dejdash)** is the **operator system**: queue, attention,
  operator actions.
- **`autopilot` (agentic-job)** is the **execution engine**: workflow
  execution, Temporal, browser automation.

Both subrepos are **git submodules**. They are included by reference only —
their source of truth is always their own upstream repo.

## Independence guarantees

The two product repos remain fully independent. Specifically:

- Each repo is **independently owned** and **independently deployed**.
- There is **no shared build system** across the two repos.
- There is **no monorepo tooling** in this workspace
  (no Nx, no Turborepo, no pnpm workspaces, no Lerna, no Rush).
- There is **no linking** of `package.json`, `node_modules`, tsconfig
  paths, or any language toolchain between repos.
- Deployment configs inside each submodule are **not modified** by this
  workspace.
- Submodule pointers are **updated intentionally**, never drifted.

This workspace is a read/reason aid for Cursor Cloud. Real changes to
`candidateos` or `autopilot` must be made in their own repos via their own
branches and PRs.

## First-time setup

Clone the workspace **with its submodules**:

```bash
git clone --recurse-submodules https://github.com/dejspice/dejsol-workspace.git
cd dejsol-workspace
```

If you already cloned without `--recurse-submodules`:

```bash
git submodule update --init --recursive
```

## Pulling updates

Pull the workspace repo itself, then sync submodules to the commits this
repo pins:

```bash
git pull
git submodule update --init --recursive
```

## Working inside a submodule

Submodules are normal git repos. `cd` in and use git as usual. Their
upstream is the real product repo, **not** this workspace.

```bash
cd candidateos
git fetch origin
git checkout <feature-branch>
git pull origin <feature-branch>
```

```bash
cd autopilot
git fetch origin
git checkout <feature-branch>
git pull origin <feature-branch>
```

Open PRs for submodule changes **in their own repos**
(`dejspice/dejdash`, `dejspice/agentic-job`), not in this workspace.

## Intentionally updating the submodule pointer

When you want this workspace to point at a newer commit of a submodule
(for example, to match an active feature branch), do it explicitly:

```bash
# from the workspace root
cd candidateos
git fetch origin
git checkout <branch-or-sha>
git pull origin <branch-or-sha>
cd ..

git add candidateos
git commit -m "Bump candidateos submodule pointer to <branch-or-sha>"
git push
```

Same pattern for `autopilot`. Never commit a submodule pointer unless
you meant to move it.

## What this repo intentionally does NOT do

- It does **not** merge the two product repos.
- It does **not** copy files between them.
- It does **not** introduce monorepo tooling.
- It does **not** share `package.json` / `node_modules`.
- It does **not** change deployment configs of the inner repos.
- It does **not** restructure anything inside the submodules.

## Layout

```
dejsol-workspace/
  candidateos/     # submodule → dejspice/dejdash
  autopilot/       # submodule → dejspice/agentic-job
  docs/
    integration/   # cross-repo flow + ownership
    contracts/     # cross-repo data contracts (statuses, reasons)
    runbooks/      # operator runbooks
  README.md
  .gitmodules
```
