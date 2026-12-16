# Groups Toggle (MooBox)

One switch per group in your workflow. Switching a group off bypasses (or mutes) all its nodes; switching it on makes
them active again. It also reaches groups inside subgraphs. Use it to turn whole steps of a workflow, such as a hires
pass or a detailer, on and off from one place.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `action` | choice: `bypass`, `mute` | `bypass` | What switching a group off does to its nodes. |
| `match_title` | STRING | empty | Advanced. Only show groups whose title contains this text or matches this regular expression (case does not matter). |
| `match_colors` | STRING | empty | Advanced. Only show groups with these colors: ComfyUI color names or hex values, comma separated. |
| `sort` | choice: `position`, `alphanumeric` | `position` | Advanced. Order of the switches. |
| `root graph` | boolean | on | On: list the groups of the graph this node is in. Off: list the groups inside subgraphs instead. |
| `subgraph` | choice | `(all)` | With `root graph` off: only list the groups of this subgraph and the subgraphs inside it. The editor fills in the list. |

No outputs. The node never runs; it only works in the editor.

## How to use it

1. Put the nodes of each step in a group (for example "Hires", "Detailer", "Upscale").
2. Add Groups Toggle anywhere in the workflow.
3. Click a switch to turn that group off or on. **→** next to a group jumps to it.
4. Optional: limit the list with `match_title` or `match_colors`. These and `sort` are advanced inputs, which ComfyUI shows apart from the
   node's other inputs.
5. To switch groups inside a subgraph from the main view, switch `root graph` off. The subgraph name is shown above its
   groups. Choose one subgraph in `subgraph` to see only its groups.

## Example

Title and color filtering, checked with the node's own matching functions:

| `match_title` | Group title | Shown? |
| --- | --- | --- |
| `detail` | `Detailer SFW` | yes (contains the text) |
| `detailer$` | `Face Detailer` | yes (regular expression) |
| `^(sfw\|nsfw)` | `Detailer SFW` | no |

`match_colors` = `red, #335` shows groups with ComfyUI's `red` group color or the color `#335`.

Groups titled `Step 10`, `Step 2` and `Step 1`, placed from top to bottom as `Step 1`, `Step 10`, `Step 2`:

| `sort` | Order of the switches |
| --- | --- |
| `position` | Step 1, Step 10, Step 2 (top to bottom, then left to right) |
| `alphanumeric` | Step 1, Step 2, Step 10 (numbers sorted as numbers) |

## Tips and pitfalls

- A group counts as on while at least one of its nodes is active.
- Switching a group on only undoes this toggle's own mode: a node muted by hand inside a bypass group stays muted. A node
  you bypassed by hand inside a bypass group cannot be told apart, and is switched on as well.
- A subgraph used by several nodes is one shared definition, so switching its groups affects every copy.
- The node itself is never toggled by its own group.
- The node grows when the list needs more room, so the switches never stick out below it. A height you gave it by hand is
  kept; the node never shrinks by itself.
- Which nodes are in a group is worked out from their position and size, also in subgraphs that were never opened.
- The list refreshes when the workflow loads, when you use the node and with its Refresh button, not on a timer. After
  adding or moving groups, press Refresh.

## Works well with

- [Image Switch (MooBox)](Image-Switch): choose which branch feeds the next step.
- [Upscale Refine (MooBox)](Upscale-Refine) and [Img2Img Pass (MooBox)](Img2Img-Pass): these also have their own
  `enabled` switch.
- See [Example workflows](Example-Workflows), workflow 5.

## Node ID and API use

Node ID: `MooBoxGroupsToggle`

The node does nothing when a prompt runs; in API prompts it has no effect.
