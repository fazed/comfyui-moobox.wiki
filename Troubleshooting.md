# Troubleshooting and FAQ

## When something goes wrong

**There is no MooBox LM button, or you see "MooBox LM is not running".**
MooBox LM is switched off or did not start. Check that the environment variable `MOOBOX_MANAGER` is not set to `0`,
restart ComfyUI and look for an error about `comfyui-moobox` in the ComfyUI window. With the classic menu
(`Comfy.UseNewMenu` = Disabled) the button, with its arrow, sits in the floating menu.

**The MooBox LM overlay or sidebar panel stays empty.**
Behind a reverse proxy, the proxy may forbid pages in a frame (`X-Frame-Options: DENY` or a `frame-ancestors 'none'` policy). Allow the same origin there,
or set **Settings > MooBox > MooBox LM > The MooBox LM button opens** to **New tab**. The links to MooBox LM on nodes follow that setting too.

**"No LoRA node found in an open ComfyUI workflow".**
Open a workflow with a [LoRA Loader (MooBox)](LoRA-Loader) that is not bypassed. Click into its tab and send again. Or use
**Copy LoRA syntax** instead.

**A model or folder is missing.**
Check your folders in MooBox LM's Settings, then press **Refresh**. An extra folder is picked up when you save it; MooBox LM
lists its models, but ComfyUI's own loader nodes do not look in it. If the list still looks wrong, use **Diagnostics** to repair it.

**A checkpoint is missing from Load Checkpoint (MooBox).**
The list holds only checkpoints whose header shows a text encoder and a VAE, because without them the node would pass on
`None` and the next node fails with "clip input is invalid: None". A file that holds only the diffusion model (most Anima
files) is listed in [Load Combined (MooBox)](Load-Combined) instead, or load it with ComfyUI's own Load Checkpoint. A
workflow saved with such a checkpoint shows "Incomplete checkpoint" on the node; the tooltip names what is missing.

**"Host not allowed" when you open ComfyUI through a web address with a name.**
MooBox LM only answers to addresses it trusts. Add that name with the environment variable `MOOBOX_ALLOWED_HOSTS`
(comma separated) or the `allowed_hosts` key in `ComfyUI/user/moobox/settings.json`.

**A LoRA name fits several files.**
ComfyUI refuses to run and lists them, for example
`LoRA 'gamma' is ambiguous, use a folder-qualified name: chars/gamma.safetensors, old/gamma.safetensors`. Pick the right
file in the loader; the folder shows which one is which.

**The Wildcards node leaves `__name__` as it is.**
That list is not switched on in MooBox LM, or MooBox LM is off. See [Wildcards](Wildcards).

**MooBox LM shows a page about building.**
Some files are missing. Download MooBox again.

**Thumbnails are missing.**
Select the models and choose **Fetch missing previews** from the selection menu, or use **Tools > Fetch missing previews**
for the whole library. It downloads only the thumbnails of models linked to Civitai; names and other metadata stay as
they are.

**The LoRA loader shows a strange "family" value in an old workflow.**
The loader used to save `[loras, loader, family]`, so in a workflow from before the change the old loader value lands in
**family**. Export the workflow and run, in the MooBox folder:

```bash
python migrate_workflow.py path/to/workflow.json
```

It writes a new file ending in `-moobox.json` and never changes the original. It also swaps rgthree's Fast Groups
Bypasser/Muter for [Groups Toggle](Groups-Toggle), Seed for [Seeds](Seeds) and Image Comparer for
[Image Compare](Image-Compare). See the README section "Convert old workflows" for the details.

**Image Switch stops with "switch is on but on_true is not connected".**
The chosen side of [Image Switch](Image-Switch) has no wire. Connect it or flip the switch.

**Two-Stage Sampler stops with "Stage 2 has no step for this handoff".**
Use more `stage2_steps` or move `handoff_percent`. See [Two-Stage Sampler](Two-Stage-Sampler).

**My JPEG has no workflow in it.**
ComfyUI does not read a workflow from a JPEG, and a JPEG that cannot hold all metadata drops the prompt and workflow
first. Save as PNG or WebP. See [Save Image Advanced](Save-Image-Advanced).

## FAQ

**Do the nodes work without MooBox LM?**
Yes. Set `MOOBOX_MANAGER=0` before starting ComfyUI to switch MooBox LM off. The buttons and links that need it are
hidden, the loaders keep their preview lists, and the Wildcards node passes its text through unchanged.

**Do the nodes go online?**
No. The only exception is the tag list download, and only when you click **Download from URL** in the tag autocomplete
settings. MooBox LM only goes online when you ask for something (a look-up, a download) or switch on a setting that does
so. It sends no usage data.

**Does MooBox change my workflows or model files?**
No. Workflows are never converted automatically; `migrate_workflow.py` writes a new file. The nodes never write to model
files.

**Where do the extra schedulers come from?**
When MooBox loads, it adds these schedulers to ComfyUI's scheduler list if they are not there yet: `bong_tangent`,
`beta57`, `ays`, `ays+`, `ays_30`, `ays_30+`, `gits` and `beta_1_1`. They show up in every sampler's scheduler list,
including KSampler and the MooBox sampler nodes.

**Which ComfyUI version do I need?**
A recent ComfyUI with the V3 node API, including `DynamicCombo` and `Autogrow` inputs. MooBox follows ComfyUI 0.46.4 and
its frontend 1.59.6; older versions are not tested.

**Can I use the nodes from the API?**
Yes. Every node page lists its node ID. The [LoRA Loader](LoRA-Loader) page shows the JSON format of the `loras` input.
For nodes with dynamic inputs (Union ControlNet Stack, Krea 2 Model Sampling, Save Image), export a workflow with
**Export (API)** in ComfyUI to get the exact format.

## See also

- [Getting Started](Getting-Started)
- [MooBox LM web UI](MooBox-LM-Web-UI)
