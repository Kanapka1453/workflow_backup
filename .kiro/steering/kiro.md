# Instrukcje specyficzne dla Kiro — Piechota Frenzy

> **Źródło prawdy o zasadach projektu to `AGENTS.md` w katalogu głównym** (niezależne od narzędzia,
> czytają je też Codex i Claude Code). Kiro ładuje `AGENTS.md` automatycznie jako *default resource*
> — dla agenta domyślnego i dla agentów custom (o ile nie ustawiono
> `chat.disableInheritingDefaultResources`). **Ten plik zawiera wyłącznie rzeczy specyficzne dla Kiro
> i celowo nie duplikuje `AGENTS.md`.**

## Roster agentów (`.kiro/agents/`)

| Agent | Rola | Pisze do |
|-------|------|----------|
| `plan-keeper` | Opiekun `ROADMAP.md`; z wywiadu tworzy `docs/spec/<przyrost>.md`. Read-only wobec kodu. | `docs/ROADMAP.md`, `docs/spec/*.md` |
| `increment-implementer` | Agent dev: implementuje przyrost z `docs/spec`, aktualizuje `GAME.md`, flip statusu, archiwizacja spec. | kod/sceny/zasoby, `GAME.md`, status w `ROADMAP.md`, `docs/spec/archive/` |
| `architecture-auditor` | Read-only audyt sprzężeń. | `docs/ARCHITECTURE_AUDIT.md` |
| `refactor-executor` | Wykonuje pojedyncze zadanie refaktoru `Rn` zachowujące zachowanie. | kod (tylko struktura) |
| `balance-analyst` | Read-only walidacja balansu pomysłów i audyt liczb `.tres` (efektywne obrażenia, TTK, koszt vs siła, ekonomia, symetria). Werdykt karmi spec plan-keepera. | nic w trybie walidacji; opcjonalnie transientny `docs/BALANCE_REVIEW.md` w trybie audytu |

Dokładne granice zapisu i prime directive każdego agenta są w jego pliku `.kiro/agents/<nazwa>.json`.
Przepływ: `plan-keeper → increment-implementer → (architecture-auditor → refactor-executor,
gdy sprzężenia rosną)`. `balance-analyst` wpina się przed `plan-keeperem`: pomysł →
`balance-analyst` (werdykt) → `plan-keeper` (spec, sekcja „decyzje balansowe") → implementer.

## Mechanizm kontekstu Kiro

- **Steering** (`.kiro/steering/*.md`) — auto-ładowane przez **agenta domyślnego** (`kiro_default`).
  Agenci **custom** muszą je mieć jawnie w `resources` (`file://.kiro/steering/**/*.md`) — tylko wtedy
  je widzą.
- **`AGENTS.md`** — dziedziczony jako *default resource* (patrz wyżej), więc jest zawsze w kontekście.
  **Nie kopiuj jego treści tutaj.**
- **Skille** (`.kiro/skills/*/SKILL.md`) — ładowane na żądanie (`skill://`); muszą zaczynać się od
  frontmatter `name` + `description`. Aktualne skille: `godot-headless-testing`,
  `behavior-preserving-refactor`.
- **Referencje plików w steering:** składnia `#[[file:ścieżka]]` (np. `#[[file:docs/ROADMAP.md]]`).
- Podgląd załadowanego kontekstu: `/context show`.

## Samodoskonalenie — mapowanie na pliki Kiro

Zasada (uniwersalna) jest w `AGENTS.md` §11. W ekosystemie Kiro zapisuj wnioski tak:
- **how-to / skróty diagnostyczne** (build, import, cache, headless, PowerShell) → nowy lub istniejący
  skill `.kiro/skills/<skill>/SKILL.md`;
- **trwałe reguły / „czego NIE robić"** → jeśli uniwersalne, do `AGENTS.md`; jeśli dotyczą wyłącznie
  Kiro (agenci, steering, CLI) — do tego pliku.
- Zawsze osobna zmiana `docs:`/`chore:`, bez duplikatów.

## Uruchamianie sesji

1. PowerShell → `cd` do katalogu `piechota-frenzy`.
2. `kiro-cli` (agent domyślny) albo `kiro-cli chat --agent <nazwa>` dla konkretnej roli.
3. Opisz zadanie lub wskaż przyrost (np. „Zaimplementuj przyrost X zgodnie z ROADMAP.md i docs/spec/X.md").
4. Regresja headless i smoke F5 — procedura w skillu `godot-headless-testing` oraz w `AGENTS.md` §8.
