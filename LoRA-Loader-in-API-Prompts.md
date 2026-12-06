# The LoRA loader in API prompts

How to fill the LoRA Loader (MooBox) in a prompt you send to ComfyUI's API.

The loader keeps its LoRAs as JSON text in the `loras` input. `name` may have a folder and extension or not; `clipStrength`
defaults to `strength`:

```json
"2": {
  "class_type": "MooBoxLoraLoader",
  "inputs": {
    "model": ["1", 0],
    "clip": ["1", 1],
    "loras": "[{\"name\": \"styles/alpha\", \"strength\": 0.8, \"active\": true}, {\"name\": \"beta\", \"strength\": 1, \"clipStrength\": 0.5, \"active\": true}]"
  }
}
```

`loaded_loras` then gives `<lora:alpha:0.8> <lora:beta:1:0.5>`: the CLIP strength is added only when it differs. Send to ComfyUI
and Copy LoRA syntax use the same `<lora:name:strength>` and `<lora:name:model:clip>` forms, and the save nodes read them from a
prompt for the picture's information. The loader itself does not load LoRAs from `<lora:...>` text in a prompt.

See [LoRA Loader](LoRA-Loader) for how it works in the graph.
