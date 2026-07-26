# G.1.0 — Stabilność buildu i czysta diagnostyka testów

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Przyrost G jest ukończony, praca znajduje się
> na dedykowanym branchu `feat/post-g-quality-upgrades`, a zintegrowana regresja
> headless kończy się wynikiem `93/93`.

## Cel

Przywrócić wiarygodną bazę diagnostyczną przed zmianami architektury, zachowania
botów i interfejsu. Zielony test ma oznaczać brak pozostawionych obiektów
domenowych, `Node`-ów i RID-ów, które mogłyby ukryć regresję cyklu życia.
Wyłącznie potwierdzony cache klas i zasobów skryptowych Godota 4.7.1 może
pozostać jako jawnie sklasyfikowane ograniczenie silnika na zasadach opisanych
poniżej.

## Stan wejściowy

- Konflikt kontraktu `hud_accessibility` został rozwiązany bez osłabienia
  pokrycia: puste sloty ekwipunku są pomijane przez nawigację klawiaturą,
  a sześć zajętych slotów pozostaje w cyklu fokusu.
- `main_menu_navigation`, `pause_menu` i `hud_accessibility` są zielone.
- Pełna regresja headless jest zielona: `93/93`.
- Prawdziwe problemy teardown/RID zostały usunięte z sześciu testów:
  - `combat_approach_navigation`;
  - `combat_approach_slot_allocator`;
  - `dev_tools_mechanics`;
  - `developer_tools`;
  - `match_rng_service`;
  - `team_development_api`.
- W trzech testach pozostają wyłącznie wpisy `GDScript`,
  `GDScriptNativeClass` oraz powiązanych zasobów skryptowych:
  - `combat_damage_resolution`;
  - `effect_resolution`;
  - `team_visibility`.
- Pomiar `--verbose` nie wykazuje w tej trójce żywych `Node`-ów, RID-ów ani
  instancji domenowych. Próby A/B przez `WeakRef` po teardown wykazują
  `0/16` żywych obiektów `Result`/`Context`, natomiast podwyższony
  `reference_count` skryptu występuje już w `_initialize()`, przed wykonaniem
  scenariusza.
- Ręczny smoke F5 zintegrowanego buildu nie został jeszcze potwierdzony.

## Zakres IN

- Zachowanie napraw prawdziwych problemów teardown/RID w sześciu wskazanych
  testach.
- Jawne zwalnianie tworzonych w testach węzłów, scen, zasobów i serwerowych
  RID-ów zgodnie z ich rzeczywistym właścicielem oraz cyklem życia.
- Punktowe korekty produkcyjnego cleanupu tylko wtedy, gdy test ujawnia prawdziwy
  wyciek runtime, a nie brak teardown fixture.
- Zachowanie powtarzalnego pomiaru `--verbose` oraz kontroli `WeakRef`, które
  odróżniają cache skryptów od żywych instancji domenowych w
  `combat_damage_resolution`, `effect_resolution` i `team_visibility`.
- Traktowanie resztkowych wpisów wyłącznie z kategorii `GDScript`,
  `GDScriptNativeClass` i zasobów skryptowych w tej dokładnej trójce jako znanego
  ograniczenia Godota 4.7.1, o ile nie zmieniają się ich typy ani liczniki.
- Zachowanie obecnego kontraktu fokusu pustego i zajętego ekwipunku.
- Skupiona weryfikacja dziewięciu testów oraz trzech testów integracyjnych:
  `hud_accessibility`, `main_menu_navigation`, `pause_menu`.

## Zakres OUT

- Maskowanie, filtrowanie, przekierowanie lub wyciszanie ostrzeżeń silnika.
- Rozszerzanie wyjątku cache'u skryptów na inne testy, typy obiektów albo nowe
  liczniki bez osobnego dochodzenia.
- Osłabianie asercji, pomijanie testów albo globalne wymuszanie cleanupu ukrywające
  błędnego właściciela.
- Zmiana gameplayu, balansu, botów, lokalizacji lub ikon.
- Redesign UI albo zmiana zamierzonego kontraktu nawigacji klawiaturą.
- Szeroki refaktor HUD, `Match` lub systemów walki.
- Realizacja G.1.1–G.1.7.

## Reguły implementacyjne

- Najpierw rozróżnić brak teardown testu od wycieku produkcyjnego; poprawka trafia
  do najwęższego właściciela cyklu życia.
- Każdy fixture zwalnia wyłącznie obiekty, które sam utworzył. Nie wolno dodawać
  ogólnego „sprzątania wszystkiego” po teście.
- Cleanup zależny od drzewa scen musi zaczekać na wymagane klatki, zamiast zakładać,
  że samo `queue_free()` zakończy zwalnianie przed zamknięciem `SceneTree`.
- Nie dodawać nowej logiki do `match.gd`, `match_hud.gd` ani innych hotspotów.
- Jeśli ostrzeżenie wynika z powtarzalnego quirku runnera Godota, zapisać krótką
  procedurę w istniejącym skillu testów headless dopiero po potwierdzeniu, że reguła
  nie jest już udokumentowana.

## Znane ograniczenie cache'u skryptów Godota 4.7.1

Resztkowe logi w `combat_damage_resolution`, `effect_resolution` i
`team_visibility` są sklasyfikowane jako cache skryptów silnika, a nie wyciek
runtime. Klasyfikacja opiera się łącznie na następujących dowodach:

- `--verbose` pokazuje wyłącznie `GDScript`, `GDScriptNativeClass` i zasoby
  skryptowe, bez żywych `Node`-ów, RID-ów i instancji domenowych;
- próby A/B przez `WeakRef` po teardown pokazują `0/16` żywych obiektów
  `Result`/`Context`;
- `reference_count` skryptu jest podwyższony już w `_initialize()`, przed
  utworzeniem badanego stanu;
- normalny cleanup, osobna granica helpera, dodatkowe klatki/opóźnienia,
  `disconnect`, wspólny fixture i dynamiczny runner nie zmieniają typów ani
  liczników resztkowych wpisów.

Oficjalna dokumentacja Godota wskazuje, że z powodu błędu skrypty obecnie nie są
zwalniane nawet przy użyciu `@static_unload`:
[GDScript reference — `@static_unload`](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_basics.html#static-unload-annotation).

Jest to wąski, jawny wyjątek od oczekiwania całkowicie pustego logu, a nie zgoda
na maskowanie. Próba uruchomienia z `stderr=0`, która jedynie sztucznie
preloadowała całą `match.tscn`, została odrzucona. Nie wolno jej przywracać ani
zastępować filtrem, allowlistą, przekierowaniem wyjścia lub zmianą poziomu
logowania.

Wyjątek nie blokuje G.1.0 tylko wtedy, gdy pomiar `--verbose` i kontrola `WeakRef`
pozostają odtwarzalne, zestaw typów i ich dokładne liczniki nie rosną ani nie
zmieniają się, a log nadal nie zawiera żywych `Node`-ów, RID-ów lub instancji
domenowych. Każdy nowy typ, licznik albo żywa instancja ponownie otwiera
diagnostykę i blokuje zamknięcie przyrostu.

## Kryterium akceptacji

- Sześć naprawionych testów przechodzi bez prawdziwego szumu
  teardown/ObjectDB/RID/resource cleanup.
- `combat_damage_resolution`, `effect_resolution` i `team_visibility` nie
  pozostawiają żywych `Node`-ów, RID-ów ani instancji domenowych. Mogą raportować
  wyłącznie niezmieniony zestaw typów i dokładnych liczników cache'u
  `GDScript`/`GDScriptNativeClass`/zasobów skryptowych potwierdzony pomiarem
  `--verbose`.
- Próby `WeakRef` po teardown nadal potwierdzają `0/16` żywych obiektów
  `Result`/`Context`; zmiana tego wyniku jest blockerem.
- `hud_accessibility`, `main_menu_navigation` i `pause_menu` pozostają zielone.
- Żadna asercja ani grupa testów nie została usunięta, osłabiona lub wyłączona.
- Pełna regresja pozostaje zielona na poziomie co najmniej `93/93`.
- Log nie maskuje ani nie filtruje ostrzeżeń i nadal pozwala wykrywać nowe typy,
  liczniki oraz prawdziwe wycieki.
- Użytkownik potwierdza ręczny smoke F5:
  **menu główne i opcje → przygotowanie → start → mecz → HUD/sklep/ekwipunek →
  wynik → rewanż → powrót**.

## Testy punktowe

Uruchomić wspólnie:

```text
combat_approach_navigation,
combat_approach_slot_allocator,
combat_damage_resolution,
dev_tools_mechanics,
developer_tools,
effect_resolution,
match_rng_service,
team_development_api,
team_visibility,
hud_accessibility,
main_menu_navigation,
pause_menu
```

Pełna regresja i ręczny smoke F5 pozostają końcową bramką użytkownika.
Do czasu potwierdzenia F5 przyrost nie jest `UKOŃCZONY`.
