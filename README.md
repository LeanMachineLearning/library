# The Lean Machine Learning library site

**Site:** https://leanmachinelearning.org/library/

What is formalized in Lean Machine Learning, to discover in words and to review: the human-reviewed
core [LML](https://github.com/LeanMachineLearning/LML), the AI-written
[LMLExplore](https://github.com/LeanMachineLearning/LMLExplore), and
[Statlib](https://github.com/stat-lib/statlib), which LML builds on. Every page says which library a
result comes from; a result's page takes its statement apart, shows what it rests on by library and
who has reviewed it, and asks whether it is correctly stated.

It is built with the [LeanTrustBuilders](https://github.com/LeanTrustBuilders) tools: the three
libraries extracted as one dataset (the extractor, with three roots), the evidence stores
[LMLExplore-evidence](https://github.com/LeanMachineLearning/LMLExplore-evidence) and
[LML-evidence](https://github.com/LeanMachineLearning/LML-evidence) (Statlib's declarations are
reviewed in LML's), and `referee-site library`.

## What is here

| file | what it is |
|---|---|
| `site.toml` | the site: its libraries (each with its store and how it is written), navigation, sections, how to contribute |
| `topics.toml` | which folders of which library make up each topic; titles and summaries are shown as written |
| `scripts/roadmaps.py` | the roadmaps of [LMLRoadmaps](https://github.com/LeanMachineLearning/LMLRoadmaps) as the plans the site reads |
| `.github/workflows/site.yml` | the build: twice a day after LMLExplore's dataset, and every 15 minutes when a review was filed |

The literature comes from LMLExplore's `scripts/literature/annotations.py`, run on the three
libraries' dataset, and the papers from the `papers.json` LMLExplore's site publishes.

The characterizations of the libraries' definitions, on their pages under "What pins it down", are
the theorems of two catalogues, [lmlexplore-catalogue](https://github.com/LeanMachineLearning/lmlexplore-catalogue)
and [lml-catalogue](https://github.com/LeanTrustBuilders/lml-catalogue), whose newest datasets are
merged into the libraries' for the site. They show while a catalogue is built on the same versions of
what it shares with the libraries, Mathlib's included: otherwise the run warns and builds the site
without it.

A topic's main results are the claims of its modules: the `claims` of the `evidence/store.json` of
[LML-evidence](https://github.com/LeanMachineLearning/LML-evidence) (for LML and Statlib) and of
[LMLExplore-evidence](https://github.com/LeanMachineLearning/LMLExplore-evidence), library by library
in `site.toml`'s order, each in its store's order. Choose them there; a topic none of whose results
is claimed lists none. A topic with claims has as key notions the definitions its claims are stated
with, its own first; one without keeps every definition its modules' main sections name.

## Reviewing

How to review a declaration is explained in the
[contribution guide](https://leanmachinelearning.org/contribute/#review) of Lean Machine Learning.

## Building it locally

```bash
pip install "referee-site @ git+https://github.com/LeanTrustBuilders/referee-site@v0.26.0"
python3 scripts/roadmaps.py --roadmaps path/to/LMLRoadmaps --out plans.json
referee-site library --config site.toml --dataset DATASET --source path/to/LMLExplore --out site/ \
  --evidence path/to/LMLExplore-evidence/evidence --imports IMPORTS \
  --literature annotations.jsonl --papers papers.json --plans plans.json
```

`DATASET` is a release of this repository (`dataset-<commit12>`), and `IMPORTS` what
`evidence-store fetch-imports` writes. `#/check` on the site lists what the topics file, the
literature and the papers say that the dataset does not bear out.
