# Example Workflows

Five workflows that combine several MooBox nodes. The wiring is described as text; ComfyUI's own nodes (KSampler, Empty
Latent Image, VAE Decode, Load ControlNet Model) are named as they appear in ComfyUI.

The sampler values below are **typical settings**, not tested results: adjust them to your model. Values that come from
MooBox's own logic (sizes, prompt text, file names) were computed with the nodes' code and are marked as such.

## 1. Illustrious pipeline

A complete SDXL/Illustrious workflow with ordered tags, a LoRA and metadata in the saved picture.

```text
Load Checkpoint (MooBox) --MODEL, CLIP--> LoRA Loader + Triggers (MooBox)
LoRA Loader + Triggers --trigger_words--> Illustrious Tags (MooBox) (trigger_words)
Illustrious Tags --tags--> Prompt Encode (MooBox) (text)
LoRA Loader + Triggers --CLIP--> Prompt Encode (clip)
Illustrious Resolution (MooBox) --width, height--> Empty Latent Image
Seeds (MooBox) --seed_1--> KSampler (seed)
LoRA Loader + Triggers --MODEL--> KSampler
Prompt Encode --positive, negative--> KSampler
Empty Latent Image --> KSampler --> VAE Decode --> Save Image Advanced (MooBox)
```

Steps:

1. [Load Checkpoint (MooBox)](Load-Checkpoint): pick your Illustrious checkpoint.
2. [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): add a LoRA, for example `alpha` at 0.8, with trigger words
   `sks style` and `watercolor`; click `watercolor` off.
3. [Illustrious Tags (MooBox)](Illustrious-Tags): type `masterpiece, smile, 1girl`, `quality_tags` = `front`.
4. [Prompt Encode (MooBox)](Prompt-Encode): `negative_mode` = `text`, `negative_text` = `lowres, bad hands`.
5. [Illustrious Resolution (MooBox)](Illustrious-Resolution): `Portrait 832 x 1216 (13:19)` (the default).
6. [Seeds (MooBox)](Seeds): one row, `-1`.
7. KSampler, typical settings: 28 steps, CFG 5.5, `euler_ancestral`, `karras`, denoise 1.0.
8. [Save Image Advanced (MooBox)](Save-Image-Advanced): `filename_prefix` = `%date%/%model%_%seed%`.

Computed with the nodes' code:

- Illustrious Tags output: `masterpiece, 1girl, smile, sks style`, which is also the prompt Prompt Encode encodes.
- Empty Latent Image gets 832 x 1216.
- With checkpoint `illustrious/exampleModel_v10.safetensors`, seed 123456 and the date 2026-05-01 the file is saved as
  `2026-05-01/exampleModel_v10_123456_00001_.png`.

## 2. Hires path with Upscale Refine

Adds a hires stage after workflow 1 and lets you switch it on and off.

```text
VAE Decode --IMAGE--> Image Switch (on_false)
VAE Decode --IMAGE--> Upscale Refine --IMAGE--> Image Switch (on_true)
Image Switch --IMAGE--> Save Image Advanced (MooBox)
LoRA Loader + Triggers --MODEL--> Upscale Refine (model)
Prompt Encode --positive, negative--> Upscale Refine
Load Checkpoint --VAE--> Upscale Refine (vae)
Seeds --seed_2--> Upscale Refine (seed)
```

Steps:

1. Add [Upscale Refine (MooBox)](Upscale-Refine). Pick a 4x upscale model and keep `scale_by` 0.5: an 832 x 1216 picture
   becomes 1664 x 2432.
2. Keep `refine` on and connect model, conditioning and VAE. Typical settings: the defaults (20 steps, CFG 5.0,
   `dpmpp_2m`, `karras`, denoise 0.3).
3. Add a second row in [Seeds](Seeds) and connect `seed_2`.
4. Add [Image Switch (MooBox)](Image-Switch). With `switch` off only the base picture is made; with `switch` on the
   upscale stage runs and its result is saved.
5. Optional: connect both sides of the switch to [Image Compare (MooBox)](Image-Compare) to see the difference (this makes
   both sides run).

Save Image Advanced keeps the base KSampler's settings in the metadata, because that sampler has the highest denoise.

## 3. Two-stage sampler (Krea 2 raw + turbo)

A raw model starts the picture and a turbo model finishes it.

```text
Load Diffusion Model (MooBox) [raw]   --> Krea 2 Model Sampling (raw_dynamic, 1024 x 1024) --> Two-Stage Sampler (stage1_model)
Load Diffusion Model (MooBox) [turbo] --> Krea 2 Model Sampling (turbo_fixed)             --> Two-Stage Sampler (stage2_model)
Load CLIP --> Prompt Encode (MooBox) (negative_mode text) --positive, negative--> Two-Stage Sampler
Empty Latent Image (1024 x 1024) --> Two-Stage Sampler --LATENT--> VAE Decode --> Save Image (MooBox)
```

Steps:

1. Two [Load Diffusion Model (MooBox)](Load-Diffusion-Model) nodes: the raw and the turbo model.
2. Two [Krea 2 Model Sampling (MooBox)](Krea-2-Model-Sampling) nodes: `raw_dynamic` with 1024 x 1024 for the raw model
   (shift 0.9062, computed), `turbo_fixed` for the turbo model (shift 1.15).
3. [Prompt Encode (MooBox)](Prompt-Encode) with `negative_mode` = `text` and a real negative prompt, because the raw
   stage uses CFG 4. (Prompt Encode's tooltip suggests `zero out` for Krea 2; with the Two-Stage Sampler the raw stage
   needs a real negative, and the sampler zeroes the stage 2 negative itself at `stage2_cfg` 1.)
4. [Two-Stage Sampler (MooBox)](Two-Stage-Sampler) with its defaults: 52 raw steps at CFG 4, `handoff_percent` 16.67
   (stage 1 runs 9 of its 52 steps, computed), 12 turbo steps at CFG 1.
5. VAE Decode and [Save Image (MooBox)](Save-Image).

Set the Empty Latent Image size and the `raw_dynamic` size to the same values.

## 4. ControlNet stack

Pose and depth from one union ControlNet.

```text
Prompt Encode --positive, negative--> Union ControlNet Stack --positive, negative--> KSampler
Load ControlNet Model (union) --> Union ControlNet Stack (control_net)
Load Image (pose)  --> lock_1 image
Load Image (depth) --> lock_2 image
Load Checkpoint --VAE--> Union ControlNet Stack (vae)
```

Steps:

1. Load a union ControlNet with ComfyUI's Load ControlNet Model.
2. Add [Union ControlNet Stack (MooBox)](Union-ControlNet-Stack). Typical settings: `lock_1` = `openpose`, strength 0.8,
   end 0.6, with the pose picture; `lock_2` = `depth`, strength 0.5, with the depth map; `lock_3` and `lock_4` off.
3. Connect the outputs to the KSampler instead of Prompt Encode's outputs.
4. Optional: in a hires stage, connect the same ControlNet to [Upscale Refine](Upscale-Refine) `control_net` and set its
   `tile_strength` (advanced) above 0.

## 5. Groups Toggle to switch steps on and off

Keep one workflow with optional stages and switch them from one place.

```text
[group "Base"]      Load Checkpoint, LoRA Loader, Prompt Encode, KSampler, VAE Decode
[group "Hires"]     Upscale Refine, Preview Image
[group "Compare"]   Image Compare
Groups Toggle (action bypass, sort position)
```

Steps:

1. Put the nodes of each stage in a group with a clear title.
2. Add [Groups Toggle (MooBox)](Groups-Toggle) outside the groups. It lists one switch per group.
3. Switch "Hires" off: its nodes are bypassed and the workflow runs without them. Switch it on again to bring them back.
4. With `match_title` = `hires|compare` only those two switches are shown (the field also takes regular expressions).
5. If the hires stage feeds a save node directly, a bypassed [Upscale Refine](Upscale-Refine) passes its input picture
   through. You can also use its own `enabled` switch instead of the group.

Tips:

- Use `mute` instead of `bypass` when the nodes of a group should not pass anything on.
- For a stage inside a subgraph, switch `root graph` off to reach its groups from the main view.

## See also

- [Getting Started](Getting-Started)
- [Troubleshooting](Troubleshooting)
