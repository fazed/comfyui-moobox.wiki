# Illustrious Tags (MooBox)

Puts your tags in the order Illustrious and NoobAI models like: quality, count, character, series, rating, artist, the
rest. Within a group your own order is kept. Duplicates are removed, like in [Tag Prompt](Tag-Prompt). For Anima models
use [Anima Prompt](Anima-Prompt).

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `tags` | tag field (widget) | empty | Your tags, with suggestions. |
| `quality_tags` | choice: `front`, `end` | `front` | Where the quality, aesthetic, resolution, period and year tags go. |
| `trigger_words` | STRING | | Optional, socket only. Trigger words that are sorted along with your tags. |
| `unknown_tags` | choice: `end`, `after series` | `end` | Optional. Where tags that are not in the tag list go, such as LoRA trigger words. |
| `artist_tags` | choice: `before general`, `after general` | `before general` | Optional. NoobAI was trained with the artist before the general tags, Illustrious with the artist after them. |
| `sort` | boolean | on | Optional. Off: your tags keep the order you wrote them in; only duplicates are removed. |

| Output | Type | What it gives |
| --- | --- | --- |
| `tags` | STRING | The sorted tags. |

## The order

1. Quality, aesthetic, resolution and period tags and year tags (with `quality_tags` = `front`): `masterpiece`,
   `best quality`, `amazing quality`, `great quality`, `good quality`, `average quality`, `normal quality`, `bad quality`,
   `low quality`, `worst quality`, `very awa`, `very aesthetic`, `aesthetic`, `displeasing`, `very displeasing`,
   `worst aesthetic`, `absurdres`, `highres`, `lowres`, `newest`, `recent`, `modern`, `mid`, `early`, `old`, `oldest`, and
   `year 2024` and the like.
2. Count: `1girl`, `2boys`, `solo`, `no humans`, `multiple girls` and the like.
3. Character tags.
4. Series (copyright) tags.
5. Rating tags: `general`, `safe`, `sensitive`, `questionable`, `nsfw`, `explicit`.
6. With `unknown_tags` = `after series`: the tags that are not in the tag list, such as LoRA trigger words. Models weigh
   them more here.
7. Artist tags, with `artist_tags` = `before general`.
8. General tags.
9. Artist tags, with `artist_tags` = `after general`.
10. Meta tags.
11. With `unknown_tags` = `end`: the tags that are not in the tag list.
12. Quality tags, when `quality_tags` = `end`.

Character, series, artist, general and meta tags need a tag list with a type column (a1111 format,
`tag,type,count,aliases`), such as the default danbooru list. See [Tag autocomplete](Tag-Autocomplete). Without that
list, all tags except quality, count and rating stay in your order as tags that are not in the list.

With `sort` off none of this happens: the tags only get the tidy formatting of [Tag Prompt](Tag-Prompt).

## How to use it

1. Type your tags.
2. Optional: connect `filtered_trigger_words` from [Trigger Words](Trigger-Words) (or `trigger_words` from
   [LoRA Loader + Triggers](LoRA-Loader-Triggers)) to `trigger_words`.
3. Connect `tags` to the `text` of [Prompt Encode (MooBox)](Prompt-Encode).
4. Optional: the **Sort** button next to **Browse** writes the tags into the field in the order the node sends them, with
   the current `quality_tags`, `unknown_tags` and `artist_tags`, also when `sort` is off. You can then see and adjust the
   result. The `trigger_words` input is not part of it.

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
| `front`, `unknown_tags` = `after series`, with the tag list | `masterpiece, best quality, year 2024, 1girl, hatsune miku, vocaloid, sks style, sample_artist, smile, blue hair, signature` |
| `front`, `artist_tags` = `after general`, with the tag list | `masterpiece, best quality, year 2024, 1girl, hatsune miku, vocaloid, smile, blue hair, sample_artist, signature, sks style` |
| `sort` off | `smile, sample_artist, hatsune miku, masterpiece, 1girl, signature, vocaloid, blue hair, best quality, year 2024, sks style` |

With `tags` = `masterpiece, smile, 1girl` and `trigger_words` = `sks style` the output is
`masterpiece, 1girl, smile, sks style`.

## Tips and pitfalls

- Spaces and underscores count the same when the node looks up a tag, and weighted tags such as `(smile:1.2)` are sorted
  by the tag inside.
- Trigger words are usually not in a danbooru list, so they end up last (before the quality tags when those are at the
  end). Choose `unknown_tags` = `after series` to move them up, before the artist.
- The node reads the tag list file again only when it changed.

## Works well with

- [Illustrious Resolution (MooBox)](Illustrious-Resolution): the picture size.
- [Anima Prompt (MooBox)](Anima-Prompt): the same idea for Anima models.
- [Trigger Words (MooBox)](Trigger-Words) or [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): trigger words.
- [Prompt Encode (MooBox)](Prompt-Encode).

## Node ID and API use

Node ID: `MooBoxIllustriousTags`

```json
"4": {"class_type": "MooBoxIllustriousTags", "inputs": {"tags": "masterpiece, smile, 1girl", "quality_tags": "front", "trigger_words": ["3", 0]}}
```

`unknown_tags`, `artist_tags` and `sort` are optional; left out they are `end`, `before general` and on.
