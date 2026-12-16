# Load Diffusion Model (MooBox)

Loads a diffusion model like ComfyUI's Load Diffusion Model, with the same searchable preview list and picker as
[Load Checkpoint (MooBox)](Load-Checkpoint).

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `unet_name` | choice (preview list) | | The model from ComfyUI's `diffusion_models` folders. |
| `weight_dtype` | choice: `default`, `fp8_e4m3fn`, `fp8_e4m3fn_fast`, `fp8_e5m2` | `default` | Advanced. Weight type, as in ComfyUI's Load Diffusion Model. |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model. |

## How to use it

1. Click the model field and pick a model from the preview list, or use the picker button (needs MooBox LM). The details
   button next to it opens the chosen model's page in MooBox LM.
2. Load the text encoder and VAE with ComfyUI's Load CLIP and Load VAE, or use [Load Combined (MooBox)](Load-Combined)
   instead.
3. Connect `MODEL` to a LoRA loader, a model sampling node or the sampler.

## Example

Typical setup for Krea 2 with the [Two-Stage Sampler](Two-Stage-Sampler): two of these nodes, one with the raw model and
one with the turbo model, each followed by [Krea 2 Model Sampling](Krea-2-Model-Sampling).

```json
"1": {"class_type": "MooBoxDiffusionModelLoader", "inputs": {"unet_name": "my_model.safetensors", "weight_dtype": "default"}}
```

## Tips and pitfalls

- The list, previews, search, picker and details button work as in [Load Checkpoint](Load-Checkpoint). This list holds every
  diffusion model; a checkpoint that has only the diffusion model is in [Load Combined](Load-Combined).
- The input names and values match ComfyUI's Load Diffusion Model, so API prompts look the same.
- The list choices come from the options of ComfyUI's own node, so the `weight_dtype` list follows your ComfyUI version.

## Works well with

- [Krea 2 Model Sampling (MooBox)](Krea-2-Model-Sampling), [Two-Stage Sampler (MooBox)](Two-Stage-Sampler)
- [LoRA Loader (MooBox)](LoRA-Loader)
- [Load Combined (MooBox)](Load-Combined)

## Node ID and API use

Node ID: `MooBoxDiffusionModelLoader`

Inputs: `unet_name`, `weight_dtype`.
