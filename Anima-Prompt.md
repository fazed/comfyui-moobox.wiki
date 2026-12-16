# Anima Prompt (MooBox)

A whole prompt for Anima: tags in the order of its model card, artists written as `@name`, and your sentences after them.
Within a group your own order is kept. Duplicates are removed, like in [Tag Prompt](Tag-Prompt).

## Inputs and outputs

| Input | Type | Default | What it does |
| --- | --- | --- | --- |
| `tags` | tag field (widget) | empty | Your tags, with suggestions. |
| `unknown_tags` | choice: `end`, `after series` | `end` | Where tags that are not in the tag list go, such as LoRA trigger words: last, or before the artist, where a model weighs them more. |
| `sort` | boolean | on | The order of the Anima model card. Off: your tags keep the order you wrote them in; artists still get the `@`. |
| `trigger_words` | STRING | | Optional, socket only. Trigger words that are sorted along with your tags. |
| `natural_text` | STRING (multiline) | empty | Optional. Sentences for Anima, added after the tags exactly as written. No suggestions here. |

| Output | Type | What it gives |
| --- | --- | --- |
| `prompt` | STRING | The ordered tags followed by the sentences. |

## The order

1. Quality, score (`score_7`), meta, year and rating tags.
2. Count: `1girl`, `2boys`, `solo`, `no humans` and the like.
3. Character tags.
4. Series (copyright) tags.
5. With `unknown_tags` = `after series`: the tags that are not in the tag list.
6. Artist tags.
7. General tags.
8. With `unknown_tags` = `end`: the tags that are not in the tag list.

Characters, series, artists, general and meta tags need a tag list with a type column (a1111 format,
`tag,type,count,aliases`), such as the default danbooru list. See [Tag autocomplete](Tag-Autocomplete). Without that
list, only quality, score, year, rating, count and `@` tags are recognised and the rest stays in your order.

Anima barely follows an artist that is written without `@`. Every artist of the tag list is therefore written as `@name`,
also inside a weight: `(@name:1.5)`. A tag you wrote with `@` always counts as an artist, with or without a tag list.

## How to use it

1. Type your tags. Typing `@` in the tag field suggests artists only (see [Tag autocomplete](Tag-Autocomplete)).
2. Optional: write sentences in `natural_text`.
3. Optional: connect `filtered_trigger_words` from [Trigger Words](Trigger-Words) (or `trigger_words` from
   [LoRA Loader + Triggers](LoRA-Loader-Triggers)) to `trigger_words`.
4. Connect `prompt` to the `text` of [Prompt Encode (MooBox)](Prompt-Encode).
5. Optional: the **Sort** button next to **Browse** writes the tags into the field in the order the node sends them, with
   `@` before the artists, using the current `unknown_tags`. It also works when `sort` is off. The `trigger_words` input
   is not part of it.

## Example

Computed with the node's own ordering function, using a small sample tag list where `hatsune_miku` is a character,
`vocaloid` a series, `sample_artist` an artist, `blue_hair` and `smile` general tags and `signature` a meta tag.
`sks style` is not in the list.

Input:

```text
smile, sample_artist, hatsune miku, score_7, 1girl, signature, vocaloid, blue hair, year 2024, sks style, sensitive
```

| Setting | Output |
| --- | --- |
| `unknown_tags` = `end` | `score_7, signature, year 2024, sensitive, 1girl, hatsune miku, vocaloid, @sample_artist, smile, blue hair, sks style` |
| `unknown_tags` = `after series` | `score_7, signature, year 2024, sensitive, 1girl, hatsune miku, vocaloid, sks style, @sample_artist, smile, blue hair` |
| `sort` off | `smile, @sample_artist, hatsune miku, score_7, 1girl, signature, vocaloid, blue hair, year 2024, sks style, sensitive` |

With the same tag list, the tags `smile, 1girl, sample_artist` and `natural_text` = `She waits in the rain, smiling.` give
`1girl, @sample_artist, smile, She waits in the rain, smiling.` The parts are joined with `, `, or with a space when the
tags end in `.`, `!` or `?`. A weighted artist, `(sample_artist:1.5)`, becomes `(@sample_artist:1.5)`.

## Tips and pitfalls

- Sentences go in `natural_text`. A sentence typed in `tags` is split at its commas and treated as tags that are not in
  the list. `natural_text` is never sorted or split.
- Spaces and underscores count the same when the node looks up a tag, and weighted tags such as `(smile:1.2)` are sorted
  by the tag inside.
- Trigger words are usually not in a danbooru list, so they end up last. Choose `unknown_tags` = `after series` to move
  them up, before the artist.
- The node reads the tag list file again only when it changed.

## Works well with

- [Load Combined (MooBox)](Load-Combined): loads an Anima model with its text encoder and VAE.
- [Trigger Words (MooBox)](Trigger-Words) or [LoRA Loader + Triggers (MooBox)](LoRA-Loader-Triggers): trigger words.
- [Prompt Encode (MooBox)](Prompt-Encode): its tooltip names Anima for the `text` negative mode.
- [Illustrious Tags (MooBox)](Illustrious-Tags): the same idea for Illustrious and NoobAI models.

## Node ID and API use

Node ID: `MooBoxAnimaPrompt`

```json
"4": {"class_type": "MooBoxAnimaPrompt", "inputs": {"tags": "score_7, 1girl, sample_artist", "unknown_tags": "end", "sort": true, "natural_text": "She waits in the rain."}}
```

`unknown_tags` and `sort` are required in an API prompt; `trigger_words` and `natural_text` are optional.
