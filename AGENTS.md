# AGENTS.md — januszlenkiewiczcom

Przed pracą zapoznaj się z [`README.md`](README.md).

## Zasady ogólne

Obowiązują wspólne reguły globalne z `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md` i `~/.codex/AGENTS.md`:
- **Git workflow:** nigdy nie commituj prosto na `main`; każdą zmianę rób na gałęzi odbitej od aktualnego `main`, scalaj przez merge do `main`, a po scaleniu usuwaj własną tymczasową gałąź (`git branch -d`). Przy pracy równoległej użyj `git worktree add`.
- **Modele chmurowe LLM:** nigdy nie wysyłaj zapytań do chmury seriami ani w pętlach w testach i skryptach.
