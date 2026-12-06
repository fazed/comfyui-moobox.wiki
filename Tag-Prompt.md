# Tag Prompt (MooBox)

A text field for tags with suggestions while you type. The result is tidy: one comma and space between tags, no double
spaces, no empty tags and no duplicates.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `tags` | tag field (widget) | empty | Your tags. An input line with suggestions at the top, a freely editable text field below. |

| Output | Type | What it gives |
| --- | --- | --- |
| `tags` | STRING | The tidied tags. |

## How to use it

1. Type in the input line at the top. Suggestions from your tag list appear (see [Tag autocomplete](Tag-Autocomplete)).
2. Pick a suggestion, or press Enter to add your own text. The tag is added to the field below.
3. Edit the field below freely. When you leave it, it formats itself.
4. **Browse** opens a window with the tags of your list: **Popular** (highest count first) and **Most used** (the tags you
   added most often; counted in this browser only). Type to filter, use the arrow keys, Enter or a click adds or removes
   a tag, Tab switches lists, Esc closes.
5. Connect `tags` to a prompt node, for example the `text` of [Prompt Encode (MooBox)](Prompt-Encode).

## Example

Input (computed with the node's own formatting function):

```text
1girl,  solo,,blue hair ,
 smile, Solo, (red eyes, glowing:1.2), smile
```

Output:

```text
1girl, solo, blue hair, smile, (red eyes, glowing:1.2)
```

Line breaks become commas, the empty tag between `,,` is gone, `Solo` and the second `smile` are removed as duplicates
(case does not matter), and the bracket group `(red eyes, glowing:1.2)` stays as one piece.

## Tips and pitfalls

- Duplicates are compared without regard to case; the first spelling is kept.
- Tags are not reordered. For Illustrious order use [Illustrious Tags (MooBox)](Illustrious-Tags).
- The tag list is loaded the first time you type in a field, not when the page loads. Without a tag list there are no
  suggestions, but the formatting still works.

## Works well with

- [Prompt Encode (MooBox)](Prompt-Encode)
- [Wildcards (MooBox)](Wildcards-Node): the formatted text can go into a wildcard node, or the other way round.
- [Tag + Text Prompt (MooBox)](Tag-Text-Prompt) if you also want a normal sentence.

## Node ID and API use

Node ID: `MooBoxTagPrompt`

```json
"3": {"class_type": "MooBoxTagPrompt", "inputs": {"tags": "1girl, solo, Solo, smile"}}
```

Output `tags`: `1girl, solo, smile`.
