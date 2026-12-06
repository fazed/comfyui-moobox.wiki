# Illustrious Tags (MooBox)

Puts your tags in the order Illustrious models like: quality, count, character, series, artist, the rest. Within a group
your own order is kept. Duplicates are removed, like in [Tag Prompt](Tag-Prompt).

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `tags` | tag field (widget) | empty | Your tags, with suggestions. |
| `quality_tags` | choice: `front`, `end` | `front` | Where quality, year and rating tags go. |
| `trigger_words` | STRING | | Optional, socket only. Trigger words that are sorted along with your tags. |

| Output | Type | What it gives |
| --- | --- | --- |
| `tags` | STRING | The sorted tags. |

## The order

1. Quality, year and rating tags (with `quality_tags` = `front`): `masterpiece`, `best quality`, `amazing quality`,
   `great quality`, `good quality`, `normal quality`, `low quality`, `worst quality`, `very aesthetic`, `aesthetic`,
   `displeasing`, `very displeasing`, `absurdres`, `highres`, `newest`, `recent`, `mid`, `early`, `old`, `oldest`,
   `general`, `safe`, `sensitive`, `questionable`, `nsfw`, `explicit`, and `year 2024` and the like.
2. Count: `1girl`, `2boys`, `solo`, `no humans`, `multiple girls` and the like.
3. Character tags.
4. Series (copyright) tags.
5. Artist tags.
6. General tags.
7. Meta tags.
8. Tags that are not in the tag list, such as LoRA trigger words.
9. Quality tags, when `quality_tags` = `end`.

Steps 3 to 7 need a tag list with a type column (a1111 format, `tag,type,count,aliases`), such as the default danbooru
list. See [Tag autocomplete](Tag-Autocomplete). Without that list, all tags except quality and count stay in your order
in step 8.

## How to use it

1. Type your tags.
2. Optional: connect `filtered_trigger_words` from [Trigger Words](Trigger-Words) (or `trigger_words` from
   [LoRA Loader + Triggers](LoRA-Loader-Triggers)) to `trigger_words`.
3. Connect `tags` to the `text` of [Prompt Encode (MooBox)](Prompt-Encode).

## Example

Computed with the node's own sort function, using a small sample tag list where `hatsune_miku` is a character,
`vocaloid` a series, `sample_artist` an artist, `blue_hair` and `smile` general tags and `signature` a meta tag.
`sks style` is not in the list.

Input:

```text
smile, sample_artist, hatsune miku, masterpiece, 1girl, signature, vocaloid, blue hair, best quality, year 2024, sks style
```

| Setting | Output |
| --- | --- |
| `front`, with the tag list | `masterpiece, best quality, year 2024, 1girl, hatsune miku, vocaloid, sample_artist, smile, blue hair, signature, sks style` |
| `end`, with the tag list | `1girl, hatsune miku, vocaloid, sample_artist, smile, blue hair, signature, sks style, masterpiece, best quality, year 2024` |
| `front`, no tag list | `masterpiece, best quality, year 2024, 1girl, smile, sample_artist, hatsune miku, signature, vocaloid, blue hair, sks style` |

With `tags` = `masterpiece, smile, 1girl` and `trigger_words` = `sks style` the output is
`masterpiece, 1girl, smile, sks style`.

## Tips and pitfalls

- Spaces and underscores count the same when the node looks up a tag, and weighted tags such as `(smile:1.2)` are sorted
  by the tag inside.
- Trigger words are usually not in a danbooru list, so they end up last (before the quality tags when those are at the
  end).
- The node reads the tag list file again only when it changed.

## Works well with

- [Illustrious Resolution (MooBox)](Illustrious-Resolution): the picture size.
- [Trigger Words (MooBox)](Trigger-Words) or [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): trigger words.
- [Prompt Encode (MooBox)](Prompt-Encode).

## Node ID and API use

Node ID: `MooBoxIllustriousTags`

```json
"4": {"class_type": "MooBoxIllustriousTags", "inputs": {"tags": "masterpiece, smile, 1girl", "quality_tags": "front", "trigger_words": ["3", 0]}}
```
