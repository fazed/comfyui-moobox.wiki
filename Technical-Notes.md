# Technical notes

Details that matter when something behaves differently than you expect.

- MooBox needs a ComfyUI with the V3 node API (`comfy_api.latest`), including `DynamicCombo` and `Autogrow` inputs. It uses only
  the Python packages ComfyUI already installs.
- With the classic menu (`Comfy.UseNewMenu` = Disabled), the MooBox LM button sits in the floating menu.
- The loader nodes save the same file name as ComfyUI's own loaders. Their list previews are the picture next to the model file
  (`name.preview.png`, `name.jpg` and so on); previews kept in the one-folder metadata layout are not shown there. The picker
  button needs MooBox LM. Load Combined recognises Anima from the header of a `.safetensors` file; other formats never get the
  AuraFlow shift.
- MooBox LM contacts only the model sites (Civitai, CivArchive, Hugging Face, ModelScope, OpenModelDB) and, for the AI features,
  the address you set. The metadata archive download goes only to the address you enter.
