# How to use the evidence

Read this when a recommendation is disputed or the user wants its basis. Select evidence for the engine, product, language and outcome at issue. Use the linked public documents, not the number of sources, to justify a claim. A publisher can revise a document. When a conclusion depends on current product behavior, verify the live source and state any limitation.

## What supports a recommendation

| Evidence | Appropriate use | Limit |
|---|---|---|
| Page, product record, firsthand test or original measurement | Establish a defect or check a claim about the offer | A verified fact alone cannot predict a position |
| Public description of a ranking system or a policy | Identify a mechanism, scope or risk under specific conditions | No published weight for the individual edit follows |
| Publisher guidance | Design a useful page and identify plausible effects | Advice can concern presentation, indexing or usability |
| Assessor guidance | Separate a page's purpose and quality from satisfaction of a specific query | Human scores do not set individual positions |
| Court record, historical schema or patent | Identify a hypothesis and terms worth checking | Dates, task, field scope, claim dependencies and deployment status matter |
| Observed site performance | Refine a forecast for the analyzed query and market | Simultaneous releases, seasonality and competing changes can confound it |

Ranking estimates in this package are editorial judgments for specified changes. A public source linked to a case supports the mechanism, general advice or boundary named in that row. It does not assign that case a letter grade. A field name alone is especially weak evidence. Check whether it describes a site, URL, link, snippet or other object, and whether it is historical or deprecated. No private records or historical data dumps are required to use this package.

## Google

For production decisions start with the [Google module](google.md). It links the [ranking systems guide](https://developers.google.com/search/docs/ranking/ranking-systems-guide), [publisher guidance](https://developers.google.com/search/docs/fundamentals/creating-helpful-content), [spam policies](https://developers.google.com/search/docs/essentials/spam-policies) and specific product documentation to individual cases.

- The [Search Quality Evaluator Guidelines](https://static.googleusercontent.com/media/guidelines.raterhub.com/en//searchqualityevaluatorguidelines.pdf) distinguish page quality from how well a result meets a need. See sections 0.1 and 14. Section 4.6.6 is useful for distinguishing reuse with a valuable contribution from low-effort copying. Section numbers can change across editions.
- In the US search case, [Nayak's testimony, ECF 975, PDF pages 15–17](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.975.0.pdf#page=15) describes retrieval and multiple scoring steps. [Lehman's testimony, ECF 937, PDF pages 7–10](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.937.0.pdf#page=8) discusses a historical memo. Distinguish making a page identifiable from moving an already relevant page higher.
- The [2024 opinion, paragraphs 93–95](https://oag.dc.gov/sites/default/files/2024-08/1033%20-%20Redacted%20Opinion.pdf#page=40) and [ECF 935, PDF pages 109–110](https://storage.courtlistener.com/recap/gov.uscourts.dcd.223205/gov.uscourts.dcd.223205.935.0.pdf#page=109) discuss salient answer terms. A person may describe a broken appliance part without knowing its name. Verify the diagnosis and compatibility before naming the part. Avoid adding every part number found in search results.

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
| [US12326889B2, claim 1](https://patents.google.com/patent/US12326889B2/en#claims) | What does this add for someone who has already read another answer? | A fixed percentage of novelty for every page |
| [US7953720B1, claim 1](https://patents.google.com/patent/US7953720B1/en#claims) | Do conflicting answers refer to the same conditions? | A ranking bonus for a citation count |

## Yandex

For production decisions start with the [Yandex module](yandex.md). [EPOS](https://yandex.ru/support/webmaster/ru/epos) discusses relevance, useful selections and the quality of the answer. [Presentation guidance](https://yandex.ru/support/webmaster/ru/recommendations/presentation) addresses access to the main information. [SEO text guidance](https://yandex.ru/support/webmaster/ru/threat/seo-text) distinguishes abuse from legitimate repetition. Evaluate [Alice AI](https://yandex.ru/support/webmaster/ru/alice) separately from ordinary search.

### Selected Russian patent examples

Read the Russian claims when translation changes a condition. These public records illustrate possible mechanisms. They provide no independent forecast for current rankings.

| Public record | Editorial question | Inference to avoid |
|---|---|---|
| [RU2829065C1, claims 1–4](https://patents.google.com/patent/RU2829065C1/ru#claims) | Do the name and the surrounding explanation identify the intended task? | A BM25 density target or a known final weight |
| [RU2775815C2, claims 1 and 8–10](https://patents.google.com/patent/RU2775815C2/ru#claims) | Do two properties actually belong to the same product? | One required term window or a bonus for repeating a query in every field |
| [RU2815896C2, claim 1](https://patents.google.com/patent/RU2815896C2/ru#claims) | Does the evidence support the facts in a generated snippet? | Equating snippet verification with page ranking |
