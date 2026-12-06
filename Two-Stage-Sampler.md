# Two-Stage Sampler (MooBox)

Starts a picture with one model and finishes it with another, for example a slow raw model for the first steps and a fast
turbo model for the rest. Both models share one noise schedule: stage 1 runs part of its steps, then stage 2 takes over at
the same noise level. Based on Auryg's Krea 2 Two-Stage Sampler.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `stage1_model` | MODEL | | The model for the first part (for example a raw model). |
| `stage2_model` | MODEL | | The model that finishes (for example a turbo model). |
| `positive` | CONDITIONING | | Positive conditioning. |
| `negative` | CONDITIONING | | Negative conditioning. |
| `latent_image` | LATENT | | The starting latent, for example from Empty Latent Image. |
| `seed` | INT | 0 | Noise seed, with "control after generate". |
| `handoff_percent` | FLOAT | 16.67 | Share of the stage 1 steps that stage 1 runs. 0: stage 2 does everything. 100: stage 1 does everything. |
| `stage1_steps` | INT | 52 | Steps of the stage 1 schedule. |
| `stage1_cfg` | FLOAT | 4.0 | CFG of stage 1. |
| `stage1_sampler_name` | choice | `euler` | Sampler of stage 1. |
| `stage1_scheduler` | choice | `simple` | Scheduler of stage 1. |
| `stage2_steps` | INT | 12 | Steps of the stage 2 schedule. |
| `stage2_cfg` | FLOAT | 1.0 | CFG of stage 2. |
| `stage2_sampler_name` | choice | `euler` | Sampler of stage 2. |
| `stage2_scheduler` | choice | `simple` | Scheduler of stage 2. |
| `upscale_by` | FLOAT | 1.0 | Resizes the latent between the stages. Above or below 1, stage 1 ends fully denoised and stage 2 adds fresh noise. |
| `upscale_method` | choice: `nearest-exact`, `bilinear`, `area`, `bicubic`, `bislerp` | `bislerp` | Method for `upscale_by`. |
| `stage2_positive` | CONDITIONING | | Optional. Defaults to `positive`. |
| `stage2_negative` | CONDITIONING | | Optional. Defaults to `negative`. |

| Output | Type | What it gives |
| --- | --- | --- |
| `LATENT` | LATENT | The finished latent. Decode it with VAE Decode. |

## How to use it

1. Load both models. For Krea 2, put a [Krea 2 Model Sampling](Krea-2-Model-Sampling) node in front of each model input:
   `raw_dynamic` with the sampling size for the raw model, `turbo_fixed` for the turbo model.
2. Connect `positive` and `negative` from [Prompt Encode](Prompt-Encode). Give the raw stage a real negative prompt.
3. Connect an Empty Latent Image to `latent_image`.
4. Set `handoff_percent` and the steps of each stage.
5. Decode `LATENT` with VAE Decode.

## Example

Stage 1 stops at step `round(stage1_steps x handoff_percent / 100)`, at least 1 and at most `stage1_steps - 1`. Stage 2
starts at the step of its own schedule whose noise level is nearest to that point. Computed with the node's own rule:

| `stage1_steps` | `handoff_percent` | Stage 1 runs |
| --- | --- | --- |
| 52 | 16.67 (default) | 9 of 52 steps |
| 52 | 50 | 26 of 52 steps |
| 20 | 25 | 5 of 20 steps |

How many stage 2 steps follow depends on the stage 2 model's schedule, so it is not listed here.

Typical settings: the defaults (52 raw steps at CFG 4, handoff 16.67, 12 turbo steps at CFG 1, `euler` / `simple`).

```text
Load Diffusion Model (raw)   --> Krea 2 Model Sampling (raw_dynamic) --> stage1_model
Load Diffusion Model (turbo) --> Krea 2 Model Sampling (turbo_fixed) --> stage2_model
Prompt Encode --positive, negative--> Two-Stage Sampler --LATENT--> VAE Decode
```

## Tips and pitfalls

- At `stage2_cfg` 1 the stage 2 negative is zeroed. The raw stage still uses your negative, so give it a real negative
  prompt: a zeroed negative at CFG 4 makes its output grainy.
- `handoff_percent` 0 runs only stage 2 (with the resize first, if `upscale_by` is not 1); 100 runs only stage 1.
- If stage 2 has no step for the chosen handoff, the run stops with
  `Stage 2 has no step for this handoff; use more stage 2 steps or move the handoff.`
- The sigmas come from KSampler and sampling runs through Sampler Custom. A model that needs a special sampling setup
  needs a model sampling node in front of its input.
- The extra schedulers that MooBox adds to ComfyUI's list (see [Troubleshooting](Troubleshooting)) can be chosen here too.

## Works well with

- [Krea 2 Model Sampling (MooBox)](Krea-2-Model-Sampling)
- [Load Diffusion Model (MooBox)](Load-Diffusion-Model)
- [Prompt Encode (MooBox)](Prompt-Encode), [Seeds (MooBox)](Seeds)
- [Example workflows](Example-Workflows), workflow 3.

## Node ID and API use

Node ID: `MooBoxTwoStageSampler`

All inputs except `stage2_positive` and `stage2_negative` are required in an API prompt.
