# Contributing to ARA 2864 — Heritage Guide · Manuscripts

Thank you for helping improve this local-first, trilingual history and heritage agent.

## Ground rules
- **Local-first:** the page must keep working from `index.html` without a server, account or network call, so guides can use it in galleries with poor connectivity. No trackers, remote fonts or third-party scripts.
- **i18n parity:** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. Update all three in the same commit, keeping terms for folio, quire, illumination and facsimile consistent.
- **Accurate, accessible guiding:** examples separate documented fact from legend, explain fragility and no-touch rules, and plan for children, specialists and visitors with low vision. Never invent translations.
- **Small commits:** one concern per commit with a clear message.

## Before you commit
1. Open `index.html` locally and switch through EN, PT and ES.
2. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   CI runs the same command on push and pull request.
3. Check `docs/guide.md` and `examples/scenarios.md` still agree across languages.

## Reporting problems
Open an issue with browser, language, workflow step, expected versus actual behaviour, and the visitor group affected if accessibility is the issue.

## Português
Mantenha o caráter local-first, a paridade EN/PT/ES e a orientação precisa e acessível, separando fato de lenda. Antes do commit, abra `index.html`, alterne os idiomas e execute `node tests/run.mjs`.

## Español
Mantenga el carácter local-first, la paridad EN/PT/ES y la guía precisa y accesible, separando hecho de leyenda. Antes del commit, abra `index.html`, cambie de idioma y ejecute `node tests/run.mjs`.
