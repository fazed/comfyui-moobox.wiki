# Preview Image (MooBox)

Shows a picture, or a whole batch, in the node with its resolution. It works like ComfyUI's Preview Image, with a grid and
arrows for batches.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `images` | IMAGE | | The picture or batch to show. |
| `add to assets` | boolean | off | Also list the previews in ComfyUI's assets panel. |

No outputs.

## How to use it

1. Connect a picture or a batch, for example from a detailer.
2. Run the workflow.
3. A batch first shows as a grid of thumbnails. Click one to enlarge it, use the arrow buttons to step through the batch
   and the grid button to go back. A single picture is shown directly, without buttons.

## Example

A batch of four 832 x 1216 pictures from VAE Decode shows four thumbnails. Clicking the second one enlarges it with a
badge `832 × 1216` on the picture; the right arrow goes to the third.

## Tips and pitfalls

- Previews go to ComfyUI's temp folder and are not stored in the workflow.
- For several inputs in one node use [Preview Images (MooBox)](Preview-Images).

## Works well with

- [Illustrious Resolution (MooBox)](Illustrious-Resolution): check the size you picked.
- [Save Image Advanced (MooBox)](Save-Image-Advanced) with `save` off, to preview first and save later.
- [Preview Images (MooBox)](Preview-Images)

## Node ID and API use

Node ID: `MooBoxPreviewImage`

Inputs: `images` and `add_to_assets`.
