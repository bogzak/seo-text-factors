# Impact assessment

Use the [editorial rules](core-factors.md) for what to change and the cases below for how to prioritize. Each case has a matching row in [Google](google.md#ranking-estimates) and [Yandex](yandex.md#ranking-estimates). Read only the selected engines. The case numbers identify scenarios. Rule numbers identify editorial guidance.

## Assess one change at a time

Record the query group, market, device if known, intended URL, actual ranking URL if known and page version. For a new page compare a sound plan with a version missing the proposed element. Always describe the starting defect. Fixing an absent identifier and repeating one already present have different effects.

- **Reader risk before the fix.** 3 means the reader will likely make a consequential mistake or fail the task. 2 means finding, understanding or verifying the answer is difficult. 1 means minor friction. 0 means no meaningful issue. Address dangerous or false claims, access barriers and verified violations first, then missing essentials and finally refinements.
- **Query fit.** Can someone identify this object, action and constraint from the available content for this specific query? A precise tutorial for a different platform can score poorly here.
- **Page quality.** Can a reader use, trust and verify the page for its stated purpose, even without the query? A precise but unreliable tutorial for the right platform can fail here. These are editorial judgments. Separate them by engine if access or evidence differs.
- **Organic ranking.** Estimate the plausible change in position for each selected engine under comparable conditions. Give direction, magnitude, confidence and reasoning. Isolate other outcomes, including indexing, result eligibility, duplicate selection, restrictions, images, snippets, AI citations and clicks. If only one of these outcomes is supported, leave rank unknown.

## Scale

Fit and quality describe the magnitude of change, not the current score of a page. Engine tables show ranking potential followed by confidence. For example **H/M** means high potential with medium confidence. Expand codes into ordinary language for the reader.

| Code | Change in fit or quality | Potential effect on organic position |
|---|---|---|
| H | Changes whether the main task can be completed or the key claim trusted | Plausible substantial change in suitability for the target query or a material problem in an area the engine evaluates |
| M | An important condition, evidence or usability gap changes | Plausible change for a subset of queries while the core answer remains useful |
| L | Small improvement | The answer is already identifiable and the remaining contribution is limited |
| 0 | No material change | No independent shift expected under the stated assumptions |
| ? | Insufficient information | No defensible forecast for position. Explain what can still be checked. |

**Confidence** is high (H) for a directly supported conclusion such as an explicitly ignored element, medium (M) for a documented mechanism with a clear connection to the defect, low (L) for an indirect inference. A question mark has no assigned confidence. Downgrade or withhold the forecast if the source, locale, product or page does not match. A patent, field name or assessor instruction alone warrants unknown ranking impact.

**Direction** is separate from magnitude. The default hypothesis is possible improvement after fixing a real gap for the intended query. Removing an inaccurate claim can reduce visibility for an unsuitable query while improving quality. Never promise recovery after a restriction. Do not sum estimates, infer algorithm weights or project one page's result to the site.

## Query and answer

| Case | Rules | Situation and scope | Reader | Fit | Quality |
|---|---|---|---:|:---:|:---:|
| S01 | 1 | **Buying intent.** A technology explainer is the only result for a purchase query. Provide the appropriate ordering page. The article may already be excellent. | 3 | H | 0 |
| S02 | 1, 19 | **Wrong answer type.** Benefits replace pricing, or a definition replaces selection criteria. Give the relevant price, calculation or decision rule. | 3 | H | H |
| S03 | 2, 8 | **Lost constraint.** Restore a decisive negative, direction, version or prerequisite. Confirm it changes the answer. | 3 | H | M |
| S04 | 2, 6 | **Ambiguous term.** Resolve a word or acronym with several meanings. The underlying subject is already correct. | 2 | M | M |
| S05 | 3 | **Missing decision step.** Add a subquestion without which the reader cannot decide. For optional cases evaluate only the affected queries. | 3 | H | H |
| S06 | 4 | **Duplicate URLs.** Two pages differ only by a city name. Identify the preferred URL or a genuine difference in the offer. | 1 | 0 | 0 |
| S07 | 5 | **Symptom only.** Add a verified way to distinguish the fault and identify the compatible part. | 3 | H | H |
| S08 | 5, 6 | **Missing model code.** Only an internal nickname appears. Add the exact identifier needed to distinguish the requested variant. | 3 | H | M |
| S09 | 5, 7 | **Equivalent synonym.** A clear synonym already identifies the object. Add the audience term only if it helps recognition. | 1 | L | 0 |
| S10 | 7 | **Unrelated mentions.** The words refer to different objects or senses. State the actual relationship. | 3 | H | M |
| S11 | 8, 9 | **Wrong limit.** A unit, threshold or condition is attached to the wrong model. Correct it and reassess the affected queries. | 3 | H | H |
| S12 | 9, 12 | **List overpromises.** A shared heading applies to only some variants. The rows themselves are accurate. | 2 | M | M |

## Presentation and evidence

| Case | Rules | Situation and scope | Reader | Fit | Quality |
|---|---|---|---:|:---:|:---:|
| S13 | 10 | **Wrong product in headings.** Both title and main heading identify another product and the page purpose is unclear. | 3 | H | H |
| S14 | 10 | **Generic titles.** Similar titles make distinct pages hard to tell apart. Highlight the actual difference. | 2 | M | L |
| S15 | 10 | **Description only.** The description is inaccurate while visible copy is correct. If a false snippet determines a purchase, raise reader risk to 3. | 2 | 0 | 0 |
| S16 | 11 | **Detached condition.** A useful answer is under a misleading heading or separated from a qualification. | 2 | M | M |
| S17 | 12 | **Table units.** Label unclear columns and units. If a wrong decision is likely, assess the specific error under S11. | 2 | M | M |
| S18 | 13 | **Buried answer.** An answer is hidden among advertising or introductory material. Make the path obvious on mobile. | 2 | L | H |
| S19 | 14 | **Vague internal anchors.** Several “more” links lead to different destinations without context. Fit and position refer to the target, quality to the linking page. | 2 | M | L |
| S20 | 14 | **Missing image description.** A meaningful illustration lacks a text alternative. The written conclusion is already present. | 2 | 0 | M |
| S21 | 15 | **Unreliable key claim.** Correct a central factual error where acting on it carries serious consequences. Verify the original evidence. | 3 | M | H |
| S22 | 15, 16 | **Missing method.** Identify who measured what, the method and how the evidence supports the recommendation. | 2 | L | H |
| S23 | 16 | **Misattribution.** The wrong speaker may be credited with a commitment. Confirm wording and authority before publishing. | 3 | L | H |
| S24 | 17 | **Derivative article.** A summary adds no way to decide. Supply an original calculation, exception or reproducible method. | 2 | M | H |
| S25 | 18 | **Stale current answer.** Update an obsolete price or rule for a current query. Keep past terms for historical queries. | 3 | H | H |
| S26 | 18 | **Confused dates.** Publication and event dates are mixed up. Facts about the offer remain correct. | 2 | L | M |

## Page type, access and risks

| Case | Rules | Situation and scope | Reader | Fit | Quality |
|---|---|---|---:|:---:|:---:|
| S27 | 19 | **Incomplete definition.** Add the distinction from a similar concept. A short answer may suffice. | 2 | M | M |
| S28 | 20 | **Blocked tutorial.** Supply the missing permission, step or prerequisite without which the task fails. | 3 | H | H |
| S29 | 21 | **Variant mismatch.** The selected model has another variant's price, contents or description. Reconcile all visible fields. | 3 | H | H |
| S30 | 22 | **Missing service terms.** Verify the service area, same-day availability and confirmation conditions required by the query. | 3 | H | H |
| S31 | 23 | **Unsupported ranking.** An editorial product ranking is just specifications. Explain the method, trade-offs and each placement. | 3 | H | H |
| S32 | 24 | **Wrong locale.** Adapt the actual offer, language or workflow to the target market and version. | 3 | H | H |
| S33 | 25 | **Minor typo.** Fix a typo without semantic consequences. Use S08 or S11 if it changes an identifier or condition. | 1 | 0 | L |
| S34 | 25, 26 | **Filler.** Cut boilerplate and repetition that impede access to the answer. Preserve useful labels. | 2 | L | M |
| S35 | 27 | **Keyword abuse.** Resolve verified manipulative keyword lists, robot-only text or similar abuse. Check the policy before classifying it. | 2 | L | H |
| S36 | 27 | **Scaled low-value pages.** Investigate large-scale rewrites or automated catalogs made to capture searches with no useful contribution. | 2 | M | H |
| S37 | 28 | **Irrelevant listings.** Suitable offers exist but are hard to find among irrelevant items. Improve selection and ordering. | 2 | H | M |
| S38 | 28 | **Unusable category.** No matching stock or a broken filter or checkout. Fit and quality reflect restoring the offer or function. Position refers to copy alone. | 3 | H | H |
| S39 | 29 | **Missing crawler text.** People see the answer, but the selected crawler demonstrably misses it. If people also miss it, reassess reader risk and quality. | 0 | H | 0 |
| S40 | 30 | **Markup only.** An old price remains only in structured data. The visible page is correct. | 2 | 0 | 0 |
| S41 | 30 | **Systematic generation error.** A template or generation process corrupts the primary answer across a page type. Fix the source and verify edge cases. | 3 | H | H |

## Controls when the useful answer stays the same

These assume identical meaning, availability and usefulness, with no deception or abuse. If the change introduces a defect, assess that defect instead.

| Case | Rules | Situation and scope | Reader | Fit | Quality |
|---|---|---|---:|:---:|:---:|
| S42 | 10 | **Meta keywords.** Add a keywords meta tag to an already complete page. | 0 | 0 | 0 |
| S43 | 11 | **Heading count or order.** Change only the number of headings or H2/H3 order, preserving clarity and accessibility. | 0 | 0 | 0 |
| S44 | 26 | **Word count.** Change only length without adding value, losing meaning or introducing spam. | 0 | 0 | 0 |
| S45 | 7, 26 | **Mechanical targeting.** Adjust density, forms, term spacing, order, bolding, first-100-word placement or a tool score with no substantive benefit. | 0 | 0 | 0 |
| S46 | 6, 25 | **Uniqueness score.** Replace terms with synonyms just to raise a score. If a name or distinction is lost, reassess the resulting defect. | 0 | 0 | 0 |
| S47 | 25, 29 | **Necessary repetition or tabs.** Keep necessary price-list or standards wording, or use a tab with easily accessible preloaded text. | 0 | 0 | 0 |
| S48 | 3, 11, 26 | **Redundant AI formatting.** Duplicate an FAQ or slice the same answer into artificial fragments without improving navigation. | 0 | 0 | 0 |
| S49 | 15, 16, 18 | **Cosmetic trust signals.** Add a signature, review label, date or citations without improving verification. Never imply a review that did not happen. | 0 | 0 | 0 |

## Report and verify

For a brief, give each material requirement an acceptance test and explain priority. For an audit, lead with the priority order. A compact finding can include the query and passage, proposed edit, reader risk, change in fit and quality, then direction, potential, confidence and evidence for each selected engine. Tell the reader exactly which outcome to check. Leave internal case codes out unless useful.

- Save the original version, date, query set and prediction. Select comparable unchanged pages. For new content compare pages of similar age and purpose.
- After recrawling, confirm the answer is accessible and the expected URL appears. Compare coverage of intended and unsuitable queries. For position, compare the same query and URL in comparable markets, devices and periods within each engine. If the URL changes, assess both URLs and the group.
- Check completion, wrong selections and requests for clarification for page quality. For snippet changes, inspect the actual result and compare click-through rate at similar positions. Measure AI visibility separately where available.
- Account for demand, seasonality, changing results, stock, other releases and the comparison group. Low volume or simultaneous changes limit attribution. No impressions alone cannot establish crawl failure.
