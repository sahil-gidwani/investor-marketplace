# CLAUDE.md

- Follow `docs/`: `BRIEF.md` is the brief, `DATA.md` explains the fields in `data/properties.csv`, `DECISIONS.md` is the decision log, `AI_LOG.md` is the AI log.
- If the docs are silent on a product, finance or hosting choice, stop and ask me. Where the brief says "Decide. Document the decision. Move on.", that is addressed to me, not to you.
- Keep all money math in one module.
- Never change a formula or an expected number to make a test pass.
- Never print or commit secrets.
- Write commit messages as Conventional Commits, for example `feat(ranking): sort by slip-test profit (D2)`, where `(D2)` is the decision's number in `docs/DECISIONS.md`. commitlint checks the format on every commit.
