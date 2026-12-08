# AGENTS.md — januszlenkiewiczcom

Przed pracą zapoznaj się z [`README.md`](README.md).

## 🎙️ Głosówki na MacBooku Pro: zawsze lokalnie, głos M3, tempo 1.15 (decyzja Janusza 2026-12-08)

Dotyczy każdego agenta (Claude, Gemini w Antigravity, Codex) i każdego projektu. Gdy nagrywasz głosówkę albo lektora na **MacBooku Pro** (`hostname -s` = `MBP-Janusz`, `scutil --get ComputerName` = „MacBook Pro (Janusz)”), nagranie powstaje **lokalnie**: model Supertonic na CPU, bez wysyłania tekstu do chmury, **bez Fenrira i bez innych głosów chmurowych**.

- **Głos: zawsze `M3`, tempo `1.15`, lektor dwujęzyczny** (polskie zdania po polsku, angielskie nazwy i terminy po angielsku). Janusz 8.12.2026: *„to jest super głos… zawsze tym głosem”*.
- **Komenda** (jedyna dozwolona dla nagrania jednym głosem):
  ```bash
  caffeinate -dimsu ~/localhost/reparse/voice-training/klon/gotowe-glosy/.venv-super/bin/python \
    ~/localhost/ai-engineer/glosowki/_narzedzia/glosowka_dwujezyczna.py tekst.txt wynik.mp3 --glos M3 --tempo 1.15 < /dev/null
  ```
- **Inne głosy tylko wtedy, gdy w nagraniu rozmawia kilka osób** (dialog, dyskusja, scenka): wtedy jedna z postaci mówi głosem M3, a pozostałe innymi głosami Supertonic (`M1`, `M2`, `M4`, `M5`, `F1`–`F5`), w tym samym tempie 1.15. Nagranie z jednym głosem = zawsze M3.
- **Nie używaj** na MacBooku: Fenrira (`google-tts`), ElevenLabs, głosów Gemini/Google TTS ani innych chmurowych, domyślnego `M1` ze skilla `glosowka-lokalna`, tempa 1.0. Wyjątek: Janusz wprost poprosi o inny głos albo o swój klon (`--klon`, „nagraj MOIM głosem”).
- **Mac Mini, crony i maszyny bez modeli lokalnych:** tam zostaje Fenrir (`~/.local/bin/google-tts --male`).
- Wysyłka na Telegram: skill `telegram` (`~/localhost/codex/scripts/send_telegram_audio.py --mode voice`).

## Zasady ogólne

Obowiązują wspólne reguły globalne z `~/.claude/CLAUDE.md`, `~/.gemini/GEMINI.md` i `~/.codex/AGENTS.md`:
- **Git workflow:** nigdy nie commituj prosto na `main`; każdą zmianę rób na gałęzi odbitej od aktualnego `main`, scalaj przez merge do `main`, a po scaleniu usuwaj własną tymczasową gałąź (`git branch -d`). Przy pracy równoległej użyj `git worktree add`.
- **Modele chmurowe LLM:** nigdy nie wysyłaj zapytań do chmury seriami ani w pętlach w testach i skryptach.
