# Seeds (MooBox)

Keeps up to 16 seeds in one node, each with its own output. Each seed stays fixed, counts up, counts down or is random,
and you can always go back to the seed of the last run.

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `seeds` | seed list (widget, no socket) | `[-1]` | The seed rows. `-1` means a new random seed on every run. |

| Output | Type | What it gives |
| --- | --- | --- |
| `seed_1` ... `seed_16` | INT | One output per row. There is always at least one row. Outputs without a row give 0. |

## The controls

Every row has:

- a seed field. The icon inside it opens a menu with what happens after a run:
  - **Fixed**: leaves the value unchanged;
  - **Increment**: adds 1 after each run;
  - **Decrement**: subtracts 1 after each run (never below 0);
  - **Randomize**: picks a new random value after each run;
- **🔁** random each time (sets the row to `-1`);
- **✨** pick a new random seed once and keep it;
- **♻** use the last used seed (hover to see the value);
- **×** remove the row.

The **All seeds** box above the rows applies 🔁, ✨ or ♻ to every row at once.

## How to use it

1. Add the node. It starts with one row at `-1`.
2. Add rows for every sampler or wildcard node that needs its own seed.
3. Connect `seed_1` to the `seed` of a KSampler, `seed_2` to a [Wildcards](Wildcards-Node) node, and so on.
4. When you like a picture, press **♻** on its row to get that seed back, then set the row to **Fixed**.

## Example

What the row holds after a run, computed with the node's own after-run rule:

| Row before the run | Mode | Seed used | Row after the run |
| --- | --- | --- | --- |
| 42 | Fixed | 42 | 42 |
| 42 | Increment | 42 | 43 |
| 42 | Decrement | 42 | 41 |
| 0 | Decrement | 0 | 0 |
| -1 | any | a random number | -1 |

With two rows `[42, 7]`, the outputs are `seed_1` = 42, `seed_2` = 7 and `seed_3` to `seed_16` = 0.

## Tips and pitfalls

- `-1` is replaced with a real number when you queue the workflow, so saved pictures hold the real seed. This also works
  for Seeds nodes inside subgraphs.
- Only `-1` means random; other negative values are refused.
- Seeds move on (increment, decrement, randomize) only after ComfyUI accepted the prompt, so a failed queue does not skip
  a seed.
- A prompt sent through the API that still holds `-1` gets a new random seed from the server on every run (between 0 and
  2^50 - 1).

## Works well with

- KSampler, [Img2Img Pass](Img2Img-Pass), [Upscale Refine](Upscale-Refine) and [Two-Stage Sampler](Two-Stage-Sampler):
  the `seed` input.
- [Wildcards (MooBox)](Wildcards-Node): a separate seed for the prompt variety.
- [Save Image Advanced (MooBox)](Save-Image-Advanced): `%seed%` in the file name.

## Node ID and API use

Node ID: `MooBoxSeeds`

`seeds` is a JSON list of 1 to 16 whole numbers:

```json
"8": {"class_type": "MooBoxSeeds", "inputs": {"seeds": "[42, -1]"}}
```

Outputs 0 to 15 are `seed_1` to `seed_16`. Here output 0 is 42 and output 1 is a new random number on every run.
