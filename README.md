# ticket-cli

**Git-native issue tracking CLI.** Reference implementation of the [Ticket Protocol](https://github.com/pwa-bot/ticket-spec).

## Install

```bash
npm install -g @ticketdotapp/cli
```

## Quick Start

```bash
# Initialize in a repo
ticket init

# Create a ticket
ticket new "Implement feature X" --priority p1

# List tickets
ticket list

# Start working
ticket start TK-01ABC123

# Mark done
ticket done TK-01ABC123
```

## Commands

| Command | Description |
|---------|-------------|
| `init` | Create `.tickets/` structure |
| `new` | Create a new ticket |
| `list` | List tickets (table or kanban) |
| `show` | Display ticket details |
| `move` | Change ticket state |
| `start` | Move to in_progress |
| `done` | Move to done |
| `edit` | Modify ticket metadata |
| `assign` | Set assignee |
| `reviewer` | Set reviewer |
| `branch` | Create git branch for ticket |
| `validate` | Check ticket validity |
| `rebuild-index` | Regenerate index.json |
| `install-hooks` | Add pre-commit validation |

## Agent Usage

Use `--ci` mode for exact ID matching (no fuzzy resolution):

```bash
ticket list --ci
ticket start 01ABC123XYZ --ci
ticket done 01ABC123XYZ --ci
```

## License

Apache 2.0

## Links

- [Ticket Protocol](https://github.com/pwa-bot/ticket-spec) — The specification
- [ticket.app](https://ticket.app) — Web dashboard
- [npm package](https://www.npmjs.com/package/@ticketdotapp/cli)
