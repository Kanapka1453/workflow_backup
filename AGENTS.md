# AGENTS.md — Piechota Frenzy

> **Główne, niezależne od narzędzia źródło zasad projektu.** Czytają je Kiro, Codex i Claude Code.
> Instrukcje specyficzne dla Kiro (roster agentów, mechanika CLI, mapowanie na steering/skills)
> żyją osobno w `.kiro/steering/kiro.md` i nie duplikują tego pliku.
>
> Język: dokumentacja po polsku, **wszystkie identyfikatory i komentarze w kodzie po angielsku**
> (patrz „Konwencje GDScript").

## Spis treści
1. [Kontekst projektu](#1-kontekst-projektu)
2. [Przegląd projektu](#2-przegląd-projektu)
3. [Jakość ponad koszt wytworzenia (YAGNI)](#3-jakość-ponad-koszt-wytworzenia-yagni)
4. [Reguły pracy](#4-reguły-pracy)
5. [Konwencje GDScript](#5-konwencje-gdscript)
6. [Architektura i modularność](#6-architektura-i-modularność)
7. [Workflow git](#7-workflow-git)
8. [Workflow sesji i testy](#8-workflow-sesji-i-testy)
9. [Komentarze](#9-komentarze)
10. [Dokumentacja projektu](#10-dokumentacja-projektu)
11. [Utrwalanie wniosków (samodoskonalenie)](#11-utrwalanie-wniosków-samodoskonalenie)

---

## 1. Kontekst projektu

- **Godot 4.7.1** (Forward Plus renderer, Jolt Physics, D3D12 na Windows), projekt **3D**.
- **Język:** GDScript ze statycznym typowaniem. Renderer desktopowy.
- **Deweloper jest początkujący** — preferuj proste, czytelne rozwiązania.
- **Platforma 1.0:** PC, single-player vs boty. Widok 3D z kamerą z góry (izometryczny).
- **Rozdzielczość bazowa:** 1600×900 ze skalowaniem `canvas_items` (720p–4K).

---

## 2. Przegląd projektu

### Gatunek i inspiracja
Szybka gra strategiczno-akcyjna inspirowana mapami typu *Footmen Frenzy* z Warcraft III.
Gracz kontroluje bohatera i zarządza automatycznie generowaną armią na symetrycznej
arenie z czterema drużynami. Zwycięża ostatnia aktywna baza.

### Struktura katalogów

```
piechota-frenzy/
├── scenes/           — pliki .tscn (actors/, camera/, effects/, match/, ui/)
├── scripts/          — skrypty GDScript (actors/, camera/, data/, effects/, match/, ui/)
├── resources/        — zasoby .tres (balance, heroes, abilities, teams, bots, damage matrix)
├── assets/           — grafiki, dźwięki, fonty
├── tests/            — płaski katalog testów regresyjnych + run_all.ps1
├── docs/             — ROADMAP.md, GAME.md, spec/ (+ spec/archive/), archive/
└── AGENTS.md         — źródło prawdy o stylu i regułach pracy
```

### Architektura aplikacji (bez autoloadów)
Projekt nie używa autoloadów Godota. Całość opiera się na kompozycji drzewa scen:

```
GameRoot (main.gd)        — maszyna stanów PRE_MATCH → MATCH → RESULT
├── MatchSetupScreen      — ekran przygotowania (wybór drużyny, bohatera)
├── RuntimeHost           — host aktywnej instancji Match
├── MatchHud              — interfejs użytkownika w trakcie meczu
└── MatchResultLayer      — wyniki, rewanż, powrót do wyboru
```

**Match** (`match.gd`) — kompozycja root jednego meczu: posiada bazy, fale, serwisy
(`TargetingService`, `CombatResolver`, `EffectResolver`, `MatchRngService`), zarządza
`TeamRuntimeState` per drużyna (portfel, rozwój, progresja bohatera), tworzy i kontroluje
`BotController` per bot.

### Główne systemy

| System | Odpowiedzialność |
|--------|-----------------|
| GameRoot | Cykl życia aplikacji, pauza, restart, przejścia stanów |
| Match | Symulacja jednego meczu — fale, bazy, wyniki |
| TargetingService | Rejestr encji, wyszukiwanie celów, kategorie |
| CombatResolver | Centralne rozliczanie obrażeń (macierz typów, pancerz, formuły) |
| EffectResolver | Rozliczanie efektów zdolności |
| MatchRngService | Deterministyczny RNG z seedem i niezależnymi strumieniami |
| HeroStatsCalculator | Kalkulacja statystyk bohatera z definicji, poziomu i atrybutów |
| BotController | Zarządzanie AI botów (ekonomia, walka, Q) |
| TeamRuntimeState | Portfel, rozwój armii, progresja XP/rang per drużyna |
| HeroRecoveryService | Regeneracja bohatera w strefie bazy |

### Warstwa danych (`resources/`)
- `match_config.tres` — główna konfiguracja meczu (referencje do pozostałych .tres)
- `balance_config.tres` — mnożniki i progi balansu
- `heroes/` — `HeroDefinition` per bohater; `abilities/` — `AbilityDefinition`
- `teams/` — `TeamDefinition`; `bots/` — profile botów i planery ekonomii
- `damage_type_matrix.tres` — macierz 6×6 typów ataku vs pancerza
- `hero_attribute_rules.tres` — przeliczniki STR/AGI/INT → statystyki

---

## 3. Jakość ponad koszt wytworzenia (YAGNI)

- Nie odrzucaj lepszego jakościowo rozwiązania tylko dlatego, że jest bardziej pracochłonne
  do napisania. Dla autora-AI koszt napisania dobrego i złego kodu jest zbliżony — wybieraj
  więc zawsze wariant o wyższej jakości: **czytelność, niskie sprzężenie, łatwość utrzymania**.
- „Najlepsza jakość" = **najprostszy czysty projekt, który w pełni spełnia BIEŻĄCE wymaganie**
  — nie spekulacyjna ogólność. Nie dodawaj abstrakcji, warstw ani konfigurowalności „na zapas"
  (YAGNI). Celem jest modularność i prostota, nie maksymalna inżynieria.

---

## 4. Reguły pracy

- Zbadaj istniejącą strukturę projektu przed wprowadzeniem zmian.
- Wprowadzaj **tylko** zmiany wskazane w poleceniu.
- Nie dodawaj zależności zewnętrznych / pluginów bez zgody. Nie modyfikuj katalogu `.godot/`.
- Nie zmieniaj nazw scen, węzłów, skryptów ani akcji wejścia bez potrzeby.
- Preferuj małe, inkrementalne zmiany.
- **Zmiana punktowa ponad wszystko:** dąż do rozwiązań lokalnych w 1–2 plikach. Jeśli mała
  zmiana funkcjonalna wymaga edycji wielu plików — to sygnał sprzężenia; **zasygnalizuj to**,
  zamiast rozlewać edycję (patrz „Architektura i modularność" oraz tabela hotspotów).
- Nie usuwaj działającego kodu niezwiązanego z zadaniem.
- Po zmianach **wylistuj wszystkie zmodyfikowane pliki**.
- Wyjaśnij, jak przetestować zmianę w edytorze Godot, i wskaż wymagane kroki ręczne.
- Na końcu zaproponuj krótki komunikat commita (format: `typ(zakres): opis`).

---

## 5. Konwencje GDScript

### Język: kod po angielsku, dokumentacja może być po polsku
- **Wszystkie identyfikatory po angielsku:** zmienne, funkcje, klasy, obiekty, węzły, sygnały
  oraz nazwy mechanik gry.
- **Komentarze w kodzie po angielsku** (w tym doc comments `##`).
- **Dokumentacja** (Markdown, `ROADMAP.md`, `GAME.md`, `docs/spec/*`) może być po polsku.
- **Zero rozjazdu nazewnictwa:** nazwa klasy/obiektu/mechaniki jest identyczna (po angielsku)
  w kodzie i w dokumentacji. Jeśli dokumentacja opisuje mechanikę po polsku, w kodzie zostaje
  angielska nazwa (np. „Święte Światło" w dokumentacji ↔ `HolyLight` / `holy_light` w kodzie).

### Typowanie
- **Zawsze** używaj statycznego typowania: `var speed: float = 5.0`
- Typed arrays: `var bases: Array[TeamBase] = []`
- Typed dictionaries: `var states: Dictionary[StringName, TeamRuntimeState] = {}`
- Parametry i typy zwracane: `func configure(team: TeamDefinition) -> bool:`
- Casty z `as`: `var key_event := event as InputEventKey`
- Wnioskowanie `:=` tam, gdzie typ jest oczywisty: `var started := _replace_match(setup)`

### Nazewnictwo

| Element | Konwencja | Przykład |
|---------|-----------|---------|
| Klasy | PascalCase + `class_name` | `class_name PlayerHero` |
| Pliki | snake_case.gd | `player_hero.gd` |
| Funkcje | snake_case | `configure_recovery()` |
| Prywatne | prefiks `_` | `_current_health`, `_process_input()` |
| Stałe | SCREAMING_SNAKE | `TARGET_SCAN_INTERVAL` |
| Sygnały | czas przeszły / semantyczny | `died`, `wave_spawned`, `match_ended` |
| Enumy | PascalCase typ, wartości SCREAMING lub PascalCase | `UnitState.MOVING` |
| Node'y w scenie | PascalCase | `$NavigationAgent3D`, `$HealthBar` |

### Organizacja skryptu (kolejność sekcji)

```gdscript
## Doc comment opisujący rolę klasy.
class_name NazwaKlasy
extends BazowaKlasa

# 1. Sygnały
signal died(unit: CombatUnit)

# 2. Enumy
enum HeroState { IDLE, MOVING, ATTACKING, DEAD }

# 3. Stałe
const TARGET_SCAN_INTERVAL: float = 0.25

# 4. @export
@export var config: MatchConfig

# 5. @onready
@onready var _body_mesh: MeshInstance3D = $Body

# 6. Zmienne instancji (publiczne, potem prywatne)
var team_id: StringName
var _state: int = HeroState.IDLE

# 7. Lifecycle: _ready, _exit_tree, _physics_process, _process, _unhandled_input
# 8. Publiczne API: configure(), apply_damage(), ...
# 9. Metody prywatne: _find_nearest_target(), ...
# 10. Handlery sygnałów: _on_velocity_computed(), _on_death_timer_timeout(), ...
```

### Wzorce architektoniczne projektu
- **`configure()` (Dependency Injection):** każdy aktor i serwis ma publiczną `configure()`
  wołaną po dodaniu do drzewa. Nie używamy `_init()` do przekazywania zależności — serwisy
  przychodzą przez `configure()`.
- **Sygnały jako granice odpowiedzialności:** aktor emituje sygnał → Match/serwis reaguje.
  Sygnały nie noszą logiki biznesowej — jedynie dane zdarzenia
  (np. `signal died(unit: CombatUnit)` → Match obsługuje nagrodę i odrodzenie).
- **Maszyna stanów przez enum:** `enum UnitState { SPAWN, MOVING, FIGHTING, DEAD }`.
  Wstawienie nowej wartości na początek enuma (np. `MAIN_MENU` przed `PRE_MATCH` w
  `GameRoot.State`) przesuwa numeryczną wartość domyślną `var _state: int = 0` na
  nowy pierwszy człon. Każdy istniejący guard postaci `if _state != State.X: return`
  (np. w metodzie startowej wołanej z `_ready()`) zacznie się wtedy odrzucać przy
  starcie, mimo że kod guarda się nie zmienił. Po dodaniu nowego stanu na początek
  enuma sprawdź **wszystkie** miejsca porównujące `_state` do wartości domyślnej i
  jawnie ustaw właściwy stan przejściowy przed pierwszym wywołaniem zależnym od
  guarda (nie zakładaj, że enum trailing-insert jest bezpieczny bez przeglądu).
- **Skalowanie odległości:** wszystkie odległości w danych są w „jednostkach projektowych";
  konwersja przez `config.to_engine_units(design_value)` — **nigdy nie hardkoduj współczynnika**.
- **Deterministyczny RNG:** `MatchRngService` z master seedem, osobne strumienie per system
  (combat, waves, bots). **Nigdy** nie używaj globalnego `randf()` / `randi()`.
- **Walidacja przed mutacją:** sprawdzaj warunki wejścia i zwracaj enum rezultatu zamiast
  cichego niepowodzenia (np. `UpgradePurchaseResult.NOT_ENOUGH_GOLD`).
- **Stan trwały per drużyna vs stan efemeryczny aktora:** bohater (`PlayerHero`) jest
  **efemeryczną** instancją węzła — śmierć + odrodzenie tworzy **nową** instancję
  (`HeroLifecycleCoordinator._create_hero`), więc każdy stan ustawiony bezpośrednio na aktorze
  (np. flaga `set_invulnerable()`) **nie przetrwa** respawnu. Preferencje/flagi, które mają
  przetrwać cały mecz danej drużyny (np. dev-tools god mode), trzymaj w `TeamRuntimeState`
  i re-aplikuj do każdego nowo stworzonego bohatera w `_create_hero()` — nie tylko ustawiaj je
  na aktualnej instancji aktora.

### Czego NIE robimy
- Nie używamy autoloadów / singletonów.
- Nie używamy `get_node()` z dynamiczną ścieżką — preferuj `@onready` lub `configure()`.
- Nie tworzymy cyklicznych zależności `class_name` ↔ `class_name`: węzeł-dziecko
  (panel/komponent) nie sięga statycznie po stałe/enumy rodzica-hosta, gdy host ma typowaną
  referencję do dziecka — Godot zgłosi `Parse Error: Could not find type "X"`. Trzymaj
  enumy/stałe lokalnie w dziecku albo wstrzykuj wartości w runtime przez `configure()`.
- Nowy `class_name` wymaga skanu importu (`godot --headless --path . --import`), zanim
  regresja headless go zobaczy.
- Nie modyfikujemy `.godot/` ani `addons/` bez zgody. Nie dodajemy zależności zewnętrznych bez zgody.
- Nie osłabiamy / nie usuwamy testów, aby przeszły.
- Nie duplikujemy formuł — jeden kalkulator, jedno źródło prawdy.

---

## 6. Architektura i modularność

> **Cel nadrzędny:** prosta zmiana funkcjonalna ma być zmianą punktową — dotykać 1–2 plików,
> a nie połowy projektu. Jeśli zadanie wymaga edycji wielu dużych plików naraz, to sygnał
> problemu architektonicznego, a nie normy.

### Stan hotspotów sprzężeń (po wykonaniu backlogu audytu R1–R17)
Backlog refaktorów z `docs/archive/ARCHITECTURE_AUDIT.md` (R1–R17) został wykonany — dawne
god-objecty są rozbite na serwisy/komponenty/sub-configi. Tabela opisuje **stan porefaktorowy**.
Liczby to linie niepuste (pomiar 2026-07-18).

| Plik / klasa | Stan po refaktorze | Uwaga |
|--------------|--------------------|-------|
| `data/match_config.gd` | 201 linii — cienki agregator sub-configów (`arena_config`, `base_config`, `wave_config`, `footman_movement_config`, `hero_recovery_config`, `crowd_spawn_config`, `observer_camera_config`) | Zostały fasady statystyk (`calculate_hero_stats`, `get_*_combat_profile`) — świadomie (W7) |
| `match/match.gd` | 1154 linii (było 2338) — koordynator serwisów (`WaveSpawnService`, `TeamDevelopmentPurchaseService`, `HeroLifecycleCoordinator`, `BotOrchestrator`, `CombatRewardService`, `MatchResultResolver`, `MatchRecordingAdapter`) | Fasada 92 metod publicznych utrzymywana **świadomie** (36 testów woła `Match.*`) — W12; nie dokładać do niej nowej logiki |
| `ui/match_hud.gd` | 579 linii (było 2157) — kontener-koordynator paneli (`HudTopStatusBar`, `HudBottomDock`, `HudEntityPanel`, `HudAbilityBar`, `HudEntityContextPanel`, `HudDiagnosticsPanel`, `HudMessageQueue`, `HudPauseMenu`, `HudDeveloperMenu`), czyta `MatchHudViewModel` | Trzyma jeszcze panel „STAN BAZ", router komunikatów meczu i koordynację fokusu — świadomie (W11) |
| `main.gd` | 245 linii — maszyna stanów; okablowanie sygnałów w `MatchActionRouter`, ekran wyniku w `MatchResultOverlay` | — |
| `actors/player_hero.gd` | 1215 linii (było 1425) — używa `AggroTargetingComponent`, `EntityMaterialFactory` | Ruch nawigacyjny jeszcze nieprzeniesiony do `NavigationMovementComponent` — świadomie (W8) |
| `actors/footman.gd` | 809 linii (było 1046) — używa `NavigationMovementComponent`, `AggroTargetingComponent`, `EntityMaterialFactory` | — |

Otwarte wątki (W7/W8/W11/W12) to **świadome odłożenia (YAGNI)**, nie dług do pilnej spłaty —
szczegóły i kryteria powrotu w `docs/archive/WATKI_DO_OGARNIECIA.md`. Mimo odchudzenia
`match.gd` i `match_hud.gd` pozostają najgrubszymi plikami: **nie dokładaj do nich nowej
logiki, wydzielaj nowy serwis/panel.**

### Zasady modularności (obowiązują dla każdej nowej pracy)
1. **Zmiana punktowa ponad wszystko.** Przed implementacją odpowiedz: „które pliki minimalnie
   muszę dotknąć?". Jeśli więcej niż 2–3 — najpierw zaproponuj refaktor ograniczający to
   i zapytaj o zgodę.
2. **Zależ od wąskich kontraktów, nie od god-objectów.** NIE dodawaj kolejnych `config.get_xxx()`
   do `MatchConfig`. Nowe dane = osobny, mały zasób (`SomethingConfig` w `resources/`),
   wstrzykiwany przez `configure()` tylko tam, gdzie potrzebny. Konsument widzi tylko to,
   czego używa.
3. **Komunikacja przez sygnały i snapshoty, nie bezpośrednie referencje.** UI czyta *dane*
   (`BattlefieldSnapshot`), nie sięga do wnętrza `Match`. Nowa informacja w HUD = nowe pole
   w snapshocie + panel, który je czyta — **nie** nowa metoda w `match.gd` wołana z HUD.
   Aktorzy emitują sygnały; koordynator reaguje. Aktor nie zna Matcha.
4. **Jedna odpowiedzialność na plik.** Nowy plik > ~300 linii to sygnał ostrzegawczy. Nie
   dokładaj do plików z listy hotspotów — jeśli logika pasuje tam „tematycznie", to znak,
   że trzeba wydzielić nowy serwis/komponent.
5. **Kompozycja ponad dziedziczenie dla aktorów.** Zachowania współdzielone (ruch nawigacyjny,
   skan celów, cooldown ataku) wydzielaj do komponentów (child node lub obiekt serwisowy przez
   `configure()`), a nie kopiuj między `Footman` a `PlayerHero`.
6. **Granica danych ↔ runtime ↔ prezentacja.** `scripts/data/` — czyste dane (Resource),
   zero logiki runtime; `scripts/match/` — logika symulacji, serwisy, kalkulatory;
   `scripts/ui/` + `scripts/effects/` — prezentacja, czyta dane, nic nie mutuje. Przepływ
   jednokierunkowy: dane → runtime → prezentacja. Prezentacja nigdy nie mutuje stanu gry.

### Reguły przy refaktorze (żeby nie zepsuć działającej gry)
- Refaktor **nie zmienia zachowania** — najpierw upewnij się, że są testy pokrywające obszar,
  dopiero potem przenoś kod.
- Rób **małe, weryfikowalne kroki**: jeden wydzielony serwis = jeden commit = testy zielone + F5.
- Po każdym kroku uruchom regresję i smoke test F5.
- Zachowaj publiczne sygnały i `class_name`, których używają inne pliki, dopóki wszyscy
  konsumenci nie zostaną przeniesieni.
- Zawężenie publicznego API (np. odchudzenie fasady god-objectu) jest dozwolone, gdy to **cel**
  zadania — migruj wtedy wszystkich konsumentów, **w tym testy**, na węższe API/snapshot w tym
  samym kroku. Zachowanie runtime pozostaje identyczne; zmienia się tylko powierzchnia API
  i testy, które ją konsumują (intencja i pokrycie bez zmian). Poprawna architektura ma
  priorytet nad „zero zmian w testach"; zabronione pozostaje jedynie **osłabianie/wyłączanie
  testów, by przeszły** lub ukrycie realnego błędu.
- Aktualizuj `GAME.md` tylko jeśli zmienia się kontrakt runtime; czysty refaktor strukturalny
  go nie zmienia.

---

## 7. Workflow git

> Model dopasowany do solo-deva z asystą AI: **2 stałe branche + krótkie branche zadań.**
> Cel: bramki jakości jako stany zmiany, nie jako wiele długożyjących branchy. Zero merge-hell.

```
main ────●──────────────●───────────────●────►   human-verified, "formalnie zamknięte"
		  \             /               /
develop ───●───●───●───●───●───●───●───●─────►    regresja + smoke zielone (model-verified)
			\     /       \     /
task         ●─●─●         ●─●─●                   krótkie, jedno zadanie każdy
```

- **`main`** — wyłącznie kod w pełni przetestowany: pełna regresja + smoke **oraz** ręczny F5
  przez człowieka (odpowiednik statusu `UKOŃCZONY`). **Nigdy** nie commituj tu bezpośrednio.
  Milestone'y znakuj tagiem (np. `m8.2`, `v0.3`).
- **`develop`** — kod z **zieloną pełną regresją i smoke** (weryfikacja automatyczna). Czeka na
  ręczny test F5, zanim trafi na `main`. **Nigdy** nie commituj tu bezpośrednio. To domyślny
  cel (`target`) PR-ów z branchy zadań.
- **`task/*`** — krótkożyjące branche zadań: jedno zadanie = jeden branch = jeden PR. Odgałęziaj
  **od `develop`**, po merge **kasuj**. Prefiksy: `feat/`, `fix/`, `refactor/` (backlog audytu:
  `refactor/r1-...`), `chore/`, `docs/`.

**Przepływ jest jednokierunkowy:** `task/* → develop → main`. Promujesz w górę, nigdy nie
rozjeżdżasz w bok. `develop` bywa „przed" `main` — to normalny stan.

### Bramki promocji

| Promocja | Warunek |
|----------|---------|
| commit → `task/*` | dowolny stan (nawet WIP / nieprzetestowane) |
| `task/*` → `develop` | zmiana kompletna + **testy punktowe** zielone; PR otwarty |
| `develop` (integracja) | **pełna regresja + smoke** zielone (model) |
| `develop` → `main` | **ręczny test F5** przez człowieka OK; „formalne zamknięcie" |

### Co ma robić agent
- **Nigdy** nie commituj bezpośrednio do `main` ani `develop`.
- Dla każdego zadania twórz nowy branch `task/*` odgałęziony od `develop`; PR kieruj na `develop`.
- Backlog refaktorów z audytu: jeden task (R1, R2, …) = jeden `refactor/rN-...` = jeden PR.
- Po zakończeniu: uruchom regresję, podsumuj wynik, zaproponuj commit message (format
  `typ(zakres): opis`) i wskaż branch/PR.
- Promocję `develop → main` (wymaga ręcznego F5) zostaw człowiekowi.
- Używaj nieinteraktywnych, niedestrukcyjnych komend git. Destrukcyjne operacje (force push,
  reset --hard, clean -f, branch -D) wymagają wyraźnej zgody.

### Struktura commitów
Format: `feat(system): opis` / `fix(system): opis` / `test(system): opis` / `refactor(...)` /
`docs(...)` / `chore(...)`. Przykłady:
```
feat(bots): implement bot hero lifecycle and respawn
fix(combat): correct damage resolution for negative armor
test(bots): add regression for bot hero elimination
```

### Pliki ignorowane przez git
`.godot/` (cache silnika), `*.import` (generowane), `export_presets.cfg` (lokalne ustawienia eksportu).

---

## 8. Workflow sesji i testy

### Jak zlecać i realizować przyrost
Główna komenda: **„Zaimplementuj przyrost X zgodnie z `ROADMAP.md` i `docs/spec/X.md`."**
Agent dev (implementer) powinien:
1. Przeczytać `docs/ROADMAP.md` — status przyrostu i zależności (poprzednik `UKOŃCZONY`,
   dev-spec `docs/spec/X.md` istnieje).
2. Otworzyć `docs/spec/X.md` — kontrakt deweloperski (JAK) z decyzjami mechaniki i kryterium akceptacji.
3. Sprawdzić „Granice i założenia 1.0" w `ROADMAP.md` (przekrojowe niezmienniki).
4. Zaimplementować **wyłącznie** zakres z dev-speca.
5. Uruchomić **testy punktowe** dotyczące scenariuszy bezpośrednio zmienianych przez przyrost
   (`-TestId ...`). **Pełna regresja headless i smoke F5 to krok po stronie użytkownika** —
   po zielonych testach punktowych przypomnij o nich, nie uruchamiaj pełnej regresji samodzielnie.
6. Po ukończeniu: zdestylować efekt do `GAME.md`, przełączyć status w `ROADMAP.md`
   (`ZABLOKOWANY → GOTOWY → W TRAKCIE → UKOŃCZONY`) i zarchiwizować dev-spec do `docs/spec/archive/`.

Zasady: **NIE** rozpoczynaj przyrostu, jeśli jego warunki wejścia nie są zamknięte; **NIE**
zmieniaj zakresu sąsiednich przyrostów przy okazji; **TAK** — każda iteracja musi uruchamiać
się przez F5; **TAK** — preferuj małe, inkrementalne zmiany. **Flip statusu w `ROADMAP.md`
dotyczy wyłącznie przyrostu, który faktycznie zaimplementowano** — nawet jeśli ukończenie
odblokowuje kolejny przyrost, jego status zmienia użytkownik albo osobne, wyraźne polecenie.

### Testy regresyjne (headless)
- Lokalny plik wykonywalny Godota 4.7.1 (runner `tests/run_all.ps1`):
  `S:\SteamLibrary\steamapps\common\Godot Engine\godot.windows.opt.tools.64.exe`.
- Pełna regresja (z katalogu głównego, PowerShell):
  `powershell -Command "& '.\tests\run_all.ps1' -GodotPath 'S:\SteamLibrary\steamapps\common\Godot Engine\godot.windows.opt.tools.64.exe'"`.
- Testy skupione: dołóż `-TestId id1,id2` (tablica po przecinku; wołaj przez `-Command`/`&`, nie `-File`).
- Testy to skrypty `tests/test_*.gd` (`extends SceneTree`), lista w `tests/test_manifest.json`.

### Zasady testowania
- **Dopasuj nakład testowy do ryzyka i zakresu** zmiany; mała zmiana wymaga proporcjonalnie
  małej weryfikacji. Nie traktuj każdej edycji jak powodu do budowy dużego zestawu testów.
- Dla **zmiany zachowania**: dodaj/zaktualizuj skupione testy, gdy to praktyczne.
- Dla **refaktoru zachowującego zachowanie**: zwykle **nie** dopisuj nowych testów — weryfikuj
  istniejącą regresją. **Wolno** zaktualizować istniejące testy, gdy wymaga tego poprawna
  architektura (np. migracja testu z usuwanej metody-fasady na węższe API/snapshot), o ile
  intencja i pokrycie zostają zachowane.
- Uruchom testy punktowe dotyczące zmienianych scenariuszy po implementacji; **pełną regresję
  i smoke F5 uruchamia użytkownik** (krok po jego stronie).
- **Nie usuwaj, nie wyłączaj i nie osłabiaj testów** tylko po to, by przeszły lub by ukryć
  realny błąd. Adaptacja testu do świadomie zmienionego publicznego API jest dozwolona;
  usuwanie asercji lub pokrycia „na zielono" — nie.
- Jeśli użyteczny test automatyczny nie jest praktyczny, podaj krótką procedurę weryfikacji ręcznej.

### Smoke test F5
Odpal `main.tscn` w edytorze Godot. Powinna przejść pełna ścieżka:
**przygotowanie → start → mecz → wynik → rewanż.**

---

## 9. Komentarze

- Dodawaj komentarze tylko wtedy, gdy wyjaśniają **nieoczywisty intent, ograniczenia,
  workaroundy lub decyzje projektowe**.
- Nie pisz komentarzy powtarzających to, co już mówi kod.
- Aktualizuj lub usuwaj komentarze, które stały się nieprawidłowe po zmianie.
- `##` (doc comment) — dla publicznych metod i klas; `#` — tylko dla nieoczywistego intentu.

---

## 10. Dokumentacja projektu

Katalog `docs` ma architekturę **per-przyrost**:
- **`ROADMAP.md`** — roadmapa wysokiego poziomu („co i kiedy") + przekrojowe niezmienniki
  „Granice i założenia 1.0". Bez szczegółów implementacyjnych (pliki, wartości, testy) i bez
  kodów `PROD-*/SPEC-*/POST-*`. Właściciel treści: agent `plan-keeper`.
- **`docs/spec/<przyrost>.md`** — kontrakt deweloperski dla JEDNEGO przyrostu („jak"), autorstwa
  `plan-keeper` z wywiadu; trzyma decyzje projektowe mechaniki. Archiwizowany do
  `docs/spec/archive/` po wdrożeniu.
- **`GAME.md`** — żywy, zwięzły opis wdrożonych mechanik (intro + co działa + wskaźnik aktywnego
  przyrostu). Utrzymuje agent dev (implementer).
- **`docs/archive/`** — dokumenty wycofane (jednorazowe plany testów, zamknięte wątki) —
  historia tylko do odczytu, nie utrzymujemy jej.

Podział odpowiedzialności dokumentów:

| Plik | Odpowiada na pytanie |
|------|---------------------|
| `ROADMAP.md` | Co i kiedy robimy? (roadmapa + „Granice i założenia 1.0") |
| `docs/spec/<przyrost>.md` | Jak ma działać JEDEN przyrost? (kontrakt + decyzje mechaniki) |
| `GAME.md` | Co już działa w buildzie? |
| `AGENTS.md` | Jak pisać kod i pracować z projektem? |

- **WYCOFANE:** `GAME_SPEC.md` i `DECYZJE_PRODUKTOWE.md` (usunięte). Ich role przejęły `GAME.md`
  (co działa), `docs/spec/` (kontrakt mechaniki) i `ROADMAP.md` (roadmapa + granice 1.0). Kody
  `PROD-*/SPEC-*/POST-*` nie są już używane.
- **Nie prowadzimy changeloga** — historią zmian jest log commitów git; stan buildu opisuje `GAME.md`.
- Gdy zmieniają się wartości gameplay, domyślne, formuły lub reguły balansu — zaktualizuj
  `GAME.md` (i aktywny `docs/spec/<przyrost>.md`, jeśli zmienia się kontrakt mechaniki) w tym
  samym zadaniu i utrzymaj spójność z rzeczywistą implementacją.
- Po ukończeniu przyrostu agent dev: flip statusu w `ROADMAP.md`, destylacja efektu do `GAME.md`,
  archiwizacja dev-speca do `docs/spec/archive/`. Mandat zapisu `plan-keepera` obejmuje wyłącznie
  dokumenty (`ROADMAP.md`, `docs/spec/`) — nigdy kodu, scen ani zasobów; `GAME.md` należy do agenta dev.

---

## 11. Utrwalanie wniosków (samodoskonalenie)

- Po każdym zadaniu zadaj sobie pytanie: „czy napotkałem coś **nieoczywistego**, co **powtórzy
  się** (jest deterministyczne) w kolejnych iteracjach?". Jeśli tak — **z własnej inicjatywy**
  utrwal to w odpowiednim miejscu (nie czekaj, aż użytkownik poprosi).
- **Kwalifikuje się** to, co: kosztowało nieudaną próbę/timeout, wynika z quirku silnika/toolingu
  (build, import, cache, headless, PowerShell), albo jest powtarzalnym wzorcem sprzężenia/refaktoru.
  Jednorazowe detale — pomiń.
- **Gdzie zapisać:**
  - procedury „jak to zrobić" i skróty diagnostyczne → skill (`.kiro/skills/<skill>/SKILL.md`);
  - trwałe reguły/konwencje i „czego NIE robić" → jeśli uniwersalne, do **tego pliku** (`AGENTS.md`);
    jeśli specyficzne dla narzędzia — do jego konfiguracji (dla Kiro: `.kiro/steering/kiro.md`).
- **Jak:** krótko i konkretnie; **sprawdź, czy reguła już nie istnieje** (bez duplikatów); nie
  mieszaj tej zmiany z refaktorem/feature'em — to osobna zmiana `docs:`/`chore:`. Jeśli reguła
  zmienia proces pracy lub jest kontrowersyjna — najpierw zaproponuj brzmienie; jeśli to czysty
  zapis faktu technicznego — dopisz od razu i wymień to w podsumowaniu zadania.
