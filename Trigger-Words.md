# Trigger Words (MooBox)

Shows the trigger words that come from a [LoRA Loader (MooBox)](LoRA-Loader). Click a group or a single word to turn it on
or off, and make a group or a word stronger or weaker. The output is the text of the words that are on, ready for a prompt.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `selection` | trigger word list (widget) | `{"source":"","groups":[]}` | Your choices: which groups and words are on, and their weights. Stored in the workflow. |
| `default_active` | boolean | off | Whether new groups start on or off. Choices you already made are kept. |
| `trigger_words` | STRING | | Optional, socket only. Connect the loader's `trigger_words` here. |

| Output | Type | What it gives |
| --- | --- | --- |
| `filtered_trigger_words` | STRING | The words that are on, joined with `, `. Weights are written as `(word:1.2)`. |

## How to use it

1. Connect the `trigger_words` output of [LoRA Loader (MooBox)](LoRA-Loader) to `trigger_words`.
2. Run the workflow once, or add LoRAs in the loader: the groups appear as pills. A group is one trigger word entry of
   a LoRA; a group can hold several words separated by commas.
3. Click a group to switch it on or off. Click a single word to switch only that word. Change the group weight if you
   like.
4. Connect `filtered_trigger_words` to the `trigger_words` input of [Prompt Encode (MooBox)](Prompt-Encode) or
   [Illustrious Tags (MooBox)](Illustrious-Tags) or [Anima Prompt (MooBox)](Anima-Prompt).

## Example

The loader sends (see [LoRA Loader](LoRA-Loader)):

```text
sks style,, watercolor,, blue hair, long hair
```

That is three groups: `sks style`, `watercolor` and `blue hair, long hair`. Results computed with the node's own filter
function:

| Choices | `filtered_trigger_words` |
| --- | --- |
| Nothing chosen yet, `default_active` off | (empty) |
| Nothing chosen yet, `default_active` on | `sks style, watercolor, blue hair, long hair` |
| `sks style` on with weight 1.2, `watercolor` off, `blue hair, long hair` on but the word `long hair` off | `(sks style:1.2), blue hair` |
| Group `blue hair, long hair` at weight 0.8, word `blue hair` at weight 1.3 | `((blue hair:1.3), long hair:0.8)` |

## Tips and pitfalls

- `default_active` is **off** by default here, so new groups start off: you switch on what you want. In
  [LoRA Loader + Triggers](LoRA-Loader-Triggers) it is on by default.
- When a group disappears (for example you switch a LoRA off), its choices are kept and come back with it.
  **Forget N absent** removes those saved choices.
- When the connected loader is bypassed or muted, no trigger words come out.
- Without a connection the node uses the source text saved in `selection`.
- You can also type trigger words by hand.

## Works well with

- [LoRA Loader (MooBox)](LoRA-Loader): the source of the words.
- [Prompt Encode (MooBox)](Prompt-Encode) and [Illustrious Tags (MooBox)](Illustrious-Tags): take the result.
- [Save Image Advanced (MooBox)](Save-Image-Advanced): works out the prompt text through this node.

See also [Trigger words and the Jobs monitor](Trigger-Words-and-the-Jobs-Monitor).

## Node ID and API use

Node ID: `MooBoxTriggerWords`

`selection` is JSON text. A group matches the source by its text; `items` hold single words:

```json
"5": {
  "class_type": "MooBoxTriggerWords",
  "inputs": {
    "trigger_words": ["2", 2],
    "default_active": false,
    "selection": "{\"source\": \"\", \"groups\": [{\"text\": \"sks style\", \"active\": true, \"strength\": 1.2, \"items\": []}, {\"text\": \"blue hair, long hair\", \"active\": true, \"items\": [{\"text\": \"long hair\", \"active\": false}]}]}"
  }
}
```

With the source from the example, this gives `(sks style:1.2), blue hair` (the `watercolor` group has no entry, so it
follows `default_active`, which is off).
