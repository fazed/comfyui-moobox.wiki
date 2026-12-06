# Img2Img Pass (MooBox)

Reworks a picture with a sampler in one node: VAE Encode, KSampler and VAE Decode, using ComfyUI's own nodes and the same
settings as KSampler. Switch it off to pass the picture through unchanged.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `image` | IMAGE | | The picture to rework. |
| `model` | MODEL | | The model. Not evaluated when `enabled` is off. |
| `positive` | CONDITIONING | | Positive conditioning. Not evaluated when `enabled` is off. |
| `negative` | CONDITIONING | | Negative conditioning. Not evaluated when `enabled` is off. |
| `vae` | VAE | | The VAE to encode and decode. Not evaluated when `enabled` is off. |
| `seed` | INT | 0 | Sampler seed. No "control after generate": connect a seed from [Seeds](Seeds) if you want one that changes. |
| `steps` | INT | 20 | Sampler steps. |
| `cfg` | FLOAT | 8.0 | CFG scale. |
| `sampler_name` | choice | first in ComfyUI's list (`euler`) | Sampler. |
| `scheduler` | choice | first in ComfyUI's list (`simple`) | Scheduler. |
| `denoise` | FLOAT | 1.0 | How much of the picture is redrawn: 1.0 redraws everything, lower values keep more of the input. |
| `enabled` | boolean | on | Off: the picture passes through unchanged. |

| Output | Type | What it gives |
| --- | --- | --- |
| `IMAGE` | IMAGE | The reworked picture, or the input when off. |

## How to use it

1. Connect `image` (for example from VAE Decode or Load Image).
2. Connect `model`, `positive`, `negative` and `vae`.
3. Set `denoise` well below 1.0 to keep the composition.
4. Connect `IMAGE` to a preview or save node.

## Example

Typical settings, not a tested result: a second pass over a finished SDXL picture with `steps` 20, `cfg` 5.0,
`sampler_name` `dpmpp_2m`, `scheduler` `karras` and `denoise` 0.35. With `enabled` off the same workflow saves the
input picture without loading or sampling anything for this node.

```text
VAE Decode --IMAGE--> Img2Img Pass --IMAGE--> Save Image Advanced
Load Checkpoint --MODEL, VAE--> Img2Img Pass
Prompt Encode --positive, negative--> Img2Img Pass
```

## Tips and pitfalls

- The default `denoise` is 1.0, which redraws the whole picture. Lower it for a real img2img pass.
- The picture size does not change. For bigger pictures use [Upscale Refine (MooBox)](Upscale-Refine).
- [Save Image Advanced](Save-Image-Advanced) reads an enabled Img2Img Pass as a sampler. The sampler with the highest
  denoise counts as the base pass, so a low-denoise pass does not replace the base settings in the metadata.

## Works well with

- [Seeds (MooBox)](Seeds), [Prompt Encode (MooBox)](Prompt-Encode)
- [Image Switch (MooBox)](Image-Switch), [Groups Toggle (MooBox)](Groups-Toggle)
- [Image Compare (MooBox)](Image-Compare): compare before and after.

## Node ID and API use

Node ID: `MooBoxImg2ImgPass`

All inputs are required in an API prompt, including `enabled`.
