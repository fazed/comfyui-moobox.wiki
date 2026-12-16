# Prompt Encode (MooBox)

Turns your prompt and your trigger words into the `positive` and `negative` input for a sampler. It replaces a text join
node, two CLIP Text Encode nodes and, for models without a negative prompt, a Conditioning Zero Out node.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `clip` | CLIP | | The CLIP to encode with (after the LoRAs). |
| `text` | STRING (multiline) | empty | Your prompt. |
| `trigger_words` | STRING | | Optional, socket only. Added after `text`. |
| `negative_mode` | choice: `text`, `zero out` | `text` | `text`: encode `negative_text`, for SDXL, Anima and MOSS. `zero out`: zero the positive conditioning, for models without a negative prompt such as Krea 2. |
| `negative_text` | STRING (multiline) | empty | The negative prompt. Only used when `negative_mode` is `text`. |

| Output | Type | What it gives |
| --- | --- | --- |
| `positive` | CONDITIONING | The encoded prompt plus trigger words. |
| `negative` | CONDITIONING | The encoded negative, or the zeroed positive. |
| `prompt` | STRING | The joined prompt text that was encoded. |

## How to use it

1. Connect `clip` from your LoRA loader (or checkpoint loader).
2. Type your prompt in `text`, or connect a prompt node to it.
3. Connect trigger words to `trigger_words` (from [Trigger Words](Trigger-Words) or
   [LoRA Loader + Triggers](LoRA-Loader-Triggers)).
4. Choose `negative_mode` and, for `text`, type a negative prompt.
5. Connect `positive` and `negative` to your sampler.

## Example

`text` and `trigger_words` are joined like in [Tag + Text Prompt](Tag-Text-Prompt): with `, `, or with a space when
`text` ends in `.`, `!` or `?`. Empty trigger words add nothing. Computed with the node's own join function:

| `text` | `trigger_words` | `prompt` output |
| --- | --- | --- |
| `1girl, solo, smile` | `sks style` | `1girl, solo, smile, sks style` |
| `A girl reading in a cafe.` | `1girl, solo` | `A girl reading in a cafe. 1girl, solo` |
| `1girl, solo` | (empty or not connected) | `1girl, solo` |

Typical settings by model, taken from the tooltip: SDXL or Illustrious use `negative_mode` = `text` with a negative
prompt such as `lowres, bad hands`; Krea 2 uses `zero out` and leaves `negative_text` empty.

## Tips and pitfalls

- With `zero out`, `negative_text` is ignored, and [Save Image Advanced](Save-Image-Advanced) records no negative prompt.
- Encoding uses ComfyUI's own CLIP Text Encode, so weights like `(word:1.2)` and `embedding:name` work as usual.

## Works well with

- [Trigger Words (MooBox)](Trigger-Words), [LoRA Loader (MooBox)](LoRA-Loader), [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers)
- [Tag Prompt](Tag-Prompt), [Illustrious Tags](Illustrious-Tags), [Anima Prompt](Anima-Prompt), [Wildcards](Wildcards-Node) as the source of `text`.
- [Two-Stage Sampler (MooBox)](Two-Stage-Sampler) and [Union ControlNet Stack (MooBox)](Union-ControlNet-Stack).

## Node ID and API use

Node ID: `MooBoxPromptEncode`

```json
"3": {
  "class_type": "MooBoxPromptEncode",
  "inputs": {"clip": ["2", 1], "text": "1girl, solo, smile", "trigger_words": ["2", 2], "negative_mode": "text", "negative_text": "lowres, bad hands"}
}
```

Outputs: 0 `positive`, 1 `negative`, 2 `prompt`.
