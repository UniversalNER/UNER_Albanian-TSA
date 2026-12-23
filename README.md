# UNER_Albanian-TSA

Named-entity annotation of the Universal Dependencies treebank
[UD_Albanian-TSA](https://github.com/UniversalDependencies/UD_Albanian-TSA) under the
[Universal NER (UNER)](https://www.universalner.org/) guidelines, as part of the UNER project.

## Data

| split | sentences | tokens | PER | ORG | LOC | names |
|---|---|---|---|---|---|---|
| test | 60 | 922 | 5 | 1 | 8 | 14 |

File: `sq_tsa-ud-test.iob2`, in the layout of the other UNER datasets: token id, token,
UNER label (IOB2), original label (`-`), annotator. Sentences, sentence ids, tokens and
split are UD's (release r2.18; TSA has a test split only). Tokens are UD's syntactic words,
and `# text` is those words joined by spaces, as in some other UNER datasets; UD's original
text is in the treebank itself.

The annotator column is `-` on words outside a name; on names it is `both` where the two
annotators agreed, or the id of the annotator whose label was kept. The annotator ids are
`megi` (Megi Nuhaj) and `alex` (Alex Thomo).

Labels: PER, ORG, LOC. The type OTH, used while annotating (nationalities, languages,
named events), is removed from the released file.

## Source

TSA is Albanian Wikipedia text. The treebank was created by Marsida Toska at Uppsala University;
see its README for details. No article used in `UNER_Albanian-Wikipedia` shares a run of 8
consecutive words with a TSA sentence (checked by script when that dataset was sampled).

## Annotation

Both annotators, Albanian speakers, labelled all 60 sentences separately, by hand, with no
automatic draft, under the UNER guidelines and the written Albanian rules in
`albanian-notes.md`. Disagreements were decided together and logged.

## Inter-annotator agreement

Entity-level F1 over this treebank and UD_Albanian-STAF together (260 sentences, 55 names
in the final labels), computed as UNER does (exact span and type, OTH left out): PER 1.000,
ORG 1.000 (one name), LOC 0.938; together 0.981. There are too few names for figures per
treebank.

## Licence

[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), like the UD treebank
and most UNER datasets.

## Citation

If you use this dataset, please cite the dataset and the Universal NER paper, and credit the
[UD_Albanian-TSA](https://github.com/UniversalDependencies/UD_Albanian-TSA) treebank, created by
Marsida Toska. A paper describing the Albanian UNER
datasets is in preparation; its citation will replace the first one below.

This dataset:

```
@misc{nuhaj2026unertsa,
  title={{UNER\_Albanian-TSA}: Named Entity Annotation of the {UD\_Albanian-TSA} Treebank under the {Universal NER} Guidelines},
  author={Megi Nuhaj and Alex Thomo},
  year={2026},
  url={https://github.com/UniversalNER/UNER_Albanian-TSA}
}
```

Universal NER:

```
@inproceedings{
  mayhew2024universal,
  title={{Universal NER}: A Gold-Standard Multilingual Named Entity Recognition Benchmark},
  author={Stephen Mayhew and Terra Blevins and Shuheng Liu and Marek Šuppa and Hila Gonen and Joseph Marvin Imperial and Börje F. Karlsson and Peiqin Lin and Nikola Ljubešić and LJ Miranda and Barbara Plank and Arij Riabi and Yuval Pinter},
  booktitle={Proceedings of the 2024 Conference of the North American Chapter of the Association for Computational Linguistics (NAACL)},
  year={2024},
  url={https://aclanthology.org/2024.naacl-long.243/}
}
```
