# Contributing

Keep this project focused on general-purpose ChatGPT preferences. Avoid personal biographies, mandatory personas, API configuration or coding-agent workflows.

## Proposing changes

Start with a concrete failure observed in a conversation or a reproducible fixture. Explain the intended improvement, identify possible regressions, and propose a narrow change. Prefer official OpenAI guidance and first-hand evidence over accumulating rules. Use the [prompt change form](.github/ISSUE_TEMPLATE/prompt-change.yml).

## Reporting evidence

Use the [evaluation protocol](EVALUATION.md). Record model, date, settings, comparison conditions, expected results and actual outputs. Report negative or inconclusive results too. Remove personal or confidential details before sharing.

## Preparing a contribution

- Preserve scope, facts, established behavior and the distinction between tests of the tooling and tests of the model.
- Maintain both prompt variants independently and keep LF and CRLF counts within field limits, including the final newline.
- Run `python -m unittest discover -s tests -v` and `python scripts/check_content.py`.
- Update documentation and [license/provenance notices](THIRD_PARTY_NOTICES.md) as appropriate. Only submit material you have the right to contribute under [GPL-3.0-only](LICENSE).
- Do not alter existing release tags or attachments. See [release/README.md](release/README.md).
