# Illustrious Resolution (MooBox)

Pick one of seven picture sizes that suit Illustrious models. The node gives width and height as numbers for an Empty
Latent Image.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `resolution` | choice | `Portrait 832 x 1216 (13:19)` | The picture size. |

| Output | Type | What it gives |
| --- | --- | --- |
| `width` | INT | Width in pixels. |
| `height` | INT | Height in pixels. |

## The sizes

Read from the node's own list:

| `resolution` | `width` | `height` |
| --- | --- | --- |
| `Square 1024 x 1024 (1:1)` | 1024 | 1024 |
| `Portrait 832 x 1216 (13:19)` | 832 | 1216 |
| `Portrait 896 x 1152 (7:9)` | 896 | 1152 |
| `Portrait 768 x 1344 (4:7)` | 768 | 1344 |
| `Landscape 1216 x 832 (19:13)` | 1216 | 832 |
| `Landscape 1152 x 896 (9:7)` | 1152 | 896 |
| `Landscape 1344 x 768 (7:4)` | 1344 | 768 |

## How to use it

1. Add the node and ComfyUI's Empty Latent Image.
2. Connect `width` and `height` to the matching inputs of Empty Latent Image.
3. Pick a size.

## Example

Choose `Landscape 1344 x 768 (7:4)`: `width` = 1344 and `height` = 768. The saved picture is 1344 x 768, and
[Save Image Advanced](Save-Image-Advanced) writes `Size: 1344x768` into its metadata.

## Tips and pitfalls

- The sizes are fixed. For other sizes type them into Empty Latent Image directly.
- The values can also feed `width` and `height` of [Krea 2 Model Sampling](Krea-2-Model-Sampling), so the shift follows
  the picture size.

## Works well with

- [Illustrious Tags (MooBox)](Illustrious-Tags)
- [LoRA Loader (MooBox)](LoRA-Loader), [Prompt Encode (MooBox)](Prompt-Encode)
- [Example workflows](Example-Workflows), workflow 1.

## Node ID and API use

Node ID: `MooBoxIllustriousResolution`

```json
"4": {"class_type": "MooBoxIllustriousResolution", "inputs": {"resolution": "Portrait 832 x 1216 (13:19)"}}
```

Outputs: 0 `width`, 1 `height`.
