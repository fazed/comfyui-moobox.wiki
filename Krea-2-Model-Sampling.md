# Krea 2 Model Sampling (MooBox)

Sets the sampling shift of a Krea 2 model. A raw model needs a shift that follows the picture size, a turbo model uses a
fixed shift, or you type your own value.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `model` | MODEL | | A Krea 2 model. |
| `sampling_mode` | choice: `raw_dynamic`, `turbo_fixed`, `manual` | `raw_dynamic` | How the shift is chosen. Only the fields of the chosen mode are shown. |
| `width` | INT | 1024 | With `raw_dynamic`: the picture width (16 to 16384, steps of 8). |
| `height` | INT | 1024 | With `raw_dynamic`: the picture height (16 to 16384, steps of 8). |
| `manual_shift` | FLOAT | 1.15 | With `manual`: the shift to use. |

| Output | Type | What it gives |
| --- | --- | --- |
| `MODEL` | MODEL | The model with the new sampling shift. |

## How to use it

1. Put the node between the model loader and the sampler.
2. For a raw model choose `raw_dynamic` and set `width` and `height` to the size you sample at.
3. For a turbo model choose `turbo_fixed`.
4. In front of the [Two-Stage Sampler](Two-Stage-Sampler): one node per model input, `raw_dynamic` with the sampling size
   for the raw model and `turbo_fixed` for the turbo model.

## Example

`raw_dynamic` counts image tokens as `ceil(width / 16) x ceil(height / 16)` and maps 256 tokens to shift 0.5 and 6400
tokens to shift 1.15 on a straight line. Computed with the node's own function (rounded to 4 decimals):

| Mode | Size | Shift |
| --- | --- | --- |
| `raw_dynamic` | 256 x 256 | 0.5 |
| `raw_dynamic` | 512 x 512 | 0.5813 |
| `raw_dynamic` | 832 x 1216 | 0.891 |
| `raw_dynamic` | 1024 x 1024 | 0.9062 |
| `raw_dynamic` | 1280 x 1280 | 1.15 |
| `raw_dynamic` | 1536 x 1536 | 1.4479 |
| `turbo_fixed` | any | 1.15 |
| `manual` with `manual_shift` 1.3 | any | 1.3 |

## Tips and pitfalls

- The line is not capped: above 6400 tokens (larger than 1280 x 1280) the shift goes above 1.15, and below 256 tokens it
  goes below 0.5.
- Set `width` and `height` to the size the model actually samples at. With a resize between stages in the
  [Two-Stage Sampler](Two-Stage-Sampler), that is the stage 1 size for the raw model.
- The node is meant for Krea 2 models. It replaces the model's sampling object with a flow sampling with this shift.

## Works well with

- [Two-Stage Sampler (MooBox)](Two-Stage-Sampler): one Krea 2 Model Sampling per model input.
- [Load Diffusion Model (MooBox)](Load-Diffusion-Model) as the model source.
- [Prompt Encode (MooBox)](Prompt-Encode) with `negative_mode` = `zero out`.

## Node ID and API use

Node ID: `MooBoxKrea2ModelSampling`

`sampling_mode` is a dynamic choice; build the API prompt by exporting a workflow with **Export (API)** in ComfyUI rather
than by hand.
