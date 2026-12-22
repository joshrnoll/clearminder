# Capture a thought

Capture text as soon as you want to remember it. Clearminder stores the content in your inbox without assigning it to a list of actions.

```sh
clearminder capture "Ask Morgan about the lease"
```

The command prints the saved item's UUID on one line, with no other standard output. Keep that UUID if you plan to clarify the item in a script.

```sh
item_id=$(clearminder capture "Ask Morgan about the lease")
clearminder clarify "$item_id" next-action "Email Morgan for the lease" --non-interactive
```

## Save links and files

Use `--url` for each link and `--file` for each local file. You can omit the text. Each command creates one inbox item.

```sh
clearminder capture --url https://example.org/renewal
clearminder capture --file ./lease.pdf
clearminder capture "Review lease" --url https://example.org/lease --file ./lease.pdf --file ./floor-plan.png
```

The CLI reads each file and uploads its contents to the server. The item keeps the links and file references when you clarify it or move it to another list.

## Capture text from another command

Pass `-` to read all of standard input as one item:

```sh
printf '%s\n' 'Read the building report' | clearminder capture -
```

Line breaks stay in the captured text. Supply at least one non-empty input. Empty text or empty standard input alone fails without creating an item. The CLI never reads standard input unless you pass `-`.

## Check what you captured

```sh
clearminder inbox
clearminder show 2b04eb04-0b68-46d0-bbb2-44749578a50c
```

`inbox` lists unclarified items. `show` displays the captured text, links, and file details for one ID. If the server connection fails during capture, check the inbox before you retry. A request may have reached the server even if the CLI did not receive its response.

When you are ready to decide what an item means, [clarify it](clarify.md).
