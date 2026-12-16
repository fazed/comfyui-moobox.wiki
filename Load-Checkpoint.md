# Load Checkpoint (MooBox)

Loads a checkpoint like ComfyUI's Load Checkpoint, but the list shows a preview picture of each checkpoint and you can
search it. With MooBox LM running, a button opens a picker with folders and recent picks, and another opens the chosen
model's page in MooBox LM. The list holds only checkpoints that bring a text encoder and a VAE.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `ckpt_name` | choice (preview list) | | The checkpoint to load, from ComfyUI's `checkpoints` folders. Only checkpoints with a text encoder and a VAE are listed. |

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
5. With MooBox LM running, the details button next to the grid button opens the chosen checkpoint's page in MooBox LM. A
   checkpoint the library does not hold yet shows "Not in the MooBox library yet". See
   [Links to MooBox LM](MooBox-LM-Web-UI#open-it) for where the page opens.
6. Connect `MODEL` and `CLIP` to a [LoRA Loader](LoRA-Loader), and `VAE` to VAE Decode.

## Example

With the files `illustrious/exampleModel_v10.safetensors`, `illustrious/exampleModel_v09.safetensors` and
`sdxl/other_v10.safetensors`, typing `illu v10` keeps only `illustrious/exampleModel_v10.safetensors` (checked with the
node's own filter function). The saved value is ComfyUI's own file name, so the API prompt is the same as for
the native node:

```json
"1": {"class_type": "MooBoxCheckpointLoader", "inputs": {"ckpt_name": "illustrious/exampleModel_v10.safetensors"}}
```

## Tips and pitfalls

- A checkpoint is listed when the header of its `.safetensors` file shows a text encoder and a VAE. Files whose header
  cannot be read, such as `.ckpt`, are listed too. A checkpoint without them (most Anima files hold only the diffusion
  model) is not listed here: use [Load Combined (MooBox)](Load-Combined), or ComfyUI's own Load Checkpoint.
- A workflow saved with such a checkpoint shows "Incomplete checkpoint" on the node. The tooltip gives the reason, for
  example "No text encoder or VAE: use the native Load Checkpoint", and the workflow does not pass validation until you
  choose another model.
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
- [Load Diffusion Model (MooBox)](Load-Diffusion-Model) and [Load Combined (MooBox)](Load-Combined) for split model files,
  and for checkpoints that hold only the diffusion model.

## Node ID and API use

Node ID: `MooBoxCheckpointLoader`

The input name `ckpt_name` and its values are the same as for ComfyUI's Load Checkpoint, but the list leaves out the
checkpoints without a text encoder or a VAE.
