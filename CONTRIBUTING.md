# Contributing to ARA 3026 · Storyteller · Mythology

Thank you for helping improve this local-first, trilingual (EN/PT/ES) dreams and fantasy agent.

## Principles
- **Local-first:** `index.html` must work offline in a browser, with no account, tracking or required network calls. Favorites, notes, theme and quiz score stay in browser storage under the `ara3026:` prefix.
- **Trilingual parity:** every fact, quiz question, prompt and user-facing string must exist in English, Portuguese and Spanish together. Keep `README.md`, `README.pt-BR.md` and `README.es.md` in sync, and mirror guide or scenario updates across EN/PT/ES.
- **Mythology and role fit:** contributions should serve the Storyteller role — searchable facts, retellings, fables and quiz play — and distinguish creative retelling from sourced fact.
- **Small, specific commits:** one clear change per commit, with a descriptive message.

## Before you commit
1. Open `index.html` locally; search facts, favorite one, add a note and take the 3-question quiz in all three languages.
2. Run the test suite:

   ```sh
   node tests/run.mjs
   ```

3. Fix any failure and re-run until the suite passes. CI runs the same command on push and pull requests.
4. Check that new text appears in EN, PT and ES with no placeholder wording.

## Pull requests
Describe what changed, which languages were touched, and how you tested it. Please do not add dependencies, build steps or external fonts/scripts; the page should remain a single self-contained file.

## Português
Contribua mantendo o princípio local-first, a paridade trilíngue EN/PT/ES e o foco do Storyteller em fatos, recontos e quiz de mitologia. Antes de enviar, teste `index.html` nos três idiomas e execute `node tests/run.mjs` até passar.

## Español
Contribuye manteniendo el principio local-first, la paridad trilingüe EN/PT/ES y el enfoque del Storyteller en datos, relatos y quiz de mitología. Antes de enviar, prueba `index.html` en los tres idiomas y ejecuta `node tests/run.mjs` hasta que pase.
