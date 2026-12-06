# Save Image (MooBox)

The simple version of [Save Image Advanced (MooBox)](Save-Image-Advanced). It saves the prompt, LoRAs and settings inside
the picture, but not the ComfyUI workflow.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `images` | IMAGE | | The pictures to save. |
| `filename_prefix` | STRING | `ComfyUI` | File name, may contain subfolders and the same tokens as the advanced node. |
| `file_format` | choice: `png`, `jpeg`, `webp` | `png` | File format. Each format shows only its own options. |
| `compress_level` | INT | 4 | With `png`: compression level (0 to 9). |
| `quality` | INT | 95 | With `jpeg`, and with `webp` while `lossless_webp` is off: quality (1 to 100). |
| `jpeg_subsampling` | choice: `4:4:4`, `4:2:2`, `4:2:0` | `4:4:4` | With `jpeg`: chroma subsampling. |
| `lossless_webp` | choice: `off`, `on` | `off` | With `webp`: lossless. `quality` is hidden while this is on. |
| `webp_method` | INT | 4 | With `webp`: effort, 0 is fastest, 6 smallest. |

No outputs.

## What it always does

These settings are fixed (the advanced node lets you change them):

| Setting | Value |
| --- | --- |
| Save to the output folder | yes |
| Counter in the file name | yes |
| A1111 parameters | yes |
| `<lora:...>` tags after the prompt in the parameters | yes |
| Recipe block | yes |
| Embed the ComfyUI workflow | no |
| Sidecar `.txt` or `.json` files | no |
| Overrides (`positive`, `negative`, `loras`, `checkpoint`) | not available |

## How to use it

1. Connect the decoded picture to `images`.
2. Set `filename_prefix` and `file_format`.
3. Run the workflow.

## Example

With the same graph as in the metadata example of [Save Image Advanced](Save-Image-Advanced), this node saves
`ComfyUI_00001_.png` with these parameters, computed with the shared formatter (LoRA tags on, as this node always does):

```text
1girl, solo, smile, sks style
<lora:alpha:0.8>
Negative prompt: lowres, bad hands
Steps: 28, Sampler: Euler a Karras, CFG scale: 5.5, Seed: 123456, Size: 832x1216, engine: ComfyUI, Model: exampleModel_v10, Version: ComfyUI
```

followed by the recipe block.

## Tips and pitfalls

- Dragging its PNG or WebP into ComfyUI does not restore the graph, because the workflow is not embedded. Use the advanced
  node for that.
- A format keeps its values while you switch back and forth; after a reload only the chosen format's values remain.
- The defaults match the advanced node.

## Works well with

- [Save Image Advanced (MooBox)](Save-Image-Advanced)
- [LoRA Loader (MooBox)](LoRA-Loader), [Prompt Encode (MooBox)](Prompt-Encode)
- [MooBox LM web UI](MooBox-LM-Web-UI): import the picture as a recipe.

## Node ID and API use

Node ID: `MooBoxSaveImageSimple`

`file_format` is a dynamic choice with nested options; build the API prompt by exporting a workflow with **Export (API)**
in ComfyUI rather than by hand.
