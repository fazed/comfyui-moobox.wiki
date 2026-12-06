# Preview Images (MooBox)

Shows the pictures of one or more inputs in one node, batches included. Click a thumbnail to enlarge it and use the arrows
to go through them.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `image0`, `image1`, ... | IMAGE | | Connect one or more pictures. A new input appears when you connect the last one (up to 100 inputs). |
| `add to assets` | boolean | off | Also list the previews in ComfyUI's assets panel. |

No outputs.

## How to use it

1. Connect the pictures you want to see, for example the base picture, the hires picture and the detailer result.
2. Run the workflow. Every picture of every input first shows as a grid of thumbnails, in input order.
3. Click a thumbnail to enlarge it. The arrow buttons step through all pictures and wrap around at the ends; the counter
   shows the position. The grid button goes back to the thumbnails.

## Example

```text
VAE Decode (base, batch of 2) --> image0
Upscale Refine                --> image1
Preview Images
```

After a run the grid shows three thumbnails: the two base pictures, then the upscaled one. A single picture is shown
directly, without the grid.

## Tips and pitfalls

- A new run starts at the first picture again.
- The previews are not stored in the workflow; they show again only after the next run.
- With **add to assets** on, the classic view also shows the pictures as ComfyUI's own preview.
- Previews go to ComfyUI's temp folder. To keep a picture, use [Save Image Advanced](Save-Image-Advanced).

## Works well with

- [Preview Image (MooBox)](Preview-Image): one input with the resolution badge.
- [Image Compare (MooBox)](Image-Compare): two pictures on top of each other.
- [Upscale Refine (MooBox)](Upscale-Refine), [Img2Img Pass (MooBox)](Img2Img-Pass)

## Node ID and API use

Node ID: `MooBoxPreviewImages`

In an API prompt the inputs are `images.image0`, `images.image1`, ... plus `add_to_assets`.
