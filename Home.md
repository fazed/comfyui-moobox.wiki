# MooBox

MooBox is a custom node pack for ComfyUI. It adds two things:

1. **Nodes**: a LoRA loader where you pick trigger words with a click, prompt helpers with tag suggestions, wildcards,
   seeds, image compare, previews, samplers and image saving with metadata.
2. **MooBox LM**: a library for your models that opens inside ComfyUI (as an overlay or a sidebar panel) or in a browser tab, with
   [preset stacks](MooBox-LM-Web-UI#preset-stacks): named sets of LoRAs and trigger words you load with one node. See [MooBox LM web UI](MooBox-LM-Web-UI).

MooBox LM is on by default. You can switch it off with the environment variable `MOOBOX_MANAGER=0`, and every node keeps
working without it.

## Install in 3 steps

1. Open a terminal in ComfyUI's `custom_nodes` folder and run:

   ```bash
   git clone https://github.com/fazed/comfyui-moobox
   ```

2. Restart ComfyUI. You do not need to install anything else.
3. Add a node: all MooBox nodes are under **MooBox** in the node menu. Or click the **MooBox LM** button in the top bar
   to open the library.

Then follow [Getting Started](Getting-Started) for your first workflow.

## All nodes

The category is the folder in ComfyUI's node menu. The node ID is the name you use in API prompts (`class_type`).

| Node | Category | Node ID | What it does |
| --- | --- | --- | --- |
| [LoRA Loader (MooBox)](LoRA-Loader) | MooBox/LoRA | `MooBoxLoraLoader` | Loads any number of LoRAs and passes on their trigger words. |
| [Trigger Words (MooBox)](Trigger-Words) | MooBox/LoRA | `MooBoxTriggerWords` | Click trigger words on or off and give them a weight. |
| [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers) | MooBox/LoRA | `MooBoxLoraTriggers` | The loader and the trigger words in one node. |
| [Load LoRA Stack (MooBox)](Load-LoRA-Stack) | MooBox/LoRA | `MooBoxLoraStackLoader` | Loads a preset stack from MooBox LM: its LoRAs, strengths and the trigger words you chose. |
| [Image Compare (MooBox)](Image-Compare) | MooBox/LoRA | `MooBoxImageCompare` | Compares two pictures side by side, with a slider, blended, as a difference or blinking. |
| [Tag Prompt (MooBox)](Tag-Prompt) | MooBox/Prompt | `MooBoxTagPrompt` | Tags with suggestions; the output is tidy and has no duplicates. |
| [Tag + Text Prompt (MooBox)](Tag-Text-Prompt) | MooBox/Prompt | `MooBoxTagTextPrompt` | Tags plus a normal sentence, in the order you choose. |
| [Illustrious Tags (MooBox)](Illustrious-Tags) | MooBox/Prompt | `MooBoxIllustriousTags` | Puts tags in the order Illustrious models expect. |
| [Anima Prompt (MooBox)](Anima-Prompt) | MooBox/Prompt | `MooBoxAnimaPrompt` | A prompt for Anima: tags in the order it expects, artists as `@name`, then your sentences. |
| [Prompt Encode (MooBox)](Prompt-Encode) | MooBox/Prompt | `MooBoxPromptEncode` | Turns prompt and trigger words into positive and negative conditioning. |
| [Wildcards (MooBox)](Wildcards-Node) | MooBox/Prompt | `MooBoxWildcards` | Fills in `__name__` from your wildcard lists and picks from `{this\|that}`. |
| [Seeds (MooBox)](Seeds) | MooBox/Utility | `MooBoxSeeds` | Up to 16 seeds: fixed, counting up, counting down or random. |
| [Groups Toggle (MooBox)](Groups-Toggle) | MooBox/Utility | `MooBoxGroupsToggle` | One switch per group to bypass or mute all its nodes. |
| [Image Switch (MooBox)](Image-Switch) | MooBox/Utility | `MooBoxImageSwitch` | Passes on one of two pictures; only the chosen side runs. |
| [Img2Img Pass (MooBox)](Img2Img-Pass) | MooBox/Utility | `MooBoxImg2ImgPass` | VAE Encode, KSampler and VAE Decode in one node. |
| [Union ControlNet Stack (MooBox)](Union-ControlNet-Stack) | MooBox/Utility | `MooBoxUnionControlNetStack` | Uses one union ControlNet up to four times. |
| [Upscale Refine (MooBox)](Upscale-Refine) | MooBox/Utility | `MooBoxUpscaleRefine` | Upscales with a model and can add detail with a sampler. |
| [Krea 2 Model Sampling (MooBox)](Krea-2-Model-Sampling) | MooBox/Utility | `MooBoxKrea2ModelSampling` | Sets the sampling shift of a Krea 2 model. |
| [Two-Stage Sampler (MooBox)](Two-Stage-Sampler) | MooBox/Utility | `MooBoxTwoStageSampler` | Starts a picture with one model and finishes it with another. |
| [Preview Images (MooBox)](Preview-Images) | MooBox/Utility | `MooBoxPreviewImages` | Shows the pictures of several inputs in one node. |
| [Preview Image (MooBox)](Preview-Image) | MooBox/Utility | `MooBoxPreviewImage` | Shows a picture or a batch with its resolution. |
| [Illustrious Resolution (MooBox)](Illustrious-Resolution) | MooBox/Utility | `MooBoxIllustriousResolution` | Seven picture sizes that suit Illustrious models. |
| [Save Image Advanced (MooBox)](Save-Image-Advanced) | MooBox/Utility | `MooBoxSaveImage` | Saves PNG, JPEG or WebP with prompt, LoRAs, settings and workflow inside. |
| [Save Image (MooBox)](Save-Image) | MooBox/Utility | `MooBoxSaveImageSimple` | The simple save: metadata, but no workflow. |
| [Load Checkpoint (MooBox)](Load-Checkpoint) | MooBox/Loaders | `MooBoxCheckpointLoader` | Load Checkpoint with a searchable preview list. |
| [Load Diffusion Model (MooBox)](Load-Diffusion-Model) | MooBox/Loaders | `MooBoxDiffusionModelLoader` | Load Diffusion Model with a searchable preview list. |
| [Load Combined (MooBox)](Load-Combined) | MooBox/Loaders | `MooBoxCombinedLoader` | Diffusion model, text encoder and VAE in one node. |

## More pages

- [Getting Started](Getting-Started): your first workflow.
- [Example workflows](Example-Workflows): five step-by-step workflows that combine several nodes.
- [Trigger words and the Jobs monitor](Trigger-Words-and-the-Jobs-Monitor)
- [Tag autocomplete](Tag-Autocomplete)
- [Wildcards](Wildcards): lists, syntax and the editor in MooBox LM.
- [MooBox LM web UI](MooBox-LM-Web-UI)
- [Preset stacks](MooBox-LM-Web-UI#preset-stacks) and the [Load LoRA Stack](Load-LoRA-Stack) node
- [Troubleshooting and FAQ](Troubleshooting)

### Advanced

- [Settings and environment variables](Settings-and-Environment): the settings file and `MOOBOX_*` variables.
- [Download with aria2c](Download-with-aria2c)
- [Metadata storage](Metadata-Storage): keep model information in one folder.
- [LoRA loader in API prompts](LoRA-Loader-in-API-Prompts)
- [Convert old workflows](Convert-Old-Workflows)
- [Technical notes](Technical-Notes)

## What you need

- A recent ComfyUI with the V3 node API. MooBox follows ComfyUI 0.46.4 and its frontend 1.59.6; older versions are not tested.
- Windows, Linux or macOS. Both node looks work: Nodes 2.0 and the classic view.
- The nodes do not go online. The only exception is the tag list for the tag suggestions, and only when you click its
  download button in the settings.
