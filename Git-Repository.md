# Git Repository Management

Qore provides a full Git repository management interface as a connection type. Connect to any local git repository by specifying its path, and manage branches, commits, diffs, remotes, and more — all from the terminal.

---

## Connecting to a Git Repository

1. Go to the **Connections** screen and type `add`
2. Choose type: `git`
3. Enter a friendly name (e.g. "My Project")
4. Enter the repository path (e.g. `~/projects/my-repo`)

Git connections skip port, username, and password — they use the local `git` CLI via `Bun.spawn`.

---

## Dashboard

When you connect to a git repository, the service screen displays:

- **Branch list**: Local branches with `*` marking the current branch, ahead/behind counts, and commit counts
- **Commands**: All available git commands listed below the branches
- **Info panel**: Repository metadata (current branch, remote URL, commit count, etc.)

---

## Commands

### Status and Diff

| Command | Description |
|---------|-------------|
| `status` | Show staged, unstaged, and untracked files |
| `diff` | Show working tree diff |
| `diff --staged` | Show staged diff |
| `diff <b1> <b2>` | Show diff between two branches |

### Branch Operations

| Command | Description |
|---------|-------------|
| `branches` | List all branches (local and remote) with ahead/behind counts |
| `checkout <branch>` | Switch to a branch |
| `branch <name>` | Create and switch to a new branch |
| `branch -d <name>` | Delete a branch |

### Staging and Committing

| Command | Description |
|---------|-------------|
| `stage [files...]` | Stage specific files or all changes |
| `unstage [files...]` | Unstage specific files or all changes |
| `commit <message>` | Create a commit with the given message |
| `amend [message]` | Amend the last commit (with optional new message) |

### Merging and Rebasing

| Command | Description |
|---------|-------------|
| `merge <branch>` | Merge a branch into the current branch |
| `rebase <branch>` | Rebase current branch onto another branch |

### Remote Operations

| Command | Description |
|---------|-------------|
| `fetch [remote]` | Fetch from remote (default: origin) |
| `pull [remote] [branch]` | Pull from remote |
| `push [remote] [branch]` | Push to remote |
| `remotes` | List all configured remotes |
| `remote-add <name> <url>` | Add a new remote |

### History and Inspection

| Command | Description |
|---------|-------------|
| `log` | Show commit graph with ASCII branch tree visualization |
| `graph` | Alias for `log` |
| `blame <file>` | Show line-by-line blame for a file |

### Tags

| Command | Description |
|---------|-------------|
| `tags` | List all tags with hash, date, and message |
| `tag <name> [message]` | Create a new annotated tag |

### Advanced

| Command | Description |
|---------|-------------|
| `cherry-pick <hash>` | Cherry-pick a commit by hash |
| `revert <hash>` | Revert a commit by hash |
| `exec <git args...>` | Run any raw git command |

---

## ASCII Branch Tree

The `log` and `graph` commands display an ASCII commit graph showing branch structure, merge points, and commit history. Each entry shows:

- **Graph column**: Visual branch lines (`*`, `|`, `/`, `\`)
- **Short hash**: 7-character commit hash
- **Message**: Commit message (first line)
- **Refs**: Branch and tag references in parentheses
- **Author and date**: On the line below each commit

---

## Common Commands

| Command | Description |
|---------|-------------|
| `info` | Show repository information |
| `refresh` | Reload branches, status, and log |
| `back` | Return to connections screen |
| `close` | Disconnect from repository |
| `new` | Open a duplicate session |
| `quit` | Exit Qore |

---

Previous: [HTTP API](HTTP-API) -- Next: [MCP Server](MCP-Server)
