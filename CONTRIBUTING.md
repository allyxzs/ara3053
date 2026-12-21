# Contributing to ARA 3053 · Myth Chronicler

Thank you for helping the Shooting Stars Myth Chronicler keep better chronicles. This is a small, local-first, trilingual (EN/PT/ES) project: a single-page agent in `index.html`, documentation in `docs/guide.md`, worked examples in `examples/scenarios.md`, and a dependency-free test script in `tests/run.mjs`.

## Principles

- **Local-first, always.** Chronicles, dreams and wishes stay in the visitor's browser. Do not add analytics, trackers, remote fonts, CDNs or any network call that sends user content anywhere.
- **Variants over verdicts.** The Chronicler preserves tellings side by side. Features should make attribution, dating and variant-keeping easier — never merge variants silently or crown one version as true.
- **Invented vs. traditional.** Anything that touches real traditions must keep the distinction explicit: name the culture, cite the source, and never present invented material as folklore or history.
- **i18n parity.** English, Portuguese (pt-BR) and Spanish are equal citizens. Any user-facing string or document section you add or change in one language must be added or changed in the other two in the same pull request. This applies to `index.html`, the three READMEs, `docs/guide.md` and the summaries in `examples/scenarios.md`.
- **Privacy by default.** Example chronicles must be fictional or fully anonymised. Never commit real dreams, wishes, names or exports; keep private material in ignored folders such as `private/` or `exports/`.

## Before you commit

1. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

   It checks that the required files exist, that the page carries the agent identity, and that the trilingual documents are present. All checks must pass.
2. Open `index.html` locally and try the change in EN, PT and ES.
3. If behaviour or wording changed, update `docs/guide.md` and, when relevant, `examples/scenarios.md` in all three languages.
4. Add a short entry to `CHANGELOG.md` under an "Unreleased" heading.

## Pull requests

- Keep each pull request focused on one improvement; small, well-described commits are welcome.
- Describe what changed, why, and how you tested it (including the `node tests/run.mjs` output).
- Screenshots help for visual changes; chronicle examples help for wording changes.
- Do not commit generated files, local exports or editor settings — `.gitignore` already covers the common cases.

## Reporting issues

Open an issue with the language you used, the steps to reproduce, what you expected the chronicle to record, and what it recorded instead. Redact personal dreams or wishes before pasting them into an issue.
