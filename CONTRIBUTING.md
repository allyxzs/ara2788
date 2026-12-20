# Contributing to ARA 2788 — Fauna Guide · Bats

Thank you for helping improve this local-first, trilingual (EN/PT/ES) wildlife agent for guiding people to meet bats. Welcome contributions include guiding scripts, myth-busting facts, accessible walk ideas, translations, accessibility fixes and tests.

## Ground rules
- **Local-first, always.** No accounts, no analytics, no network calls, no tracking. Notes stay in the browser (`localStorage` under the `ara2788:` namespace).
- **i18n parity.** Every user-facing string must exist in English, Português (pt-BR) and Español in the same change, including the three READMEs and `docs/guide.md`.
- **Accessible by default.** Guiding content should work for different languages, reading levels and abilities; describe sounds and sights, do not rely on colour alone.
- **Wildlife ethics.** Never encourage handling bats, entering closed roosts, white light on colonies, or publishing exact sensitive locations.

## Development
1. Open `index.html` in a browser — there is no build step.
2. Make your change, keeping the page self-contained.
3. Run the tests before committing:

```sh
node tests/run.mjs
```

All tests must pass; extend `tests/run.mjs` for new behaviour and its EN/PT/ES strings.

## Commits and pull requests
Use small, focused commits with clear messages. Describe what changed, why, and how you tested it. Never include private notes, real roost coordinates or personal data.

## Translations
Native-speaker review is valued, especially for warm guiding tone. Keep local names for bats with a gloss, and scientific names in italics.
