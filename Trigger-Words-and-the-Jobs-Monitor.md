# Trigger Words and the Jobs Monitor

This page explains how trigger words travel from a LoRA to your prompt, and what the **Jobs** panel and the widgets in the
top bar show.

## Trigger words

A trigger word is a word a LoRA was trained on, such as a style name. Many LoRAs only work well when that word is in the
prompt.

### Where the words come from

- When you add a LoRA, the editor fills in its words: from MooBox LM when it is running, otherwise (or when MooBox LM
  cannot read the LoRA) from the `<model>.metadata.json` file next to the LoRA (`civitai.trainedWords`) and the
  safetensors header. The words are stored in the workflow.
- When the node runs, it uses the stored words. For an entry without words it reads the `.metadata.json` file, else the
  safetensors header.

Repeats are dropped. No internet request is made and no model file is changed. You can also type words by hand.

### Two ways to use them

```text
Separate nodes:  LoRA Loader --trigger_words--> Trigger Words --filtered_trigger_words--> Prompt Encode
One node:        LoRA Loader + Triggers --trigger_words--> Prompt Encode
```

- With [LoRA Loader (MooBox)](LoRA-Loader) and [Trigger Words (MooBox)](Trigger-Words), the loader sends all words, with
  `,, ` between the word groups of different entries, and the Trigger Words node lets you choose. New groups start
  **off** there (`default_active` off).
- With [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers), each LoRA card shows its own words. New groups start
  **on** there (`default_active` on).

Both write weights as `(word:1.2)` and a group weight around the whole group, for example
`((blue hair:1.3), long hair:0.8)`.

### Keeping choices

- Your choices are stored in the workflow.
- In Trigger Words, a group that disappears for a while (for example because you switched its LoRA off) keeps its choice
  and gets it back when it returns. **Forget N absent** clears those.
- When the connected loader is bypassed or muted, Trigger Words outputs nothing.

## The Jobs monitor

MooBox adds a **Jobs** tab to ComfyUI's sidebar, a thin progress line, and a small jobs widget in the top bar. They only
watch; they never change jobs of other clients.

### Jobs tab

- **Local builds**: jobs started from this browser tab. You can stop a running build or remove a queued one. Stopping goes
  through ComfyUI's own cancel function.
- **External jobs**: jobs from other clients, such as API scripts or another browser tab. Read-only.
- Each group has a **History** dropdown with one collapsible entry per run. Open a run to see its steps.
- When the active node reports steps (such as a sampler), a second thin line shows that node's progress. Hover it for the
  node name and step count.

### Progress line

- Shows the running local build, otherwise a running external job (in teal). Click it to open the Jobs tab.
- It is an estimate based on finished nodes, never a remaining time.
- **Settings > MooBox > Jobs > Progress bar position**: `Top of window`, `On Jobs icon` or `Both` (default).

### Jobs widget

- A progress meter in the top action bar with the current node and the counts of local and external jobs.
- Click it to open the Jobs tab. Drag its grip to float it anywhere (the position is remembered); drop it on the action bar
  or double-click the grip to dock it again.
- Hide it under **Settings > MooBox > Jobs > Widget** ("Show jobs widget in the top bar", on by default).

### System stats widget

- MooBox also adds a system stats meter to the top bar: **Settings > MooBox > System stats > Widget** (on by default).
- **Settings > MooBox > System stats > Interval** sets how often it updates: `Off`, `1 s`, `2 s` (default), `5 s` or
  `10 s`. It only fetches while the page is visible. When ComfyUI runs on the CPU there is no VRAM value.

### What is shared

Only node IDs, titles, class types, status and progress are shared with other clients. Inputs, outputs and errors are not,
and client IDs only as a hash.

## See also

- [LoRA Loader (MooBox)](LoRA-Loader), [Trigger Words (MooBox)](Trigger-Words), [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers)
- [Prompt Encode (MooBox)](Prompt-Encode)
