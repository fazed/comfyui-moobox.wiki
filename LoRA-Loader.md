# LoRA Loader (MooBox)

Loads as many LoRAs as you like on a model and its CLIP. You search a LoRA by name, switch each one on or off and set its
strength. The node also passes on the trigger words of the LoRAs that are on, and a line of `<lora:name:strength>` tags.

The loader always loads through ComfyUI's own LoRA loader and LoRA folders. It works with or without MooBox LM; with
MooBox LM running you also get pictures, details and the **Add** picker.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `model` | MODEL | | The model to put the LoRAs on. |
| `loras` | LoRA list (widget) | `[]` | The list of LoRAs, shown as cards. Stored as JSON text (see API below). |
| `clip` | CLIP | | Optional. The CLIP to put the LoRAs on. |
| `family` | choice: `Any`, `SDXL`, `Anima`, `Krea 2`, `MOSS`, `Unknown` | `Any` | Optional, no socket. Only show LoRAs of this model family in the search, read from the file header. SDXL also covers Illustrious, NoobAI, Pony and SD 1.5. `Unknown` lists files that match no family. It is a search filter only; LoRAs already added stay. |
| `lora_stack` | LORA_STACK | | Optional, the last socket. LoRAs of a [Load LoRA Stack](Load-LoRA-Stack) node, applied first with the strengths of the stack. Their words in `trigger_words` follow the choices saved in the stack. You cannot change them here, and there is no per-workflow override (see [Load LoRA Stack](Load-LoRA-Stack)). |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model with the active LoRAs. |
| `CLIP` | CLIP | The CLIP with the active LoRAs. |
| `trigger_words` | STRING | The trigger words of all active LoRAs. Words of different entries are separated by `,, ` (two commas), repeats are dropped. Meant for [Trigger Words (MooBox)](Trigger-Words). |
| `loaded_loras` | STRING | One `<lora:name:strength>` tag per active LoRA. |

## How to use it

1. Connect `MODEL` and `CLIP` from a checkpoint loader.
2. Type part of a LoRA name in the search field and click a result or press Enter. With MooBox LM running you can also
   click **Add** for Quick Pick: a list with pictures, folders, recent LoRAs and a Recipes tab.
3. Each card shows the file name and folder, an on/off switch and the strengths. Model and CLIP strength can be tied
   together with **Linked**. **×** removes a LoRA.
4. Connect `MODEL` and `CLIP` to the next node (KSampler, Prompt Encode).
5. Optional: connect `trigger_words` to [Trigger Words (MooBox)](Trigger-Words) to choose which words go into the prompt.

With MooBox LM running, each row also has an info button with the LoRA's details (overview, description, notes) and
**Manager** / **Full details** links that open the LoRA in MooBox LM. They follow **Settings > MooBox > MooBox LM > The MooBox
LM button opens**: the overlay or the sidebar panel on that page, or a browser tab. A middle or Ctrl/Cmd click always
gives a browser tab. The ComfyUI tab itself is not changed.

## Example

Four LoRA files are in the LoRA folder: `styles/alpha.safetensors`, `beta.safetensors`, `chars/gamma.safetensors`
and `old/gamma.safetensors`. These are the names the loader accepts (checked with the loader's own name matching):

| Name in the list | Result |
| --- | --- |
| `alpha` | `styles/alpha.safetensors` |
| `styles/alpha.safetensors` | `styles/alpha.safetensors` |
| `BETA` | `beta.safetensors` (case does not matter) |
| `gamma` | refused: `LoRA 'gamma' is ambiguous, use a folder-qualified name: chars/gamma.safetensors, old/gamma.safetensors` |
| `old/gamma` | `old/gamma.safetensors` |
| `missing` | refused: `LoRA 'missing' not found in ComfyUI's LoRA folders.` |

With `styles/alpha` at strength 0.8 and `beta` at strength 1 with CLIP strength 0.5, both on, `loaded_loras` is:

```text
<lora:alpha:0.8> <lora:beta:1:0.5>
```

The CLIP strength is only written when it differs from the model strength.

If `alpha` has the trigger words `sks style, watercolor` and `beta` has `blue hair, long hair` and `watercolor`, the
`trigger_words` output is:

```text
sks style,, watercolor,, blue hair, long hair
```

`watercolor` appears once. The double commas mark where one word group ends.

## Tips and pitfalls

- A name that fits several files stops the run before it starts. Pick the right file in the loader; the folder shows
  which one is which.
- LoRAs that are switched off are not checked and not loaded.
- Trigger words come from MooBox LM when it is running. Without it they come from the `.metadata.json` file next to the
  LoRA (`civitai.trainedWords`), else from the safetensors header. They are stored in the workflow when you add the LoRA.
- The loader does not read `<lora:...>` text from a prompt. Put LoRAs in the list instead.
- With a `family` filter, the search uses ComfyUI's full LoRA list instead of MooBox LM.
- MooBox LM's **Show only SFW content** and **Blur mature previews** settings also apply to the search and Quick Pick. A
  LoRA already in the list stays and still runs.
- Workflows saved before the loader lost its "loader" setting show a wrong **family** value. Convert them with
  `migrate_workflow.py` (see [Troubleshooting](Troubleshooting)).

## Works well with

- [Trigger Words (MooBox)](Trigger-Words): choose which trigger words to use.
- [Prompt Encode (MooBox)](Prompt-Encode): takes the CLIP and the trigger words.
- [Save Image Advanced (MooBox)](Save-Image-Advanced): reads the LoRAs of this node for the picture's metadata.
- [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): the same loader with trigger words built in.
- [MooBox LM web UI](MooBox-LM-Web-UI): **Send to ComfyUI** puts a LoRA into this node.

## Node ID and API use

Node ID: `MooBoxLoraLoader`

In an API prompt the LoRAs are JSON text in the `loras` input. `name` may have a folder and extension or not.
`clipStrength` defaults to `strength`, `active` defaults to true.

```json
"2": {
  "class_type": "MooBoxLoraLoader",
  "inputs": {
    "model": ["1", 0],
    "clip": ["1", 1],
    "loras": "[{\"name\": \"styles/alpha\", \"strength\": 0.8, \"active\": true}, {\"name\": \"beta\", \"strength\": 1, \"clipStrength\": 0.5, \"active\": true}]"
  }
}
```

An entry may also hold `"words": ["..."]`; then those words are used as its trigger words instead of reading the file.
