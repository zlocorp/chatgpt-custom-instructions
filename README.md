# ChatGPT Custom Instructions

**General-purpose preferences for accurate, complete, useful ChatGPT answers.**

This independently maintained project focuses on everyday ChatGPT conversations: explanations, factual questions, research, writing, editing, and requested artifacts or actions. It is not a Codex configuration, API system prompt, or autonomous agent workflow.

## Choose your version

| Version | Prompt length (LF) | With CRLF | Target limit | Get started |
| --- | ---: | ---: | ---: | --- |
| **v6.0 Compact** | 1,452 characters | 1,463 characters | 1,500 characters | [Open prompt](prompts/v6-free.md) |
| **v6.0 Extended** | 4,942 characters | 4,975 characters | 5,000 characters | [Open prompt](prompts/v6-5000.md) |

Choose by the character limit actually shown in your account. Counts include the final newline and exclude surrounding Markdown. Compact is a prioritized subset, not a line-for-line replacement for Extended.

> v6.0 is a working revision preparing the project for standalone maintenance. The latest published release is [v5.3](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.3), whose instruction text is unchanged in v6.0.

## Quick start

1. Open **ChatGPT → Settings → Personalization → Custom Instructions**.
2. Copy only the text inside the code block of one variant.
3. Replace any previous general-purpose instructions and save.

Ready-to-use TXT files are available in the [latest published release](https://github.com/zlocorp/chatgpt-custom-instructions/releases/latest).

## Design principles

- Cover the requested parts with necessary explanations and evidence; never invent facts, sources, credentials or claims of completion.
- Verify relevant primary sources and distinguish supported claims, uncertainties, assumptions and inferences.
- Respond to objections on the evidence, rather than automatically agreeing or defending mistakes.
- Adapt presentation and verification to the task. Complete authorized work using supported capabilities and respect permission boundaries.
- Preserve meaning, audience, voice and format in requested writing; do not impose a personality or compulsory answer template.

The prompt text was last revised against GPT-6.3 Astra guidance and its system card on December 13, 2026. Official recommendations take priority; compatible principles from related projects are documented in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

## Compatibility and evaluation

Custom Instructions express preferences. They do not select a model, set API parameters, install tools, unlock unsupported formats, or expand permissions. Add personal preferences separately when useful and within your field limit.

No controlled behavioral A/B comparison has established better accuracy, speed, or cost. CI checks lengths, local links, extraction and release tooling, not model-answer quality. See [EVALUATION.md](EVALUATION.md) for a reproducible ChatGPT test protocol and [CONTRIBUTING.md](CONTRIBUTING.md) for feedback.

## Releases

Earlier maintained editions are preserved at their original tags and downloads: [v5.3](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.3), [v5.2](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.2), [v5.1](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5.1), and [v5](https://github.com/zlocorp/chatgpt-custom-instructions/releases/tag/v5).

The active tree contains only the current prompt pair. See [CHANGELOG.md](CHANGELOG.md) and the [release procedure](release/README.md).

## Sources

- [OpenAI: ChatGPT Custom Instructions FAQ](https://help.openai.com/en/articles/8096356-chatgpt-custom-instructions)
- [OpenAI: GPT-6.3 Astra prompting guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.3-astra)
- [OpenAI: GPT-6.3 Astra system card](https://deploymentsafety.openai.com/gpt-6-3-astra)
- [OpenAI: GPT-6.2 prompting guide](https://developers.openai.com/api/docs/guides/latest-model?model=gpt-6.2-astra)
- [OpenAI: Citation formatting](https://developers.openai.com/api/docs/guides/citation-formatting)
- [OpenAI: Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices)
- [OpenAI: Model Spec](https://model-spec.openai.com/)
- [OpenAI: ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes)
- [OpenAI: Intelligent UI in ChatGPT](https://help.openai.com/en/articles/20001598-intelligent-ui-in-chatgpt)

## License

The maintainer's own copyrightable contributions in the v6.0 distribution are offered under [GNU GPLv3 (GPL-3.0-only)](LICENSE), to the extent the maintainer holds the necessary rights. Third-party rights and earlier snapshots are not relicensed. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for scope, provenance and limitations.

Using the instructions does not by itself place ordinary ChatGPT responses under GPLv3. Distribution of the instructions or covered modifications must comply with applicable terms.
