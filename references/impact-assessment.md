# Impact assessment

Use the [editorial rules](core-factors.md) for what to change and the cases below for how to prioritize. Each case has a matching row in [Google](google.md#ranking-estimates) and [Yandex](yandex.md#ranking-estimates). Read only the selected engines. The case numbers identify scenarios. Rule numbers identify editorial guidance.

## Assess one change at a time

Record the target queries, market, page version and intended URL. Note the device and the URL that actually appears in each engine’s results when known. For a new page compare a sound plan with a version missing the proposed element. Explain what is wrong before proposing a change. Adding a missing model number and repeating an existing one are different edits.

- **Risk to readers before the edit.** 3 means the reader will likely make a consequential mistake or fail the task. 2 means finding, understanding or verifying the answer is difficult. 1 means minor friction. 0 means no meaningful issue. This priority still applies when the effect on rankings is unknown. Address dangerous or false claims, access barriers and verified violations first, then missing essentials and finally refinements.
- **Query relevance.** Does the available text identify the subject, action and constraints in this specific search query? A precise tutorial for a different platform can score poorly here.
- **Page quality.** Set the query aside. Is the purpose of the page clear? Can readers use, trust and verify its answer? A precise but unreliable tutorial for the right platform can fail here. These are editorial judgments. Separate them by engine if access or evidence differs.
- **Impact on organic rankings.** For each engine, estimate how much the page’s position could change for the target query, other things being equal. Give the direction, potential magnitude, confidence and reasoning. If the crawler misses the content or the engine excludes the URL, investigate that first. Report indexing, retrieval, selection among duplicate URLs, spam restrictions, image search, snippets, AI citations and clicks separately. Evidence for one of these outcomes alone leaves the ranking impact unknown.

## Scale

The tables estimate the size of the change in query relevance and page quality. The engine tables pair the potential size of a ranking change with confidence in the estimate. For example, **H/M** means a substantial change is plausible, with medium confidence. The ratings cannot predict a specific number of positions gained or the probability of reaching the top results. Explain codes in plain language.

| Code | Change in relevance or page quality | Potential impact on organic rankings |
|---|---|---|
| H | Changes whether the main task can be completed or the key claim trusted | The edit closes a major gap for the target query or corrects a serious issue in the main content that the engine explicitly evaluates |
| M | The answer is usable, but an important condition, supporting detail or access path changes | Plausible change for a subset of queries while the core answer remains useful |
| L | Small, localized change | The answer is already identifiable and the remaining contribution is limited |
| 0 | No material change | No independent shift expected under the stated assumptions |
| ? | Insufficient information | No defensible forecast for position. Explain what can still be checked. |

**Confidence** is high (H) for a directly supported conclusion such as an explicitly ignored element, medium (M) for a documented mechanism with a clear connection to the defect, low (L) for an indirect inference. A question mark has no assigned confidence. Downgrade or withhold the forecast if the source, locale, product or page does not match. If all you have is a patent, a historical field name or a quality rater guideline, mark the ranking impact as unknown.

**Direction** is separate from magnitude. Choose one of four outcomes for the edit — possible improvement, possible decline, no expected change or unknown impact. Unless the case says otherwise, assume the page is accessible and any offer is genuine. A fix may improve rankings if it makes the answer more relevant to the intended query. Removing an inaccurate claim can reduce visibility for an unsuitable query while improving quality. Never promise recovery after a restriction. Do not sum estimates, infer algorithm weights or project one page's result to the site.

## Query and answer

| Case | Rules | Situation and scope | Reader risk | Relevance | Page quality |
|---|---|---|---:|:---:|:---:|
| S01 | 1 | **Informational page for a purchase query.** Shoppers land on a technical article. Estimate the effect of directing them to a page where they can order instead. The article itself may be excellent. Adding “buy” to it alone has no expected effect. | 3 | H | 0 |
| S02 | 1, 19 | **Wrong answer type.** Benefits replace pricing, or a definition replaces selection criteria. Give the relevant price, calculation or decision rule. | 3 | H | H |
| S03 | 2, 8 | **Missing query constraint.** Restore the missing negation, direction, version or prerequisite. Confirm it changes the answer. | 3 | H | M |
| S04 | 2, 6 | **Ambiguous term.** Resolve a word or acronym with several meanings. The underlying subject is already correct. | 2 | M | M |
| S05 | 3 | **Missing decision step.** Answer the missing question the reader must resolve to decide. If it only matters to a subset of queries, reassess that subset. | 3 | H | H |
| S06 | 4 | **Duplicate pages.** Two pages differ only by a city name. Identify the preferred URL or a genuine difference in the offer. | 1 | 0 | 0 |
| S07 | 5 | **Symptom without a way to identify the fault.** Add a verified way to distinguish the fault and identify the compatible part. | 3 | H | H |
| S08 | 5, 6 | **Missing model number.** A shopper searches by model number, but the page only uses an internal name. Add the verified identifier. For extra repetitions of a number already clear on the page, see S45. | 3 | H | M |
| S09 | 5, 7 | **Clear synonym already in use.** A clear synonym already identifies the object. Add the audience term only if it helps recognition. | 1 | L | 0 |
| S10 | 7 | **Unrelated mentions.** The query terms appear on the page but refer to different things or have unrelated meanings. State the actual relationship. | 3 | H | M |
| S11 | 8, 9 | **Incorrect specification or limit.** A unit, threshold or condition is wrong for the selected model. The high estimate applies to queries that depend on this condition. Reassess the direction after correcting a false promise. | 3 | H | H |
| S12 | 9, 12 | **Misleading list heading.** A shared heading applies to only some variants. The rows themselves are accurate. | 2 | M | M |

## Presentation and evidence

| Case | Rules | Situation and scope | Reader risk | Relevance | Page quality |
|---|---|---|---:|:---:|:---:|
| S13 | 10 | **Wrong product in the title and heading.** Both the HTML `<title>` and main heading name another product, obscuring the page’s purpose. A minor template error confined to the title usually warrants a lower estimate. | 3 | H | H |
| S14 | 10 | **Generic page titles.** Similar titles make distinct pages hard to tell apart. Highlight the actual difference. | 2 | M | L |
| S15 | 10 | **Incorrect meta description.** Only the meta description is inaccurate. Check whether the snippet actually uses it for the query. If it does, the potential effect on the snippet is usually moderate. If the false claim appears and determines a purchase, raise reader risk to 3. In that case, the potential impact on the snippet is high if the engine continues to use the meta description. | 2 | 0 | 0 |
| S16 | 11 | **Condition separated from the answer.** A useful answer is under a misleading heading or separated from a qualification. | 2 | M | M |
| S17 | 12 | **Table units.** Label unclear columns and units. If a wrong decision is likely, assess the specific error under S11. | 2 | M | M |
| S18 | 13 | **Buried answer.** An answer is hidden among advertising or introductory material. Make the path obvious on mobile. | 2 | L | H |
| S19 | 14 | **Vague internal anchor text.** Several “more” links lead to different destinations without context. Assess relevance and ranking impact for the destination page and usability for the linking page. | 2 | M | L |
| S20 | 14 | **Missing alt text.** An informative image lacks alt text, but the page states the conclusion. The potential benefit for image understanding and image search is moderate. Assess those outcomes separately from web rankings. | 2 | 0 | M |
| S21 | 15 | **Unreliable key claim.** Correct a central factual error where acting on it carries serious consequences. Verify the original evidence. | 3 | M | H |
| S22 | 15, 16 | **Missing method.** Identify who measured what, the method and how the evidence supports the recommendation. | 2 | L | H |
| S23 | 16 | **Misattribution.** A quote may attribute a promise to the wrong person. Check the original record, who spoke and whether they had authority to make that commitment. | 3 | L | H |
| S24 | 17 | **Derivative article.** A summary adds no way to decide. Supply an original calculation, exception or reproducible method. | 2 | M | H |
| S25 | 18 | **Outdated information.** Update an obsolete price or rule for a current query. Keep past terms for historical queries. | 3 | H | H |
| S26 | 18 | **Publication date confused with event date.** Publication and event dates are mixed up. Facts about the offer remain correct. | 2 | L | M |

## Page type, access and risks

| Case | Rules | Situation and scope | Reader risk | Relevance | Page quality |
|---|---|---|---:|:---:|:---:|
| S27 | 19 | **Incomplete definition.** Add the distinction from a similar concept. A short answer may suffice. | 2 | M | M |
| S28 | 20 | **Missing prerequisite or step.** Explain the required permissions, prerequisite or omitted step. Reserve this rating for a procedure that cannot be completed. Reassess if only a final verification step is missing. | 3 | H | H |
| S29 | 21 | **Wrong product variant.** A shopper looking for a specific variant sees another model’s price, package contents or description. Correct the visible details. For an error confined to structured data, see S40. | 3 | H | H |
| S30 | 22 | **Missing service terms.** Verify the service area, same-day availability and confirmation conditions required by the query. | 3 | H | H |
| S31 | 23 | **Ranked product list without a rationale.** A ranked list of products gives only specifications. Explain the comparison method and trade-offs, and justify each product’s place in the list. | 3 | H | H |
| S32 | 24 | **Wrong language or market.** Adapt the actual offer, language or workflow to the target market and version. | 3 | H | H |
| S33 | 25 | **Minor typo.** Fix a typo without semantic consequences. Use S08 or S11 if it changes an identifier or condition. | 1 | 0 | L |
| S34 | 25, 26 | **Filler.** Cut boilerplate and repetition that impede access to the answer. Preserve useful labels. | 2 | L | M |
| S35 | 27 | **Keyword stuffing or hidden text abuse.** Check the policy before classifying keyword lists or hidden text as abuse. The high rating describes the potential size of a ranking loss if a violation is confirmed. Investigate exclusion separately. Fixing a violation cannot guarantee recovery. | 2 | L | H |
| S36 | 27 | **Low-value pages created at scale.** Check whether a site publishes large numbers of rewrites or catalog pages primarily to manipulate rankings, with little value to readers. AI use or a shared template alone cannot establish abuse. Assess potential losses if a violation is confirmed. Recovery after a fix is uncertain. | 2 | M | H |
| S37 | 28 | **Matching products buried in the list.** Suitable offers exist but are hard to find among irrelevant items. Improve selection and ordering. | 2 | H | M |
| S38 | 28 | **Unavailable products or broken checkout.** No suitable products are in stock, or a filter or checkout is broken. Ask the catalog owner to fix the problem. Relevance and page quality estimates refer to that fix. The ranking impact of rewriting copy alone is unknown. | 3 | H | H |
| S39 | 29 | **Main content missing from the crawler’s view.** Readers can see the answer, but it is missing from the HTML rendered for the selected crawler. Verify rendering before diagnosing the cause. Restoring crawler access is a high priority. If readers also cannot reach the answer, rate their risk as 3 and the potential improvement in page quality as high. | 0 | H | 0 |
| S40 | 30 | **Outdated price in structured data.** The visible price is correct. If a search feature displays the stale price from structured data, the risk of a misleading result is high. Verify the source and inspect the actual result. | 2 | 0 | 0 |
| S41 | 30 | **Recurring error in generated content.** A template or generation process corrupts the primary answer across a page type. Fix the source and verify edge cases. | 3 | H | H |

## Controls when the useful answer stays the same

These assume identical meaning, availability and usefulness, with no deception or abuse. If the change introduces a defect, assess that defect instead.

| Case | Rules | Situation and scope | Reader risk | Relevance | Page quality |
|---|---|---|---:|:---:|:---:|
| S42 | 10 | **Meta keywords.** Add a keywords meta tag to an already complete page. | 0 | 0 | 0 |
| S43 | 11 | **Heading count or order.** Change only the number of headings or the order of H2 and H3 headings, preserving clarity and accessibility. | 0 | 0 | 0 |
| S44 | 26 | **Word count.** Change only length without adding value, losing meaning or introducing spam. | 0 | 0 | 0 |
| S45 | 7, 26 | **Keyword changes that preserve meaning.** Adjust keyword density, word forms, spacing between terms, word order, bolding or placement in the first 100 words without changing meaning or usefulness. This estimate makes no claim about whether an engine uses lexical signals. | 0 | 0 | 0 |
| S46 | 6, 25 | **Rewording to raise an originality score.** Replace precise terms with synonyms solely to lower the similarity score reported by a plagiarism checker. If a name or distinction is lost, reassess the resulting defect. | 0 | 0 | 0 |
| S47 | 25, 29 | **Necessary repetition or tabs.** Retain necessary wording in a price list or standard, or use a tab to reveal text already loaded on the page. | 0 | 0 | 0 |
| S48 | 3, 11, 26 | **Duplicate content added for AI search.** Duplicate an FAQ or slice the same answer into artificial fragments without improving navigation. | 0 | 0 | 0 |
| S49 | 15, 16, 18 | **Cosmetic signs of credibility.** Add a byline, “reviewed by” label, date or citations without making the content easier to verify. Never imply a review that did not happen. | 0 | 0 | 0 |

## Report and verify

For a brief, give each material requirement an acceptance test and explain priority. In an audit, start with the most urgent fixes and explain why they come first. For each finding, identify the query, passage, proposed edit, risk to readers and changes in relevance and page quality. For each selected engine, state the expected direction, potential magnitude, confidence and evidence. Tell the reader exactly which outcome to check. Leave internal case codes out unless useful.

- Save the original version, date, query set and prediction. Select comparable unchanged pages. For new content compare pages of similar age and purpose.
- After recrawling, confirm the answer is accessible and the expected URL appears. Compare coverage of intended and unsuitable queries. For position, compare the same query and URL in comparable markets, devices and periods within each engine. If the URL changes, assess both URLs and the group.
- To evaluate page quality, track task completion, selection errors and requests for clarification. For snippet changes, inspect the actual result and compare click-through rate at similar positions. Measure AI visibility separately where available.
- Account for demand, seasonality, changing results, stock, other releases and the comparison group. Low volume or simultaneous changes limit attribution. Zero impressions alone do not prove that a crawler missed the page. A single observation cannot reveal the weight of a ranking signal.
