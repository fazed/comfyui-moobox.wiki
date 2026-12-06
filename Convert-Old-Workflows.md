# Convert old workflows

MooBox never changes your workflows by itself. `migrate_workflow.py` writes an updated copy and keeps your original.

## One workflow

1. Export the workflow from ComfyUI.
2. In a terminal in the MooBox folder, run:

   ```powershell
   python migrate_workflow.py "C:\path	o\workflow.json"
   ```

   On Linux or macOS: `python3 migrate_workflow.py /path/to/workflow.json`

3. Open the new file, which ends in `-moobox.json`, in ComfyUI.

## What it fixes

The LoRA Loader used to save `[loras, loader, family]`. ComfyUI restores widget values by position, so in an old workflow the
former loader value (such as `ComfyUI` or `MooBox`) lands in **family**, which is not a valid family.
`migrate_workflow.py` removes that value (also in subgraphs) and keeps the family; converting a converted file again reports 0
nodes. It writes `<name>-moobox.json` and keeps the connections and selections.

To make a `-moobox` copy of every workflow in ComfyUI's workflows folder, run this from the MooBox folder (the originals are not
touched, existing copies are skipped):

```powershell
Get-ChildItem "C:\path\to\ComfyUI\user\default\workflows" -Recurse -Filter *.json |
  Where-Object { $_.BaseName -notlike "*-moobox" -and -not (Test-Path ($_.FullName -replace '\.json$', '-moobox.json')) } |
  ForEach-Object { python migrate_workflow.py $_.FullName }
```

rgthree's Fast Groups Bypasser and Muter become **Groups Toggle** (those with a connected output are left alone), Seed becomes
**Seeds** (one seed, same value; increment and decrement of the last seed become -1) and Image Comparer becomes **Image Compare**;
rgthree nodes that were not converted are listed. A loader with a connected text or `lora_stack` input, or with a connected input
after its old loader input, is refused and needs manual conversion; nothing is written then, and an existing output file is never
overwritten. rgthree settings without a MooBox equivalent (toggle restriction, navigation, custom sort alphabet, seed range) are
listed.
