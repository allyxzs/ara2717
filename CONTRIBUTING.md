# Contributing to ARA 2717 — Wildlife Chronicler · Reptiles

Thank you for improving this local-first, trilingual (EN/PT/ES) reptile-chronicle agent.

## Principles
- **Local-first:** no accounts, servers, analytics, or network calls for core use; chronicles stay in the browser and exports are explicit.
- **Accuracy:** separate observed fact from interpretation, never invent behaviour or intentions, credit sources, and correct errors transparently.
- **Wildlife first:** never stage, bait, handle, or disturb reptiles for stories/photos; withhold precise locations of rare or collected species.
- **i18n parity:** every user-facing string, README section, guide heading, and scenario summary must exist in English, Portuguese (PT-BR), and Spanish (ES) with equivalent facts and meaning.

## Development
Open `index.html` or serve the folder statically. Keep the app dependency-free. Update all three READMEs together, plus `docs/guide.md` and `examples/scenarios.md` when workflows change.

## Tests
Run before opening a pull request:

```sh
node tests/run.mjs
```

CI runs the same command on push and pull requests. Extend tests when adding files or language strings.

## Pull requests
Describe the change, chronicle use case, testing, and confirm EN/PT/ES parity. Keep commits small with imperative messages. Never commit sensitive locations or personal exports.

## Issues
Include browser/version, selected language, reproduction steps, and expected vs. actual behaviour. Cite reputable sources for natural-history claims.
