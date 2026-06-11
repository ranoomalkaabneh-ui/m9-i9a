# Integration 9A — Query Suite Notes

Fill in one section per query (Q1–Q8) with:
- **Intent:** one sentence stating what the query answers in business terms.
- **Result:** the first 5 rows (or triple count for CONSTRUCT, boolean for ASK).

Use the template below.

---

## Q1 — Authors at NeurIPS

**Intent:** Find all authors who have published at least one paper at the NeurLPS venue .

**Result:** first 5 rows 
http://aispire.example.org/publications/author000
http://aispire.example.org/publications/author001
http://aispire.example.org/publications/author100
http://aispire.example.org/publications/author004
http://aispire.example.org/publications/author111

## Q2 — Papers per topic

**Intent:** count how many papers are assigned to each research topic .

**Result:** first 5 rows:
http://aispire.example.org/publications/topic_interpretability,2
http://aispire.example.org/publications/topic_summarization,3
http://aispire.example.org/publications/topic_recommender-systems,2
http://aispire.example.org/publications/topic_self-supervised,5
http://aispire.example.org/publications/topic_attention,1

## Q3 — Canonical coauthor pairs

**Intent:** Find unique unordered pairs of authors who have coauthored at least one paper together.

**Result:** _ — first 5 rows._
http://aispire.example.org/publications/author000,http://aispire.example.org/publications/author001
http://aispire.example.org/publications/author000,http://aispire.example.org/publications/author100
http://aispire.example.org/publications/author000,http://aispire.example.org/publications/author004
http://aispire.example.org/publications/author000,http://aispire.example.org/publications/author111
http://aispire.example.org/publications/author000,http://aispire.example.org/publications/author039

## Q4 — Papers and DOIs

**Intent:**  List every paper and include its DOI when available while keeping papers without a DOI in the results.

**Result:** _ — first 5 rows, including one with unbound DOI._
http://aispire.example.org/publications/paper000,10.1000/p000
http://aispire.example.org/publications/paper001,
http://aispire.example.org/publications/paper002,
http://aispire.example.org/publications/paper003,10.1000/p003
http://aispire.example.org/publications/paper004,

## Q5 — Prolific authors (ASK)

**Intent:** Check whether the dataset contains at least one author who has written more than 10 papers.

**Result:** _ True_

## Q6 — 2023 papers with authors (CONSTRUCT)

**Intent:** Build an RDF graph of papers published in 2023 and their author links.

**Result:** _ — total triples emitted._(31)


## Q7 — Top 5 most-cited

**Intent:** Find the five papers with the highest citation counts.

**Result:** _ — five (paper, citationCount) rows._

http://aispire.example.org/publications/paper063,485
http://aispire.example.org/publications/paper043,475
http://aispire.example.org/publications/paper004,473
http://aispire.example.org/publications/paper007,470
http://aispire.example.org/publications/paper048,470

## Q8 — "Hinton" via SKOS

**Intent:** Find authors whose name matches "Hinton" through either a preferred SKOS label or an alternate SKOS label.

**Result:** _ — author URIs and which label matched._
http://aispire.example.org/publications/author000,http://www.w3.org/2004/02/skos/core#prefLabel
http://aispire.example.org/publications/author007,http://www.w3.org/2004/02/skos/core#altLabel
