# Image Switch (MooBox)

Passes on one of two pictures, depending on a switch. Only the chosen side is made: the nodes that feed the other side
do not run.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `switch` | boolean | off | Off: pass on `on_false`. On: pass on `on_true`. |
| `on_false` | IMAGE | | Optional. The picture used when `switch` is off. Only evaluated when chosen. |
| `on_true` | IMAGE | | Optional. The picture used when `switch` is on. Only evaluated when chosen. |

| Output | Type | What it gives |
| --- | --- | --- |
| `IMAGE` | IMAGE | The chosen picture. |

## How to use it

1. Connect the plain picture (for example the base VAE Decode) to `on_false`.
2. Connect the extra step (for example [Upscale Refine](Upscale-Refine)) to `on_true`.
3. Connect `IMAGE` to your save or preview node.
4. Flip `switch` to choose. With `switch` off, the upscale branch does not run at all.

## Example

```text
VAE Decode --> on_false
VAE Decode --> Upscale Refine --> on_true
Image Switch --IMAGE--> Save Image (MooBox)
```

| `switch` | What runs | What is saved |
| --- | --- | --- |
| off | only the base picture | the base picture |
| on | base picture and Upscale Refine | the upscaled picture |

## Tips and pitfalls

- The side that is not chosen need not be connected.
- If the chosen side is not connected, the run stops with a clear error, for example
  `Image Switch: switch is on but on_true is not connected.`
- Unlike ComfyUI's own If/Else switch, the types are fixed to IMAGE, so running the workflow does not change the saved
  workflow.

## Works well with

- [Upscale Refine (MooBox)](Upscale-Refine), [Img2Img Pass (MooBox)](Img2Img-Pass)
- [Image Compare (MooBox)](Image-Compare) to compare both sides.
- [Groups Toggle (MooBox)](Groups-Toggle) to switch whole groups instead.

## Node ID and API use

Node ID: `MooBoxImageSwitch`

```json
"20": {"class_type": "MooBoxImageSwitch", "inputs": {"switch": true, "on_false": ["9", 0], "on_true": ["15", 0]}}
```
