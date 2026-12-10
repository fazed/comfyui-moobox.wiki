# Upscale Refine (MooBox)

Makes a picture bigger with an upscale model, and can then add detail with a sampler. It is one hires stage built from
ComfyUI's own nodes: Upscale Image (using Model), Upscale Image By, then VAE Encode, Latent Multiply, KSampler and VAE
Decode. A union ControlNet tile lock is optional.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `image` | IMAGE | | The picture to upscale. |
| `upscale` | boolean | on | Off: skips the upscale model and `scale_by`; `refine` still runs when it is on. With `refine` off too, the picture passes through unchanged. |
| `upscale_model` | choice | | An upscale model from ComfyUI's `upscale_models` folder. |
| `scale_by` | FLOAT | 0.5 | Applied after the upscale model. 0.5 turns a 4x model into 2x. |
| `upscale_method` | choice: `nearest-exact`, `bilinear`, `area`, `bicubic`, `lanczos` | `lanczos` | Method for `scale_by`. |
| `refine` | boolean | on | Off: only the model upscale and scaling run; model, conditioning, VAE and ControlNet are not evaluated. |
| `latent_multiplier` | FLOAT | 1.0 | Advanced. Latent Multiply before sampling, to compensate brightness. |
| `model` | MODEL | | Model for the refine pass. |
| `positive` | CONDITIONING | | Positive conditioning for the refine pass. |
| `negative` | CONDITIONING | | Negative conditioning for the refine pass. |
| `vae` | VAE | | VAE for the refine pass. |
| `seed` | INT | 0 | Sampler seed. |
| `steps` | INT | 20 | Sampler steps. |
| `cfg` | FLOAT | 5.0 | CFG scale. |
| `sampler_name` | choice | `dpmpp_2m` | Sampler. |
| `scheduler` | choice | `karras` | Scheduler. |
| `denoise` | FLOAT | 0.3 | How much the refine pass redraws. |
| `control_net` | CONTROL_NET | | Optional. A union ControlNet for the tile lock on the scaled picture. |
| `tile_strength` | FLOAT | 0.0 | Advanced. Strength of the tile lock; 0 means no tile lock. |
| `tile_start_percent` | FLOAT | 0.0 | Advanced. Where the tile lock starts. |
| `tile_end_percent` | FLOAT | 1.0 | Advanced. Where the tile lock ends. |

| Output | Type | What it gives |
| --- | --- | --- |
| `IMAGE` | IMAGE | The upscaled (and refined) picture. |

## How to use it

1. Connect the picture from VAE Decode to `image`.
2. Choose an `upscale_model` and set `scale_by` for the final size.
3. For a refine pass, connect `model`, `positive`, `negative` and `vae` and keep `refine` on.
4. Optional: connect a union ControlNet to `control_net` and set `tile_strength` above 0 (advanced inputs) to keep the
   picture closer to the original during the refine pass.
5. Connect `IMAGE` to a save or preview node.

## Example

The final size is the input size times the model's factor times `scale_by`:

| Input size | Upscale model | `scale_by` | Output size |
| --- | --- | --- | --- |
| 832 x 1216 | a 4x model | 0.5 | 1664 x 2432 |
| 832 x 1216 | a 4x model | 0.375 | 1248 x 1824 |
| 1024 x 1024 | a 2x model | 1.0 | 2048 x 2048 |

Typical settings for the refine pass, not a tested result: the defaults (`steps` 20, `cfg` 5.0, `dpmpp_2m`, `karras`,
`denoise` 0.3) with the same model and prompt as the base picture.

## Tips and pitfalls

- Inputs a setting does not use are not evaluated: with `upscale` off the upscale model is not loaded, with `refine` off the model,
  conditioning, VAE and ControlNet are skipped.
- `upscale` replaced `enabled` in 0.3.0, in the same place, so saved values do not shift. A node saved with `enabled` off now has
  `upscale` off and still refines: switch `refine` off as well, or bypass the node. A prompt sent through the API must send
  `upscale` instead of `enabled`. The [converter](Convert-Old-Workflows) fills `upscale` with the old `enabled` value too.
- The tile lock needs both a connected `control_net` and `tile_strength` above 0. With only one of them it is skipped
  without an error.
- The tile lock is ComfyUI's Set Union ControlNet Type `tile` plus Apply ControlNet on the scaled picture, applied to the
  conditioning before sampling.
- [Save Image Advanced](Save-Image-Advanced) reads Upscale Refine with `refine` on as a sampler. Its low denoise keeps the
  base sampler's settings in the metadata.

## Works well with

- [Image Switch (MooBox)](Image-Switch) or [Groups Toggle (MooBox)](Groups-Toggle): turn the hires stage on and off.
- [Union ControlNet Stack (MooBox)](Union-ControlNet-Stack): uses the same union ControlNet.
- [Image Compare (MooBox)](Image-Compare): compare before and after.
- [Example workflows](Example-Workflows), workflow 2.

## Node ID and API use

Node ID: `MooBoxUpscaleRefine`

All inputs except `control_net` are required in an API prompt, also the advanced ones.
