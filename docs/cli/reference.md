# Command reference

Every domain object shares three fields that the server manages.

| Field | Meaning |
| --- | --- |
| `id` | UUID that identifies the object. |
| `created_at` | Time the server created the object. |
| `updated_at` | Time of the last successful write to the object. |

The server sets both timestamps at creation. Each successful change updates `updated_at`. Clarifying or moving an item preserves its `id`, `created_at`, and original content, including URLs and file references.

Commands that change data succeed only after the server confirms the write.

The [DBML data contract](../contract.dbml) defines item fields, relationships, and rules for changes. The notes identify open questions.

## Server and sign-in

| Command | Result |
| --- | --- |
| `clearminder config set url URL` | Save the active server's base URL for the current user. |
| `clearminder config get url` | Print the active server's base URL. |
| `clearminder auth login` | Sign in to the active server. |
| `clearminder auth logout` | Remove the saved login credential for the active server. |

`config set url` saves the URL without contacting the server. `auth login` requires a saved URL and an interactive terminal. It asks for your username and password, hides the password as you type, and verifies the login with the server. On success, it saves a server-issued credential in your user account's credential store and prints the signed-in username and server URL. It does not save your password. On failure, it saves no new credential.

Credentials belong to the server URL used at login. The active URL determines which saved credential the CLI uses. The CLI never sends a credential saved for one URL to another URL. `auth logout` removes the saved credential for the active URL. It does not delete your server account.

Commands that read or change items require a configured URL and a login for that URL. `config get url` and `auth logout` never print credentials.

## Output

`capture` and successful `clarify` each print one UUID and a newline on standard output. Other commands use human-readable output. `list` and `inbox` display tables unless you pass `--json`. Diagnostics go to standard error.

## Capture and inspect

| Command | Result |
| --- | --- |
| `clearminder capture [TEXT\|-] [--url URL]... [--file PATH]...` | Save one inbox item and print its UUID. |
| `clearminder inbox [--json]` | List unclarified items, oldest first. |
| `clearminder show ID` | Show one item, including its content, current list, and relevant fields. |

An inbox item can contain optional text, any number of URLs, and any number of uploaded files. At least one input must have content. With no content, `capture` exits with code `2` and creates no item.

`-` reads all of standard input as the text. Otherwise, the CLI never reads standard input. Each `--url` adds one link. Each `--file` uploads the contents of a local file.

## Clarify

`clearminder clarify` opens a fuzzy finder for inbox items. For items with text, type part of the captured text to narrow the results. An exact phrase is not required. Use the arrow keys to select an item and press Enter to open its clarification wizard. Press Escape to leave without changing an item. If the inbox is empty, the command prints `Inbox is empty` and exits successfully.

`clearminder clarify ID` opens the wizard for that inbox item without the finder. Both the finder and the wizard require a terminal.

`clearminder clarify ID KIND [TEXT] [OPTIONS]` records a decision for an inbox item. A complete command runs without prompts. At a terminal, the wizard can ask for missing required details and confirmation. A successful clarification removes the item from the inbox and prints its UUID. A failed or canceled clarification leaves it there.

For both `clarify` and `organize`, `--non-interactive` disables the finder, wizard, and all prompts. With this option or without a terminal, missing required inputs cause exit code `2` without a write. Invalid input also fails without a write.

| `KIND` | Positional `TEXT` | Required options | Optional options | Result |
| --- | --- | --- | --- | --- |
| `next-action` | Action | None | `--context NAME`, `--in-project ID` | Put the item on Next actions. |
| `project` | Outcome | `--next TEXT` | `--context NAME` for the new action | Create a project and its first next action. |
| `waiting` | What you expect | `--for PERSON` | `--follow-up DATE`, `--in-project ID` | Put the item on Waiting for. |
| `calendar` | Action | Either `--on DATE` or `--at TIMESTAMP` | `--in-project ID` | Put the item on Calendar. |
| `someday` | Optional title | None | None | Put the item on Someday. |
| `reference` | Optional title | None | None | Put the item on Reference. |
| `done` | None | None | None | Record that you completed the item. |
| `trash` | None | None | None | Remove the item from active lists. |

`TEXT` is required unless marked optional or absent. If you omit the title, Someday and Reference display the original captured text when available. Items with only links or files do not require titles.

For `project`, the captured UUID becomes the project UUID and the new action gets a separate UUID. The server saves both together. `--in-project ID` must name an existing project. `DATE` uses `YYYY-MM-DD`. `TIMESTAMP` uses RFC 3339 with a time zone offset. `--on` and `--at` cannot appear together.

## List and organize

`clearminder list KIND [--json]` accepts `inbox`, `next-actions`, `projects`, `waiting`, `calendar`, `someday`, `reference`, `done`, or `trash`. `clearminder inbox` is the short form of `clearminder list inbox`.

By default, each list is a table with a header row. The first column is `ID`; other columns show the fields relevant to that list. Pass `--json` after the list name to get an array of item objects instead. `clearminder inbox --json` has the same output as `clearminder list inbox --json`. An empty list succeeds, with a header but no item rows in table mode and `[]` in JSON mode.

Each JSON item has `id`, `created_at`, `updated_at`, and `kind`. Captured content can include `text`, a `urls` array, and a `files` array. File entries contain metadata and references. JSON output excludes file bytes. Other fields appear when they apply, including `action`, `outcome`, `context`, `project_id`, `person`, `on`, `at`, and `follow_up`. Field names use snake case. For example, `clearminder list next-actions --json` can return:

```json
[
  {
    "id": "fd12274e-1a38-4e21-92a6-b417e3bebd82",
    "created_at": "2026-10-20T12:00:00Z",
    "updated_at": "2026-10-20T12:00:00Z",
    "kind": "next-action",
    "text": "Check renewal requirements",
    "action": "Check renewal requirements",
    "context": "computer",
    "project_id": "2b04eb04-0b68-46d0-bbb2-44749578a50c"
  }
]
```

| Option | Applies to | Result |
| --- | --- | --- |
| `--context NAME` | `list next-actions` | Show actions with that context. |
| `--in-project ID` | `list next-actions`, `list waiting`, `list calendar` | Show items attached to that project. |
| `--on DATE` | `list calendar` | Show items on that date. |

### Organize

`organize` changes an item that has left the inbox. The item keeps its UUID and original captured text.

- `clearminder organize ID OPTIONS` updates fields on the current kind. Supply at least one field change.
- `clearminder organize ID KIND [TEXT] [OPTIONS]` sets the destination. The first positional argument after the UUID always names a kind. To edit text in place, repeat the current kind before the replacement text.

Use `--context NAME` or `--clear-context` on a next action. Use `--in-project ID` or `--clear-project` on a next action, Waiting for item, or Calendar item. Use `--for PERSON` to change the person and `--follow-up DATE` or `--clear-follow-up` on a Waiting for item. To change a Calendar date, use `--on DATE` or `--at TIMESTAMP`.

The destination can be `next-action`, `waiting`, `calendar`, `someday`, `reference`, `done`, or `trash`. The command reuses applicable text and fields, including action text when moving to Waiting for. Supply any missing details from the [Clarify table](#clarify). Moving clears fields that no longer apply. Without a title, Someday and Reference display the original captured text when available.

Only an existing project accepts `organize ID project TEXT`. It changes the outcome without creating another action. Projects cannot change kind, and only `clarify` can create a project.

`list projects` marks an active project with no current next action, Waiting for item, or Calendar item as `Needs next action`. Add a reminder by clarifying another inbox item and attaching it with `--in-project ID`.

## Errors and write behavior

| Exit code | Meaning |
| --- | --- |
| `0` | The command succeeded. |
| `2` | Invalid command, option, or item data, or an interactive command without a terminal. |
| `3` | Missing server URL, no login for that URL, or rejected credentials. |
| `4` | The server could not be reached or returned an error. |
| `5` | The ID does not exist. |
| `6` | The item changed since the CLI read it. |

Errors go to standard error, including when a list uses `--json`. A validation error leaves data unchanged. Each clarification or organization change is atomic. The CLI does not queue writes while offline. A lost connection can leave the result of a write unknown, so inspect the item or list before retrying.
