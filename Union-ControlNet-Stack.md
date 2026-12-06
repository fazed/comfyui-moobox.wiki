# Union ControlNet Stack (MooBox)

Uses one union ControlNet up to four times, for example for pose and depth at once. Each "lock" is a ControlNet type with
its own picture and strength. The result is the same as chaining ComfyUI's Set Union ControlNet Type and Apply ControlNet
nodes by hand.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `positive` | CONDITIONING | | Positive conditioning. |
| `negative` | CONDITIONING | | Negative conditioning. |
| `control_net` | CONTROL_NET | | A union ControlNet from ComfyUI's Load ControlNet Model. |
| `vae` | VAE | | Optional, as in Apply ControlNet. |
| `lock_1` ... `lock_4` | choice | `off` | The union type of this lock, or `off`. Types: `auto`, `openpose`, `depth`, `hed/pidi/scribble/ted`, `canny/lineart/anime_lineart/mlsd`, `normal`, `segment`, `tile`, `repaint`. |

Choosing a type for a lock shows its own inputs:

| Lock input | Type | Default | What it does |
| --- | --- | --- | --- |
| `image` | IMAGE | | Optional. The control picture (pose, depth map, edges). Without an image this lock does nothing. |
| `strength` | FLOAT | 1.0 | Strength, 0 to 10. 0 skips the lock. |
| `start_percent` | FLOAT | 0.0 | Where in the sampling the lock starts (0 to 1). |
| `end_percent` | FLOAT | 1.0 | Where it ends (0 to 1). |

| Output | Type | What it gives |
| --- | --- | --- |
| `positive` | CONDITIONING | Positive with all locks applied. |
| `negative` | CONDITIONING | Negative with all locks applied. |

## How to use it

1. Load a union ControlNet with ComfyUI's Load ControlNet Model and connect it to `control_net`.
2. Connect `positive` and `negative` from [Prompt Encode](Prompt-Encode).
3. Set `lock_1` to a type, for example `openpose`, and connect a pose picture to its `image`.
4. Set `lock_2` to `depth` and connect a depth map.
5. Connect the outputs to your sampler.

## Example

Typical settings, not a tested result:

| Lock | Type | `image` | `strength` | `start_percent` | `end_percent` |
| --- | --- | --- | --- | --- | --- |
| `lock_1` | `openpose` | pose picture | 0.8 | 0.0 | 0.6 |
| `lock_2` | `depth` | depth map | 0.5 | 0.0 | 1.0 |
| `lock_3` | `off` | | | | |
| `lock_4` | `off` | | | | |

```text
Prompt Encode --positive, negative--> Union ControlNet Stack --positive, negative--> KSampler
Load ControlNet Model --> control_net
```

## Tips and pitfalls

- Locks run in order 1 to 4, each on the conditioning of the one before.
- A lock with type `off`, no image, or strength 0 is skipped.
- The image stays connected when you switch types, but `off` removes it.
- A type remembers its own values while you switch types; after a reload only the chosen type's values remain.

## Works well with

- [Prompt Encode (MooBox)](Prompt-Encode)
- [Upscale Refine (MooBox)](Upscale-Refine): has its own tile lock for the same union ControlNet.
- [Two-Stage Sampler (MooBox)](Two-Stage-Sampler)

## Node ID and API use

Node ID: `MooBoxUnionControlNetStack`

The lock inputs are dynamic choices; build the API prompt by exporting a workflow with **Export (API)** in ComfyUI rather
than by hand.
