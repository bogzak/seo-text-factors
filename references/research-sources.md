# How to use the evidence

Use this guide to trace a recommendation to its sources. Check that each source covers the search engine, product, language and outcome in question. Explain which part of the evidence supports the recommendation. When a conclusion depends on current product behavior, verify the live source and state any limitation.

## Research coverage

The study covered **17 topics**. It searched the available text of **2,929 patent publications**, **605 official guidance documents** and **418 court PDFs**. The detailed review covered 166 passages from 50 guidance documents and 58 claims from 42 patent publications.

### Research topics and editorial checks

The numbers refer to the [30 editorial rules](core-factors.md). Use the [49 assessment cases](impact-assessment.md) to judge the priority of a specific edit.

| Research topic | What the agent checks | Rules |
|---|---|---|
| 1. Search intent and the user's task | Does a pricing query lead to a price or a way to calculate it? | 1–3, 19, 20 |
| 2. Exact matches | Can a shopper find the right part by its full model number, including the suffix? | 5, 6 |
| 3. Term frequency and proximity | Do the terms refer to the same item, or do they just appear close together? | 7, 25, 26 |
| 4. Meaning and relationships | Does “USB-C to HDMI” still identify the correct direction after a rewrite? | 7, 8 |
| 5. Conditions and units | Does “up to eight hours” specify the operating mode? | 2, 8, 9 |
| 6. Page titles and search snippets | If the result promises free delivery, where did that claim come from? | 10, 30 |
| 7. Passages, questions and answers | Will readers who jump to a section see the exception that changes the answer? | 3, 11 |
| 8. Lists and tables | Does the heading apply to every row, and are the units clear? | 9, 12 |
| 9. Access to the main content | Can readers and search crawlers each access the answer on mobile? | 13, 29 |
| 10. Originality and duplication | Do the services or delivery terms actually differ between city pages? | 4, 17, 27 |
| 11. Evidence and page quality | Who tested the product, under what conditions and with what result? | 15–17 |
| 12. Dates and freshness | Is the price valid for the period in the query? | 18 |
| 13. Spam and unnecessary repetition | Which repetitions help identify a product, and which are keyword stuffing? | 25–27 |
| 14. Links and images | Can a reader tell where a linked image leads? | 14 |
| 15. Products, selection and firsthand experience | Do the listed products meet the stated criteria? What supports each recommendation? | 21, 23, 28 |
| 16. Language and region | Does the business actually serve the area named on the local page? | 22, 24 |
| 17. AI and automated publishing | Does a generated listing still promise delivery when the product is out of stock? | 27, 30 |

### Search systems, methods and guidance

| Source | Examples reviewed | How the skill uses them |
|---|---|---|
| [Google’s ranking systems guide](https://developers.google.com/search/docs/ranking/ranking-systems-guide) | BERT, RankBrain, neural matching, passage ranking, freshness systems and the reviews system | Check meaning in context, time-sensitive facts and the evidence behind editorial reviews. |
| Yandex’s published accounts of [Palekh and Korolyov](https://www.yandex.com/company/history) and [YATI](https://habr.com/ru/companies/yandex/articles/529658/) | Historical approaches to matching queries with [titles and page content](https://yandex.ru/company/news/2017-0823) | Check whether a paraphrase preserves the reader's intent and constraints. |
| Google Search court records | [Query-based Salient Terms (QBST)](https://oag.dc.gov/sites/default/files/2024-08/1033%20-%20Redacted%20Opinion.pdf#page=40), [Topicality (T*)](https://www.justice.gov/media/1398871/dl#page=1) and [RankEmbed](https://www.justice.gov/media/1398866/dl#page=2) | Ask which terms a good answer might contain even if the query omits them. Verify exact identifiers for rare queries. |
| [US patent examples](#selected-patent-examples) and [Russian patent examples](#selected-russian-patent-examples) | [Phrase-based indexing](https://patents.google.com/patent/US7536408B2/en#claims), [information gain](https://patents.google.com/patent/US12326889B2/en#claims), [BM25 and semantic matching](https://patents.google.com/patent/RU2829065C1/ru#claims) | Check what a related phrase explains and what new information helps the reader decide. |
| Publisher guidance | [Google on E-E-A-T](https://developers.google.com/search/docs/fundamentals/creating-helpful-content), [Yandex on page quality (ЭПОС)](https://yandex.ru/support/webmaster/ru/epos) and [keyword stuffing](https://yandex.com/support/webmaster/en/threat/seo-text) | Verify who did the work, whether readers can complete their task and whether repetition serves a purpose. |

Historical records also described term frequency, query term coverage, field weighting (BM25F) and the context around a match. These descriptions prompted checks for missing terms and misleading combinations of words. They provide no target keyword density or ideal distance between words.

The review did not test live algorithms or measure ranking gains. Patents describe possible techniques, and historical records cannot establish current use.

## What supports a recommendation

| Evidence | Appropriate use | Limit |
|---|---|---|
| Page, product record, firsthand test or original measurement | Establish a defect or check a claim about the offer | A verified fact alone cannot predict a position |
| Public description of a ranking system or a policy | Identify a mechanism, scope or risk under specific conditions | The guidance gives no ranking weight for an individual edit |
| Publisher guidance | Design a useful page and identify plausible effects | Advice can concern presentation, indexing or usability |
| Quality rater guidelines | Distinguish the quality of the page itself from how well a result meets a specific need | Raters do not determine individual search rankings |
| Court record, historical schema or patent | Identify a hypothesis and terms worth checking | Dates, task, field scope, claim dependencies and deployment status matter |
| Observed site performance | Refine a forecast for the analyzed query and market | Simultaneous releases, seasonality and competing changes can confound it |

Ranking estimates in this package are editorial judgments for specified changes. The sources in each engine’s table explain the mechanism, advice or limits behind the assessment. The ratings come from the skill’s editorial scale. A field name alone is especially weak evidence. Check whether it describes a site, URL, link, snippet or other object, and whether it is historical or deprecated. No private records or historical data dumps are required to use this package.

## Google

For page-specific advice, start with the [Google module](google.md). It links the [ranking systems guide](https://developers.google.com/search/docs/ranking/ranking-systems-guide), [publisher guidance](https://developers.google.com/search/docs/fundamentals/creating-helpful-content), [spam policies](https://developers.google.com/search/docs/essentials/spam-policies) and specific product documentation to individual cases.

- The [Search Quality Evaluator Guidelines](https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf) distinguish **Page Quality** (how well a page fulfills its purpose) from **Needs Met** (how well a result satisfies the user’s query). See sections 0.1 and 14. The skill’s query relevance check focuses on the subject, action and constraints expressed in the text. Its ratings are independent of Google’s rater scales. Section 4.6.6 is useful for distinguishing reuse with a valuable contribution from low-effort copying. Section numbers can change across editions.
- In the US search case, [Nayak's testimony, ECF 975, PDF pages 15–17](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.975.0.pdf#page=15) describes retrieval and multiple scoring steps. [Lehman's testimony, ECF 937, PDF pages 7–10](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.937.0.pdf#page=8) discusses a historical memo. Distinguish making a page identifiable from moving an already relevant page higher.
- The [2024 opinion, paragraphs 93–95](https://oag.dc.gov/sites/default/files/2024-08/1033%20-%20Redacted%20Opinion.pdf#page=40) and [ECF 935, PDF pages 109–110](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.935.0.pdf#page=109) discuss Query-based Salient Terms (QBST), words or phrases expected in a useful answer even when the query omits them. A person may describe a broken appliance part without knowing its name. Verify the diagnosis and compatibility before naming the part. Avoid adding every part number found in search results.

### Selected patent examples

These are technical illustrations. Use the specific publication and claims, including the independent claim behind a dependent one. A granted patent cannot establish present use.

| Public record | Editorial question | Inference to avoid |
|---|---|---|
| [US8661012B1, claim 1](https://patents.google.com/patent/US8661012B1/en#claims) and [US10452718B1, claim 1](https://patents.google.com/patent/US10452718B1/en#claims) | Does the substitution preserve the meaning of the whole phrase? | A universal rule to delete stop words or add synonyms |
| [US7716216B1, claim 1](https://patents.google.com/patent/US7716216B1/en#claims) | Do the heading and one list item together support the claim? | A fixed maximum distance between terms |
| [US7536408B2, claim 1](https://patents.google.com/patent/US7536408B2/en#claims) and [US8078629B2, claims 1 and 5](https://patents.google.com/patent/US8078629B2/en#claims) | Which actual fact would a related phrase help explain? | A quota of related words |
| [US10019513B1, claim 1](https://patents.google.com/patent/US10019513B1/en#claims) and [US9940367B1, claim 1](https://patents.google.com/patent/US9940367B1/en#claims) | Are the terms that express the answer present as well as the question? | Treating an answer passage score as a URL position |
| [US10592540B2, claims 1 and 6–8](https://patents.google.com/patent/US10592540B2/en#claims), [US10180964B1, claim 1](https://patents.google.com/patent/US10180964B1/en#claims) and [US11409748B1, claims 1 and 8](https://patents.google.com/patent/US11409748B1/en#claims) | Does the task need a quantity, steps or a comparison? | A universal bonus for a list or table |
| [US8041713B2, claim 1](https://patents.google.com/patent/US8041713B2/en#claims) | Can someone recognize the subject outside the template? | Assuming every navigation term is ignored |
| [US12326889B2, claim 1](https://patents.google.com/patent/US12326889B2/en#claims) | What additional information does this page offer someone who already saw a related answer? | A fixed percentage of novelty for every page |
| [US7953720B1, claim 1](https://patents.google.com/patent/US7953720B1/en#claims) | Do conflicting answers refer to the same conditions? | A ranking bonus for a citation count |

## Yandex

For page-specific advice, start with the [Yandex module](yandex.md). [Yandex’s page quality guidance (ЭПОС)](https://yandex.ru/support/webmaster/ru/epos) covers relevance, product selection and the quality of the answer. [Presentation guidance](https://yandex.ru/support/webmaster/ru/recommendations/presentation) addresses access to the main information. [Yandex’s SEO text policy](https://yandex.com/support/webmaster/en/threat/seo-text) distinguishes keyword stuffing from legitimate repetition. Track inclusion in [Alice AI answers](https://yandex.ru/support/webmaster/ru/alice) separately from organic rankings.

### Selected Russian patent examples

Read the Russian claims when translation changes a condition. These public records illustrate possible mechanisms. They cannot establish how an edit will affect rankings.

| Public record | Editorial question | Inference to avoid |
|---|---|---|
| [RU2829065C1, claims 1–4](https://patents.google.com/patent/RU2829065C1/ru#claims) | Do the name and the surrounding explanation identify the intended task? | A target keyword density or a known weight in the final ranking |
| [RU2775815C2, claims 1 and 8–10](https://patents.google.com/patent/RU2775815C2/ru#claims) | Do two properties actually belong to the same product? | A fixed distance between terms or a bonus for repeating the query in every field |
| [RU2815896C2, claim 1](https://patents.google.com/patent/RU2815896C2/ru#claims) | Does the evidence support the facts in a generated snippet? | Equating snippet verification with page ranking |
