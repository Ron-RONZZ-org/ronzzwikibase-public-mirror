# ronzzwikibase-public-mirror

**Generated, one-way mirror of the public content on
[librescience.org](https://librescience.org). Do not edit these files by
hand.** The wiki is the source of truth; this repository is refreshed from it
every 15 minutes.

## What is mirrored

**Classic pages** — `<Namespace>/<Title>.wiki` (`Main/` for the main namespace;
subpages become directories):

- **Main** — encyclopedia/theory pages
- **Cheatsheets**, **HowItWorks**, **FOSS**
- **Person**, **Source**, **Collective**, **Software**, **Dataset**,
  **Animation**, **GeoGebra**, **Agent**
- **File** (the page text), **MediaWiki**, **Template**, **Help**, **Category**,
  **Forum**, **Module**

**Entities** — `entities/<Q-id>.json`, one file per Wikibase item and property,
plus `entities/index.json` (label, description, sitelinked pages). The
semantic namespaces (`Person:`, `Source:`, …) are thin classic pages: the
statements (ORCID, DOI, licence, authorship) live in the entity, so a
text-only snapshot would carry the labels without the facts.

**Media** — `media/<file>`, the binaries behind `[[File:…]]`, **only** those
whose licence allows redistribution (CC BY, CC BY-SA, CC0, public domain,
GPL). `media/index.json` lists **every** file of the wiki with its licence,
author, source, sha1 and upstream URL, so a link-only file is never silently
dropped.

`state.json` records each page's wiki `revid` and content hash, each entity's
revision and each file's sha1, so the next run downloads only what changed.

Deliberately excluded:

- **`RonzzIT:` / `RonzzInt:`** — gated documentation, mirrored in the private
  `ronzz-it-runbooks` repository. This repository is public; the mirror tool
  refuses those namespaces.
- **Media whose licence does not allow redistribution** — non-commercial
  (CC BY-NC\*), no-derivatives (CC BY-NC-ND\*), "all rights reserved",
  proprietary, and files with no licence recorded. They stay on the live
  wiki; the private mirror carries them for offline use. The licence is read
  from the file's Wikibase item (`P34` license, `P86` rights basis, `P61`
  author name, `P6` attributed to, `P28` source, `P7` source URL).

## How it works

The mirror tool lives in
[`ronzz-wikibase/tools/wiki_content_mirror.py`](https://github.com/Ron-RONZZ-org/ronzz-wikibase/blob/main/tools/wiki_content_mirror.py)
(with the entity and media layers in `wiki_mirror_entities.py` and
`wiki_mirror_media.py`).
[`.github/workflows/mirror.yml`](.github/workflows/mirror.yml) checks out this
repository, clones the tooling with `--depth=1`, runs the tool with
`--dir . --state state.json --prune`, and commits any changes with
`[skip ci]`.

Local use:

```bash
git clone --depth=1 https://github.com/Ron-RONZZ-org/ronzz-wikibase.git /tmp/wb
git clone https://github.com/Ron-RONZZ-org/ronzzwikibase-public-mirror.git
cd ronzzwikibase-public-mirror
python3 /tmp/wb/tools/wiki_content_mirror.py --dir . --dry-run      # preview
python3 /tmp/wb/tools/wiki_content_mirror.py --dir . --prune        # update
python3 /tmp/wb/tools/wiki_content_mirror.py --dir . --full         # refetch all
python3 /tmp/wb/tools/wiki_content_mirror.py --dir . --no-media     # text + entities only
```

A mass prune of more than 10% of the mirror is refused unless
`--force-prune` — a transient partial listing must never wipe the snapshot.

The decision behind the three layers and the licence gate is recorded in
[`docs/decisions/public-content-mirror-layers.md`](https://github.com/Ron-RONZZ-org/ronzz-wikibase/blob/main/docs/decisions/public-content-mirror-layers.md).

## Content licensing

The mirrored text is the wiki's content, © its contributors, and subject to
the terms of https://librescience.org. This repository adds no license of
its own; the tooling in `ronzz-wikibase` is GPL-2.0-or-later.

The mirrored **media** carries its own licence, recorded per file in
`media/index.json` — take it from there before reusing a file (the
share-alike licences oblige the derivatives to stay share-alike).
