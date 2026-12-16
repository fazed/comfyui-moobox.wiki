# MooBox LM Web UI

MooBox LM is the model library that comes with MooBox. It opens inside ComfyUI, or in a browser tab of its own, and shows your LoRAs, checkpoints
and embeddings with their pictures. You can find and download new models, keep recipes and wildcard lists, and send a
model into your ComfyUI workflow with one click.

![MooBox LM showing a library of LoRAs with the base model quick filter and the quick view panel](https://raw.githubusercontent.com/fazed/comfyui-moobox/master/docs/screenshots/lm-ui.png)

The models and pictures in this screenshot are credited in the [README](https://github.com/fazed/comfyui-moobox#readme).

## Open it

- Click the **MooBox LM** button (the box logo) in ComfyUI's top bar. It opens MooBox LM as an **overlay** on top of the canvas. The arrow next to the button
  lets you pick **Overlay on the canvas**, **Sidebar panel** or **New browser tab** each time and marks the one the button uses, or
- open the **MooBox LM** tab in ComfyUI's sidebar for the compact layout next to the canvas; drag the edge of the sidebar to make it wider, or
- type your ComfyUI address followed by `/lm-ui/`, for example `http://127.0.0.1:8188/lm-ui/`.

The overlay closes with its close button, a click next to it, or the button again. Escape closes it while the overlay itself has the focus; inside MooBox LM,
Escape belongs to its own dialogs. Opening a workflow from the Workflows page closes the overlay so you see the workflow. **Open in a browser tab** (in the status bar,
or under **More** in the compact layout) opens the current page in a tab of its own.

Overlay and sidebar panel show the same MooBox LM, and closing one keeps it as you left it: the page, the search text, the filters, the place you scrolled to and
an open dialog are there again when you open the overlay or the panel the next time, also when you switch from one to the other. While it is closed it stays in memory and asks the
server nothing. To start on the first page every time instead, set **Settings > MooBox > MooBox LM > When the overlay or sidebar panel opens again** to
**Start on the home page**; MooBox LM is then closed together with its panel. After a reload of the ComfyUI tab, and in a browser that cannot move a frame without reloading
it, MooBox LM opens on the page you last had open.

To change what the button does, go to **Settings > MooBox > MooBox LM > The MooBox LM button opens** and choose **Overlay**, **Sidebar** or **New tab**.
Links to MooBox LM on nodes follow the same setting: a model's details button and **Full details** in the loaders' picker, a LoRA's **Manager** and **Full details**
in the [LoRA Loader](LoRA-Loader), and **Edit** in [Load LoRA Stack](Load-LoRA-Stack). They open the overlay or the sidebar panel on that page, or a browser tab, and
the ComfyUI tab itself is not changed. A middle click, or a Ctrl or Cmd click, always gives a browser tab. Following such a link replaces what MooBox LM had open, so the
page, search and dialogs that were kept are gone. The commands **Toggle MooBox LM overlay** and **Open MooBox LM in a new browser tab** can be given a key in ComfyUI's keybinding settings.

It starts on your LoRAs. The first time, it shows the folders it found and asks where to keep model information: next to
your models, or in one folder. Then press **Start scan**.

MooBox LM is on by default; `MOOBOX_MANAGER=0` switches it off.

## A short tour

The icon bar on the left holds the pages you use most: your libraries, Preset Stacks, Tag Explorer, Updates and Downloads, then the send tray (it shows up once you have put something in it), Search, Appearance, Settings and Activity. Statistics, Assistant, Diagnostics and Help are in the **More** menu at the bottom of the bar. Hover an icon to see its name. On a phone, everything is in the **More** button of the bottom bar.

| Page | Address | What it is for |
| --- | --- | --- |
| LoRAs | `/lm-ui/loras` | Browse and manage your LoRAs, and send them to ComfyUI. |
| Checkpoints | `/lm-ui/checkpoints` | Your checkpoints and diffusion models. |
| Embeddings | `/lm-ui/embeddings` | Your embeddings (textual inversions). |
| Other models | `/lm-ui/other` | VAE, upscalers, text encoders, CLIP vision and ControlNet models. Switch on in Settings. |
| Workflows | `/lm-ui/workflows` | Your saved ComfyUI workflows: open them in ComfyUI and save changes back. Switch on in Settings. |
| Wildcards | `/lm-ui/wildcards` | Your wildcard lists: import, edit or create them and switch them on or off. Switch on in Settings. |
| Recipes | `/lm-ui/recipes` | Pictures with the LoRAs and settings that made them. |
| Preset Stacks | `/lm-ui/stacks` | Named sets of LoRAs with their strengths and trigger word choices. Send a whole set to a loader or use it with [Load LoRA Stack](Load-LoRA-Stack). |
| Tag Explorer | `/lm-ui/tags` | Find Danbooru tags by describing them, and send them to a prompt or tag node. See [Tags](#tags). |
| Search | `/lm-ui/search` | Search results from all your models and recipes. Press `/` anywhere to search. |
| Downloads | `/lm-ui/downloads` | Your downloads: pause, resume or cancel them. |
| Updates | `/lm-ui/updates` | Newer versions on Civitai of models you have. The line under the title says when the most recent check ran. |
| Settings | `/lm-ui/settings` | All settings, backups, where model information is kept, and About. |
| Statistics | `/lm-ui/stats` | How many models you have and which ones you use most. In the **More** menu. |
| Assistant | `/lm-ui/assistant` | Chat with an AI service you set up about your library (optional). In the **More** menu. |
| Diagnostics | `/lm-ui/doctor` | Check your setup, repair the model list, make a support file. In the **More** menu. |

### The library pages

- Cards or a list, browse by folder, filter by base model or tag, sort by name, date, size or how often you use a model.
- A row of **base model** chips (with the number of models each) sits above the grid. Click one to filter; the rest are
  under **More**. Switch the row off in **View**.
- Turn on **Quick view** (the last button in the toolbar, next to the panel it opens) and click a model to see its picture, base model, folder, size and usage next to the list. Open
  the full details to change its name, base model, tags, notes or picture.
- In a long list, a round **Back to top** button appears at the bottom right once you have scrolled past one screen.
- Move, rename and delete models. A delete can be undone.
- The bar at the bottom shows a running scan, how many models you see, your selection and your downloads. **NSFW shown**
  in that bar hides models with a mature Civitai rating.

### Messages and Activity

MooBox LM tells you what happened with small messages at the bottom of the page. They all have the same width and there are three kinds:

- **Short confirmations**, like "Copied", go away after a few seconds and are not kept.
- **Results**, like "Model deleted", stay a little longer. A message with **Undo** stays as long as the undo works.
- **Problems** (errors and warnings) stay until you close them. The **Activity** button in the icon bar then shows a red dot until you open it.

A long task, such as fetching previews, shows as one message with a progress bar and a **Cancel** button, and turns into the result when it is done. The same message twice shows once with a count, like "x3".

**Activity** lists what is running or just finished, then this session's messages, then the history of moves, renames and deletes. **Clear finished** removes the finished tasks and **Clear messages** empties the list of messages. The messages are only kept while the page is open.

### Send to ComfyUI

1. Open your workflow in ComfyUI with a [LoRA Loader (MooBox)](LoRA-Loader) (or
   [LoRA Loader + Triggers](LoRA-Loader-Triggers)) in it, and click into that tab once.
2. In MooBox LM, click **Send to ComfyUI** on a LoRA. It is added to the loader; if it was already there it is switched on
   with the new strength. Shift+click replaces all LoRAs in the loader.

A checkpoint, VAE or upscaler goes into the matching loader node, such as [Load Checkpoint (MooBox)](Load-Checkpoint). An
embedding goes into your prompt. Tags from the Tags page go into the tag field of a tag node or a text node (see [Tags](#tags)). To send prompts to one of your own text nodes, right-click it in ComfyUI and choose
**Mark as > Send Prompt Target**. **Copy LoRA syntax** copies text like `<lora:my_style:0.8>`.

### Recipes

A recipe is a picture together with how it was made. Pictures saved with
[Save Image Advanced (MooBox)](Save-Image-Advanced) or [Save Image (MooBox)](Save-Image) already hold everything a recipe
needs: open **Recipes**, click **Import** and choose the picture. Later, **Send to ComfyUI** puts its LoRAs back in your
loader, or **Load workflow in ComfyUI** opens the saved workflow in a new tab (this needs the workflow inside the picture,
which only Save Image Advanced embeds).

### Preset stacks

A preset stack is a named set of LoRAs with a model strength, a CLIP strength, an on/off switch and the trigger words you want on
for each LoRA. Make one with **New stack**, with **Add to preset stack** in the menu of a LoRA or a selection, or with **Save as
preset stack** in the send tray. The list is on the left, the editor on the right.

- **Many stacks.** **Filter stacks...** narrows the list while you type (every word you type must be in the name or in a tag). Down
  moves into the list, Up, Down, Home and End walk through it, Enter opens a stack and Escape clears the filter. Sort by **Name**,
  **Last used**, **Last edited** or **Most LoRAs**; the page remembers your choice and the stack you had open.
- **Pins and tags.** The star in a row (or **Pin** in the editor) keeps a stack at the top in every order; the star button in the
  list shows only the pinned ones. Add up to 20 tags in the editor header (Enter or a comma); the tag button in the list shows the
  tags with their counts, and choosing two tags shows only the stacks that have both.
- **Last used.** A stack counts as used when you press **Send to ComfyUI**, or **Choose** or **Refresh** in a
  [Load LoRA Stack](Load-LoRA-Stack) node. Stacks never used say **Not used yet** and come last in that order.
- **Previews.** A row shows up to three small previews of the first LoRAs that are on. They follow the blur and SFW settings.
- **Trigger words.** Open a row's **words** to switch word groups and single words on or off; every change is saved at once. The
  bar **Trigger words output** at the bottom of the editor shows the text that the stack gives out; **Copy** copies it.
- A LoRA that is no longer in the library shows **Not in the library**; the warning button in the list shows only such stacks.
  Pinning, tagging and using a stack do not count as an edit, so a Load LoRA Stack node does not report **changed in library** for them.

### Tags

The **Tags** page (Tag Explorer) finds a Danbooru tag when you only know what it looks like: type "hair covering one eye" and it shows `hair_over_one_eye` with its
description. It needs a tag catalog. Without one the page explains what it holds and offers **Download and build tag catalog**: it downloads about 145 MB from Hugging Face
(the Danbooru wiki dataset and a tag taxonomy), builds the catalog on your computer (about 55 MB) and asks first. Searching then happens locally and in English. **Rebuild**
builds it again and **Remove** deletes the catalog; your favourites, notes and own search words are kept.

- **Search and filters.** The chips choose the category (General, Character, Copyright, Artist, Meta or All) and the sort (*Relevance*, *Most posts*, *Fewest posts*);
  **Favourites** shows only the tags you starred. **Min. posts** hides general tags with few posts on Danbooru, which a model has rarely seen; your favourites and a tag you type by its
  exact name always show.
- **Groups.** General tags are divided into groups such as clothing or poses, and a group into parts such as headwear. The **Group** list beside the results shows the number of tags
  the search finds in each; a group opens its parts, and the name on a row limits the list to that group.
- **Select and copy.** Tick tags and press **Copy** to copy them as prompt text, written like the tag autocomplete writes them (spaces or underscores, escaped brackets).
- **Send to ComfyUI.** On a row, on the selection or in a tag's details, it adds the tags to a tag or prompt node of the open workflow. Tags the node already holds are not added twice, and
  with several fitting nodes you choose one. Without one, the message offers to copy the tags instead.
- **Details.** A tag's details show its description, aliases and group, and hold your favourite mark, a note and your own search words for it.

The **Browse tags** window of the tag nodes uses the same catalog to search descriptions and to filter by group; see [Tag Prompt](Tag-Prompt).

### Wildcards

See [Wildcards](Wildcards) for the list formats, switching lists on and the editor.

## The browser extension

**MooBox LM Companion** is a separate browser extension:
[fazed/moobox-lm-companion](https://github.com/fazed/moobox-lm-companion). While you browse Civitai it shows which model
versions you already have, lets you start a download in MooBox LM, and can send a model to ComfyUI.

## Privacy

MooBox LM only goes online when you ask for something, such as a look-up or a download, or when you switch on a setting
that does so. It contacts only the model sites (Civitai, CivArchive, Hugging Face, ModelScope, OpenModelDB) and, for the
optional AI features, the address you set. The tag catalog is downloaded from Hugging Face only when you press **Download and build tag catalog**. It sends no usage data. It never changes your existing model files.

## More

The README has the full feature list, the settings at a glance and the setup steps:
[README](https://github.com/fazed/comfyui-moobox#readme).
