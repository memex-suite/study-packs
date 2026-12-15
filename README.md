# Study packs

Data files that Memex Study downloads with the texts of its corpus.

## Contents

Files are published as release assets. Each release tag names its kind and date.

| Release tag | Files | What a file holds |
|---|---|---|
| `names-<date>` | `<work>.names.json` | The people, places, events and groups of one edition of a work, in format `memex.work-names/2`. The file holds no text of the book. |
| `names-<date>` | `<work>.names.tei.xml` | The same people, places, events and groups as a TEI P5 file, with their printed forms, Wikidata identities, locations and the paragraphs of the edition they occur in. |
| `names-<date>` | `<work>.places.lpf.json` | The places of the pack as a Linked Places Format file, with their printed names, coordinates and data sources. |
| `texts-<date>` | `<work>.txt` | A text that Memex made from a public scan of a public-domain edition, in format `Memex produced text 1`. The file states its source scan and its measured error rate. |

Memex Study pins every file by size and SHA-256. A file that does not match its pin is refused.

Memex Study reads the `.names.json` file. The TEI and Linked Places files are made from it and validated against the official schemas before release. [docs/formats.md](docs/formats.md) describes the three formats, the mapping between them, the occurrence addresses, the schema versions and the licences.

The same files are also in this repository, so you can read them here before you use them. The files are UTF-8. A browser can show letters such as æ, ø and å wrongly when it opens a release download, because GitHub serves release files without their encoding.

| Folder | Contents |
|---|---|
| `texts/<work>/` | The text, `measurement.json` (the source scan, its rights, the readings used and the measured error rate) and `decisions.jsonl` (every place where the two readings differed, and how it was decided) |
| `names/` | The names packs of the current release, each with its TEI file and its Linked Places file |
| `docs/` | `formats.md`: the file formats of the names packs |

## Rights

Every work in the corpus is in the public domain in the United States, and in Norway and the EEA every contributor to the edition died in 1955 or earlier.

- Names packs: each file states its licence and attribution. A `.names.json` file gives them in its `data` entries, a TEI file in its header, and a Linked Places file in its top-level `license` and `attribution` and on each point. Location and identity data come from Reba, Reitsma and Seto (2016) (CC BY 4.0), Natural Earth (public domain) and Wikidata (CC0 1.0). Keep the attribution when you share a pack.
- Produced texts: the work is in the public domain. Memex's transcription is dedicated to the public domain under CC0 1.0.
