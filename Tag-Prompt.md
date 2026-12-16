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
   a tag, Tab switches lists, Esc closes. The sort next to the filter orders **Popular** by *Best match*, *Most posts* or
   *Fewest posts*; by posts the filter looks at tag names only. With a tag catalog (see below) you can also filter on what
   a tag looks like, and limit the list to a group of tags.
5. Connect `tags` to a prompt node, for example the `text` of [Prompt Encode (MooBox)](Prompt-Encode).

### Tag catalog in the Browse window

When MooBox LM has a tag catalog (its **Tags** page builds one, see [MooBox LM web UI](MooBox-LM-Web-UI#tags)):

- The filter on **Popular** also searches the descriptions of the tags. Type "light coming from behind" and each hit shows
  a line of description. The status line at the bottom of the window says "Searching names and descriptions" or "Searching names".
- A **Group** list next to the list limits the tags to one group of the catalog, such as clothing or poses ("All
  clothing"), or to one part of it ("Headwear"). Each choice shows its number of tags. A group works with and without filter
  text. Alt+Up and Alt+Down in the filter walk through the groups. The groups are greyed out on **Most used**.

Without a catalog, with MooBox LM switched off, or when the search fails, the filter searches the names of your local tag
list as before and the group list is not shown. The suggestions while you type always use the local list.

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
- Tags are not reordered. For Illustrious order use [Illustrious Tags (MooBox)](Illustrious-Tags), for Anima use
  [Anima Prompt (MooBox)](Anima-Prompt); both also have a **Sort** button that writes the order into the field.
- **Send to ComfyUI** on the Tags page of MooBox LM adds tags to this field; tags it already holds are not added twice.
- The tag list is loaded the first time you type in a field, not when the page loads. Without a tag list there are no
  suggestions, but the formatting still works.

## Works well with

- [Prompt Encode (MooBox)](Prompt-Encode)
- [Wildcards (MooBox)](Wildcards-Node): the formatted text can go into a wildcard node, or the other way round.
- [Tag + Text Prompt (MooBox)](Tag-Text-Prompt) if you also want a normal sentence.
- The **Tags** page of MooBox LM: find tags by description and send them here.

## Node ID and API use

Node ID: `MooBoxTagPrompt`

```json
"3": {"class_type": "MooBoxTagPrompt", "inputs": {"tags": "1girl, solo, Solo, smile"}}
```

Output `tags`: `1girl, solo, smile`.
