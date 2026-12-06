# Use case Prabowo: What headlines containing 'Prabowo' covered, October 2024 to November 2026

Last updated **6 December 2026**. Data to **30 November 2026**.

Foreign relations was the largest theme among the articles the topic model assigned to a topic. But from August to November 2026, the same 12 outlets returned about half as many foreign-relations articles per month as from November 2024 to July 2026. Energy (mostly forest and land fires), law enforcement (mostly an alleged illegal wiretapping of the president’s telephone) and party politics (largely the vice-presidential succession after Gibran Rakabuming Raka’s resignation) averaged more. With only 12 outlets, the intervals for these comparisons are probably too narrow.

The collection covers 71,015 articles from 56 outlets, from 20 October 2024, the day Prabowo Subianto took office, through 30 November 2026; 19,827 of them (27.9%) received no topic. A headline search misses some coverage and can catch stories about other people named Prabowo; [Coverage and limits](#coverage-and-limits) explains both.

## After July 2026, foreign relations fell and three themes rose

For the same 12 outlets, the *constant panel* searched in every month, none of the four intervals crosses 1 ([Coverage and limits](#coverage-and-limits) explains why comparisons use the panel).

![Ratios of monthly articles, August to November 2026 against November 2024 to July 2026, for the 12-outlet panel. Foreign relations lies below the same-monthly-average line at 0.48; energy, mining and environment (2.60), law enforcement (1.51) and party politics as assigned (1.49) lie above it, and no interval crosses the line.](assets/prabowo/theme_change_ratio.png)

The intervals come from 2,000 resamples of whole outlets; with only 12 outlets to resample, intervals of this kind tend to be too narrow. The Kompas search reached a page cap and left more results unread after August, so the comparison was repeated without Kompas and without the four KG Media outlets (Kompas, Kontan, Grid and Tribunnews); each interval stayed on the same side of 1.

| Theme | Constant panel (95% interval) | Without Kompas | Without KG Media | Without other-name headlines |
|---|---:|---:|---:|---:|
| Foreign relations | 0.48 (0.41 to 0.57) | 0.52 (0.42 to 0.59) | 0.50 (0.40 to 0.58) | unchanged |
| Energy, mining and environment | 2.60 (2.08 to 3.38) | 2.75 (2.03 to 3.57) | 2.78 (1.94 to 3.72) | unchanged |
| Law enforcement | 1.51 (1.13 to 2.10) | 1.81 (1.44 to 2.26) | 1.81 (1.43 to 2.27) | 1.45 (1.08 to 2.01) |
| Party politics, as assigned | 1.49 (1.21 to 1.90) | 1.63 (1.27 to 2.03) | 1.60 (1.22 to 2.01) | unchanged |

To see which stories lay behind the ratios, we read the panel articles from the collection that began on 17 August 2026 (*the extension set*). Energy, mining and environment rose mostly through coverage of forest and land fires, which supplied 459 of the theme’s 733 panel articles in the extension set. Law enforcement rose almost entirely in November 2026: 417 of its 549 panel articles there cover an alleged illegal wiretapping of the president’s telephone. Party politics rose largely through the succession of the vice president; [how those stories are classified](#the-leading-theme-depends-on-how-succession-coverage-is-classified) matters for its rise and its rank.

**As reported 3 November 2026**, the national police’s criminal investigation agency named Listyo Sigit Prabowo, a former national police chief, a suspect (*ditetapkan tersangka*) in that alleged wiretapping case. A suspect designation does not establish guilt. ([Media Indonesia, 3 November 2026](https://mediaindonesia.com/politik-dan-hukum/951908/polri-tetapkan-listyo-sigit-ahrie-sonta-dan-eko-hadi-tersangka-penyadapan-presiden-prabowo))

**Status checked 5 December 2026.** CNN Indonesia reported on 2 December that he remained a suspect in detention while the police investigation continued. The same report says the investigation had been widened into an alleged treason (*makar*) case in which six police officers, including him, were named suspects, and that the police had dismissed him from the force (*pemberhentian tidak dengan hormat*) after an ethics hearing. As of the 5 December check, the cited reports showed that no court had ruled on the allegation. ([CNN Indonesia, 2 December 2026](https://www.cnnindonesia.com/nasional/20261202063950-12-1433914/update-kasus-makar-ajudan-jokowi-diperiksa-listyo-tulis-surat))

His name also contains the standalone word `prabowo`. Excluding every headline that qualified only through his name or Angga Raka Prabowo’s removes 24 of the 417 wiretapping articles, and law enforcement is still 1.45 times its earlier level (95% interval 1.08 to 2.01). The other ratios are unchanged (table, last column).

## Foreign relations is the largest theme

Of the 51,188 assigned articles, foreign relations and state visits had 9,084 (17.7%), the largest of 17 themes. Party politics and public opinion accounts for 6,091 assigned articles (11.9%), followed by cabinet, appointments and protocol with 5,873 (11.5%). The themes group the 140 topics of the main model run, which all figures show.

![All 17 themes ranked by share of the 51,188 assigned articles. Foreign relations and state visits is the largest, at 9,084 articles (17.7%); party politics and cabinet coverage follow close together.](assets/prabowo/theme_size_bar.png)

The lead held across model runs. Foreign relations ranked first by size in the main model run and in five other model runs; party politics ranked second or third, and cabinet second to fourth. On the constant panel, foreign relations held 18.9% of assigned articles (95% confidence interval 17.3% to 20.9%) and ranked first in every resample. The boundaries of individual topics were only moderately stable ([Method notes](#method-notes) gives the agreement scores).

## The leading theme depends on how succession coverage is classified

We read the 230 articles about nominating a replacement vice president and placed them under party politics, along with assessments of the administration’s first and second years, which the automatic method had put under fiscal policy, and reports on student and public demonstrations. Gibran Rakabuming Raka’s resignation, the court disputes over his diploma and talk of impeachment before it, and the nomination of his replacement make up 363 of the theme’s 932 panel articles in the extension set. Counted that way, party politics leads the extension set.

Cabinet appointments is also a plausible category for the nominations; then party politics, energy and cabinet each hold 13% to 14% of the extension set’s assigned articles, with energy marginally ahead. If the assessments also return to fiscal policy, party politics falls below foreign relations.

| Assignment | Party politics, Aug to Nov vs earlier (95% interval) | Party politics, share of the extension set’s assigned articles | Foreign relations, same share |
|---|---:|---:|---:|
| As assigned: nomination under party politics | 1.49 (1.21 to 1.90) | 17.7% (14.5% to 21.3%) | 12.0% (10.1% to 13.9%) |
| Nomination as cabinet coverage | 1.15 (0.98 to 1.38) | 13% to 14% | 12.0% |
| Nomination as cabinet, assessments as fiscal policy | 1.02 (0.86 to 1.25) | 604 (11.5%) | 628 (12.0%) |

With the nomination counted as cabinet coverage, the interval for the rise in party politics also includes 1.

## What else news-watch can extract

The sections below are worked examples for developers: what news-watch’s tone, name and place extraction return for the same articles, with their limits.

### Tone: neutral labels lead, and law enforcement has the lowest score

Across all 71,015 articles, the classifier labelled 36,629 neutral (51.6%), 20,344 positive (28.6%) and 14,042 negative (19.8%). A language model (the "reader") read a stratified sample of 300 earlier articles and also placed neutral first, at an estimated 53.7% (95% interval 47.6% to 59.4%), so it is unclear whether neutral labels are a majority. In a later sample of 150 extension articles, the reader’s neutral share of 41.8% (33.9% to 49.3%) excludes the 56.3% the classifier labelled neutral, so on the new articles the classifier calls more articles neutral than the reader does. The reader’s labels are model-based, not human-coded ([How reliable is the tone measure?](#how-reliable-is-the-tone-measure)).

Law enforcement is the only theme in which negative labels lead, with 1,657 of its 3,415 articles (48.5%). In the reader’s labels for 28 law-enforcement articles, the interval for negative tone’s lead over the next category included zero, so which tone led there is uncertain.

![Negative, neutral and positive classifier labels as shares within each of the 17 themes. Law enforcement, in full colour at the top, is the only theme where negative labels lead; the other themes are muted.](assets/prabowo/topic_sentiment_diverging.png)

The classifier’s score is each article’s positive probability minus its negative probability. Law enforcement had the lowest mean, also when every theme was compared using the same mix of outlets. Greetings and formal language can raise its scores, which measure neither editorial stance nor public approval.

### People

With Prabowo Subianto and single-word names excluded, Joko Widodo, Gibran Rakabuming Raka and Teddy Indra Wijaya are named most often, and their article ranges overlap.

![The ten most-named people after excluding Prabowo Subianto and single-word names, each drawn as a bar from the lower to the upper limit of its article range and ordered by the lower limit. The ranges of Joko Widodo, Gibran Rakabuming Raka and Teddy Indra Wijaya overlap; Bahlil Lahadalia and Sufmi Dasco Ahmad close the list.](assets/prabowo/person_top_bar.png)

Article counts for people and places, in the charts and in the network, are *disclosure ranges*, not confidence intervals. Each range holds the current count and every value an earlier edition printed, with an upper limit at least 10 above each, so comparing editions cannot show how many articles were added. Both charts are ordered by the lower limit, not by exact count.

The extractor merges known name variants before counting. Ambiguous names and unrecognised aliases can still split one person across entries or join different people.

### Places

After Jakarta and Aceh, every place in the top ten is abroad. Jakarta leads the place ranking, with 1,600–2,099 articles.

![The ten places with the most articles containing a qualifying phrase, ordered by the lower limit of each article range. Jakarta comes first, followed by Aceh; the other eight, starting with Russia, are abroad, and six places start at 150.](assets/prabowo/place_top_bar.png)

A place qualifies only after *di*, *ke* or *dari* in a sentence containing an activity or event term, so it may be a destination or a point of departure, not a verified event site. The chart combines *Tiongkok* and *China*; Beijing keeps its city label, so an article can appear under both. “America (unspecified)” is *Amerika* where the text does not specify the United States.

### People named together

[Explore which people appeared in the same articles](assets/prabowo/person_comention_network.svg). The network is a lookup, not a finding: it draws all 125 names in the largest connected group, and hovering over a name shows its article range. It shows who appears together, not how often.

A line of one width joins every pair that shares at least five articles with a Jaccard overlap of at least 0.05.

## Coverage and limits

### What a headline search captures

A *search result* is one raw hit returned by a search, before any checks or duplicate removal. An *article* is a search result that passed this study’s checks and remained after duplicate links and titles were removed. An *outlet* is a news publisher. Here the checks are the date window, a headline containing `prabowo`, a body of at least 200 characters and a language check.

The corpus describes what those searches retrieved: a theme’s prominence depends both on what editors put in headlines and on how much of each outlet’s archive its search exposed. The archive check flagged 35 of the 56 outlets in the extension, most because their search archive reaches back only a few weeks, so August to October is thin. Monthly totals across all 56 outlets therefore measure how much each search retrieved, not how coverage changed, and every comparison over time uses the *constant panel*: 12 outlets that each contributed at least one article in all 26 months and passed the archive check ([Method notes](#method-notes) lists them and the check). An included outlet can still be incomplete, as Kompas shows below.

Because the rule matches the standalone word `prabowo` in any case, a headline naming Listyo Sigit Prabowo or Angga Raka Prabowo qualifies even if it says nothing about the president. In 145 articles, one of their names supplied the only standalone `prabowo` in the headline. They stay in the corpus; the [period comparison](#after-july-2026-foreign-relations-fell-and-three-themes-rose) shows what removing them changes.

The headline rule also misses articles that mention the president only in the body. A coverage audit of the 17 August 2026 build found 29,850 such search results among 91,218 in the date window; 2,318 of them named a flagship programme in the headline, and 15,926 came from Metro TV (the cause was not established). A search for the programme itself would find some of that coverage.

### Monthly coverage on the panel

The figure shows the panel’s monthly counts behind the period comparison, with August to November 2026 shaded.

![Monthly assigned articles from the 12-outlet constant panel for foreign relations, energy, law enforcement, party politics and cabinet coverage, on a common scale, with August to November 2026 shaded. Energy peaks in August 2026, law enforcement jumps in November 2026, party politics climbs in the final months and cabinet coverage peaks in the opening month.](assets/prabowo/theme_trendline.png)

Cabinet coverage’s busiest month was October 2024, and it remained the peak in every resample and every model run, although only 12 days of that month fall in the window.

### How much did the searches miss?

Kompas counts are lower bounds in both periods. Kompas contributed 17,057 of the 71,015 articles (24.0%): 15,527 of the 59,564 articles to 17 August (26.1%) and 1,530 of the 11,451 extension articles (13.4%). Its search reads at most 38 pages of each seven-day window, and a probe in December 2026 found that 27 of the 96 weeks to 17 August and 8 of the 16 extension weeks reached that limit, leaving an estimated 10.8% and 26.2% of the site’s search results unread. Unread search results include items that might have failed the study’s checks. The probe read the site’s current index, which may differ from the index at collection time.

Outlet shares reflect archive access as well as editorial coverage, so they cannot show which outlet published the most about Prabowo: Warta Ekonomi’s 4,067 articles span just 186 publication days.

Two audits checked coverage of the 17 August 2026 build; neither was repeated for the extension. Against the Kompas date index on ten sampled publication days, the corpus contained at least 98% of the indexed articles meeting the headline rule (95% interval 96.6% to 99.5%). Only Kompas had an independent reference set.

The second, an alternate-keyword search over 1 July to 14 August 2026, found 248 additional URLs whose normalised titles were absent from the corpus. It used the same portals and scrapers, so articles that both searches missed remain uncounted.

## Method notes

The figures and analyses use the 30 November 2026 build (ordered-link SHA-256 prefix `06855d92`). Its first 59,564 articles are the 17 August 2026 build (prefix `daf667b7`), unchanged.

- **Constant panel.** The 12 outlets are Detik, Harian Jogja, JPNN, Kompas, Kontan, Media Indonesia, Metro TV, Niaga Asia, NusaBali, RMOL, Suara Merdeka and VIVA, with 61,087 articles (86.0%). The archive check flagged an outlet when a month from August to November had no articles or fell below a quarter of the outlet’s own June and July average, whatever the reason for the fall.
- **Topics.** BERTopic used multilingual MiniLM embeddings (`paraphrase-multilingual-MiniLM-L12-v2`), minimum cluster size 120 and seed 42 on all 71,015 articles. Of the 140 topics, 120 inherited a theme from articles they shared with the 17 August model, and 20 were assigned after reading their terms and articles.
- **Topic stability.** Counting unassigned articles as one group, the five other model runs agreed with each other at a mean adjusted Rand index (ARI; 1 = identical groupings) of 0.641 (range 0.600 to 0.675). A model run on a random 99% of articles scored 0.579 against the main model run, below the 0.60 floor set in advance, and 0.888 on the articles both runs assigned to a topic. A saved topic was stable if, in at least four of the five other model runs, its match had similar vocabulary (cosine similarity ≥0.70) and a membership Jaccard overlap of at least 0.50: 119 of the 140 saved topics, with 44,292 articles in the main model run, or 62.4% of the full corpus.
- **Sentiment.** The Indonesian RoBERTa classifier (`w11wo/indonesian-roberta-base-sentiment-classifier`) read the title followed by the body, cut from the right at 512 model tokens. For longer stories, this gives the opening more weight.
- **Tone reader.** The reader was Qwen2.5-7B-Instruct, a four-bit build run locally on the full title and body. A second, hosted model saw only the reader's anonymised English notes, never the article text. The two models share evidence, so they are not independent annotators.
- **Entities.** Body text was processed with `cahya/bert-base-indonesian-NER` at a minimum score of 0.40. A person needed two name tokens and at least 25 articles to enter the network.

### How reliable is the tone measure?

On the earlier sample a second model reviewed the reader’s labels; the extension sample was drawn by month and label. The table measures agreement with the classifier by Cohen’s κ (agreement beyond chance; 0 = chance, 1 = perfect) and macro-F1 (the average of the per-label F1 scores).

| Sample and reference labels | Articles | Cohen’s κ (95% interval) | Macro-F1 (95% interval) |
|---|---:|---:|---:|
| Earlier sample, after the second model’s review | 300 | 0.346 (0.249 to 0.437) | 0.590 (0.529 to 0.648) |
| Earlier sample, reader’s own labels | 300 | 0.362 (0.271 to 0.450) | 0.587 (0.528 to 0.645) |
| Extension sample, reader’s own labels | 150 | 0.402 (0.292 to 0.514) | 0.609 (0.535 to 0.685) |

The agreement intervals for the two samples overlap; they reflect sampling uncertainty with both sets of labels held fixed.

## Reproduce with news-watch

### Try a new search

This command requests one page of results from Mongabay Indonesia’s public article API. It is a starting point, not a replay of the collection behind this page; [Historical collection command](#historical-collection-command) describes that. [Mongabay Indonesia’s guidance on article use](https://mongabay.co.id/pertanyaan-paling-sering-diajukan/)

```bash
uv run newswatch --method search --keywords prabowo --start_date 2024-10-20 \
  --scrapers mongabay --max-pages 1 --scraper-timeout 60 \
  --max-concurrent-scrapers 1 --output_format jsonl --output_path prabowo-mongabay.jsonl
```

### Historical collection command

For the corpus to 17 August 2026, the driver ran this command once per ordinary batch, on development code after version 1.2.5 ([release history](changelog.md)). `BATCH_SOURCES` held that batch’s comma-separated outlet list and `BATCH_FILE` its JSONL output. The batches included Kompas. Top-ups ran separately.

```bash
uv run newswatch --method search --keywords prabowo \
  --start_date 2024-10-20 --daterange 2024-10-20/2026-08-17 \
  --scrapers "$BATCH_SOURCES" --scraper-timeout 600 --max-pages 1000 \
  --max-concurrent-scrapers 3 --output_format jsonl --output_path "$BATCH_FILE" --progress
```

There is no CLI command for the extension. Its driver called the version 1.3.0 scrapers directly, one outlet per job, with the keyword `prabowo`, a start date of 17 August 2026 and at most 1,000 result pages. Search results published after 30 November were dropped, and the same checks ran with the earlier links and titles already counted as seen.

## How this differs from the MBG study

The [MBG case study](use-case-mbg.md) uses different settings, so numbers on the two pages cannot be compared directly. [That page lists the differences](use-case-mbg.md#how-this-differs-from-the-prabowo-study).

## How to cite

**This guide.**

```bibtex
@misc{mabruri_usecase_prabowo_2026,
  author       = {Okky Mabruri},
  title        = {Use case Prabowo: What headlines containing 'Prabowo' covered,
                  October 2024 to November 2026},
  year         = {2026},
  howpublished = {news-watch documentation, revised 5 December 2026},
  url          = {https://github.com/okkymabruri/news-watch/blob/main/docs/use-case-prabowo.md}
}
```

**Software.** The repository’s citation file identifies release 1.3.0 and DOI [10.5281/zenodo.14908389](https://doi.org/10.5281/zenodo.14908389).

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

**News articles.** Copyright in the source articles stays with their rights holders. When quoting an article, cite the publisher, author, title, publication date and URL.
