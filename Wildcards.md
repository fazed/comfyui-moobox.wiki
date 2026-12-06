# Wildcards

Wildcards put variety into your prompts. You keep lists of choices in files, switch them on in MooBox LM, and the
[Wildcards (MooBox)](Wildcards-Node) node fills them in: `__hair_color__` becomes one of your hair colours.

## Set up the folder

1. Open MooBox LM, go to **Settings > Library & folders > Workflows and wildcards**.
2. Switch on **Wildcards** and choose a folder for your lists. Save.
3. The **Wildcards** page appears in MooBox LM.

## List files

MooBox reads TXT, YAML and JSON files, and ZIP files that hold them.

### TXT: one list per file

The file name is the list name. One choice per line. Empty lines and lines that start with `#` are skipped.

`colors.txt`:

```text
# colors
red
2::blue
{light|dark} green
```

### YAML or JSON: several lists in one file

Nested keys give list names with `/`. This `outfits.yaml` makes the list `outfit/top`:

```yaml
outfit:
  top:
    - white shirt
    - __colors__ sweater
```

The same in JSON:

```json
{"outfit": {"top": ["white shirt", "__colors__ sweater"]}}
```

A key defined twice in one file keeps the first definition and shows a warning.

### ZIP

A ZIP pack is read in memory and never unpacked to disk. Each TXT, YAML or JSON file inside becomes a list named after its
path inside the ZIP (without extension). When all files sit in one top folder, that folder is left out of the name. Other
files are skipped and listed.

## Syntax in a prompt

| You write | Result |
| --- | --- |
| `__colors__` | One line of the list `colors`. Names match without regard to case. |
| `__outfit/top__` | One line of the list `outfit/top`. |
| `{smiling\|serious}` | One of the options. |
| `2::blue` | In a list line or a `{}` option: twice as likely. Any number works, for example `0.5::`. |
| `__unknown__` | Stays as written when there is no such list. |

A chosen line may contain more references and groups, which are filled in as well (up to 1,000 replacements per text). A
list name can be written as `__name__` only when it starts and ends with a letter or digit and holds only letters, digits,
spaces and `_ - . /`, and no `__`.

## The Wildcards page in MooBox LM

- **Switch on or off**: only lists that are switched on are used by the node. Switching a list on or off makes the node
  run again on the next queue.
- **Key prefix and aliases**: when you switch a pack on, you can give it a key prefix or rename single keys (aliases). This
  is needed when two packs would use the same name; MooBox LM then reports the clash and changes nothing until you choose
  a prefix or aliases.
- **Import files**: add TXT, YAML, JSON or ZIP files to your folder.
- **Editor**: open a TXT, YAML or JSON list to edit it, or create a new list. **Save** writes the file in one step. If the
  file changed on disk since you opened it, saving is refused so you do not overwrite that change.

## Example

With the two lists above switched on and the text

```text
1girl, __outfit/top__, __colors__ background, {smiling|serious}
```

the node gives `1girl, light green sweater, blue background, serious` with seed 0 and
`1girl, white shirt, dark green background, smiling` with seed 1. More results are on the
[Wildcards (MooBox)](Wildcards-Node) page.

## Tips and pitfalls

- The same seed always gives the same text, as long as the switched-on lists do not change.
- If the node leaves `__name__` as it is, the list is not switched on, or MooBox LM is off (`MOOBOX_MANAGER=0`). With
  MooBox LM off, the node passes its text through unchanged.
- MooBox LM only rewrites a list file when you press **Save** in the editor.

## See also

- [Wildcards (MooBox)](Wildcards-Node)
- [MooBox LM web UI](MooBox-LM-Web-UI)
- [Seeds (MooBox)](Seeds)
