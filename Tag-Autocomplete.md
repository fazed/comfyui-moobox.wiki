# Tag Autocomplete

MooBox suggests tags while you type in a multiline text field of a node. It works in Nodes 2.0 and in the classic view,
in MooBox nodes and in the text fields of other nodes. The `natural_text` field of [Tag + Text Prompt](Tag-Text-Prompt)
has no suggestions.

## Using it

- Type in a text field. Suggestions from your tag list appear, sorted by popularity. Aliases are found too.
- **↑ / ↓** selects, **Tab** or **Enter** inserts, **Esc** closes.
- It is not active inside `<lora:...>`.
- A tag with escaped brackets such as `hatsune miku \(voc` is completed as one tag, and inside a weight group such as
  `(@wlo` no comma is added.
- Start a tag with **`@`** and only artist tags are suggested (explicit artist activation, as in Anima models). The `@`
  stays in the inserted text. This needs a tag list with a type column (see below), such as the default danbooru list.
- When you leave a field, extra spaces are tidied: one space after a comma, none before it and none at the start or end of
  a line. Tags, their order and line breaks are not changed. The [Tag Prompt](Tag-Prompt) field formats itself anyway.
- The tag list is loaded the first time you type in such a field, not when the page loads.

## The tag list

MooBox comes without a tag list. It is stored on your computer in ComfyUI's user folder (`moobox/tags.csv`). Fill it in
**Settings > MooBox > Tag autocomplete > Tag list**:

- paste a whole list and click **Save list**, or
- click **Download from URL**. Only then is the address in **Tag list URL** fetched. The default address is the
  `danbooru.csv` of the a1111 tag autocomplete project.

Accepted line formats:

| Format | Example |
| --- | --- |
| `tag` | `blue_hair` |
| `tag,count` | `blue_hair,1500000` |
| `tag,type,count,"alias1,alias2"` | `hatsune_miku,4,90000,"miku,初音ミク"` |

The type column uses the danbooru numbers: 0 general, 1 artist, 3 copyright (series), 4 character, 5 meta. The `@` artist
search and the sorting of [Illustrious Tags](Illustrious-Tags) and [Anima Prompt](Anima-Prompt) need this column.

A list larger than 256 KB is not shown in the setting. To replace it, paste a complete new list.

## Settings

All under **Settings > MooBox > Tag autocomplete**:

| Setting | Default | What it does |
| --- | --- | --- |
| Enable tag autocomplete in text fields | on | Switches suggestions on or off. |
| Minimum characters before suggesting | 2 | 1 to 6. |
| Maximum suggestions | 10 | 3 to 30. |
| Insert spaces instead of underscores | on | `blue_hair` is inserted as `blue hair`. `score_` tags and `^_^` keep their underscore. |
| Escape ( ) in inserted tags | on | A tag with brackets is inserted with `\(` and `\)`, so it is not read as a weight. |
| Append a comma after the tag | on | Adds `, ` after an inserted tag. |
| Tidy extra spaces between tags when leaving a text field | on | The tidying described above. |
| Tag list URL | the danbooru list address | Downloaded only when you click **Download from URL**. |
| Tag list | empty | Paste, save or download the list. |

## Example

Checked with the node's own search and insert functions, using a small sample list with `blue_hair`, `blue_eyes`,
`hatsune_miku` (alias `miku`, type 4) and `some_artist` (type 1), and the default settings:

| You type | Suggested | Inserted |
| --- | --- | --- |
| `blue_h` | `blue_hair` | `blue hair, ` |
| `miku` | `hatsune_miku` (found by its alias) | `hatsune miku, ` |
| `@so` | `some_artist` only (artist search) | `@some artist, ` |

Inserting the tag `hatsune_miku_(cosplay)` gives `hatsune miku \(cosplay\), `, and `score_9` keeps its underscore:
`score_9, `. No comma is added when the text right after the cursor already starts with a comma, a colon or a closing bracket, nor inside a weight group that is still open.

Leaving a field with `1girl ,solo,   smile  ` tidies it to `1girl, solo, smile`.

## Privacy

The download of the tag list is the only internet request the nodes make, and it happens only when you click
**Download from URL**.

## See also

- [Tag Prompt (MooBox)](Tag-Prompt): the **Browse** window with Popular and Most used tags, description search and groups.
- [Illustrious Tags (MooBox)](Illustrious-Tags) and [Anima Prompt (MooBox)](Anima-Prompt): use the type column.
- [MooBox LM web UI](MooBox-LM-Web-UI#tags): the **Tags** page and its tag catalog.
- [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): **+ word** uses the suggestions.
