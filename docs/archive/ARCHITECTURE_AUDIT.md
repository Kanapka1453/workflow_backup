# Audyt architektury — Piechota Frenzy (przebieg 2, po backlogu R1–R17)

> **Zakres i ograniczenia.** Ten dokument jest wyłącznie analizą. Nie zmienia kodu
> gry, scen ani zasobów. Ewentualne zadania z backlogu (RA1…) to **refaktory
> zachowujące zachowanie** — mają przenosić strukturę, nigdy logikę. Kryterium
> prawdy pozostaje: zielona pełna regresja (`tests/run_all.ps1`) + smoke F5 po
> każdym pojedynczym zadaniu.
>
> **Metoda pomiaru.** Linie = linie niepuste (`Select-String -Pattern '\S'`) na
> katalogu `scripts/`. Fan-in mierzony case-sensitive (`-CaseSensitive`), aby nie
> mylić klasy `Match` ze słowem kluczowym `match` (patrz W9). Publiczne funkcje =
> `^func [a-z]`. Data pomiaru: **2026-07-18**.
>
> **Ten dokument zastępuje poprzedni audyt (przebieg 1, 2026-07-17).** Tamten opis
> huba `match.gd` (1967 linii) i backlog R1–R17 są już historią — R1–R17 zostały
> wykonane. Poniżej mierzymy stan **po** refaktorze i oceniamy, czy cel „zmiana
> punktowa" został osiągnięty.

---

## 1. Streszczenie (executive summary)

**Werdykt: jest dobrze.** Backlog R1–R17 osiągnął swój główny cel — trzy pierwotne
przyczyny bólu „mała zmiana dotyka pół projektu" zostały przecięte, a pełna
regresja `54/54` jest zielona (potwierdzone uruchomieniem 2026-07-18, `00:01:35`).

Najważniejsze, mierzalne poprawy względem przebiegu 1:

- **HUD ↔ Match — rdzeń problemu — rozwiązany.** `match_hud.gd` spadł z `1882` do
  `579` linii, liczba węzłów `@onready` z `95` do `13`, a liczba różnych wywołań
  `_match.*` z `56` do `17`. HUD czyta teraz `MatchHudViewModel` (11 odwołań) i
  jest rozbity na widżety (`HudBottomDock`, `HudEntityPanel`, `HudAbilityBar`,
  `HudEntityContextPanel`, `HudTopStatusBar`, `HudDiagnosticsPanel`,
  `HudMessageQueue`, `HudPauseMenu`, `HudDeveloperMenu`). Dodanie danych do HUD
  nie wymaga już nowej metody w `match.gd`.
- **God-config rozbity.** `match_config.gd` z `229` do `201` linii, pól `@export`
  z `54` do `26`; reszta domen żyje w sub-zasobach (`arena_config`, `base_config`,
  `wave_config`, `footman_movement_config`, `hero_recovery_config`,
  `crowd_spawn_config`, `observer_camera_config`). Fan-in spadł z `27` do `23`.
- **Hub `Match` odchudzony.** Z `1967` do `1154` linii; ciała logiki wyprowadzone
  do serwisów (`WaveSpawnService`, `TeamDevelopmentPurchaseService`,
  `HeroLifecycleCoordinator`, `BotOrchestrator`, `CombatRewardService`,
  `MatchResultResolver`, `MatchRecordingAdapter`). `match.gd` jest dziś
  koordynatorem tych serwisów.
- **`main.gd` odchudzony** z `321` do `245` linii (`MatchActionRouter` +
  `MatchResultOverlay`), a duplikacja aktorów częściowo usunięta
  (`AggroTargetingComponent`, `EntityMaterialFactory` w obu aktorach).

Co **nie** zostało w pełni domknięte (wszystko to **świadome odłożenia YAGNI**
udokumentowane w `docs/archive/WATKI_DO_OGARNIECIA.md`, nie regresje ani błędy):

- `player_hero.gd` (`1215` linii) jest dziś **największym plikiem projektu** i nadal
  ma własny kod ruchu nawigacyjnego — `NavigationMovementComponent` używa tylko
  `Footman`. To jedyny realny hotspot „zmiany punktowej", który jeszcze zostaje
  (W8) i jedyny kandydat wart pracy w najbliższym czasie, jeśli ruch będzie
  zmieniany.
- `match.gd` `1154` > miękka aspiracja `1000` z Checkpointu A — fasada 92 metod
  publicznych utrzymywana świadomie dla 36 testów + view-model + router (W12).
- `match_hud.gd` (`579`) i `hud_entity_panel.gd` (`429`) > próg „~300 linii/panel"
  — decyzja: wariant (a), stan zaakceptowany jako spójny koordynator/panel (W11).
- `battlefield_selection_controller.gd` (`634`) miesza input/selekcję/komendy —
  odłożone (W3), nie jest hotspotem bieżących zmian.
- `MatchConfig` trzyma jeszcze 4 fasady statystyk (W7).

**Rekomendacja:** nie rozpoczynać profilaktycznie żadnego dużego refaktoru.
Architektura jest zdrowa i wspiera „zmianę punktową" dla wszystkich systemów poza
ruchem bohatera. Jedyne zadanie warte rozważenia (i to warunkowo) to dokończenie
R11 dla `PlayerHero` (RA1 poniżej). Reszta pozostaje słusznie odłożona.

---

## 2. Mapa sprzężeń (stan po refaktorze, 2026-07-18)

Fan-in = liczba **innych** plików w `scripts/` odwołujących się do klasy
(case-sensitive). Fan-out orientacyjnie. Public = funkcje `^func [a-z]`.

| Klasa / plik | Linie (było) | Funkcje (pub) | Sygnały / @onready | fan-in | Rola | Ocena |
|---|---:|---:|---:|---:|---|---|
| `actors/player_hero.gd` | 1215 (1223) | 102 (48) | 7 sig | 17 | Bohater gracza/bota | **Największy plik.** Nadal własny ruch nawigacyjny (W8) — jedyny realny hotspot |
| `match/match.gd` | 1154 (1967) | 124 (92) | 12 sig | 21 | Koordynator serwisów meczu | Ciała wyprowadzone; fasada 92 metod świadoma (W12) — akceptowalne |
| `actors/footman.gd` | 809 (833) | 70 (19) | 1 sig | 5 | Jednostka liniowa | Używa komponentów ruchu/aggro/materiału — OK |
| `match/battlefield_selection_controller.gd` | 634 (634) | 43 (13) | 0 | 2 | Selekcja i komendy pola | Niezmieniony; miesza input/selekcję/komendy (W3) — odłożone |
| `ui/match_hud.gd` | 579 (1882) | — | 13 sig / 13 onready | 1 | Kontener-koordynator HUD | **Ogromna poprawa** (95→13 onready, 56→17 `_match.*`); >300 świadomie (W11) |
| `match/front/front_analysis_service.gd` | 573 (573) | 19 (5) | 0 | 1 | Analiza frontów botów | Duży, ale spójny i izolowany (fan-in 1) — OK |
| `ui/hud_entity_panel.gd` | 429 (—) | — | — | 1 | Panel wybranej encji | Nowy widżet; >300 świadomie (W11) — spójny blok prezentacji |
| `match/bots/bot_orchestrator.gd` | 313 (—) | — | 0 | 1 | Prowadzenie botów | Nowy serwis (z R4) — OK |
| `match/combat_resolver.gd` | 313 (—) | — | 0 | wysoki | Rozliczanie obrażeń | Kontrakt stabilny — OK |
| `ui/match_minimap.gd` | 301 (—) | — | — | 1 | Minimapa | Na granicy progu — OK |
| `data/match_config.gd` | 201 (229) | 37 (37) | 0 / — | 23 | Agregator sub-configów | Pól `@export` 54→26; 4 fasady statystyk (W7); fan-in wysoki, ale wąski |

Sub-configi (`arena_config` 42, `base_config`, `wave_config`, `footman_movement_config`,
`hero_recovery_config`, `crowd_spawn_config`, `observer_camera_config`) i nowe
serwisy (`wave_spawn_service` 232, `team_development_purchase_service` 258,
`hero_lifecycle_coordinator` 235, `combat_reward_service`, `match_result_resolver`,
`match_recording_adapter` 140) są małe i jednoodpowiedzialnościowe — zgodnie z celem.

### Porównanie kluczowych metryk (przebieg 1 → przebieg 2)

| Metryka | 2026-07-17 | 2026-07-18 | Zmiana |
|---|---:|---:|---|
| `match.gd` linie | 1967 | 1154 | −41% |
| `match_hud.gd` linie | 1882 | 579 | −69% |
| `match_hud.gd` @onready | 95 | 13 | −86% |
| `match_hud.gd` różnych `_match.*` | 56 | 17 | −70% |
| `match_config.gd` pola `@export` | 54 | 26 | −52% |
| `match_config.gd` fan-in | 27 | 23 | −15% |
| `main.gd` linie | 321 | 245 | −24% |
| `player_hero.gd` linie | 1223 | 1215 | ~0% (W8) |
| Testy regresji | 54 | 54 (zielone) | = |

---

## 3. Ocena celu „zmiana punktowa"

Dla najczęstszych klas zmian sprawdzam, ile plików realnie trzeba dotknąć dziś:

- **Nowa wartość strojenia (balans/ekonomia/kamera/fale/baza):** 1 sub-config
  `.tres`/`.gd`. ✅ Cel osiągnięty (było: god-config + 27 zależnych).
- **Nowa informacja w HUD:** pole w `MatchHudViewModel` + odczyt w panelu. ✅ Bez
  nowej metody w `match.gd` (było: metoda w `match.gd` + węzeł + kod HUD).
- **Nowa reguła spawnu/nagrody/zakupu/wyniku:** właściwy serwis (`WaveSpawnService`
  itd.). ✅ (było: hub 1967 linii).
- **Nowy panel HUD:** nowy widżet czytający view-model. ✅
- **Nowa zdolność/bohater:** definicja danych + executor (wzorzec z 7.3). ✅
- **Zmiana ruchu jednostek:** `NavigationMovementComponent` dla `Footman`, ale
  `PlayerHero` ma własną kopię → **2 miejsca**. ⚠️ Jedyny obszar, gdzie „zmiana
  punktowa" wciąż nie jest w pełni osiągnięta (W8 / RA1).

Wniosek: 5 z 6 typowych klas zmian jest już punktowych. Pozostaje jeden obszar.

---

## 4. Backlog (opcjonalny, warunkowy)

> **Uwaga o zakresie.** Kod jest po refaktorze zdrowy. Zgodnie z YAGNI
> (`AGENTS.md`, `architecture-modularity.md`) **nie** generuję listy zadań „na
> zapas". Poniżej jest jedno realne zadanie oraz jawnie warunkowe pozycje, które
> należy podjąć **tylko** po zadziałaniu ich wyzwalacza. Domyślna weryfikacja dla
> każdego: `tests/run_all.ps1` (54/54) + smoke F5 (przygotowanie → start → mecz →
> wynik → rewanż). Domyślny zakaz: nie zmieniać publicznych `class_name`/sygnałów
> przed migracją wszystkich konsumentów; nie osłabiać testów.

### RA1 — Dokończyć R11: zmigrować `PlayerHero` do `NavigationMovementComponent`
- **Status:** rekomendowane jako jedyne aktywnie warte rozważenia; **wyzwalacz:**
  kolejna zmiana ruchu/nawigacji, która wymusiłaby edycję `PlayerHero` **i**
  `Footman` naraz. Bez takiej zmiany — YAGNI, zostawić (jest to W8).
- **Cel:** usunąć ostatnią dużą duplikację zachowań ruchu; `PlayerHero` przestaje
  mieć własną kopię nawigacji.
- **Pliki wejściowe:** `scripts/actors/player_hero.gd`,
  `scripts/actors/components/navigation_movement_component.gd`,
  (referencyjnie) `scripts/actors/footman.gd`.
- **Zakres:** wstrzyknąć `NavigationMovementComponent` przez `configure()` do
  `PlayerHero` i przenieść do niego wspólny ruch (konfiguracja `NavigationAgent3D`,
  start/kontynuacja nawigacji, `_move_along_navigation`, `_stop_movement`,
  `_face_position`, `_on_velocity_computed`). Zostawić w `PlayerHero` reguły
  specyficzne: pierwszeństwo ręcznego rozkazu gracza nad autonawigacją i aggro.
- **Zachowanie 1:1:** identyczne prędkości, unikanie tłoku, promienie; ręczny
  rozkaz PPM nadal ma pierwszeństwo przed automatycznym aggro/kontratakiem.
  Przenosić kod, nie zmieniać formuł.
- **Weryfikacja:** `test_player_hero_commands`, `test_lane_route_continuation`,
  `test_aggro_leash`, `test_base_attack_target_priority` + regresja/F5 (obserwacja
  braku korków i regresji ruchu bohatera gracza i bota).
- **Kryterium ukończenia:** ruch nawigacyjny żyje w jednym komponencie; obaj
  aktorzy go używają bez kopii; `player_hero.gd` istotnie maleje.
- **Zależności:** brak (R11 już dostarczył komponent).

### RA2 — (warunkowo) Podział `battlefield_selection_controller.gd`
- **Status:** odłożone (W3). **Wyzwalacz:** kolejna zmiana w selekcji lub
  wydawaniu komend okaże się kosztowna. Nie ruszać profilaktycznie.
- **Cel:** rozdzielić trzy odpowiedzialności (obsługa inputu ↔ selekcja encji ↔
  wydawanie komend) tego 634-liniowego pliku.
- **Pliki wejściowe:** `scripts/match/battlefield_selection_controller.gd` + nowe
  komponenty/serwisy inputu/selekcji/komend.
- **Zakres/zachowanie:** przenieść bloki 1:1; te same skróty, ta sama selekcja,
  te same komendy (`issue_move`/`issue_attack`/`issue_ability`).
- **Weryfikacja:** `test_player_hero_commands`, `test_command_feedback`,
  `test_minimap`, `test_hud_target_panel` + regresja/F5.
- **Kryterium ukończenia:** każda z trzech odpowiedzialności w osobnym module;
  zmiana jednej nie dotyka pozostałych.

### RA3 — (warunkowo) Zawężenie fasady publicznej `Match` (domknięcie W12)
- **Status:** odłożone (W12). **Wyzwalacz:** fasada 92 metod zacznie utrudniać
  zmiany. Wymaga migracji testów (dozwolone wg zaktualizowanego paradygmatu).
- **Cel:** sprowadzić `match.gd` poniżej aspiracji `1000` linii, migrując
  konsumentów fasady na węższe API/snapshot.
- **Zakres/kolejność:** najpierw `MatchHudViewModel` i `MatchActionRouter` na
  pojedyncze gettery/snapshot, na końcu 36 testów wołających `Match.*`. Migrować
  intencję i pokrycie testu bez osłabiania.
- **Weryfikacja:** pełna regresja + F5; hash zachowania bez zmian.
- **Kryterium ukończenia:** powierzchnia publiczna `Match` ograniczona do
  faktycznie potrzebnej; testy na węższym API.

Pozycje **niezalecane** (świadomie zostawione, patrz WATKI): W7 (fasady statystyk
w `MatchConfig`), W11 (cięcie `match_hud.gd`/`hud_entity_panel.gd` pod 300 linii).
Dalsze cięcie dawałoby sztuczne podziały bez zysku na sprzężeniu.

---

## 5. Rekomendacja strategii

**Utrzymać obecny stan; nie uruchamiać profilaktycznego refaktoru.** Uzasadnienie:

1. Cel audytu (przebieg 1) został osiągnięty — „zmiana punktowa" działa dla
   konfiguracji, HUD, serwisów meczu, paneli, zdolności. Pozostaje jeden obszar
   (ruch `PlayerHero`).
2. Wszystkie niedomknięcia są udokumentowanymi decyzjami YAGNI z jawnymi
   wyzwalaczami powrotu (`docs/archive/WATKI_DO_OGARNIECIA.md`), nie ukrytym długiem.
3. Model gałęzi (`task/* → develop → main`) i siatka 54 testów pozwalają wykonać
   RA1–RA3 pojedynczo, gdy (i jeśli) zadziała ich wyzwalacz — każdy jako osobny
   `refactor/` z zieloną regresją + F5.

Kolejność, gdyby prace ruszyły: **RA1** (jedyny realny hotspot) → **RA2** →
**RA3**. Każde niezależne; po każdym `54/54` + F5 i gra grywalna.

---

## 6. Ryzyka i pułapki (nadal aktualne)

- **Kolejność faz kroku symulacji** (`GAME_SPEC.md` rozdz. 41: TIME→INTENT→…→
  PUBLISH) i determinizm RNG (`combat`/`ai:<team_id>`/`content:*`) — każdy przyszły
  refaktor musi zachować kolejność wywołań w `_process`/`_physics_process` 1:1.
- **Fasada `Match` (W12):** dopóki nie wykonano RA3, nie usuwać publicznych metod
  `Match` przed migracją wszystkich konsumentów (36 testów + view-model + router).
- **RA1 — pierwszeństwo rozkazu gracza:** przy migracji ruchu `PlayerHero` łatwo
  zgubić regułę „ręczny PPM > automatyczne aggro/kontratak". To zachowanie musi
  zostać nietknięte (pokryte `test_player_hero_commands`).
- **HUD `@onready`/ścieżki węzłów:** przy dalszych cięciach paneli utrzymywać
  strukturę sceny lub aktualizować `@onready` atomowo z testami HUD (i pamiętać o
  W5 — koordynacja fokusu przez publiczne API paneli, nie ścieżki węzłów).
- **`.tres` musi nadążać za kodem** przy każdej zmianie sub-configów (rozbieżność
  daje wartości domyślne skryptu; `GAME_SPEC.md` 38.1).
- **Pomiar sprzężeń:** `Select-String` domyślnie case-insensitive myli `Match`/
  `match` — mierzyć fan-in z `-CaseSensitive` (W9).

---

## 7. Obserwacje poboczne (nie naprawiać w zadaniach refaktoru)

- **`tmp_probe2.gd` w katalogu głównym** — ✅ rozwiązane (2026-07-18, `chore:`).
  Plik roboczy (`tmp_probe2.gd` + `.uid`) był sondą diagnostyczną poza `scripts/`,
  niereferowaną przez grę. Usunięty.
- **`resources/heroes/prototype_hero.tres`** — ✅ rozwiązane (2026-07-18, `chore:`).
  Zasób osierocony po W1 (zero referencji w `scripts/`, scenach i `.tres`).
  Usunięty.
- **`match.gd` fan-in 21 / `MatchConfig` fan-in 23** to naturalny fan-in
  koordynatora i agregatora konfiguracji — nie jest to sygnał god-objectu, o ile
  nie dokłada się do nich nowej logiki (reguła z `architecture-modularity.md`).
- **Higiena dokumentacji:** ✅ potwierdzone i poprawione (2026-07-18, `docs:`).
  Tabela hotspotów w `.kiro/steering/architecture-modularity.md` jest zgodna z tym
  pomiarem (`match.gd` 1154, `match_config.gd` 201, `match_hud.gd` 579,
  `player_hero.gd` 1215, `footman.gd` 809); wpis `main.gd` skorygowano z `306` na
  `245` (bieżący pomiar linii niepustych).
