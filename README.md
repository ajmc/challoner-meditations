# Challoner's Meditations for Every Day in the Year

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24762077.svg)](https://doi.org/10.5281/zenodo.24762077)

Bishop Richard Challoner's *Considerations upon Christian Truths and Christian Duties, Digested into Meditations for Every Day in the Year* (1753), a meditation for every day, long the standard book of mental prayer for English-speaking Catholics.

Prepared by Andrew McAlorum ([ORCID 0009-0001-0877-2043](https://orcid.org/0009-0001-0877-2043)) for [Way of Saints](https://wayofsaints.com).
About 300,549 words.

## Why this exists: what it adds to the scans

The scans on the Internet Archive are pictures of pages. The Archive also makes an automatic text of each
scan (OCR), but that text has not been corrected. It is full of misread words, mixes in running heads and page
numbers, breaks words across lines, and is not divided into the book's own parts. You can read the scans, but
you cannot easily search, quote, reuse or study their text.

This repository gives the text itself, corrected and divided the way the book divides it, in two forms: a JSON
file for software and a plain text file for reading. It can be:

- read on a phone or with a screen reader, which cannot read a scanned page;
- searched, quoted and copied without retyping;
- studied with text-analysis tools, or compared with other editions and translations;
- used as a starting point for proofreading, for example on [Wikisource](https://en.wikisource.org);
- built into other projects, as it is on [Way of Saints](https://wayofsaints.com).

The edition, the scans and every step of the method are recorded below, so the text can be checked against the
page and its limits are known. It is released under CC BY 4.0, so anyone may use it
for any purpose, with credit.

**Other copies online.** No free full text was found online: only scans, and 18th-century editions in subscription databases. The *Meditations for Every Day in the Year* on Wikisource is a different book, by Roger Baxter (1823).

## Source

- **Edition:** Philadelphia: Cummiskey, 1874 (both parts), and Dublin: James Duffy, 1859. The Webb edition on the Internet Archive (MN5108ucmf_1) is Fr. John Bell's abridgement, and was not used. In the public domain.
- **Scans** on the Internet Archive:
  - https://archive.org/details/ConsiderationsUponChristianTruths
  - https://archive.org/details/Meditations1859
  - https://archive.org/details/considerationsup00chaluoft

## Files

| File | What |
|---|---|
| `meditations.json` | `fixed`: the meditations for each date, by `MM-DD`; `movable`: those of the movable feasts and seasons, by days from Easter (`+0` is Easter Sunday). Each has a `title` and `paragraphs` |
| `meditations.txt` | The same, as plain text |

## Method

The OCR of every scan was compared word by word by a script. Where the scans disagree, the reading most of them give is kept, or, with two scans, the one that is a real word. Most OCR errors are random, so two scans rarely misread the same word in the same way, and comparing them removes most errors. Running heads, page numbers and words broken across lines were then removed, and the typeface's usual misreadings repaired.

### How much the text improves on the scans' OCR

The share of lower-case words that are not in a spelling dictionary:

| Text | Not in the dictionary |
|---|---|
| The Internet Archive's OCR of scan `considerationsup00chaluoft` | 2.07% |
| The Internet Archive's OCR of scan `Meditations1859` | 3.20% |
| The Internet Archive's OCR of scan `ConsiderationsUponChristianTruths` | 3.11% |
| **This text** | **0.57%** |

This is a rough upper bound on the errors: it also counts British spellings, old words, Latin and names. The scans' OCR also includes front matter and indexes.

## Conventions

Spelling, capitals and punctuation are the book's.

## Known limits

- **Some OCR errors remain.** The text was corrected by machine and has not yet been proofread in full by a person. Corrections are welcome.
- The third scan covers only July to December, so the first half of the year was compared between two scans only.

## How to cite

Use "Cite this repository" on GitHub, or the DOI [10.5281/zenodo.24762077](https://doi.org/10.5281/zenodo.24762077), which always leads to the latest version (this first release, v0.1, is [10.5281/zenodo.24762078](https://doi.org/10.5281/zenodo.24762078)). Please cite the original book as
well, as given under Source.

## Corrections

Corrections are welcome as an issue or a pull request. Please give the page of the scan.

## Licence

The book is in the public domain.
This text is released under CC BY 4.0 (see `LICENSE`): you may use it for any purpose, commercial use
included, provided you credit Andrew McAlorum (citing the DOI) and say if you changed it. Versions released before
December 2026 were CC0 1.0 and stay so.
