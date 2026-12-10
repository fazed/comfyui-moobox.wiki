# LoRA Loader + Triggers (MooBox)

The [LoRA Loader (MooBox)](LoRA-Loader) and [Trigger Words (MooBox)](Trigger-Words) in one node. Every LoRA card shows its
own trigger words as pills. Click them on or off, give them a weight or type your own. No wire between two nodes is needed.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `model` | MODEL | | The model to put the LoRAs on. |
| `loras` | LoRA list with trigger words (widget) | `[]` | The LoRAs and, per LoRA, the chosen trigger words. Stored as JSON text. |
| `clip` | CLIP | | Optional. The CLIP to put the LoRAs on. |
| `family` | choice: `Any`, `SDXL`, `Anima`, `Krea 2`, `MOSS`, `Unknown` | `Any` | Optional, no socket. Search filter by model family, as in the [LoRA Loader](LoRA-Loader). |
| `default_active` | boolean | on | Optional. Whether word groups you have not touched start on or off. Choices you made are kept. |
| `lora_stack` | LORA_STACK | | Optional, the last socket. LoRAs of a [Load LoRA Stack](Load-LoRA-Stack) node. They are applied first, with the strengths of the stack, then your own list. Their trigger words follow the choices made in the stack (see the tips below). |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model with the active LoRAs. |
| `CLIP` | CLIP | The CLIP with the active LoRAs. |
| `trigger_words` | STRING | The chosen words, ready for a prompt: the words of each LoRA in stack order, joined with `, `, weights as `(word:1.2)`. |
| `loaded_loras` | STRING | One `<lora:name:strength>` tag per active LoRA. |

## How to use it

1. Connect `MODEL` and `CLIP` from a checkpoint loader.
2. Add LoRAs by search or **Add**, as in the [LoRA Loader](LoRA-Loader). It also takes **Send to ComfyUI** from MooBox LM.
3. On each card, click a trigger word pill to switch it on or off and set its weight next to it. A group of several
   words (one trained-words entry with commas) has its own switch and **Group** weight.
4. **+ word** opens a field with tag suggestions. Enter adds the word to that LoRA; **×** removes a word you added. Words
   from the metadata stay.
5. The eye button on a card hides or shows that LoRA's words in the node. Hidden words keep their choices and are still
   output. A card whose eye button you have not used follows the setting **Hide trigger words by default** (below).
6. **Output** at the bottom shows the text the node sends, with a copy button and the number of LoRAs and words that are on.
   The arrow next to it folds the panel to its heading line; the node remembers that.
7. Connect `trigger_words` to the `trigger_words` input of [Prompt Encode (MooBox)](Prompt-Encode).

## Example

One LoRA `alpha` at strength 0.8 with the trigger words `sks style` and `watercolor`. You click `watercolor` off and
leave `default_active` on. Computed with the node's own functions:

```text
trigger_words: sks style
loaded_loras:  <lora:alpha:0.8>
```

If a second LoRA is switched off on its card, its words are dimmed and left out of `trigger_words`.

## Tips and pitfalls

- **Settings > MooBox > LoRA Loader + Triggers > Hide trigger words by default** (on by default): cards you have not touched show
  no words until you use their eye button. Switching it updates open nodes at once. Cards you did choose for keep their choice.
- `default_active` is **on** here (it is off in the separate Trigger Words node).
- The choices are stored per LoRA in the `loras` value, so removing a LoRA forgets them.
- An entry saved without words gets the words read from its file after the first run.
- The trigger words of LoRAs that come in through `lora_stack` follow the choices saved in the stack (made on the Preset Stacks page of MooBox LM). **You cannot change them in this node**, and there is no per-workflow override: change them in MooBox LM and press **Refresh** in the stack node, use a copy of the stack, or filter the words with [Trigger Words](Trigger-Words). The pills on the cards are only for LoRAs in this node's own list.
- This node never writes to a connected Trigger Words node. You do not need one.
- [Save Image Advanced (MooBox)](Save-Image-Advanced) and the MooBox LM usage count read this node like the loader.

## Works well with

- [Prompt Encode (MooBox)](Prompt-Encode) or [Illustrious Tags (MooBox)](Illustrious-Tags) for the trigger words.
- [Load Checkpoint (MooBox)](Load-Checkpoint) as the model source.
- [Save Image Advanced (MooBox)](Save-Image-Advanced).

## Node ID and API use

Node ID: `MooBoxLoraTriggers`

Each entry in `loras` takes the same fields as in the [LoRA Loader](LoRA-Loader) (`name`, `strength`, `clipStrength`,
`active`, `words`) plus `selection`, with the same group format as [Trigger Words](Trigger-Words):

```json
"2": {
  "class_type": "MooBoxLoraTriggers",
  "inputs": {
    "model": ["1", 0],
    "clip": ["1", 1],
    "default_active": true,
    "loras": "[{\"name\": \"alpha\", \"strength\": 0.8, \"active\": true, \"words\": [\"sks style\", \"watercolor\"], \"selection\": {\"groups\": [{\"text\": \"watercolor\", \"active\": false, \"items\": []}]}}]"
  }
}
```

This gives `trigger_words` = `sks style`.
