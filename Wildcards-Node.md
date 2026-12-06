# Wildcards (MooBox)

Puts variety into a prompt. `__name__` is replaced with one line of your wildcard list `name`, and `{this|that}` with one of
its options. The seed decides every pick, so the same seed always gives the same text.

The lists live in MooBox LM; see [Wildcards](Wildcards) for how to make them and switch them on.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `text` | STRING (multiline) | empty | Your prompt with `__name__` and `{a\|b}`. |
| `seed` | INT | 0 | Decides the picks. Has ComfyUI's "control after generate" (fixed, increment, decrement, randomize). |

| Output | Type | What it gives |
| --- | --- | --- |
| `text` | STRING | The text with every known reference and group filled in. |

## How to use it

1. In MooBox LM, switch on Wildcards in Settings and switch your lists on (see [Wildcards](Wildcards)).
2. Add the node and write your prompt with references, for example `1girl, __outfit/top__, __colors__ background`.
3. Connect `text` to the `text` of [Prompt Encode (MooBox)](Prompt-Encode).
4. Set `seed`, or connect a seed from [Seeds (MooBox)](Seeds).

## Syntax

| You write | Result |
| --- | --- |
| `__colors__` | One line of the list `colors`. Names match without regard to case. |
| `__outfit/top__` | One line of a grouped list: nested YAML or JSON keys, or a folder inside a ZIP pack. |
| `{smiling\|serious}` | One of the options. |
| `2::blue` (in a list or a `{}` group) | This choice is twice as likely. |
| `__hat__` when there is no list `hat` | Stays as written. |

A chosen line may hold more references and groups; they are filled in as well.

## Example

The two lists from the README, `colors.txt`:

```text
# colors
red
2::blue
{light|dark} green
```

and `outfits.yaml`:

```yaml
outfit:
  top:
    - white shirt
    - __colors__ sweater
```

Text: `1girl, __outfit/top__, __colors__ background, {smiling|serious}`

Results computed with the node's own expansion and the same random generator it uses:

| `seed` | Output |
| --- | --- |
| 0 | `1girl, light green sweater, blue background, serious` |
| 1 | `1girl, white shirt, dark green background, smiling` |
| 2 | `1girl, light green sweater, red background, serious` |
| 3 | `1girl, white shirt, blue background, smiling` |
| 5 | `1girl, blue sweater, dark green background, serious` |

With seed 0, `a __hat__ and __colors__` gives `a __hat__ and dark green`: the unknown `__hat__` stays.

## Tips and pitfalls

- Without MooBox LM (`MOOBOX_MANAGER=0`) the text passes through unchanged.
- If `__name__` stays as written, that list is not switched on in MooBox LM, or MooBox LM is off.
- Switching a list on or off makes the node run again on the next queue, even with the same seed.
- To see which text was used, connect the output to a text display node or check the prompt saved by
  [Save Image Advanced](Save-Image-Advanced).

## Works well with

- [Seeds (MooBox)](Seeds): one seed for the picture, another for the wildcards.
- [Prompt Encode (MooBox)](Prompt-Encode), [Tag + Text Prompt (MooBox)](Tag-Text-Prompt).
- [Wildcards](Wildcards): making and editing the lists.

## Node ID and API use

Node ID: `MooBoxWildcards`

```json
"6": {"class_type": "MooBoxWildcards", "inputs": {"text": "1girl, __outfit/top__, __colors__ background, {smiling|serious}", "seed": 0}}
```
