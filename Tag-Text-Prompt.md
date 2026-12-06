# Tag + Text Prompt (MooBox)

Tags with suggestions plus a normal sentence, joined in the order you choose. Useful for models that understand both
tags and natural language.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `tags` | tag field (widget) | empty | Tags with suggestions, tidied like in [Tag Prompt](Tag-Prompt). |
| `natural_text` | STRING (multiline) | empty | A normal sentence. No suggestions here. |
| `order` | choice: `tags first`, `text first` | `tags first` | Which part comes first. |

| Output | Type | What it gives |
| --- | --- | --- |
| `prompt` | STRING | Both parts joined. |
| `tags` | STRING | Only the tidied tags. |
| `natural_language` | STRING | Only the sentence, trimmed. |

## How to use it

1. Type tags in the tag field and a sentence in `natural_text`.
2. Choose `order`.
3. Connect `prompt` to the `text` of [Prompt Encode (MooBox)](Prompt-Encode).

## Example

The parts are joined with `, `, or with a space when the first part ends in `.`, `!` or `?`. Computed with the node's own
join function:

| `tags` | `natural_text` | `order` | `prompt` |
| --- | --- | --- | --- |
| `1girl, solo` | `A girl reading in a cafe.` | tags first | `1girl, solo, A girl reading in a cafe.` |
| `1girl, solo` | `A girl reading in a cafe.` | text first | `A girl reading in a cafe. 1girl, solo` |
| `1girl, solo` | `A girl reading in a cafe` | text first | `A girl reading in a cafe, 1girl, solo` |
| `1girl, solo` | (empty) | either | `1girl, solo` |

## Tips and pitfalls

- An empty part adds nothing, so there is no stray comma.
- End your sentence with a full stop when it comes first; then the tags follow after a space instead of a comma.

## Works well with

- [Prompt Encode (MooBox)](Prompt-Encode): joins the trigger words in the same way.
- [Wildcards (MooBox)](Wildcards-Node): put variety into the sentence.
- [Save Image Advanced (MooBox)](Save-Image-Advanced): reads the combined prompt from this node.

## Node ID and API use

Node ID: `MooBoxTagTextPrompt`

```json
"3": {"class_type": "MooBoxTagTextPrompt", "inputs": {"tags": "1girl, solo", "natural_text": "A girl reading in a cafe.", "order": "text first"}}
```

Output `prompt`: `A girl reading in a cafe. 1girl, solo`.
