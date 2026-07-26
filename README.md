# Piechota Frenzy — backup workflow (2026-07-26)

To jest migawka konfiguracji pracy agentów, dokumentacji sterującej i aktywnych
specyfikacji. Nie aktualizuje się razem z projektem.

## Źródła prawdy

1. `AGENTS.md` — nadrzędne, niezależne od narzędzia zasady projektu: architektura,
   GDScript, Git, testy i dokumentacja.
2. `.agents/skills/route-piechota-workflow/` — router Codex wybierający właściwą rolę.
3. `.codex/` — konfiguracja agentów Codex.
4. `.kiro/agents/` i `.kiro/steering/kiro.md` — role i mechanika specyficzna dla Kiro.
5. `.kiro/skills/` — procedury specjalistyczne; linki w `.agents/skills/` udostępniają
   je Codexowi.
6. `docs/ROADMAP.md` — co i kiedy; `docs/spec/<przyrost>.md` — kontrakt jednego
   przyrostu; `docs/GAME.md` — co faktycznie działa w buildzie.

W razie sprzeczności najpierw stosuj `AGENTS.md`, potem konfigurację właściwego
narzędzia i używanego agenta/skilla.

## Role

- `balance_analyst` — tylko analiza liczb i ryzyk; nie zmienia gry ani żywych dokumentów.
- `plan_keeper` — prowadzi wywiad, utrzymuje `ROADMAP.md` i tworzy spec przyrostu;
  nie zmienia kodu ani `GAME.md`.
- `increment_implementer` — implementuje dokładnie jeden gotowy przyrost, uruchamia
  testy punktowe, aktualizuje `GAME.md`, zamyka status i archiwizuje spec.
- Kiro ma dodatkowo `architecture-auditor` (audyt bez zmian w kodzie) oraz
  `refactor-executor` (jeden refaktor zachowujący zachowanie).

Praca przekrojowa przebiega sekwencyjnie:
`balance_analyst` (jeśli dotyczy balansu) → `plan_keeper` → akceptacja użytkownika
→ `increment_implementer`. Planisty i implementera nie uruchamiaj równolegle.

## Cykl jednego przyrostu

1. Sprawdź `ROADMAP.md`, warunki wejścia i status poprzednika.
2. `plan_keeper` doprecyzowuje jeden najbliższy przyrost; po akceptacji zapisuje
   `docs/spec/<przyrost>.md` i ustawia go jako gotowy.
3. Utwórz krótki branch zadaniowy od `develop`; nigdy nie commituj bezpośrednio
   do `develop` ani `main`.
4. `increment_implementer` realizuje wyłącznie zakres speca. Zmiana ma być punktowa;
   konieczność edycji wielu plików oznacza problem sprzężenia, który trzeba zgłosić.
5. Implementer uruchamia właściwe testy punktowe. Nie wolno osłabiać testów.
6. Po zielonych testach aktualizuje `GAME.md`, ustawia przyrost jako `UKOŃCZONY`
   i przenosi spec do `docs/spec/archive/`.
7. Użytkownik uruchamia pełną regresję oraz ręczny F5:
   przygotowanie → start → mecz → wynik → rewanż.
8. PR trafia do `develop`. Promocja `develop → main` następuje dopiero po ręcznym F5.

## Najważniejsze ograniczenia

- Godot 4.7.1, statycznie typowany GDScript; identyfikatory i komentarze w kodzie
  są po angielsku.
- Bez autoloadów, globalnego RNG, nowych zależności i zmian w `.godot/`.
- Nie dokładaj logiki do hotspotów wymienionych w `AGENTS.md`; wydzielaj mały
  serwis, komponent, panel lub config i wstrzykuj zależności przez `configure()`.
- UI czyta snapshoty; aktorzy komunikują się sygnałami; prezentacja nie mutuje gry.
- Nowy `class_name` wymaga skanu importu przed testami headless.
- Pełne procedury testów są w `.kiro/skills/godot-headless-testing/SKILL.md`.

## Powrót po przerwie

1. Porównaj tę migawkę z aktualnym repo — nie nadpisuj nowszych plików w ciemno.
2. Przeczytaj kolejno: `AGENTS.md`, `docs/ROADMAP.md`, `docs/GAME.md` i aktywny spec.
3. Sprawdź bieżący branch i status roboczego drzewa.
4. Ustal z roadmapy najbliższy przyrost i wybierz właściwą rolę.
5. Przed merge wykonaj testy wymagane dla tej ścieżki oraz ręczny F5.

Przy odtwarzaniu kopiuj katalogi z zachowaniem struktury i dowiązań symbolicznych.
