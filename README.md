# Study packs

Data files that Memex Study downloads with the texts of its corpus.

## Contents

Files are published as release assets. Each release tag names its kind and date.

| Release tag | Files | What a file holds |
|---|---|---|
| `names-<date>` | `<work>.names.json` | The people, places, events and groups of one edition of a work, in format `memex.work-names/2`. The file holds no text of the book. |
| `texts-<date>` | `<work>.txt` | A text that Memex made from a public scan of a public-domain edition, in format `Memex produced text 1`. The file states its source scan and its measured error rate. |

Memex Study pins every file by size and SHA-256. A file that does not match its pin is refused.

## Rights

Every work in the corpus is in the public domain in the United States, and in Norway and the EEA every contributor to the edition died in 1955 or earlier.

- Names packs: each file states its licence and attribution in its `data` entries. Location and identity data come from Reba, Reitsma and Seto (2016) (CC BY 4.0), Natural Earth (public domain) and Wikidata (CC0 1.0). Keep the attribution when you share a pack.
- Produced texts: the work is in the public domain. Memex's transcription is dedicated to the public domain under CC0 1.0.
