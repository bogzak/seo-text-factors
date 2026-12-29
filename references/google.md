# Google

## Writing and review

- Identify the subject in the words people use. Where useful, include that wording naturally in the page title, main heading and body copy. Preserve identifiers, conditions and relationships. Google describes both language understanding and passage ranking as ways of assessing relevance. Make each section understandable in context. [Search Essentials] · [Ranking systems]
- Check the title link and snippet in the actual search result. Google can generate a title link from several sources, including the HTML `<title>` and visible headings. It usually draws the snippet from page content and may use the meta description. Snippets can vary by query. Google ignores the keywords meta tag. [Title links] · [Snippets] · [Starter guide]
- Check the evidence, what the page adds and whether readers can complete their task. Explain who did the work and how when relevant. Use experience, expertise, authoritativeness and trustworthiness (E-E-A-T) to assess credibility. Google describes E-E-A-T as a framework for understanding quality, with no single ranking factor or score to target. [Helpful content]
- For reviews, verify that the reviews system covers the language and content type. It covers English and Russian, among other languages. It evaluates first-party, standalone content such as editorial reviews, comparisons and ranked lists. Customer reviews posted on product or service pages fall outside its scope. Give enough evidence in a ranked list for readers to choose without opening each full review. [Reviews system] · [Review guidance]
- Check whether Google can access the main content on the mobile page. Google does not click or type to load content. Distinguish an expandable panel with preloaded text from content fetched only after a click. Compare structured data with visible content. Check hidden text, keyword stuffing and scaled content abuse against the relevant policy. [Mobile indexing] · [Structured data] · [Spam policies]
- Use the [Search Console] performance report to compare pages, queries, countries and devices. Check the generative AI performance report separately when available. In query fan-out, a model runs related searches to gather information for an answer. These searches may suggest topics to investigate. Avoid creating near-duplicate pages or fragmenting content solely to appear in AI answers. [AI search guide] · [AI performance]

## Ranking estimates

Use the [case definitions and scale](impact-assessment.md). Each estimate applies to one change for the target query. The first value describes the potential size of a change in organic rankings. The second describes confidence in that assessment. H, M and L mean high, medium and low. **0** means no independent change is expected. **?** means the effect is unknown. State the direction separately. The sources explain the reasoning behind these editorial estimates.

| Case | Scenario | Potential / confidence | Basis and limits |
|---|---|:---:|---|
| S01 | Informational page for a purchase query | H/M | Shoppers need a page where they can order. Repeating “buy” cannot create one. [Relevance] |
| S02 | Wrong answer type | H/M | Answer the question the visitor came to resolve. [Helpful content] |
| S03 | Missing query constraint | H/M | A changed constraint alters the intended meaning. [Ranking systems] |
| S04 | Ambiguous term | M/M | Resolve the intended sense in the first relevant answer. [Ranking systems] |
| S05 | Missing decision step | H/M | Focus on what is essential for the task. [Helpful content] |
| S06 | Duplicate pages | ? | Check which URL Google chose as canonical and which pages it indexed. Ordinary duplication alone does not establish a penalty. [Canonical URLs] |
| S07 | Symptom without a way to identify the fault | M/M | The historical example concerns terms expected in an answer. Verify the diagnosis independently. [Relevance] · [Court opinion §95] |
| S08 | Missing model number | H/M | A verified model number can distinguish similar variants when someone searches for that number. [Search Essentials] |
| S09 | Clear synonym already in use | L/L | Language understanding may already connect both wordings. [Ranking systems] |
| S10 | Unrelated mentions | H/M | Make the relevant relationship clear. There is no established ideal distance between the words. [Ranking systems] |
| S11 | Incorrect specification or limit | H/M | Correcting a false claim can reduce impressions for queries the product no longer matches. [Relevance] |
| S12 | Misleading list heading | M/L | The estimate applies to correcting what the heading promises. Changing the list markup alone has no established ranking benefit. [Helpful content] |
| S13 | Wrong product in the title and heading | H/M | The estimate assumes confusion about the actual subject, beyond a minor template error. [Search Essentials] |
| S14 | Generic page titles | M/L | The clearest change may be a more distinctive title link in search results. [Title links] |
| S15 | Incorrect meta description | ? | Check whether Google used the meta description in the snippet for this query. [Snippets] |
| S16 | Condition separated from the answer | M/M | Passages help establish page relevance. No separate URL or position is implied for each section. [Ranking systems] |
| S17 | Table units | M/L | The benefit comes from clearer meaning. There is no established ranking benefit from a table tag alone. [Helpful content] |
| S18 | Buried answer | M/L | Making the answer easier to find is useful. The effect of moving one paragraph remains uncertain. [Helpful content] |
| S19 | Vague internal anchor text | M/M | Meaningful internal links help people and Google understand the destination. [Crawlable links] |
| S20 | Missing alt text | ? | Assess image understanding and image search separately. [Google Images] |
| S21 | Unreliable key claim | H/M | Trust matters particularly when mistakes can cause harm. Detection of this particular error is unknown. [Trust] |
| S22 | Missing method | M/L | Show the method and provenance. A byline alone cannot support this estimate. [Trust] |
| S23 | Misattribution | ? | Make it clear who made the statement. There is no established ranking benefit to positioning a name near a quote. [Helpful content] |
| S24 | Derivative article | M/M | Add something that helps readers decide. Google gives no target percentage for originality. [Helpful content] |
| S25 | Outdated information | H/M | Freshness matters for queries that call for recent information. [Ranking systems] |
| S26 | Publication date confused with event date | ? | Correcting a date in search results and updating the facts on the page are separate changes. [Publication dates] |
| S27 | Incomplete definition | M/L | Help the reader recognize the distinction. [Helpful content] |
| S28 | Missing prerequisite or step | H/M | Missing steps can prevent readers from completing the task. [Helpful content] |
| S29 | Wrong product variant | H/M | Make the purchasable variant identifiable. [Helpful content] |
| S30 | Missing service terms | H/M | Confirm the conditions behind the offer. Copy cannot establish service capacity. [Helpful content] |
| S31 | Ranked product list without a rationale | H/M | This estimate applies to standalone editorial reviews, including ranked lists, in supported languages. Exclude third-party reviews on product or service pages. [Reviews system] · [Review guidance] |
| S32 | Wrong language or market | H/M | Check that the intended audience receives the correct language and regional version. [Localized versions] |
| S33 | Minor typo | L/L | A small improvement in polish. An incorrect model number is a different case. [Helpful content] |
| S34 | Filler | L/L | Prioritize access to the useful answer over a word count target. [Helpful content] |
| S35 | Keyword stuffing or hidden text abuse | H/M | If the page violates the policy, assess the risk of a ranking drop or exclusion. Recovery is uncertain. [Spam policies] |
| S36 | Low-value pages created at scale | H/M | Check the purpose and usefulness of the pages against Google’s scaled content abuse policy. The use of automation alone is insufficient evidence. [Spam policies] |
| S37 | Matching products buried in the list | M/L | The estimate for reordering products is an inference from general guidance on usefulness. [Helpful content] |
| S38 | Unavailable products or broken checkout | ? | Restore a working path to relevant products. Check crawlable links separately. [Store structure] |
| S39 | Main content missing from the crawler’s view | ? | Check the rendered mobile page and indexing status before estimating any effect on rankings. [Mobile indexing] |
| S40 | Outdated price in structured data | ? | An inaccurate price can affect a rich result even when the visible copy is correct. [Structured data] |
| S41 | Recurring error in generated content | H/M | Verify main text, generated metadata and source data across the affected set. [Generated content] |
| S42 | Meta keywords | 0/H | Google ignores the keywords meta tag. [Starter guide] |
| S43 | Heading count or order | 0/H | Google prescribes no ideal heading count and says heading order does not matter for Search. Keep a logical heading structure for readers and screen readers. [Starter guide] |
| S44 | Word count | 0/H | There is no preferred word total. This assumes equivalent content. [Starter guide] |
| S45 | Keyword changes that preserve meaning | 0/L | Rearranging keywords alone is unlikely to improve rankings when the answer is unchanged. [Starter guide] |
| S46 | Rewording to raise an originality score | 0/L | Assess the original contribution and retain precise terms. [Helpful content] |
| S47 | Necessary repetition or tabs | 0/L | Legitimate, user-accessible content can appear in tabs. Intent matters. [Spam policies] |
| S48 | Duplicate content added for AI search | 0/L | Artificial fragmentation alone has no established advantage for organic position. [AI search guide] |
| S49 | Cosmetic signs of credibility | ? | A trust label cannot establish real experience or verification. [Trust] |

[Relevance]: https://www.google.com/search/howsearchworks/how-search-works/ranking-results/
[Helpful content]: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
[Ranking systems]: https://developers.google.com/search/docs/ranking/ranking-systems-guide
[Canonical URLs]: https://developers.google.com/search/docs/crawling-indexing/canonicalization
[Court opinion §95]: https://oag.dc.gov/sites/default/files/2024-08/1033%20-%20Redacted%20Opinion.pdf#page=40
[Search Essentials]: https://developers.google.com/search/docs/essentials
[Title links]: https://developers.google.com/search/docs/appearance/title-link
[Snippets]: https://developers.google.com/search/docs/appearance/snippet
[Crawlable links]: https://developers.google.com/search/docs/crawling-indexing/links-crawlable
[Google Images]: https://developers.google.com/search/docs/appearance/google-images
[Trust]: https://developers.google.com/search/docs/fundamentals/creating-helpful-content
[Publication dates]: https://developers.google.com/search/docs/appearance/publication-dates
[Reviews system]: https://developers.google.com/search/docs/ranking/reviews-system
[Review guidance]: https://developers.google.com/search/docs/specialty/ecommerce/write-high-quality-reviews
[Localized versions]: https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites
[Spam policies]: https://developers.google.com/search/docs/essentials/spam-policies
[Store structure]: https://developers.google.com/search/docs/specialty/ecommerce/help-google-understand-your-ecommerce-site-structure
[Mobile indexing]: https://developers.google.com/search/docs/crawling-indexing/mobile/mobile-sites-mobile-first-indexing
[Structured data]: https://developers.google.com/search/docs/appearance/structured-data/sd-policies
[Generated content]: https://developers.google.com/search/docs/fundamentals/using-gen-ai-content
[Starter guide]: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
[AI search guide]: https://developers.google.com/search/docs/fundamentals/ai-optimization-guide
[Search Console]: https://support.google.com/webmasters/answer/7576553
[AI performance]: https://support.google.com/webmasters/answer/16984139
