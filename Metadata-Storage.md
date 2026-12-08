# Keep model information in one folder

By default, each model gets a small information file (`.metadata.json`) and a preview picture next to it. You can keep them all in one place instead, so your model folders stay clean.

1. In **Settings > Library & folders > Metadata storage**, choose **One central folder**.
2. Choose a folder, or leave it empty to use one inside ComfyUI's user folder. It must not be inside your model folders.
3. Press **Save and continue**, then **Move existing files now**.

To go back, choose **Next to the models** and move the files again.

Note: the MooBox loader nodes show the previews from either layout. For a model whose preview is a video they show a still picture (`name.poster.jpeg`), which **Fetch missing previews** downloads from Civitai.
