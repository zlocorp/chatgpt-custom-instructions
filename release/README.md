# Release procedure

The current major-version Markdown pair in `prompts/` is canonical. Old prompt sources remain accessible at their published tags; do not keep redundant copies in the active tree.

## Prepare

1. For a minor release such as v6.1, edit the v6 source pair in place. For a new major release, move the active pair to the new major-version filenames.
2. Update README counts, the version heading in CHANGELOG, feedback form choices and prompt page headings. Keep both LF and CRLF versions within their limits.
3. Check the license and provenance notice. Before the v6.0 publication, complete administrative detachment, verify the saved historical releases, and resolve any remaining rights questions.
4. Merge into main and verify successful Content checks.

## Publish

Push a version tag on the tested commit, or create an explicit request branch such as `release/v6.0` at that commit. Only these requests trigger publication. The workflow validates the exact source, generates TXT assets, includes the license and provenance notice, and verifies uploaded bytes before publishing. The source commit must belong to main.

For prereleases, use the same major-version sources and an exact prerelease changelog heading. Prereleases are not marked as latest. A published release or tag must never be overwritten.

## Local checks

```bash
python -m unittest discover -s tests -v
python scripts/check_content.py --release-tag v6.0 --export-dir release-preview
```

Use the version being prepared. The preview contains two paste-ready TXT files, license and provenance documents, and release notes. A matching unpublished draft may be resumed only if its notes, target ancestry, asset names and bytes satisfy the publication checks.
