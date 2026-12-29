# SEO Text Factors — Writing & Auditing for Google and Yandex

[![Install via skills.sh](https://img.shields.io/badge/skills.sh-Install-171717)](https://skills.sh/bogzak/seo-text-factors/seo-text-factors)

**Write, localize and audit SEO content for Google and Yandex with your AI agent.** Turn a brief, a draft or a product feed into copy you can publish or a prioritized list of edits you can verify.

Run this command from your project directory with Node.js 22.20 or later.

```sh
npx skills add bogzak/seo-text-factors
```

The [skills CLI](https://github.com/vercel-labs/skills) installs the skill in the current project by default. For a personal installation across projects, add `--global`.

[Download the skill ZIP](https://github.com/bogzak/seo-text-factors/releases/latest/download/seo-text-factors.zip) · [Get the single Markdown file](https://github.com/bogzak/seo-text-factors/releases/latest/download/seo-text-factors.md) · [Install](#download-and-install) · [Automatic activation](#automatic-activation) · [Try it](#try-it) · [Research](#research-behind-the-skill) · [MIT license](LICENSE)

[Browse all SEO skills for Google and Yandex](https://github.com/bogzak/seo-skills)

A shopper searches for a replacement filter by model number. If the page calls it “our standard filter,” adding the verified code can make the right product identifiable. If the code is already clear, repeating it five more times offers little reason to expect a ranking gain. **The starting problem determines the priority.**

SEO Text Factors gives your agent **30 editorial rules** and **49 assessment cases**. Each case links to the evidence behind the recommendation. Google and Yandex have separate estimates with confidence levels where the evidence supports a forecast. Focus on one search engine or compare both.

## What you get

| Your task | What the agent delivers |
|---|---|
| Plan a page | A brief that groups queries by the answer they need, identifies missing evidence and gives the writer a way to check each requirement |
| Write or revise copy | Titles, headings and finished text grounded in your facts, with essential conditions next to the claims they qualify |
| Audit a draft | The most consequential issues first, with the affected passage, the risk to readers, a suggested rewrite and an acceptance check |
| Review a catalog | A check of the actual selection, filters, variants and delivery promises, including problems a paragraph cannot fix |
| Localize for a market | Natural wording, local units, product identifiers and real service boundaries. The report and the replacement copy can use different languages |
| Evaluate a proposed SEO edit | A comparison of query relevance, page quality and potential ranking impact, with uncertainty made explicit |

Use it for articles, tutorials, editorial reviews, category pages, product listings and service pages. See [eight worked examples in English](examples/english.md), including a Dubai service page, a Moscow category page and a misleading delivery snippet.

## How prioritization works

A category page lists washing machines under the heading “Up to 45 cm deep.” Six models qualify, but all six appear below fourteen deeper machines. **Show the six matches first.** Put deeper alternatives in a separate section. Check that the filter includes a machine exactly 45 cm deep and excludes one measuring 45.1 cm.

| What changes | Assessment for this example |
|---|---|
| Risk to readers before the fix | 2 out of 3. Finding a suitable product is difficult. |
| Query relevance | Large improvement. Shoppers can immediately see the models that meet the depth limit. |
| Page quality | Moderate improvement. The right products were already available. |
| Google ranking | A moderate improvement is possible, with low confidence. The estimate for reordering products draws on [general guidance on helpful content](https://developers.google.com/search/docs/fundamentals/creating-helpful-content). |
| Yandex ranking | A substantial improvement is possible, with medium confidence. [Yandex describes this selection problem directly](https://yandex.ru/support/webmaster/ru/epos). |

The [assessment guide](references/impact-assessment.md) distinguishes **unknown impact** from **no expected change**. It also separates organic position from indexing, snippets, AI citations and clicks. Correcting a false promise can improve a page even when it loses traffic from unsuitable searches.

## Research behind the skill

The research covered **17 topics**, from search intent and exact model numbers to passage relevance, product comparisons and AI-generated content. It drew on documentation about Google’s BERT, RankBrain and passage ranking, historical accounts of Yandex’s Palekh, Korolyov and YATI, and public patent and court records.

[Explore all 17 topics, the search systems reviewed and the rules they informed](references/research-sources.md#research-coverage)

A full-text search screened **2,929 patent publications**, **605 official guidance documents** and **418 court PDFs**. The review did not test live algorithms or measure ranking gains. The impact estimates reflect editorial judgment about specific changes.

## Works with your agent

The package follows the [Agent Skills specification](https://agentskills.io/specification). Use it with Codex, Claude Code or another compatible client. For a chat that accepts documents, attach the standalone Markdown edition. The skill needs no build step, separate API key or research database to review a supplied draft. Live checks depend on the agent's access to the page and performance data.

## Download and install

### Install with the skills CLI

Use the command at the top of this page, or specify the agents you want. For example, this command installs the skill for both Codex and Claude Code in the current project.

```sh
npx skills add bogzak/seo-text-factors --agent codex --agent claude-code
```

Run `npx skills list` to check a project installation or `npx skills list --global` to check a personal installation. Look for `seo-text-factors` from `bogzak/seo-text-factors`. You can then [test the skill](#verify-and-update).

### Download without the CLI

Check that the [release](https://github.com/bogzak/seo-text-factors/releases) comes from `bogzak/seo-text-factors`. You can [review the instructions and reference files](#explore-the-package) before installing.

- Download [seo-text-factors.zip](https://github.com/bogzak/seo-text-factors/releases/latest/download/seo-text-factors.zip) from the [latest release](https://github.com/bogzak/seo-text-factors/releases/latest). For Claude on the web, keep the ZIP intact.
- If you downloaded the whole repository using **Code → Download ZIP**, extract it and locate the folder containing `SKILL.md` and `references/`. Use that folder, named `seo-text-factors`. Ignore extra repository wrappers such as a branch name. For upload, compress just the skill folder so the ZIP opens to `seo-text-factors/SKILL.md`.
- If your chat only accepts individual documents, download [seo-text-factors.md](https://github.com/bogzak/seo-text-factors/releases/latest/download/seo-text-factors.md) or follow [manual use](#manual-use) below.

### Install from the ZIP

**Local agents.** Extract the ZIP and copy the whole `seo-text-factors` folder into one of the directories below. Use the personal column for all your projects, or the project column for just one repository. Create missing parent folders. Keep `references/` and `examples/` beside `SKILL.md`. One shared installation is enough for tools using the same parent.

| Agent | Personal installation directory | Project installation directory | How to start |
|---|---|---|---|
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/` | `.agents/skills/` | Type `$seo-text-factors` followed by the task |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/` | `.claude/skills/` | Type `/seo-text-factors` followed by the task |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `~/.agents/skills/` | `.agents/skills/` | Ask to use `seo-text-factors` by name |
| [GitHub Copilot](https://docs.github.com/en/copilot/concepts/customizations/agent-skills) | `~/.agents/skills/` | `.github/skills/` | Ask to use the skill in a supported agent session |

- **Windows.** In File Explorer, right-click the ZIP and choose **Extract All**. Type `%USERPROFILE%` in the address bar for your home folder. For example, the personal Codex entry file should be `%USERPROFILE%\.agents\skills\seo-text-factors\SKILL.md`. For WSL or a remote workspace, install in the filesystem where the agent runs.
- **macOS.** Open the ZIP in Finder. Use **Go → Go to Folder** to open the parent path. A leading `~` means your home folder.
- **Linux.** Extract the ZIP with your archive manager. Open your home folder and show hidden files to find dot-prefixed directories.
- **Check the path.** A personal Claude Code install should contain `~/.claude/skills/seo-text-factors/SKILL.md`. If the folder name occurs twice in the path, move the inner folder up one level.

**Claude on the web.** Sign in to Claude. If your workspace allows custom skills, open **Plugins** in the sidebar, select **Add → Upload plugin** and choose the intact skill ZIP. In the older layout use **Customize → Skills → + → Create skill → Upload a skill**. Verify that the skill is enabled. Ask for it by name in a new chat. [Claude upload instructions](https://support.claude.com/en/articles/12512180-use-skills-in-claude)

**Other Agent Skills clients.** Use the host's documented folder or ZIP importer. Keep the name and relative layout. Discovery, available commands and support for attachments vary by client.

### Manual use

If your assistant cannot load skills automatically, attach the standalone `seo-text-factors.md` document to the conversation and ask it to follow the included instructions. Alternatively, supply [SKILL.md](SKILL.md), [core rules](references/core-factors.md) and the selected [Google](references/google.md) or [Yandex](references/yandex.md) module. For an audit, include [impact assessment](references/impact-assessment.md). Add [language checks](references/language-specifics.md) for localized work. If attachments are unavailable, paste the relevant sections. This provides context for the current conversation only.

### Verify and update

Start a fresh session if the host has not refreshed its skills. Select the skill using the method above and try this small test.

> Audit this draft for Google only. The heading says “Eight hours of video calls.” The manual guarantees no such duration and only states “up to eight hours of reading.” Give the top fix and its priority.

Expect a correction that preserves “up to” and limits the claim to reading. The report should discuss only Google and should not claim to have checked live results. If the skill is missing, verify the folder depth, the exact uppercase filename `SKILL.md` and that the host allows custom skills. If the agent cannot find the ratings, check that `references/` was copied too.

- **Project installation.** Run `npx skills update seo-text-factors --project` to update the skill or `npx skills remove seo-text-factors` to remove it from this project.
- **Personal installation.** Run `npx skills update seo-text-factors --global` to update the skill or `npx skills remove seo-text-factors --global` to remove it.
- **Manual installation.** Save any personal changes elsewhere before replacing the installed folder. To uninstall, remove that folder or disable the uploaded skill in the host.

Avoid installing both a personal copy and a project copy for the same agent.

## Automatic activation

Once installed, the skill can be selected automatically by agents that support skill discovery. Describe the search goal in your own language. You can mention the page type, target query, search engine or the decision you need help with. No fixed trigger phrase is required.

> Turn these keywords into a short content brief for a UK service page.

> Audit this product description for Google Search. Which edit would most improve its relevance to the target query?

> Write a title and an opening paragraph for a category page targeting “washing machines up to 45 cm deep”.

The skill covers the content part of a broader SEO task. Requests limited to technical diagnostics, backlink checks, keyword volumes or proofreading fall outside its scope.

**To request it directly**, start the prompt with `$seo-text-factors` in Codex CLI or `/seo-text-factors` in Claude Code. Automatic selection varies by agent, settings and other installed skills. Attaching the standalone Markdown file only supplies instructions for that conversation.

<details>
<summary>How Codex CLI and Claude Code choose skills</summary>

- [Codex CLI](https://learn.chatgpt.com/docs/build-skills) can match a task to a skill by name. Starting with version 0.176.0, the initial list omits descriptions by default. The optional `omit_skill_descriptions = false` setting includes descriptions for all skills and uses more context. You can request `$seo-text-factors` by name with the default settings.
- [Claude Code](https://code.claude.com/docs/en/skills) uses the description in `SKILL.md` to decide when to load the skill. If the command is missing, check the installation directory and whether skills are enabled for the session.

</details>

## Try it

Select the skill in your agent, then use an ordinary prompt with a brief, draft or page the agent can inspect. Supply the target audience and any verified product or service facts.

> Audit the attached UK buying guide for Google. Prioritize the three changes most likely to prevent a wrong purchase. Show the replacement copy and one acceptance check per change.

> Write a Russian service page for Dubai. Target Google only. Use the attached rate card. Deliver just the Russian copy.

> Review a Russian-language category page for shoppers in Moscow. Explain your recommendations in English, give replacement headings in Russian and estimate the impact separately for Google and Yandex.

For **copy only**, the skill keeps its assessment out of the publishable text. For a **brief**, it connects each requirement to an answer, evidence and acceptance check. For an **audit**, it explains the defect and suggests a concrete fix.

## Language and search engines

Explicit instructions take priority. Otherwise, use the search engines specified for the project. Otherwise, English content defaults to Google. Russian content defaults to both engines for Russia or an unspecified market, and Google for a known market outside Russia. Other languages default to Google. These are configurable choices for the task, with no assumption that language establishes a country.

By default, the report follows the language of the conversation. Page copy and replacements follow the target content language. The [language and market checks](references/language-specifics.md) explain English and Russian usage in English.

## Explore the package

- [SKILL.md](SKILL.md) selects languages, markets, engines and output.
- [Editorial rules](references/core-factors.md) cover the reader's task, terminology, evidence, page formats and delivery.
- [Google](references/google.md) and [Yandex](references/yandex.md) each explain the 49 cases and link to their own sources. Use the case number to compare them.
- [Research sources](references/research-sources.md) distinguish publisher guidance, quality rater guidelines, court records, patent examples and editorial interpretation.

## License

[MIT](LICENSE) © 2026 bogzak. The license covers the original skill materials. Linked third-party publications retain their own terms.

This project is independent of Google, Yandex and the agent platforms listed above.
