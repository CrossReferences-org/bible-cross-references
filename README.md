# Cross-References Data

Phrase-level Bible cross-references exported from [CrossReferences.org](https://crossreferences.org).

This dataset is derived from the Treasury of Scripture Knowledge (originally anchored to KJV phrasing) and restructures it so that each translation has its own anchor phrases mapped to its own text and versification.

If you want to explore the data _interactively_, check out the [Bible Reader](https://crossreferences.org/read/19/23/BSB/) (code is [here](https://github.com/CrossReferences-org/reader-template)).

## Phrase-Level References
References are attached to the words they explain, usually a word or short phrase, sometimes the whole verse, as in the Treasury of Scripture Knowledge. When a verse holds several ideas, this shows the reader why each passage is cited, and lets them follow one thread at a time.

**Job 1:21** has four anchor phrases. Below are its references as one list for the verse, and then grouped by phrase.

> saying: “**Naked I came**<sup>1</sup> from my mother’s womb, and naked I will return. **The LORD gave**<sup>2</sup>, and **the LORD has taken away**<sup>3</sup>. **Blessed be the name of the LORD**<sup>4</sup>.”

**As one list for the verse** (27 references):

> Gen 3:19 · Gen 30:2 · Gen 45:5 · 1 Sam 3:18 · 2 Sam 16:12 · 1 Kgs 12:15 · 2 Kgs 20:19 · Job 1:11 · Job 2:10 · Ps 34:1 · Ps 39:9 · Ps 49:17 · Ps 89:38-52 · Eccl 5:15 · Eccl 5:19 · Eccl 12:7 · Isa 24:15 · Isa 42:24 · Isa 45:7 · Lam 3:38 · Amos 3:6 · Matt 20:15 · Acts 4:28 · Eph 5:20 · 1 Thess 5:18 · 1 Tim 6:7 · Jas 1:17

**Anchored to phrases:**

|  | Phrase | References |
|---|---|---|
| 1 | Naked I came | Gen 3:19 · Ps 49:17 · Eccl 5:15 · Eccl 12:7 · 1 Tim 6:7 |
| 2 | The LORD gave | Job 2:10 · Gen 30:2 · Eccl 5:19 · Lam 3:38 · Jas 1:17 |
| 3 | the LORD has taken away | Gen 45:5 · 2 Sam 16:12 · 1 Kgs 12:15 · Ps 39:9 · Isa 42:24 · Isa 45:7 · Amos 3:6 · Matt 20:15 · Acts 4:28 |
| 4 | Blessed be the name of the LORD | Job 1:11 · 1 Sam 3:18 · 2 Kgs 20:19 · Ps 34:1 · Ps 89:38-52 · Isa 24:15 · Eph 5:20 · 1 Thess 5:18 |

For a reader, the grouping is what makes a long list usable: you can follow the thread you care about and leave the rest. The Treasury of Scripture Knowledge kept that grouping, but tied it to KJV wording. Carrying it into other translations meant finding each anchor phrase in each translation's own text, which is part of the main work behind this dataset.

## On Curation
The reference set is not a verbatim copy of TSK. References are added, split, merged, or removed where doing so serves the reader. Such changes are deliberate and conservative (currently well under 1% of the set) and are expected to grow modestly as the project matures.  

The aim is to improve the connections themselves, not to pile more references onto every verse. References are removed when they make more sense in the other direction, or when they depend on KJV phrasing that doesn't carry into other translations. A shorter, sounder list serves the reader better — and following the references onward, from verse to verse, recovers the wider picture when it is wanted. 

Refinements are released in rolling updates; [the report](general_report.md) tracks anchor quality across translations.

## Format

### JSON

The json folder includes everything you need to get started with your own app or research.
#### bible_books.json
```json
{
    "id": 1,
    "name_eng": "Genesis",
    "name_fra": "Genèse",
    "name_afr": "Genesis",
    "abbreviation_eng": "Gen",
    "abbreviation_fra": "Gn",
    "abbreviation_afr": "Gen"
  },
```
#### bible_verses.json
```json
{
    "id": 10,
    "book_id": 1,
    "kjv_ch": 1,
    "kjv_vs": 1,
    "kjv_sort": 1,
    "kjv_text": "In the beginning God created the heaven and the earth.",
    "bsb_ch": 1,
    "bsb_vs": 1,
    "bsb_sort": 1,
    "bsb_text": "In the beginning God created the heavens and the earth.",
    "aov_ch": 1,
    "aov_vs": 1,
    "aov_sort": 1,
    "aov_text": "IN die begin het God die hemel en die aarde geskape.",
    "lsg_ch": 1,
    "lsg_vs": 1,
    "lsg_sort": 1,
    "lsg_text": "Au commencement, Dieu créa les cieux et la terre."
  },
```

#### cross_references.json
```jsonc
{
    "verse_id": 10,  // References are for this verse
    "sort": 1,
    "kjv": "beginning",  
    "bsb": "beginning",  // The phrase in the verse to which the references are anchored
    "aov": "IN die begin",
    "lsg": "commencement",
    "s21": "commencement",
    "refs": [   // Each entry is a collection of verses meant to be one reference
      [166970, 166980, 166990],  // Prov 8:22-24
      [169170],                  // Prov 16:4
      [248100],                  // Mark 13:19
      [261190, 261200, 261210],  // John 1:1-3
      [300490],                  // Heb 1:10
      [306170]                   // 1 John 1:1
    ]
  },
```

### Anchors on the entire verse
From `v3.0`, an anchor on the entire verse can be marked with `whole_verse` instead of repeating the verse as its phrase:

```jsonc
{
    "verse_id": 266330,   // John 11:35, "Jesus wept."
    "sort": 1,
    "whole_verse": true,  // Only there when true
    "kjv": "",            // Always empty in all five translations
    "bsb": "",
    "aov": "",
    "lsg": "",
    "s21": "",
    "refs": [ ... ]
  },
```

- **A missing `whole_verse` means false.**
- An empty phrase _without_ `whole_verse` still means that the anchor has no phrase in that translation.
- The anchor covers the whole text of its `verse_id`, in every translation. It is only used for verses that are a single record in every translation.
- In the TSV files its `anchor` is `*`.
- Anchors are being converted progressively. Until then, an anchor on the entire verse still has the verse's text as its phrase.

### TSV
Each translation has a single TSV file with five columns:

| Column | Description |
|---|---|
| `book` | Book abbreviation in the translation's language |
| `chapter` | Chapter number |
| `verse` | Verse number |
| `anchor` | The phrase in the verse that the cross-references are anchored to. `*` means the entire verse; empty means there is no phrase in this translation |
| `references` | Target references, separated by `\|` |

Example (`tsv/crossreferences_bsb.tsv`):

```
Gen	1	1	beginning	Prov 8:22-24|Prov 16:4|Mark 13:19|John 1:1-3|Heb 1:10|1 John 1:1
```

Example (`tsv/crossreferences_s21.tsv`):

```
Gn	1	1	commencement	Pr 8:22-24|Pr 16:4|Mc 13:19|Jn 1:1-3|He 1:10|1 Jn 1:1
```

Example of an anchor on the entire verse:

```
John	11	35	*	John 11:33|Gen 43:30|Job 30:25|Ps 35:13-15|Ps 119:136|Isa 53:3|Isa 63:9|Jer 9:1|Jer 13:17|Jer 14:17|Lam 1:16|Luke 19:11,41|Rom 9:2-3|Heb 2:16-17|Heb 4:15
```

### SQL

The [`queries`](queries/) folder has a few [DuckDB](https://duckdb.org) queries that run
straight against the JSON files — top-cited verses, densest chapters, and so on.
Run them from inside that folder, since the paths are relative:
```
cd queries
duckdb < verses_most_often_cited.sql
```
They double as worked examples if you want to write your own. When you read `cross_references.json`, name its columns, as shown in [the JSON readme](json/Readme.md#reading-it-with-duckdb).


## Translations

| Code | Translation | Language | Status | License |
|---|---|---|---|---|
| KJV | King James Version | English | Complete | Public domain |
| BSB | Berean Standard Bible | English | Complete | Public domain |
| LSG | Louis Segond 1910 | French | Complete | Public domain |
| S21 | Segond 21 | French | Complete | Used with permission from Société Biblique de Genève |
| AOV | Afrikaanse Ou Vertaling | Afrikaans | Complete | Public domain |

**Note on S21:** The Segond 21 Bible text is © Société Biblique de Genève. This dataset contains only the anchor phrases (short fragments used to locate cross-references within a verse), not the full Bible text.

## License

The cross-reference data in this repository is dedicated to the public domain under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). You may use, change and share it for any purpose, also commercially, without asking.

### A request, not a condition

If you use this data, please mention [CrossReferences.org](https://crossreferences.org) somewhere, so that others can find it and be helped by it too.

Releases before v3.1 required this, for that same reason. But we don't want to hinder anyone, so now we simply ask.

## Corrections

Corrections are welcome. [Open an issue](../../issues/new?title=Correction:%20&labels=correction&body=**Verse:**%20%0A**Anchor%20phrase:**%20%0A**Reference:**%20%0A%0A**Why:**%20)
with the verse, the anchor phrase, and why you think the reference is wrong.
Note that the data files are _generated exports_, so pull requests against them
can't be merged.

## Starting Source
The digital base is the TSK text published by JustVerses (`tskxref.txt` in their `tsk.zip`, dated 2011-06-28; SHA-256 `6741647c7ab23c3710d1f070a7413994d1059b64dc3e7fc13ebc50f281e35e54`). It served as the starting point: the TSK's chronological notes were left out because they are out of scope for this project, and entries that don't match the printed TSK are corrected against the print as they are found.

## About

This data is maintained as part of [CrossReferences.org](https://crossreferences.org). The Treasury of Scripture Knowledge is a remarkable work, and this project stands on it gratefully. The aim is to make it accessible across translations, languages, and devices, as well as to refine it where appropriate.
