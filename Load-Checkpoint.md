# Load Checkpoint (MooBox)

Loads a checkpoint like ComfyUI's Load Checkpoint, but the list shows a preview picture of each checkpoint and you can
search it. With MooBox LM running, a button opens a picker with folders and recent picks.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `ckpt_name` | choice (preview list) | | The checkpoint to load, from ComfyUI's `checkpoints` folders. |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model. |
| `CLIP` | CLIP | The text encoder. |
| `VAE` | VAE | The VAE. |

## How to use it

1. Click the model field. A list with a preview picture per checkpoint opens.
2. Type to filter: every word must match, folder names count. Up/Down and Enter choose, Esc closes.
3. Hover a row, or the picture in the node, to see the preview larger.
4. With MooBox LM running, the grid button opens a picker with a folder view and a flat view, search, a larger preview,
   the base model and **Recent** (kept in the browser).
5. Connect `MODEL` and `CLIP` to a [LoRA Loader](LoRA-Loader), and `VAE` to VAE Decode.

## Example

With the files `illustrious/exampleModel_v10.safetensors`, `illustrious/exampleModel_v09.safetensors` and
`sdxl/other_v10.safetensors`, typing `illu v10` keeps only `illustrious/exampleModel_v10.safetensors` (checked with the
node's own filter function). The saved value is ComfyUI's own file name, so the API prompt is the same as for
the native node:

```json
"1": {"class_type": "MooBoxCheckpointLoader", "inputs": {"ckpt_name": "illustrious/exampleModel_v10.safetensors"}}
```

## Tips and pitfalls

- The preview is the picture MooBox LM keeps for the model: next to the model file (`name.preview.png`, `name.jpg` and so
  on) or in its one-folder metadata layout. A model without a picture shows an empty frame.
- If a model's preview is a video, the list shows a still picture of it instead (`name.poster.jpeg`). Get it with
  **Tools > Fetch missing previews** in MooBox LM, or a metadata refresh: both download the still from Civitai for models
  that only have a video. MooBox LM itself keeps showing the video.
- Without MooBox LM (`MOOBOX_MANAGER=0`) the picker button is hidden; the list and its previews still work.
- Press R (Refresh) in ComfyUI to update the list after adding files.
- MooBox LM's **Show only SFW content** and **Blur mature previews** settings apply to the list and the picker; a model
  already chosen stays and runs.
- **Send to ComfyUI** on a checkpoint in MooBox LM sets this node's model.

## Works well with

- [LoRA Loader (MooBox)](LoRA-Loader), [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers)
- [Save Image Advanced (MooBox)](Save-Image-Advanced): records the checkpoint.
- [Load Diffusion Model (MooBox)](Load-Diffusion-Model) and [Load Combined (MooBox)](Load-Combined) for split model files.

## Node ID and API use

Node ID: `MooBoxCheckpointLoader`

The input name `ckpt_name` and its values are the same as for ComfyUI's Load Checkpoint.
