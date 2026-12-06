# Getting Started

This page builds a first workflow with MooBox nodes: a checkpoint, one LoRA with its trigger words, a prompt and a saved
picture with all settings inside. It assumes MooBox is installed (see [Home](Home)).

## What you build

```text
Load Checkpoint (MooBox) --MODEL/CLIP--> LoRA Loader + Triggers (MooBox)
LoRA Loader + Triggers --CLIP, trigger_words--> Prompt Encode (MooBox)
LoRA Loader + Triggers --MODEL--> KSampler
Prompt Encode --positive, negative--> KSampler
Illustrious Resolution (MooBox) --width, height--> Empty Latent Image --> KSampler
Seeds (MooBox) --seed_1--> KSampler
KSampler --> VAE Decode --> Save Image Advanced (MooBox)
```

KSampler, Empty Latent Image and VAE Decode are ComfyUI's own nodes.

## Steps

1. **Load the model.** Add [Load Checkpoint (MooBox)](Load-Checkpoint). Click the model field: a list with a preview picture
   per checkpoint opens. Type part of the name and press Enter.
2. **Add a LoRA.** Add [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers). Connect `MODEL` and `CLIP` from the
   checkpoint loader. In the node, type part of a LoRA name and press Enter, or click **Add** to pick from a list with
   pictures (needs MooBox LM). Set the strength.
3. **Pick trigger words.** The LoRA card shows its trigger words as pills. Click a word to switch it off or on. All word
   groups start on (`default_active` is on).
4. **Write the prompt.** Add [Prompt Encode (MooBox)](Prompt-Encode). Connect the loader's `CLIP` to `clip` and its
   `trigger_words` to `trigger_words`. Type your prompt in `text`, for example `1girl, solo, smile`, and your negative
   prompt in `negative_text`.
5. **Choose a size.** Add [Illustrious Resolution (MooBox)](Illustrious-Resolution) and ComfyUI's Empty Latent Image.
   Connect `width` and `height` to the matching inputs of Empty Latent Image.
6. **Set a seed.** Add [Seeds (MooBox)](Seeds) and connect `seed_1` to the KSampler `seed` input. The default row is `-1`,
   which means a new random seed for every run.
7. **Sample and save.** Add KSampler, VAE Decode (with the checkpoint's `VAE`) and
   [Save Image Advanced (MooBox)](Save-Image-Advanced). Connect the decoded image to `images`.
8. Press **Queue**.

## What you get

- The picture is saved in ComfyUI's output folder as `ComfyUI_00001_.png` (the default `filename_prefix` is `ComfyUI`
  and the counter is on).
- The PNG holds the prompt, negative prompt, seed, steps, CFG, sampler, size, checkpoint and LoRAs in the A1111
  `parameters` format, a recipe block for MooBox LM, and the ComfyUI workflow. Drag the PNG back into ComfyUI to restore
  the graph, or import it as a recipe in MooBox LM.
- Because Seeds replaces `-1` with the real number when the workflow is queued, the saved seed is the one that was used.

## Two nodes instead of one

You can also use [LoRA Loader (MooBox)](LoRA-Loader) with a separate [Trigger Words (MooBox)](Trigger-Words) node:

```text
LoRA Loader --trigger_words--> Trigger Words --filtered_trigger_words--> Prompt Encode (trigger_words)
```

This is the layout the README describes under "Load a LoRA in your workflow". The combined node needs no wire between the
two.

## Next

- [Example workflows](Example-Workflows) shows hires, two-stage, ControlNet and group switching setups.
- [MooBox LM web UI](MooBox-LM-Web-UI) explains how to send a LoRA from the library straight into the loader.
