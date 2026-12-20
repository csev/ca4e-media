# CA4E media tree

Binary media for Computer Architecture for Everybody, used with
`/Users/csev/htdocs/ca4e/media.env` (`MEDIA_ROOT` points here).

Course site: `/Users/csev/htdocs/ca4e`  
`lessons.json` `media` paths are relative to this directory.

## Layout

```text
ca4e-media/
  00-Welcome/
  01-Origins/
  …
  07-Emulator/
  captions/           # vtt/srt/txt next to the same relative path
  whisper/            # vocabulary and replacements
  media.yaml
  media.env
  README.md
```

Retired masters live beside this folder in `ca4e-media-archive/`.

`captions/` holds the transcript next to the same relative path (`.vtt`, `.srt`,
and `.txt`). `whisper/` holds the vocabulary and replacement files. Titles and
descriptions live in `media.yaml`.

Source `media.env` in this folder before running `tv`. Course tools still use
`/Users/csev/htdocs/ca4e/media.env`.

## Keeping this tree in sync

`media.yaml` in this folder is the publish surface for titles, descriptions,
and YouTube ids. After replacing a live file or editing a title:

```bash
source /Users/csev/htdocs/ca4e/media.env
cd /Users/csev/htdocs/ca4e

compare-media-root.py
compare-lessons.py
update-media-meta-from-fs.py          # dry-run; add --apply to write media.yaml
update-lessons-from-media-yaml.py --dry-run
# update-lessons-from-media-yaml.py   # copy media.yaml titles into lessons.json
```
