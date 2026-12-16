# Save Image Advanced (MooBox)

Saves pictures as PNG, JPEG or WebP with the prompt, LoRAs and settings inside, so Civitai and MooBox LM can read them. It
finds that information itself by following the workflow back from the picture to the sampler, the prompt and the model.
It can also embed the ComfyUI workflow, and you can preview first and save later.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `images` | IMAGE | | The pictures to save. |
| `filename_prefix` | STRING | `ComfyUI` | File name, may contain subfolders and tokens (see below). |
| `file_format` | choice: `png`, `jpeg`, `webp` | `png` | File format. |
| `save` | boolean | on | On: save to the output folder. Off: only preview in the temp folder, with the same metadata; the **Save** button on the node saves the last run later. |
| `embed_workflow` | boolean | on | Embed the ComfyUI prompt and workflow, so dragging a PNG or WebP into ComfyUI restores the graph. ComfyUI does not read it from a JPEG. |
| `recipe_metadata` | boolean | on | Append a recipe block with LoRAs, checkpoint and generation settings (for MooBox LM recipes). |
| `add_loras_to_prompt` | boolean | off | Add `<lora:name:strength>` tags after the prompt in the A1111 parameters. |
| `save_with_metadata` | boolean | on | Advanced. Embed the A1111 parameters (and the recipe block). Off: no generation parameters in the file. |
| `counter` | boolean | on | Advanced. Add a counter to the file name. Off: a fixed name gets a `_0001` suffix when it exists, unless `overwrite` is on. |
| `overwrite` | boolean | off | Advanced. With the counter off, replace a file with the same name instead of adding a suffix. |
| `quality` | INT | 95 | Advanced. JPEG and lossy WebP quality (1 to 100). |
| `lossless_webp` | boolean | off | Advanced. Lossless WebP. |
| `webp_method` | INT | 4 | Advanced. WebP effort: 0 is fastest, 6 smallest. |
| `jpeg_subsampling` | choice: `4:4:4`, `4:2:2`, `4:2:0` | `4:4:4` | Advanced. JPEG chroma subsampling. |
| `compress_level` | INT | 4 | Advanced. PNG compression level (0 to 9). |
| `optimize_png` | boolean | off | Advanced. Smallest PNG at the cost of save time. |
| `easy_remix` | boolean | off | Advanced. Remove `<lora:...>` tags from the saved prompt and shorten embedding paths to their names. |
| `save_workflow_as_json` | boolean | off | Advanced. Also write the workflow as `<name>.json` next to the picture. |
| `caption_txt` | boolean | off | Advanced. Also write the prompt as `<name>.txt` next to the picture. |
| `additional_data` | STRING | empty | Advanced. Extra `Key: value` text added to the parameters line. |
| `positive` | STRING | | Optional, socket only. Use this prompt instead of the one found in the graph. |
| `negative` | STRING | | Optional, socket only. Use this negative prompt instead of the one found. |
| `loras` | STRING | | Optional, socket only. `<lora:name:strength>` tags that replace the LoRAs found. |
| `checkpoint` | STRING | | Optional, socket only. Checkpoint or diffusion model file name to record instead of the one found. |

| Output | Type | What it gives |
| --- | --- | --- |
| `images` | IMAGE | The same pictures, to chain further. |
| `parameters` | STRING | The A1111 parameters text that was written (without the recipe block). |

## What it reads from the graph

- **Sampler**: KSampler, KSamplerAdvanced, SamplerCustom, SamplerCustomAdvanced, an enabled
  [Img2Img Pass](Img2Img-Pass) or an [Upscale Refine](Upscale-Refine) with `refine` on. The one with the highest denoise
  counts, so hires and detailer passes do not replace the base pass. Seed, steps, CFG, sampler and scheduler always come
  from that sampler.
- **Prompt texts** through the encoders, including [Prompt Encode](Prompt-Encode), [Trigger Words](Trigger-Words),
  [Tag Prompt](Tag-Prompt), [Tag + Text Prompt](Tag-Text-Prompt), [Illustrious Tags](Illustrious-Tags) and
  [Anima Prompt](Anima-Prompt). A seed that
  comes from [Seeds](Seeds) is read as well.
- **Clip skip** from CLIP Set Last Layer.
- **LoRAs** from ComfyUI's LoRA loader, the MooBox loaders, other common loader and stacker nodes, rgthree's Power Lora
  Loader, and `<lora:name:weight>` tags in the prompt.
- **Checkpoint or diffusion model** from the loader at the start of the model chain.

Fields it cannot work out are left out. Connect `positive`, `negative`, `loras` or `checkpoint` to set them yourself.

Model hashes come from a `<model>.sha256` file, the `<model>.metadata.json` file, or are computed once and kept in
MooBox's user folder. Civitai IDs come only from the local `.metadata.json` or `.civitai.info`. Nothing is downloaded and
model folders are never written.

## How to use it

1. Connect the decoded picture to `images`.
2. Set `filename_prefix`, for example `%date%/%model%_%seed%`.
3. Choose `file_format`. Keep `png` or `webp` if you want to drag the picture back into ComfyUI.
4. Run the workflow.
5. To preview first: switch `save` off, run, and press **Save** on the node for the pictures you want to keep. They get the
   normal name and sidecar files, as if saved in that run.

## Example: file names

Tokens: `%date%`, `%date:yyyy-MM-dd%`, `%time%`, `%seed%`, `%width%`, `%height%`, `%steps%`, `%cfg%`, `%sampler%`,
`%scheduler%`, `%model%`, `%model:N%`, `%pprompt:N%`, `%nprompt:N%`, `%batch_num%`, `%counter%`, `%counter:N%`. `:N` cuts
the text to N characters.

Computed with the node's own naming functions for a picture made on 2026-05-01 at 14:30:05 with seed 123456, size
832 x 1216 and checkpoint `illustrious/exampleModel_v10.safetensors`, in an empty folder:

| `filename_prefix` | `counter` | Saved as |
| --- | --- | --- |
| `ComfyUI` | on | `ComfyUI_00001_.png` |
| `%date%/%model%_%seed%` | on | `2026-05-01/exampleModel_v10_123456_00001_.png` |
| `%date:yyyyMMdd%/img` | on | `20260501/img_00001_.png` |
| `test_%counter:3%` | on | `test_001.png` |
| `final` | off | `final.png`; if `final.png` exists: `final_0001.png`; with `overwrite` on: `final.png` is replaced |

With `ComfyUI_00007_.png` already in the folder the next one is `ComfyUI_00008_.png`. A batch of two with `counter` off
and no `%batch_num%` still gets numbers (`final_00001_.png`, `final_00002_.png`). A prefix such as `../x` is refused:
`filename_prefix must stay inside the output folder.`

## Example: metadata

For this graph (API prompt, shortened):

```text
CheckpointLoaderSimple (illustrious/exampleModel_v10.safetensors)
 -> LoRA Loader (MooBox): styles/alpha at 0.8 with trigger word "sks style"; beta switched off
 -> Prompt Encode: text "1girl, solo, smile", trigger_words from the loader, negative "lowres, bad hands"
 -> KSampler: seed 123456, 28 steps, CFG 5.5, euler_ancestral, karras, denoise 1.0
 -> VAE Decode -> Save Image Advanced (832 x 1216)
```

the node's own graph reader and formatter give these A1111 parameters (no hash files present, so no hashes):

```text
1girl, solo, smile, sks style
Negative prompt: lowres, bad hands
Steps: 28, Sampler: Euler a Karras, CFG scale: 5.5, Seed: 123456, Size: 832x1216, engine: ComfyUI, Model: exampleModel_v10, Version: ComfyUI
```

With `add_loras_to_prompt` on, a line `<lora:alpha:0.8>` follows the prompt. With `recipe_metadata` on, a
`Recipe metadata: {...}` block with the title `alpha-0.80`, the LoRA, the checkpoint and the settings is appended.

## Tips and pitfalls

- A JPEG that cannot hold all metadata drops the prompt first, then the workflow, then the parameters, and logs a warning.
  Use PNG or WebP to keep everything.
- If the graph is unusual and cannot be read, the picture is still saved, without generation parameters.
- Previews made with `save` off are gone after ComfyUI restarts.
- ComfyUI's `--disable-metadata` option also switches off the metadata of this node.
- Workflows saved before this node was renamed keep working: the node ID is still `MooBoxSaveImage`.

## Works well with

- [LoRA Loader (MooBox)](LoRA-Loader), [Prompt Encode (MooBox)](Prompt-Encode), [Seeds (MooBox)](Seeds): read for the metadata.
- [MooBox LM web UI](MooBox-LM-Web-UI): import the picture as a recipe.
- [Save Image (MooBox)](Save-Image): the simple version.

## Node ID and API use

Node ID: `MooBoxSaveImage`

An output node. Outputs: 0 `images`, 1 `parameters`. In API prompts all non-optional inputs, including the advanced ones,
must be present.
