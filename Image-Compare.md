# Image Compare (MooBox)

Puts two pictures on top of each other so you can compare them: switch between them, drag a slider, blend them, show
the difference, or let them blink. Handy to see what a LoRA, a seed or a setting changes.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `image0`, `image1`, ... | IMAGE | | Connect two or more pictures. A new input appears when you connect the last one (up to 100 inputs). |

No outputs. The node shows the comparison itself.

Controls in the node (not inputs): an **A** and a **B** dropdown to choose which two inputs to compare, **⇄** to swap
them, a mode choice and **ⓘ**, which explains the chosen mode.

| Mode | What you see |
| --- | --- |
| A/B | Click the image to switch between A and B. |
| Slider (default) | Drag the line: A on the left, B on the right. |
| Blend | Drag to fade B over A. The percentage is the opacity of B. |
| Difference | Orange shows where A and B differ, black where they match. |
| Blink | Switches between A and B automatically. |

## How to use it

1. Connect two pictures, for example the VAE Decode output of two KSamplers. The first two connected inputs are A and B.
2. Run the workflow.
3. Pick a mode and drag or click in the picture.

## Example

Typical settings: two KSamplers with the same prompt and seed, one model with a LoRA and one without. Connect both decoded
images, choose **Difference** and run. Orange areas are where the LoRA changed the picture.

## Tips and pitfalls

- Only the first picture of each input is compared. To step through whole batches, use
  [Preview Images (MooBox)](Preview-Images).
- The pictures are not stored in the workflow. After reloading the workflow (also after undo) they show again only after
  the next run.
- The node sits under **MooBox/LoRA** in the node menu.

## Works well with

- [Image Switch (MooBox)](Image-Switch) and [Upscale Refine (MooBox)](Upscale-Refine): compare before and after.
- [Seeds (MooBox)](Seeds): give both samplers the same seed.
- [Preview Images (MooBox)](Preview-Images): for more than two pictures.

## Node ID and API use

Node ID: `MooBoxImageCompare`

The inputs count from zero: in an API prompt they are `images.image0`, `images.image1`, and so on. The node is an output
node and returns no values.
