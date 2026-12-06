# Use case MBG: Collecting and analysing Indonesian news on Makan Bergizi Gratis

Last updated **6 December 2026**. Data to **30 November 2026**.

Five outlets, Infobank News, Kontan, NusaBali, RMOL and VIVA, contributed MBG
articles in every study month, and their searches reached back to 1 August
2026; this page calls them the *constant panel*. In June 2026 they returned
1.63 times as many articles about *Makan Bergizi Gratis* (MBG), Indonesia's
national free-meals programme, as in October 2025, the busiest earlier month,
though the evidence that June exceeded that peak is borderline. From August to
November 2026 they returned fewer every month than in October 2025; by
November, about a fifth as many. If the searches missed more articles in the
later months, that could explain some or all of the fall.

Over the whole study, **5 January 2025 to 30 November 2026** (**17,428
articles** from **52 outlets**), food poisoning and corruption investigations
were the two largest named topics after one large mixed group, and negative
tone labels outnumbered positive ones in both. The topic model left 37.8% of
articles unassigned and fails our own stability tests.

The [practical guide](practical-guide.md) covers installation and collection.
To run a search of your own, start with [Try a new search](#try-a-new-search).

## Background: what is MBG?

MBG is run by the National Nutrition Agency (*Badan Gizi Nasional*, BGN) and
serves school students, pregnant women, breastfeeding mothers and young
children. Local service units called SPPG (*Satuan Pelayanan Pemenuhan Gizi*)
prepare and distribute the meals. BGN links SPPG procurement to local
farmers, fishers, cooperatives and small businesses, so reporting spans food
safety, procurement, public spending and political accountability.

The corpus starts on **5 January 2025**, when BGN formally introduced the
2025 programme. Official context:
[launch statement](https://www.bgn.go.id/news/artikel/bgn-akan-memulai-program-mbg-secara-bertahap),
[frequently asked questions](https://www.bgn.go.id/faq) and
[SPPG quality oversight](https://www.bgn.go.id/news/siaran-pers/bgn-perkuat-pengawasan-sppg-untuk-menjaga-kualitas-penyelenggaraan-program-mbg).

## Coverage peaked in June 2026, then fell

![After a June 2026 peak, the five constant-panel outlets returned fewer MBG articles every month from August to November 2026 than in October 2025; the line and its 95% intervals lie below the October 2025 level in all four months](assets/mbg/topic_trendline.png)

All three outlet panels in the figure reach their highest point in June
2026. The panel of outlets present before June 2026 rose
above its October 2025 level again in September 2026, so the fall after June
does not show at every outlet.

**How sure is the June peak?** October 2025 was the busiest month before June
2026 in every panel. On the constant panel, the 95% confidence interval for
June's 1.63 times, 1.04–2.11, only just excludes 1, so the rise is borderline.

| Outlet panel | Outlets | Oct 2025 articles | Jun 2026 articles | June / peak | 95% CI |
|---|---:|---:|---:|---:|---:|
| Present in all 23 months | 7 | 406 | 615 | 1.51× | 0.97–1.93 |
| Constant panel | 5 | | | 1.63× | 1.04–2.11 |
| Present in at least 21 months | 10 | 628 | 909 | 1.45× | 0.96–2.00 |
| Present before June 2026 | 38 | 901 | 2,387 | 2.65× | 1.80–3.45 |
| All outlets (retrieved volume) | 52 | 901 | 2,848 | | |

Including Poskota widens the interval across 1 (1.53×, 0.99–2.00). Without KG Media (Kompas, Kontan, Grid and Tribunnews)
the panel gives 1.74× (1.07–2.25). The June rise is clear across outlets that
appeared before June, but different outlets contributed in different months,
so changes in which archives the searches reached could explain part of that
rise. Archive gaps add uncertainty outside all these intervals. Constant-panel
counts are withheld because, with the earlier edition, they would reveal
counts below ten.

**After June.** Every interval from August to November lies below 1, against
both October 2025 and June 2026, and excluding the four KG Media outlets gives
similar levels. If the searches missed more articles in the later months, that
could explain some or all of the fall.

| Month | Constant panel vs June (95% CI) | Constant panel vs Oct 2025 peak (95% CI) | Without KG Media, vs Oct 2025 peak (95% CI) |
|---|---:|---:|---:|
| Aug 2026 | 0.38 (0.26–0.56) | 0.62 (0.40–0.79) | 0.57 (0.36–0.73) |
| Sep 2026 | 0.35 (0.23–0.53) | 0.57 (0.36–0.75) | 0.54 (0.34–0.70) |
| Oct 2026 | 0.30 (0.21–0.44) | 0.49 (0.32–0.63) | 0.48 (0.31–0.59) |
| Nov 2026 | 0.13 (0.09–0.20) | 0.21 (0.13–0.28) | 0.23 (0.14–0.30) |

## Food poisoning and corruption investigations are the largest named topics

The topic model, BERTopic, assigned 10,848 articles to 14 topics. Student
food poisoning (1,606 articles) and corruption investigations (1,573) are the
two largest named topics; a mixed group of 4,807 is larger, and 6,580 articles
(37.8%) are unassigned.

![Food poisoning (1,606 articles) and corruption investigations (1,573) are the two largest named topics; the mixed group (4,807) and the unassigned articles (6,580, 37.8%) are each larger than both](assets/mbg/topic_size_bar.png)

The mixed group (T0 in the figures) is a merge, not one subject: it combines
103 of the model's 219 underlying clusters, against a median of two for the
other topics, and mixes food-safety and governance reports with unrelated
stories. Labels summarise each topic's frequent Indonesian terms and a review
of article assignments. The model fails our
[stability tests](#topic-resolution-and-stability), and topic membership
varied across model runs, so these numbers are descriptive.

### When the named topics peaked

The busiest month of each named topic lines up with dated news.
Corruption-investigation articles were most numerous in June 2026, the month
prosecutors named three former BGN officials as suspects
([Named suspects](#named-suspects)). Food-poisoning articles were most
numerous in September 2026, around reports from Sidoarjo and Karo
([ANTARA on the Sidoarjo poisoning](https://www.antaranews.com/berita/5724388/kepala-bgn-akui-keracunan-mbg-di-sidoarjo-karena-kelalaian-sppg)).
The mixed group also peaked in June 2026, around school holidays and calls to
halt MBG. These subjects describe each peak month's coverage; they do not
explain the peaks.

These peak months count all outlets, so they are retrieved volume (see the
[coverage chart](#coverage-and-limits)); Kompas supplied 338 of the 676
food-poisoning articles in September 2026. On the constant panel, the mixed
group and corruption investigations also peaked in June 2026, while food
poisoning peaked in September 2025.

For the three largest groups combined, the constant panel does not establish
a June rise: their June count was 1.40 times the panel's busiest earlier month
for these topics, September 2025 (95% CI 0.80–1.93). Among outlets present
before June it was 2.30 times the October 2025 peak (1.46–2.97). Both
multiples vary with the model run.

### Named suspects

**As reported 3 June 2026**, prosecutors named former BGN head Dadan
Hindayana and former deputies Lodewyk Pusung and Sony Sonjaya as suspects
in an investigation into alleged corruption involving SPPG sites. The June
T2 callout in the coverage chart refers to their status on that date. A
suspect designation does not establish guilt.
[Jawa Pos report, 3 June 2026](https://www.jawapos.com/kasuistika/2606030204/susul-dadan-hindayana-lodewyk-pusung-dan-sony-sonjaya-jadi-tersangka-korupsi-sppg)

**Status checked 5 December 2026.** On 14 September 2026 the South Jakarta
District Court rejected a pretrial challenge by Lodewyk Pusung to his suspect
designation. On 3 December 2026 the Attorney General’s Office said the case
against Dadan Hindayana, who is detained, had reached the prosecution stage
and would be filed with the district court within weeks. The same report still
names Sony Sonjaya and Lodewyk Pusung as suspects in the case alongside
Hindayana. It says six suspects, including Hindayana, were handed to
prosecutors in September 2026, but does not say who the other five were. As of
the 5 December check, the cited reports did not identify a trial or verdict.
This corpus does not track the case to judgment.
[CNN Indonesia, 14 September 2026](https://www.cnnindonesia.com/nasional/20260914092836-12-1403552/hakim-pn-jaksel-tolak-praperadilan-lodewyk-pusung)
[ANTARA, 3 December 2026](https://www.antaranews.com/berita/5895459/kejagung-pastikan-segera-limpahkan-dadan-hindayana-ke-pengadilan)

## Negative labels outnumber positive ones in both named topics

Negative labels outnumbered positive labels for both food poisoning and
corruption investigations. The classifier labelled 58.0% of food-poisoning
articles and 47.4% of corruption-investigation articles negative.

![Negative labels outnumber positive ones in food poisoning (58.0% negative) and corruption investigations (47.4% negative); other topics are drawn in lighter colours, sorted by negative share, with small topics pooled in the last row](assets/mbg/topic_sentiment_diverging.png)

With the predictions held fixed, the mean tone score of both topics stayed
negative in all five model runs. The mixed group's mean stays close to zero,
and the sign itself flips across runs.

A language model (the "reader") read the full text of 300 articles and also
put negative labels ahead of positive ones in both topics. Its agreement with
the classifier was 0.411 on Cohen’s κ (0 = chance, 1 = perfect); its labels
are model-based, not human-coded
([How reliable is the tone measure?](#how-reliable-is-the-tone-measure)).

Across the corpus, the classifier assigned 3,728 articles a positive label
(21.4%), 7,281 a neutral label (41.8%) and 6,419 a negative label (36.8%).
Within topics, the mean score is the average of `P(positive) − P(negative)`.
The chart pools topics wherever a label count falls between one and nine.

The Indonesian RoBERTa classifier was trained on comments and reviews. It
reads up to the first 512 tokens of headline and body, so long articles are
represented mainly by their opening. The scores describe textual tone, not
public opinion or programme effectiveness.

## What else news-watch can extract

These are worked examples for developers: what the extractors find in the same
articles, with the values and ranges this edition can publish.

### People

Among the multi-word names counted, Prabowo Subianto is the most-named
person: he appears in 4,727 articles, 27.1% of the corpus.

![Prabowo Subianto appears in 27.1% of MBG articles, more than any other multi-word name](assets/mbg/person_top_bar.png)

The chart’s multi-word filter drops people known by a single name, such as
Sudaryono, whom the extractor finds in 1,681 articles. Alias rules combine
known variants, such as Sony Sanjaya with Sony Sonjaya. A shared surname or
an ambiguous fragment such as Yusuf can still split or conflate identities.

The charts rank entities by the number of articles naming them. Some counts
are shown as ranges covering every value an earlier edition published, so
comparing editions cannot reveal fewer than ten added articles; bars end at
the lower limit and are ordered by it.

### Places

Sidoarjo and Karo, both named in the September 2026 poisoning reports, are
among the ten most-named places. Jakarta leads the place chart, appearing near
event terms in 541 articles, and Sidoarjo ranks third.

![Sidoarjo and Karo, named in the September 2026 poisoning reports, are among the ten most-named places; Jakarta leads with 541 articles](assets/mbg/place_top_bar.png)

A match needs an event phrase and a locative construction, so it can also
name an origin or destination; unrecognised fragments can still enter the
counts.

### SPPG kitchens

Palmerah (40 to 69 articles) and Tembok Dukuh (30) lead the kitchen chart.
Units in Karo and Sidoarjo, both named in the September 2026 poisoning
reports, are in the top ten.

![Palmerah and Tembok Dukuh are the most-named SPPG kitchens; the other eight share one range](assets/mbg/sppg_top_bar.png)

These are references extracted from articles, not an official count of
kitchens.

### People named together

Prabowo Subianto links to only two people, Dadan Hindayana and Nanik
Sudaryati Deyang; the denser group is around Sony Sonjaya. Dadan Hindayana and
Prabowo Subianto share the strongest edge, 616 articles (Jaccard 0.1069), and
stay the most co-mentioned pair at all seven threshold settings under both
versions of the spelling rules. A
co-mention does not establish a personal relationship: two people can appear
together as officials, critics or subjects of the same investigation.

![Prabowo Subianto links to only two people; the denser group is around Sony Sonjaya. Thirteen people in the largest co-mention component, each labelled by name and article count](assets/mbg/person_comention_network.png)

A name needs at least two words and 25 articles, and a link at least five
shared articles and a Jaccard overlap (the share of articles in either set
that are in both) of at least 0.05. The figure draws the largest group of
names, omitting links where the shared count or either person’s count outside
the overlap is between one and nine, so one person with only such links is
left out; labels use the ranges above.

## Coverage and limits

### What a headline search captures

A *search result* is one raw hit returned by a search, before any checks or
duplicate removal. An *article* is a search result that passed this study's
checks and remained after duplicate links and titles were removed. An
*outlet* is a news publisher.

A search result counts as MBG coverage only when its headline contains a
standalone programme term (`MBG`, `SPPG` or `BGN`) or an explicit programme
phrase. Articles that mention MBG only in the body, or name it in other words,
are left out. The searches returned 109,746 search results. Of these, 40,154
had a relevant headline inside the window, and 17,428 articles remained after
duplicates were removed. [Validation steps](#validation-steps) gives every
check.

Counts depend on how much of its archive each outlet exposed, so totals across
all outlets are retrieved volume, not a trend. Trend comparisons use fixed
outlet panels, chief among them the constant panel: outlets with at least one
article in every study month whose extension searches reached back to
1 August 2026 without an archive limit, a block or an empty parser
([method notes](#method-notes)). A fixed panel removes changes caused by
outlets entering or leaving the corpus, but gaps within an outlet's archive
can remain, and they could explain some or all of a fall.

![More outlets contributed from June 2026, so all-outlet topic counts are retrieved volume, not a trend: outlets contributing each month, and monthly articles in the three largest topics with the subjects in their peak months](assets/mbg/coverage_volume.png)

Gaps in the topic lines withhold small counts and totals that would disclose
them.

### Kompas search cap

Kompas counts are floors. Release 1.3.0 reads at most 38 result pages for
each seven-day Kompas search window. A probe of that limit on the Prabowo
searches found it cut off results in both periods, and more often after
August. Kompas was not re-collected with shorter windows. It appears only
from June 2026 and supplied 2,337 of all 17,428 articles (13.4%). The trend
comparisons exclude Kompas or show that excluding it changes nothing.

### Archive gaps in the extension

The extension flagged 38 of the 52 outlets: 27 for an archive limit, three
blocked, three with an empty parser and five that were searched back to
1 August but found few matching headlines. Tempo's search host no longer
resolves, and Bisnis and Surabaya Pagi refused search requests.

### Topic resolution and stability

By the stability rules we set in advance, this model is not stable: it passes
one of three tests, and no tested target passed all three. Treat topic-level
numbers as descriptive.

| Test | This model | Other targets that passed (even targets 8–40) |
|---|---|---|
| Shape (limits on dominant and very small topics) | Largest-topic ceiling exceeded in all five model runs | None in the model run shown here |
| Agreement between pairs of model runs | Mean adjusted Rand index (ARI; 1 = identical groupings) 0.617, above the 0.60 floor | 10–20, 28–40 |
| Survival under subsampling | 145 of 280 topic–subsample comparisons survived (51.8%), below the required two thirds | None |

The largest topic takes 44.3% of assigned articles, above the 40% ceiling.
The survival test refitted the model on 20 resamples, each dropping a random
10% of articles. Our advance rules then call for presenting topics as a
hierarchy; this page keeps the flat model so that it stays comparable with the
August 2026 edition.
No claim is made that this resolution is optimal.

Across five model runs, the largest topic held 44.3%–57.3% of assigned
articles, the three largest groups 44.1%–57.8% of the corpus, and the
unassigned share ranged from 33.8% to 40.7%. Eight of the 14 topics, including
the three largest, find a match (term-profile cosine of at least 0.70 and
article Jaccard of at least 0.50) in at least four of the five runs; for the
three largest, best-match Jaccard overlaps range from 0.49 to 0.66.

Peak months move less: in all five runs, retrieved volume put the
food-poisoning peak in September 2026, the corruption-investigation peak in
June 2026 and the mixed group's in June or October 2026. For the three largest
groups combined, the June multiple ranged from 0.73× to 1.61× on the constant
panel and from 1.20× to 2.30× on the before-June panel.

## Method notes

**Constant panel.** All five panel outlets were flagged in the extension
audit only because a monthly count from August to November fell below a
quarter of their June–July average, which is the change the panel measures.
NiagaAsia and Poskota published every month, but their searches reached back
only to 3 August and 18 August, so they are left out. The audit did not flag
Poskota, so a rule of "no flag at all" would have kept Poskota alone.

**Intervals.** The intervals resample whole days within each month, keeping
outlets from the same day together and finding the earlier peak again in each
draw (20,000 draws).

**Topic model.** BERTopic used `paraphrase-multilingual-MiniLM-L12-v2`
embeddings of headline and body. UMAP reduced them to five dimensions
(15 neighbours, minimum distance 0, cosine distance, seed 42), HDBSCAN found
clusters with a minimum cluster size of 15 and minimum samples of 5, and the
clusters were merged to a target of 15 groups, 14 topics plus the unassigned
group.

**Tone reader.** The reader was Qwen2.5-7B-Instruct, a four-bit build run
locally on the full title and body. A second, hosted model saw only the
reader's anonymised English notes, never the article text. The two models
share evidence, so they are not independent annotators.

### How reliable is the tone measure?

The reader's 300 articles came from the 6 August 2026 build, stratified by
topic and classifier label, and a second model reviewed its notes. To check
for drift, the same reader read 150 extension articles, stratified by month
and label, without that review. The table weights strata back to corpus size;
macro-F1 averages the per-label F1 scores, and the intervals measure sampling
uncertainty with the labels held fixed.

| Sample and reference labels | Articles | Cohen’s κ (95% CI) | Macro-F1 (95% CI) |
|---|---:|---:|---:|
| 6 August 2026 build, after the second model's review | 300 | 0.411 (0.323–0.498) | 0.617 (0.557–0.674) |
| 6 August 2026 build, reader's own labels | 300 | 0.427 (0.339–0.513) | 0.629 (0.569–0.685) |
| Extension, reader's own labels | 150 | 0.356 (0.236–0.466) | 0.583 (0.504–0.656) |

Across the 6 August 2026 build, neutral was the classifier’s most common
label, while the reader estimated 41.3% negative and 37.1% neutral; the 95%
interval for that difference, −5.5 to +13.4 percentage points, lets either
lead.

Estimated agreement was lower in the later sample, but the difference in κ,
−0.07 (95% CI −0.22 to +0.08), does not establish a decline. With 150
articles the check would reliably detect only a fall of about 0.2, so it
neither shows nor rules out moderate drift.

## Reproduce with news-watch

### Try a new search

This example searches JPNN and NusaBali for the same six queries over one week.
It is a starting point, not a replay of the runs behind this page;
[Collection history](#collection-history) describes those.

```bash
uv run newswatch \
  --method search \
  --keywords "mbg,makan bergizi gratis,program MBG,satuan pelayanan pemenuhan gizi,SPPG,badan gizi nasional" \
  --start_date "2026-06-01" \
  --daterange "2026-06-01/2026-06-07" \
  --scrapers "jpnn,nusabali" \
  --scraper-timeout 180 \
  --max-concurrent-scrapers 1 \
  --output_format jsonl \
  --output_path mbg-jpnn-nusabali.jsonl \
  --progress
```

### Collection history

The 6 August 2026 build (10,915 articles) combined several runs of
`--method search` with `--scrapers all`. The exact command line and collector
version were not recorded, and the build predates release 1.3.0, which
repaired Kompas historical search and other outlet adapters.
[Release history](changelog.md)

For the extension to 30 November 2026, release 1.3.0 first re-collected the
16 outlets that first appeared in June or July 2026, adding 660 articles for
a base of 11,575. It then searched all 52 outlets from 1 August to
30 November 2026 and added 5,853 articles. The run used
the six queries above with `--start_date "2026-08-01"` and
`--daterange "2026-08-01/2026-11-30"`. The same checks and duplicate removal
ran over the base and the extension together.

### Validation steps

Each collection passes four checks in order:

1. **Schema.** The collector’s eight fields are present.
2. **Study window.** The publication timestamp falls from
   2025-01-05 00:00:00 through 2026-11-30 23:59:59.
3. **Relevance.** The title contains a standalone `MBG`, `SPPG` or `BGN`, or
   one of `Makan Bergizi Gratis`, `Program MBG`, `satuan pelayanan pemenuhan
   gizi` or `Badan Gizi Nasional`. Matching is case-insensitive, and acronym
   boundaries reject collisions such as `PVMBG`.
4. **Duplicates.** Exact duplicate links go first, then titles that repeat
   after lowercasing and collapsing whitespace.

Replaying the checks on the 30 November 2026 build gives 109,746 search
results, all well-formed, 108,966 inside the window, 40,154 with a relevant
headline, 17,510 with distinct links and 17,428 articles with distinct
normalised titles. All 23 calendar months are represented.

## How this differs from the Prabowo study

The [Prabowo case study](use-case-prabowo.md) uses different settings, so
numbers on the two pages cannot be compared directly:

- **Checks.** MBG keeps headlines with a programme term and no minimum body length; Prabowo keeps headlines with the standalone word `prabowo` and at least 200 body characters.
- **Topic agreement.** The MBG mean ARI counts only articles assigned in both model runs; the Prabowo index counts every article.
- **Stability tests.** MBG resamples drop 10% of articles; Prabowo refits once on 99%.

## How to cite

**This guide.**

```bibtex
@misc{mabruri_usecase_mbg_2026,
  author       = {Okky Mabruri},
  title        = {Use case MBG: Collecting and analysing Indonesian news
                  on Makan Bergizi Gratis},
  year         = {2026},
  howpublished = {news-watch documentation, revised 5 December 2026},
  url          = {https://github.com/okkymabruri/news-watch/blob/main/docs/use-case-mbg.md}
}
```

**Software.** The repository’s citation file identifies release 1.3.0 and DOI
[10.5281/zenodo.14908389](https://doi.org/10.5281/zenodo.14908389).

```bibtex
@software{mabruri_newswatch,
  author    = {Okky Mabruri},
  title     = {news-watch},
  version   = {1.3.0},
  year      = {2026},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.14908389}
}
```

**News articles.** When quoting an article, cite the publisher, title,
publication date and URL; the corpus copy is a pointer, not the source of
record. This guide shares aggregates; article text stays private.
