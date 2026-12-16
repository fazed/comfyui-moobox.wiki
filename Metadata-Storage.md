# Keep model information in one folder

By default, each model gets a small information file (`.metadata.json`) and a preview picture next to it. You can keep them all in one place instead, so your model folders stay clean.

1. In **Settings > Library & folders > Metadata storage**, choose **One central folder**.
2. Choose a folder, or leave it empty to use one inside ComfyUI's user folder. It must not be inside your model folders.
3. Press **Save and continue**, then **Move existing files now**.

To go back, choose **Next to the models** and move the files again.

Note: the MooBox loader nodes show the previews from either layout. For a model whose preview is a video they show a still picture (`name.poster.jpeg`), which **Fetch missing previews** downloads from Civitai.

## Share a models folder between two systems

A models folder on a shared disk, for example used from Windows and from Linux, works with MooBox LM on both. The information
files next to the models hold file names, not folders, so what one system fetched shows on the other after a scan, a model
deleted to the trash on one system can be restored on the other, and a recipe saved on one opens on the other. Older files stay readable.

With **One central folder**, MooBox LM writes a small file `.moobox-root.json` in each model folder. It holds the name of that
folder's own folder inside the central folder, so a second system that reaches the model folder by another path uses the same
one. The file is not listed as a model. If the second system had already made a folder of its own for that model folder, it is
merged into the first at the next start; of two files with one name, the newer stays. Two systems that run at the same time see
a new `.moobox-root.json` only after their next start.
