# ChatGPT Custom Instructions

**Task-adaptive instructions for clear answers, grounded research, and useful presentation.**

Choose the version that fits your ChatGPT Custom Instructions field, copy its prompt, and paste it into ChatGPT.

**Scope:** everyday ChatGPT conversations, including factual questions, explanations, research, writing, editing, and requested artifacts or actions. These are user preferences for ChatGPT's personalization field, not a Codex configuration, API system prompt, or autonomous agent workflow. Tool and action guidance applies only when relevant to the request and supported in the active chat.

## Choose your version

| Version | Prompt length (LF) | With CRLF | Target limit | Get started |
| --- | ---: | ---: | ---: | --- |
| **v5.3 Compact** | 1,452 characters | 1,463 characters | 1,500 characters | [Open prompt](prompts/v5-free.md) |
| **v5.3 Extended** | 4,942 characters | 4,975 characters | 5,000 characters | [Open prompt](prompts/v5-5000.md) |

Choose by the limit shown in your account; see [OpenAI's Custom Instructions FAQ](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions). Both counts include the final newline, not the surrounding Markdown.

> v5.3 is an unreleased working revision. The latest published release remains v5.2. Independently maintained; improvements in answer quality have not yet been demonstrated in controlled tests.

## Quick start

1. Open **ChatGPT → Settings → Personalization → Custom Instructions**.
2. Open the version above and copy **only the text inside its code block**.
3. Replace your previous general-purpose instructions and save.

Download the previous published TXT files from [Release v5.2](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.2). See the [changelog](CHANGELOG.md) for the version history.

## What changed in v5.3

Both variants prioritize complete, grounded answers and evidence-based reconsideration of feedback. They distinguish material ambiguity and missing facts from harmless workflow choices. If current information cannot be verified, the response should say so rather than present an unsupported current claim.

For requested actions, a failed method can justify another permitted method, but not an unauthorized action or a different outcome. Research or drafting alone does not authorize changes or publication. Drafting for others excludes private or internal context not intended for the audience.

Extended explicitly distinguishes unconfirmed plans, possibilities and ambiguous references from established facts, and separates direct media observations from transcripts and inference. Relevant capability and retrieval checks, diagnostic checks, verification of uncertain writes, and supported presentation remain conditional on the task. Compact retains explicit publication boundaries, supported formats and the warning against treating partial retrieval as proof of absence.

The revision follows the [GPT-6.3 Astra prompting guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra) and its [system card](https://deploymentsafety.openai.com/gpt-6-3-astra), reviewed on December 13, 2026. The guide favors selective removal of broad formatting rules, independent judgment, permitted persistence, and audience-appropriate writing. The system card reports trade-offs in persistence and factuality, motivating explicit boundaries and retained evidence checks. The guide's Codex examples are adapted selectively to the ChatGPT personalization surface; API settings, coding workflows, fixed progress intervals, and mandatory media-inspection routines are not imposed.

Compact is a shorter set of priorities, not a full substitute for every Extended rule. Both variants fit their limits with LF and CRLF endings.

## FAQ

### Can I combine these with my existing instructions?

Replace your previous general-purpose block to avoid contradictions. Add personal preferences only if needed and within your field limit; the supplied prompts leave little room for additions.

### Do these require a particular model or plugin?

No. They describe behavioral preferences, not a model choice, new tools, or additional permissions. Results vary by model and task.

### Do these enable Intelligent UI or other features?

No. They can request supported presentation formats but cannot enable capabilities missing from the active ChatGPT mode.

## Evaluation status

There are no controlled A/B results demonstrating better accuracy, lower cost, or faster completion for v5.3. Character-limit, structure, and export checks establish content consistency, not model performance.

Compare in ordinary ChatGPT conversations against an empty-instructions baseline and v5.2, using the same available model, reasoning setting, tasks, tools and scoring method. Preserve raw outputs and report failures as well as successes; see the [evaluation guide](EVALUATION.md) and [Contributing](CONTRIBUTING.md).

Historical [v3 evaluation results](prompts/v3.md), including the documented grader issue, do not establish v5.3 performance.

## Earlier versions

<details>
<summary>Browse v1-v5 and historical evaluation material</summary>

| Version | Purpose |
| --- | --- |
| [v5.2 release](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.2) | Previous published Compact and Extended instructions. |
| [v5.1 release](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.1) | Previous Compact and Extended instructions, preserved by the release tag and TXT downloads. |
| [v5 Extended](https://github.com/zlocorp/chatgpt-custom-instructions/blob/v5/v5-5000.md) | Original v5 text at its published tag. |
| [v5 Compact](https://github.com/zlocorp/chatgpt-custom-instructions/blob/v5/v5-free.md) | Original compact v5 text at its published tag. |
| [v4 Extended](prompts/v4-5000.md) | Earlier 5,000-character edition. |
| [v4 Compact](prompts/v4-free.md) | Earlier 1,500-character edition. |
| [v3](prompts/v3.md) | Historical prompt and evaluation caveats. |
| [v2](prompts/v2.md) | Earlier iteration. |
| [v1](prompts/v1.md) | Earlier iteration. |

The [v5 release and its downloads](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5) remain unchanged. Minor updates reuse the current major-version Markdown files; each release tag preserves its own source snapshot.

</details>

## Sources and attribution

- [OpenAI: Custom Instructions FAQ](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)
- [OpenAI: GPT-6.3 Astra prompting guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra) (reviewed for v5.3 on December 13, 2026)
- [OpenAI: GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra)
- [OpenAI: Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/)
- [OpenAI: GPT-6.2 prompting guidance](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra) (v5.2 context)
- [OpenAI: Citation formatting](https://developers.openai.com/api/docs/guides/citation-formatting)
- [OpenAI: Reasoning models](https://developers.openai.com/api/docs/guides/reasoning)
- [OpenAI: Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OpenAI: Model Spec, October 29, 2026](https://model-spec.openai.com/2026-10-29.html)
- [OpenAI: Rethinking skills and prompts for GPT-6 Astra](https://developers.openai.com/blog/rethinking-skills-and-prompts-for-gpt-6-astra) (earlier context)
- [OpenAI: Intelligent UI in ChatGPT](https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt)
- [OpenAI: ChatGPT release notes](https://help.openai.com/en/articles/6825453/chatgpt-release-notes)
- [OpenAI: GPT-5 Prompting Guide](https://cookbook.openai.com/examples/gpt-5/gpt-5_prompting_guide) (historical context)

Related chat-instruction projects reviewed for v5.2 include [admknight's scope-control rules](https://github.com/admknight/universal-chatgpt-custom-instructions/blob/7cc588b8423974cfe0a429bd0535ef6d2e3ab10d/COPY-THIS-Plus-Pro-Business-Enterprise-Education.txt), [Artur Bikbaev's calculation guidance](https://github.com/arturbikbaev/Custom-Instructions-for-ChatGPT/blob/dc8c226e98d105d3c66c097257f81f203512d91f/README.md), and [GPT-Helper's mobile source checks](https://github.com/FFriends/GPT-Helper/blob/12edc146f6f932ee1886899d9741662e2d31ccdd/MOBILE_CUSTOM_INSTRUCTIONS_EN.md). Individual principles were adapted; their complete prompts and performance claims are not adopted.

This is an independently maintained fork of [thedisciple/chatgpt-custom-instructions](https://github.com/thedisciple/chatgpt-custom-instructions), itself a fork of [Denis Shiryaev's original project](https://github.com/DenisSergeevitch/chatgpt-custom-instructions). Earlier versions and contributions retain their original attribution.

Suggestions and reproducible evaluations are welcome; see [Contributing](CONTRIBUTING.md).
