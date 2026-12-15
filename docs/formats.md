# File formats of the names packs

Each work in a `names-<date>` release has three files. All three are UTF-8 without a byte order mark.

| File | Format | Holds |
|---|---|---|
| `<work>.names.json` | `memex.work-names/2` (JSON) | The people, places, events and groups of one edition of the work. Memex Study reads this file. |
| `<work>.names.tei.xml` | TEI P5 | The same people, places, events and groups, with their printed forms, Wikidata identities, locations and occurrences. |
| `<work>.places.lpf.json` | Linked Places Format (GeoJSON-LD) | The places of the pack, with their printed names, coordinates and data sources. |

The TEI file and the LPF file are made from the JSON pack by a script. The same pack gives the same bytes. Memex Study does not read the TEI file or the LPF file.

None of the files holds text of the book. They hold names as the edition prints them, identifiers, coordinates, rules and occurrence addresses.

## Occurrence addresses

An occurrence (a unit) is a string of the form `<division path>/<paragraph>`, for example `c5/23` or `p1/c3/12`.

- The division path is the path of the division (part, book, chapter) as Memex Study divides the pinned files of the edition. Path parts are separated by `/`.
- The paragraph is the number of the paragraph in that division, counting from 1.
- A unit is not an address inside a source file. To resolve it, divide the pinned edition files as Memex Study does.

The edition and its pinned files (address, bytes and SHA-256) are given in the TEI header, in `sourceDesc/bibl[@xml:id="edition"]`.

## Identifiers

- An entry `key` is unique in its pack across the four lists.
- A key is made from the label of the entry. A key can change when a pack is built again. Identifiers hold within one release only.
- The TEI `xml:id` of an entry is its key. A character that an XML name does not allow at that position, and `_` itself, is written as `_`, its Unicode code point in hexadecimal and `_`. Example: the key `d-ª-maría` is the `xml:id` `d-_aa_-maría`. Allowed are the ASCII letters, the digits, `-` and `.` (not as the first character), and the Latin letters from U+00C0 to U+024F except U+00D7 and U+00F7.
- The `@id` of an LPF feature is the release address of the TEI file followed by `#` and the `xml:id` of the place, for example `https://github.com/memex-suite/study-packs/releases/download/names-2026-12-15/galdos-bailen.names.tei.xml#bailén`. The LPF feature and the TEI place are the same entity.

## Format `memex.work-names/2`

### Top level

| Field | Type | Meaning |
|---|---|---|
| `format` | string | Always `memex.work-names/2`. |
| `workId` | string | Identifier of the work. |
| `editionId` | string | Identifier of the edition the pack was built from. |
| `builder` | object | `id` (string) and `version` (whole number, 2 or more) of the builder. |
| `model` | object | `id` of the language model that read the names and `via`, the service it ran on. |
| `builtAt` | string | Build date, `YYYY-MM-DD` or an ISO 8601 date and time. |
| `setting` | object | `startYear` and `endYear` (whole numbers) of the years the work is set in. `startYear` is not after `endYear`. |
| `data` | list | The data sources of identities and locations. Each has `id`, `version`, `rights`, `attribution` and `url` (https). Ids are unique. |
| `counts` | object | `people`, `places`, `events` and `groups` (each equal to the length of its list), and optional `identified` and `located`. |
| `quality` | object | How the pack was measured. See below. |
| `people`, `places`, `events`, `groups` | lists | The entries. See below. |
| `removed` | list | Names the builder found and left out, each with `label` and `kind` (the reason, for example `a title on its own`). |
| `convertedFrom` | object | Only in a pack converted from format `memex.work-names/1`: `format` of the source pack. |

### Quality

| Field | Meaning |
|---|---|
| `method` | How the measurement was made. |
| `chapters` | The divisions read for the measurement, three or more. |
| `reference.names`, `reference.recurring` | Number of names the independent reading listed, and of those, the number the work prints three or more times. |
| `coverage` | Share (0 to 1) of the recurring reference names the pack holds. A released pack has 0.9 or more. |
| `correctness` | Share (0 to 1) of the checked entries that are right in kind and in identity or location. A released pack has 0.95 or more. |
| `checkedEntries` | Number of entries checked for correctness. |

A pack converted from format 1 has `method` `not measured`, no chapters, and `null` for `coverage` and `correctness`.

### Entry

| Field | Type | Meaning |
|---|---|---|
| `key` | string | Unique key of the entry in the pack. |
| `label` | string | The name shown for the entry. It is one of its printed forms. |
| `kind` | string | `person` in `people`, `place` in `places`, `event` in `events`, `group` in `groups`. |
| `matchNames` | list of strings | The forms of the name exactly as the edition prints them. A form broken by a line-break hyphen is kept as printed. |
| `notNames` | list of strings, optional | Longer phrases that contain a printed form but are not this entry, for example `Grandes de España` for the place `España`. |
| `units` | list of strings | The occurrences of the entry, as occurrence addresses. |
| `identity` | object, optional | `qid`: the Wikidata item of the entry (`Q` and digits). |
| `point` | object, optional | A location: `lon` and `lat` in decimal degrees (WGS 84), `featureId` (the identifier of the feature in its source, for example `wikidata:Q29`) and `source` (the `id` of an entry in `data`). |
| `approximate` | true, optional | The point is a point in the middle of a country, not a boundary. |
| `note` | string, optional | A note on the location of an approximate point. |
| `confidence` | string | `high` or `medium` when the entry has an identity, `none` when it has none. |
| `rule` | string | How the entry was found and checked. |

No field of a pack may hold a passage of the book. Fields named `excerpt`, `quote`, `context`, `snippet`, `passage`, `sentence` or `text` (and their plurals) are refused.

## TEI file

The file is a `TEI` document with a `teiHeader` and a `standOff`. It is valid against `tei_all.rng` of TEI P5 4.12.0.

### Header

| Pack or edition field | TEI |
|---|---|
| Title | `fileDesc/titleStmt/title` |
| `counts` | `fileDesc/extent/measure[@unit][@quantity]`, one per count |
| `workId`, `editionId` | `publicationStmt/idno[@type="workId"]`, `idno[@type="editionId"]` |
| Release | `publicationStmt/idno[@type="release"]` and `idno[@type="URI"]` (release address of the file) |
| `builtAt` | `publicationStmt/date[@when]` |
| Licence, rights and attribution of the pack | `publicationStmt/availability[@status="free"]`: one `licence[@target]` per licence, then the rights and the attribution as `p` |
| Edition | `sourceDesc/bibl[@xml:id="edition"]`: title, author, translator, edition version, publisher, `idno[@type="editionId"]`, `ref[@target]` to the edition page, `note[@type="attribution"]`, and one `relatedItem[@type="file"]` per pinned file with its address, `idno[@type="sha256"]` and `measure[@unit="byte"]` |
| `data` | `sourceDesc/listBibl[@type="data"]/bibl[@xml:id="data-<id>"]`: title, `edition` (the version), `ref[@target]`, `availability/licence` and `note[@type="attribution"]` |
| `builder`, `format`, `model` | `encodingDesc/appInfo/application[@ident][@version]` with a `label` and a `p` that names the model |
| `quality` | `encodingDesc/editorialDecl/interpretation`: the method as `p`, the measured chapters as `ref[@cRef]`, and `measure[@type][@quantity]` for `coverage`, `correctness`, `checkedEntries`, `referenceNames` and `referenceRecurring` |
| Identifier rule and printed forms | `encodingDesc/editorialDecl/normalization/p` |
| Occurrence addresses | `encodingDesc/refsDecl/p` |
| Wikidata prefix | `encodingDesc/listPrefixDef/prefixDef[@ident="wikidata"]`: `wikidata:Q29` stands for `http://www.wikidata.org/entity/Q29` |
| Coordinates | `encodingDesc/geoDecl[@datum="WGS84"]`: each `geo` is latitude, a space, longitude |
| Edition language | `profileDesc/langUsage/language[@ident]` (shortest BCP 47 tag) |
| `setting` | `profileDesc/settingDesc/setting/date[@from][@to]` |

### Entries

| Pack | TEI |
|---|---|
| `people`, `places`, `events`, `groups` | `standOff/listPerson/person`, `listPlace/place`, `listEvent/event`, `listOrg/org`. A list with no entries is left out. |
| `key` | `@xml:id`, see Identifiers |
| `label` | `persName`, `placeName`, `eventName` or `orgName` with `@type="main"` and `@xml:lang` |
| `matchNames` | one name element per form with `@type="printed"` and `@xml:lang`, the text as printed |
| `identity` | `idno[@type="URI"][@subtype="wikidata"]` with the full Wikidata address |
| `confidence` | `@cert` on the `idno` and the `location`: `high` gives `high`, `medium` gives `medium`, `none` gives no `@cert` |
| `point` | `location[@source="#data-<source>"][@corresp="<featureId>"]/geo` |
| `approximate`, `note` | `location/note` with the note, or "A point in the middle of the country, not a boundary." |
| `rule` | `note[@type="rule"]` |
| `units` | `listRef[@type="occurrences"]/ptr[@cRef]`, one `ptr` per unit |

Element order follows `tei_all.rng`: a `place` has its names, then `location`, then `idno`; an `event` has `idno` before `eventName`; a `person` and an `org` have their names before `idno`. Then follow `note` and `listRef`.

`notNames` and `removed` are not in the TEI file. They are rules for how Memex Study marks names in the text, not names of an entry. `quality.reference` is given only as the two `measure` elements.

## Linked Places Format file

The file is a GeoJSON `FeatureCollection` with one feature per place of the pack, located or not. It is valid against the World Historical Gazetteer schema `lpf_v2.0`.

| Pack or edition field | LPF |
|---|---|
| File | `type: "FeatureCollection"`, `@context` the Linked Places context v1.1 (see Schemas) |
| Licence of the pack | top-level `license` (SPDX identifier), a GeoJSON foreign member |
| Attribution of the pack | top-level `attribution`, a GeoJSON foreign member |
| `key` | feature `@id`, see Identifiers |
| `label` | `properties.title` |
| `matchNames` | `names`, one per form: `toponym` (as printed), `lang` (shortest BCP 47 tag of the edition language), `citations` and `when` |
| Edition | each name's `citations`: one entry with `label` (title, edition source and version) and `@id` (the edition page) |
| `setting` | each name's `when`: `timespans` with `start.in` and `end.in` (years as strings) and `label` "the years the work is set in" |
| Place type | `types: [{ "label": "place named in the text" }]` |
| `point` | `geometry`: `type: "Point"`, `coordinates: [lon, lat]`, `certainty`, and `citations` with the attribution and address of the data source |
| Place with no point | `geometry: null` |
| `confidence` | `geometry.certainty`: `high` gives `certain`, `medium` gives `less-certain`, `none` gives no `certainty` |
| `approximate`, `note` | `geometry.certainty: "less-certain"` and `descriptions: [{ "value": <note>, "lang": "en" }]` |
| `identity` | `links: [{ "type": "closeMatch", "identifier": "http://www.wikidata.org/entity/Q..." }]` |

Occurrences, rules, quality, people, events and groups are not in the LPF file. They are in the TEI file, at the feature's `@id`.

## Schemas used for validation

Every TEI file and LPF file in a release was validated against these files before release. A file that did not validate was not released.

| Schema | Version | Source | SHA-256 | Licence |
|---|---|---|---|---|
| TEI P5 `tei_all.rng` (RELAX NG) | 4.12.0, tag `P5_Release_4.12.0`, commit `113e933e21f016e2655518321e9d10214b8d9fcb` | https://tei-c.org/Vault/P5/4.12.0/xml/tei/custom/schema/relaxng/tei_all.rng (1,098,331 bytes) | `b0f115095ead2ccc6933aa3365c6f4a82cba3b2ec7eee7f76bb616d7a63b7e48` | CC BY 3.0 or BSD 2-Clause |
| World Historical Gazetteer `lpf_v2.0.jsonld` (JSON Schema) | repository WorldHistoricalGazetteer/whg3, commit `cd05cf16ee0052ead18dfa12c59dc1f53565de61` | https://raw.githubusercontent.com/WorldHistoricalGazetteer/whg3/cd05cf16ee0052ead18dfa12c59dc1f53565de61/validation/static/lpf_v2.0.jsonld (45,777 bytes) | `30e27f0d8d55304042fbd51fed5481daa50718df048864f79a98aa73ce5b7f5a` | BSD 3-Clause |
| `csl-citation.json`, referenced by `lpf_v2.0.jsonld` | same commit | https://raw.githubusercontent.com/WorldHistoricalGazetteer/whg3/cd05cf16ee0052ead18dfa12c59dc1f53565de61/validation/static/csl-citation.json (19,250 bytes) | `8a2d66066b2aefa8c3a95e21550b5e309b405bf3183488ff4d8aa041d885a38f` | BSD 3-Clause |

The LPF files name the Linked Places context v1.1 as their `@context`: https://raw.githubusercontent.com/LinkedPasts/linked-places-format/3f0f00460fc783cb3da9cbb3aedf68918cf62dd4/linkedplaces-context-v1.1.jsonld (SHA-256 `acccea42b93cb93112f00ecef5659d2d4ad2b8669ba860bbfdb442784e822a7c`). It is referenced by address only.

Validators: xmllint-wasm 5.3.0 (libxml2) for the RELAX NG schema, and Ajv 8.20.0 for the JSON Schema. The Schematron rules embedded in `tei_all.rng` were not run. The export checks the ones that apply to these files: every `xml:id` is unique, every `@source` points to a `bibl` in the same file, and every `ptr` has only a `@cRef`.

## Licences and attribution

- Each pack gives its licence, rights and attribution. The JSON pack gives the rights and attribution of each data source in its `data` entries. The TEI file gives the licence, rights and attribution of the pack in `publicationStmt/availability`, and the licence and attribution of each data source in `sourceDesc/listBibl[@type="data"]`. The LPF file gives the licence and attribution of the pack in its top-level `license` and `attribution`, and the attribution of the data source on each point.
- The packs of release `names-2026-12-15` are CC0 1.0. Their identities and locations come only from Wikidata (CC0 1.0), credited as "Wikidata contributors."
- A pack whose locations come from other sources credits them in the same places, for example Reba, Reitsma and Seto (2016) (CC BY 4.0) and Natural Earth (public domain). Keep the attribution when you share such a file.
- The schema files above are not in this repository. Their licences apply to the schema files only, not to the packs.
