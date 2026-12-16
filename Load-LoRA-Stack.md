# Load LoRA Stack (MooBox)

Loads a Preset Stack from MooBox LM: a named set of LoRAs with a model strength, a CLIP strength, an on/off switch and
the trigger words you want on for each LoRA. You make and edit stacks on the **Preset Stacks** page of
[MooBox LM](MooBox-LM-Web-UI) (`/lm-ui/stacks`). The node keeps its own copy of the stack in the workflow, so it also runs
without MooBox LM and gives the same result later.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `model` | MODEL | | Optional. Without `model` and `clip` nothing is loaded; the node only passes on `LORA_STACK` and the trigger words. |
| `clip` | CLIP | | Optional. The CLIP to put the LoRAs on. |
| `stack` | stack (widget) | empty | The copy of the stack, shown as a list. **Choose** copies a stack from MooBox LM into the node. |
| `lora_stack` | LORA_STACK | | Optional. LoRAs of earlier stack nodes; passed on first in `LORA_STACK`, not applied here. |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model with the LoRAs of the stack that are on. |
| `CLIP` | CLIP | The CLIP with those LoRAs. |
| `LORA_STACK` | LORA_STACK | The LoRAs of the stack, for a [LoRA Loader](LoRA-Loader) or [LoRA Loader + Triggers](LoRA-Loader-Triggers) that applies them. |
| `trigger_words` | STRING | The trigger words that are switched on in the stack, for each LoRA that is on. |
| `loaded_loras` | STRING | One `<lora:name:strength>` tag per LoRA that is on. |

## How to use it

1. In MooBox LM open **Preset Stacks**, make a stack and add LoRAs. Use **Add to preset stack** in a LoRA's menu, or
   **Save as preset stack** in the send tray.
2. Open a row's **words** to switch trigger word groups and single words on or off. Every change is saved at once.
3. In ComfyUI add Load LoRA Stack and press **Choose**, then wire it up in one of the two ways below. Choosing or refreshing marks the
   stack as used, for the order **Last used** (see [Preset stacks](MooBox-LM-Web-UI#preset-stacks) for filters, pins and tags).
4. Press **Refresh from MooBox LM** after you changed the stack; the node does not change before that. **Edit** opens the
   stack in MooBox LM, the way **Settings > MooBox > MooBox LM > The MooBox LM button opens** says (overlay, sidebar panel or
   browser tab); a middle or Ctrl/Cmd click always gives a browser tab.

### A. The stack node loads the LoRAs

Connect `model` and `clip` from your checkpoint loader. Use the `MODEL` and `CLIP` outputs of this node from there on
(for the sampler and the CLIP encode), and send `trigger_words` to your prompt. You do not need `LORA_STACK`.

To use several stacks, chain them: `MODEL` and `CLIP` of the first node go into `model` and `clip` of the next.

### B. A loader applies the stack

Leave `model` and `clip` empty and connect `LORA_STACK` to the `lora_stack` input of a [LoRA Loader](LoRA-Loader) or
[LoRA Loader + Triggers](LoRA-Loader-Triggers). That loader applies the stack first, then its own list, so use this when the
workflow also has LoRAs of its own in a loader. Use only the `MODEL` and `CLIP` of the loader.

Without `model` and `clip` this node loads nothing, so its `MODEL` and `CLIP` outputs are empty: do not connect them.
Chain several stack nodes by passing `LORA_STACK` from one to the `lora_stack` input of the next. A connected `lora_stack` is
passed on first and not applied by the stack node itself.

**Pick one way per stack.** If `model` and `clip` are connected and `LORA_STACK` also goes into a loader, the LoRAs are applied twice.

## Tips and pitfalls

- When the workflow loads, the node compares its copy once: **changed in library**, **not in library** (deleted) or
  **missing** (a LoRA file is not found). Nothing changes until you press Refresh.
- **Trigger words are chosen in MooBox LM, not in the node or the loaders.** The loaders that take `lora_stack` output the
  same words for the stack's LoRAs as this node, and you cannot change them there. There is no per-workflow override. To
  use other words in one workflow, change them on the Preset Stacks page and press Refresh, use a copy of the stack, or
  filter the words with [Trigger Words](Trigger-Words).
- A LoRA without choices outputs all words of its file; words added to the file later start on. The node shows
  **N words off** on a LoRA with words switched off. Choices for words the file no longer has are kept until you press
  **Forget them** on the Preset Stacks page.
- **Send to ComfyUI** from a stack to a LoRA Loader adds LoRAs and strengths only. That loader keeps its own word choices.
- `LORA_STACK` is made for the MooBox nodes. Nodes of other packs that take three values per row cannot use it.

## Node ID and API use

Node ID: `MooBoxLoraStackLoader`

`stack` is JSON text with the copy of the stack: `id`, `name`, `revision` and `loras` (each `name`, `strength`,
`clipStrength`, `active` and, optionally, `selection` in the group format of [Trigger Words](Trigger-Words)).
