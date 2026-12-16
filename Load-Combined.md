# Load Combined (MooBox)

Loads a diffusion model, a text encoder and a VAE in one node: Load Diffusion Model, Load CLIP and Load VAE together. For an
Anima model it also shows and applies the AuraFlow sampling shift.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `unet_name` | choice (preview list) | | The diffusion model, with the searchable preview list of [Load Checkpoint](Load-Checkpoint). The list also holds the checkpoints without a text encoder, shown under `checkpoints / ...`. |
| `weight_dtype` | choice | `default` | Advanced. Weight type of the diffusion model, also for a checkpoint. |
| `clip_name` | choice | | The text encoder from ComfyUI's `text_encoders` folders. |
| `type` | choice | first in ComfyUI's list | Advanced. The text encoder type, as in ComfyUI's Load CLIP. |
| `vae_name` | choice | | The VAE. |
| `device` | choice: `default`, `cpu` | `default` | Optional, advanced. Where the text encoder runs. |
| `shift` | FLOAT | 1.73 | Optional. Model Sampling AuraFlow shift. Only shown and used for Anima models. |
| `sampling` | choice: `flow`, `img_to_img_velocity` | `flow` | Optional, advanced. Model Sampling AuraFlow sampling. Only shown and used for Anima models. |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The diffusion model (with AuraFlow sampling for Anima). |
| `CLIP` | CLIP | The text encoder. |
| `VAE` | VAE | The VAE. |

## How to use it

1. Pick the diffusion model in `unet_name`. This can also be a checkpoint that has no text encoder (model only, or model
   and VAE): it is listed after the diffusion models, under `checkpoints / ...`.
2. Pick the text encoder in `clip_name` and set `type` (advanced) to match your model.
3. Pick the VAE in `vae_name`.
4. For an Anima model, `shift` appears; leave it at 1.73 or change it.
5. Optional: with MooBox LM running, the details button next to the grid button opens the chosen model's page in MooBox LM
   (also for a checkpoint). A model the library does not hold shows "Not in the MooBox library yet".
6. Connect the three outputs as you would the outputs of a checkpoint loader.

## Example

Typical settings for an Anima model, not a tested result: `unet_name` an Anima `.safetensors` file, its text encoder in
`clip_name` with the matching `type`, its VAE in `vae_name`, `shift` 1.73 and `sampling` `flow`. For a non-Anima model the
same node loads the three files and leaves the model's sampling as it is.

## Tips and pitfalls

- A checkpoint in the list is saved as `checkpoints:<name>`. Only its diffusion model is loaded; the text encoder and the
  VAE come from `clip_name` and `vae_name`, even when the checkpoint holds its own VAE. Checkpoints that have a text
  encoder, and files whose header cannot be read, are not listed: use [Load Checkpoint](Load-Checkpoint) for those.
- The grid picker lists the diffusion models only.
- Anima is recognised from the header of a `.safetensors` file when the node runs. Other file formats never get the
  AuraFlow shift.
- Because the server checks the model itself, a hidden `shift` value in a workflow or an API prompt never changes a model
  that is not Anima.
- `type` must match your text encoder, as in ComfyUI's Load CLIP.

## Works well with

- [LoRA Loader (MooBox)](LoRA-Loader) or [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers)
- [Prompt Encode (MooBox)](Prompt-Encode) with `negative_mode` = `text` (its tooltip names Anima for that mode).
- [Save Image Advanced (MooBox)](Save-Image-Advanced): records the diffusion model.

## Node ID and API use

Node ID: `MooBoxCombinedLoader`

Inputs: `unet_name`, `weight_dtype`, `clip_name`, `type`, `vae_name`, and the optional `device`, `shift`, `sampling`.

For a checkpoint, `unet_name` is `checkpoints:` followed by the name in ComfyUI's `checkpoints` list, for example
`checkpoints:anima/model_only.safetensors`. A name from the `diffusion_models` list that happens to start with
`checkpoints:` is read as that diffusion model.
