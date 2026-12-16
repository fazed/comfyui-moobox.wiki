# Settings and environment variables

MooBox LM keeps its settings in a file, and two environment variables change how MooBox starts. Most people only use the Settings page in MooBox LM (see the [web UI](MooBox-LM-Web-UI)); this page is for editing by hand.

## Environment variables

You set these before you start ComfyUI.

- `MOOBOX_MANAGER`: set to `0` to switch MooBox LM off. The nodes keep working; the buttons and links that need MooBox LM are hidden, and the Wildcards node passes its text through unchanged.
- `MOOBOX_ALLOWED_HOSTS`: extra web address names MooBox LM accepts, separated by commas. Needed when you open ComfyUI through a name instead of `localhost` or an IP address. Same as `allowed_hosts` in the settings file.

## The settings file

The file is `ComfyUI/user/moobox/settings.json`, next to its model list and backups. Some useful keys:

- `civitai_api_key`, `huggingface_api_key`: your keys.
- `extra_folder_paths`: extra model folders, per kind: `loras`, `checkpoints`, `unet`, `embeddings`, and for the other model
  types `vae`, `upscaler`, `text_encoder`, `clip_vision` and `controlnet`. In the Settings page, each **Default ... root**
  list ends with **Add folder...**: it adds the folder you pick to the extra folders of that type and selects it. An extra
  folder is picked up when you save; MooBox LM lists its models, ComfyUI's own loader nodes do not.
- `enable_other_models`, `enable_workflows` with `workflow_path`, `enable_wildcards` with `wildcard_path`: the optional libraries.
- `download_backend` (`python` or `aria2`) and `aria2c_path`, for example
  `{ "download_backend": "aria2", "aria2c_path": "C:\\Tools\\aria2\\aria2c.exe" }`. The path must end in `aria2c` or
  `aria2c.exe`. MooBox starts aria2c itself, talks to it only on 127.0.0.1 and stops it with ComfyUI. It falls back to the
  built-in downloader when aria2c is missing, fails to start, has no HTTPS support or a SOCKS proxy is set.
- `sidecar_storage_mode` (`alongside` or `centralized`) and `sidecar_storage_path`: where the `.metadata.json` files and previews
  go. The central folder must be an absolute path outside your model folders, the recipes folder and the example images folder.
- `lora_syntax_format`: `legacy` (file name only) or `full` (folder and file name) for copied LoRA text.
- `allowed_hosts`: the host names MooBox LM accepts besides `localhost` and IP addresses.

## Settings in ComfyUI

Two MooBox LM settings are in ComfyUI's own settings, under **MooBox > MooBox LM**:

- **The MooBox LM button opens**: **Overlay**, **Sidebar** or **New tab**. Links from nodes to MooBox LM follow it too.
- **When the overlay or sidebar panel opens again**: **Continue where I left off** (the default) keeps MooBox LM as you left it
  while it is closed; **Start on the home page** starts on the first page every time.

On the first start, MooBox LM imports the settings of a previous installation from its settings folder in
`%LOCALAPPDATA%` (Windows), `~/Library/Application Support` (macOS) or `$XDG_CONFIG_HOME`, else `~/.config` (Linux). It only
reads those files.

See also [Download faster with aria2c](Download-with-aria2c) and [Keep model information in one folder](Metadata-Storage).
