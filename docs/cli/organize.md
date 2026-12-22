# Organize your lists

Clarifying an item puts it on a list. Use `list` to see the reminders you have stored. Lists appear as tables by default:

```sh
clearminder list next-actions
clearminder list projects
clearminder list waiting
clearminder list calendar
clearminder list someday
clearminder list reference
```

Add `--json` to a list command when you need its items as a JSON array. For example, run `clearminder list next-actions --json`. The `inbox` shortcut also accepts `--json`.

Use `--context` to narrow next actions, `--in-project` to find items attached to a project, or `--on` to show calendar items for one date:

```sh
clearminder list next-actions --context computer
clearminder list waiting --in-project 2b04eb04-0b68-46d0-bbb2-44749578a50c
clearminder list calendar --on 2026-11-06
```

The CLI stores calendar items on its own list. It does not add events to an external calendar.

## Change an item's details

Use `organize` after an item leaves the inbox. For an inbox item, [clarify it](clarify.md) first. To change fields without changing the kind, put the options directly after the UUID.

```sh
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 --context calls
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 --in-project 2b04eb04-0b68-46d0-bbb2-44749578a50c
```

To remove either value, use `--clear-context` or `--clear-project`. To edit text, repeat the current kind before the new text. This works for an action, a project outcome, or a Someday or Reference title.

```sh
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 next-action "Email Morgan"
clearminder organize 2b04eb04-0b68-46d0-bbb2-44749578a50c project "Lease renewed"
```

## Move an item to another list

Put the destination kind after the UUID. The first command keeps the action text and adds the person you are waiting for.

```sh
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 waiting --for Morgan
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 calendar --on 2026-11-06
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 next-action --context computer
clearminder organize fd12274e-1a38-4e21-92a6-b417e3bebd82 someday
```

The item keeps its ID, creation time, links, and files. Any fields that still apply stay on the item. Supply missing details in the same command. You cannot move a project or turn another item into a project with `organize`.

For scripts and agents, add `--non-interactive` to prevent prompts. Missing or invalid required data leaves the item unchanged.

To recover a trashed item, find its ID with `clearminder list trash`, then move it to a list. Use `clearminder show ID` to inspect an item before you move it.

The [command reference](reference.md) lists the allowed fields for each list.
