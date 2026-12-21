# Contributing to ARA 2945 — Host · Repairs

Thanks for helping improve this local-first, trilingual (EN/PT/ES) home and everyday agent for hosts handling repairs.

## Principles
- **Local-first:** `index.html` must work offline from a plain file or static hosting. No accounts, trackers, remote fonts, analytics, or required network calls. User notes stay on the device unless the user exports them.
- **Safety first:** repair guidance must distinguish cosmetic/comfort issues from gas, electrical, flooding, and structural risks, and must direct users to qualified professionals where appropriate.
- **Guest dignity:** host-facing copy should be honest, calm, and specific about workarounds, privacy, quiet hours, and update times.

## i18n parity
Every user-visible string, checklist, and scenario must exist in English, Portuguese (pt-BR), and Spanish with equivalent meaning—not word-for-word filler. When you add or change one language, update `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md`, and the in-page language data together. Keep placeholders, numbers, dates, and safety warnings consistent across all three.

## Run the tests
```sh
node tests/run.mjs
```
All checks must pass before opening a pull request. The suite verifies required files, trilingual markers, local-first constraints, and that no placeholder text remains. If you add a feature, add or extend a check in `tests/run.mjs` that would fail without it.

## Making changes
1. Keep changes small and focused; one concern per commit with a clear message.
2. Do not add dependencies or build steps; plain HTML/CSS/JS and Markdown only.
3. Test in a browser with the network disabled and in all three languages.
4. Update `CHANGELOG.md` for user-visible changes.
5. Describe what changed, why, and how you tested it in the pull request.

## Português
Mantenha o projeto local-first, sem contas nem rastreadores; preserve a paridade EN/PT/ES em toda a interface e documentação; rode `node tests/run.mjs` antes de enviar.

## Español
Mantén el proyecto local-first, sin cuentas ni rastreadores; conserva la paridad EN/PT/ES en toda la interfaz y documentación; ejecuta `node tests/run.mjs` antes de enviar.
