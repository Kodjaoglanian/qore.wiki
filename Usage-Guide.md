# Usage Guide

Qore is operated entirely through the keyboard. Commands are typed in the bottom input bar and executed with Enter. Navigation uses arrow keys, Tab, and Escape.

---

## Global Commands

| Command | Description |
|---------|-------------|
| `discover` | Scan ports, containers, daemons, system info, network, processes, and services |
| `connections` | Manage saved service connections |
| `dashboard` | Multi-service status overview (requires unlocked vault) |
| `health` | Health checks with sparklines & uptime % (requires unlocked vault) |
| `storage` | Browse and manage Local Emulated S3 or AWS S3 buckets and objects |
| `providers` | Switch between Local and AWS storage/messaging providers & test Pub/Sub |
| `theme [name]` | Cycle or set TrueColor theme (`torlink`, `cyber`, `emerald`, `amber`, `rose`) |
| `update [install]` | Check GitHub for a newer release or install it from inside the TUI |
| `lock` | Lock the vault and zero encryption keys in memory |
| `vault` | Create or unlock the credential vault |
| `wiki` | Open the built-in Qore documentation book |
| `help` | Show the searchable command reference |
| `Ctrl+K` | Open the fuzzy Command Palette from any screen |
| `back` / `esc` | Return to the previous screen |
| `quit` / `exit` / `^c` | Restore terminal and exit Qore from any screen |

## Navigation

| Key | Action |
|-----|--------|
| `Enter` | Execute typed command |
| `Escape` | Go back to previous screen |
| `Control-C` | Quit Qore |
| `Tab` | Autocomplete matching commands |
| `Up/Down` (empty input) | Navigate command list |
| `Up/Down` (with text) | Navigate command history |
| `Ctrl+Tab` / `Ctrl+Right` | Switch to next connection tab |
| `Ctrl+Left` | Switch to previous connection tab |

## UX Features

### Command Palette (`Ctrl+K`)

Press `Ctrl+K` from any screen to open the fuzzy Command Palette. Search and jump directly to any screen, TrueColor theme, saved vault connection, or global action (`refresh`, `update`, `lock`, `quit`).

### Themes

Qore ships with 5 24-bit TrueColor themes (`torlink`, `cyber`, `emerald`, `amber`, `rose`). Type `theme` to cycle or `theme <name>` to apply. Your choice is persisted in `~/.qore/config.json`.

### Command History & Inline Ghost Autocomplete

Previous commands are saved during the session. When the input bar has text, use Up/Down arrows to cycle through history. Matching commands appear inline as ghost text — press `Tab` to accept or cycle through matches, `Ctrl+W` to delete a word, and `Ctrl+U` to clear the line.

### Favorites

Star frequently used commands for quick recall:

| Command | Description |
|---------|-------------|
| `star <command>` | Add a command to favorites |
| `unstar <command>` | Remove a command from favorites |
| `favorites` | List all starred commands |

### Multi-Connection Tabs

Open multiple service connections simultaneously. All tabs remain mounted with their state preserved when switching. Use `Ctrl+Tab` or `Ctrl+Right` to switch to the next tab and `Ctrl+Left` for the previous tab.

### Multi-Session

Open multiple sessions of the same connection (for example, two SSH sessions to the same server). Use the `new` command inside any service screen to open a duplicate session.

### Auto-Refresh

On the discovery screen, type `auto` to toggle automatic refresh every 5 seconds.

---

## Screen Reference

| Screen | Purpose |
|--------|---------|
| Welcome | Initial landing screen |
| Discovery | Infrastructure scanning and management |
| Connections | Add, remove, test, and connect to saved services |
| Vault | Create or unlock the credential vault |
| Service | Type-specific console (SSH, database, S3, HTTP) |
| Help | Full command reference |
| Storage | Local S3 object browser |
| Providers | Switch between local and AWS S3 providers |

See [Discovery Screen](Discovery-Screen), [Connections](Connections), [SSH Toolkit](SSH-Toolkit), [Database Tools](Database-Tools), [S3 Storage](S3-Storage), and [HTTP API](HTTP-API) for screen-specific commands.

---

Previous: [Configuration](Configuration) -- Next: [Discovery Screen](Discovery-Screen)
