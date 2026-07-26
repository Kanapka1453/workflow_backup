---
name: behavior-preserving-refactor
description: Playbook bezpiecznego refaktoru zachowującego zachowanie 1:1 dla Piechota Frenzy — jak przenosić strukturę bez zmiany logiki (backlog R1..R17 z ARCHITECTURE_AUDIT.md).
---

# Behavior-preserving refactor — playbook

Cel: przenieść **strukturę** (rozbić god-objecty, wydzielić serwisy/komponenty)
**bez zmiany zachowania**. Kryterium prawdy po każdym zadaniu: zielona pełna
regresja (`tests/run_all.ps1`, 54 testy) + ręczny smoke F5.

Ten skill towarzyszy zadaniom R1..R17 z `docs/ARCHITECTURE_AUDIT.md` i regułom z
`AGENTS.md` (sekcja „Architektura i modularność").

## Zasada nadrzędna

> Przenoszę kod **1:1**. Nie zmieniam formuł, warunków, kolejności wywołań ani
> liczby/kolejności pobrań z RNG. Jeśli „przy okazji" musiałbym zmienić
> zachowanie — zatrzymuję się i zgłaszam to jako osobną obserwację.

## Procedura (jedno zadanie Rn)

1. **Przeczytaj kontrakt zadania** w `ARCHITECTURE_AUDIT.md`: Cel, Pliki wejściowe,
   Zakres, Zachowanie, Weryfikacja, Kryterium, Zależności. Sprawdź, że zależności
   są już zrobione.
2. **Załóż branch** `refactor/rN-...` od `develop` (w GitHub Desktop).
3. **Wydziel przez kompozycję, nie dziedziczenie.** Nowy serwis/komponent
   otrzymuje zależności przez `configure()` (bez autoloadów, bez dynamicznego
   `get_node`). Zachowaj kolejność sekcji i nazewnictwo z
   `AGENTS.md` (sekcja „Konwencje GDScript").
4. **Przenieś funkcje 1:1.** Kopiuj ciała bez przepisywania. Zachowaj nazwy,
   typy, wartości domyślne.
5. **Zostaw cienkie delegaty.** Publiczne metody i `class_name`/sygnały
   `Match`/`MatchHud` zostają — stara metoda deleguje do nowego serwisu. Usuwasz
   je dopiero, gdy WSZYSCY konsumenci (w tym testy) są zmigrowani. 36 testów woła
   `Match.*` bezpośrednio. Wyjątek: jeśli **celem** zadania jest zawężenie
   powierzchni publicznej (np. odchudzenie fasady `Match`), wolno świadomie
   zmienić/usunąć publiczną metodę **razem** z migracją wszystkich jej
   konsumentów — w tym testów — na węższe API/snapshot w tym samym kroku.
   Zachowanie runtime pozostaje identyczne; zmienia się tylko API i testy, które
   je konsumują (intencja i pokrycie testu bez zmian). Nigdy nie zostawiaj
   konsumenta wskazującego na usuniętą metodę.
6. **Pilnuj kolejności symulacji i RNG.** Kolejność wywołań w
   `_process`/`_physics_process` musi pozostać identyczna
   (kolejność faz kroku symulacji: TIME→INTENT→…→PUBLISH). Strumienie RNG
   (`combat`, `ai:<team_id>`, `content:*`) muszą być pobierane w tej samej
   liczbie i kolejności.
7. **Grupa D (konfiguracja):** przy wydzielaniu sub-zasobu z `MatchConfig`
   aktualizuj `resources/match_config.tres` razem z kodem — inaczej wartości
   spadną do domyślnych ze skryptu.
8. **Weryfikuj.** Najpierw testy wskazane w zadaniu (`-TestId ...`), potem pełna
   regresja. Patrz skill `godot-headless-testing`.
9. **Smoke F5** (człowiek): przygotowanie → start → mecz → wynik → rewanż.
10. **Przegląd + merge** w GitHub Desktop: sprawdź diff, commit
    (`refactor(scope): ...`), push, PR do `develop`. Promocję do `main` po F5
    robisz sam.

## Czego NIE robić

- ❌ Nie zmieniaj publicznych sygnałów/`class_name`, dopóki wszyscy odbiorcy nie
  są przełączeni.
- ❌ Nie osłabiaj, nie wyłączaj ani nie usuwaj testów, by przeszły lub by ukryć
  realny błąd. ✅ **Wolno** natomiast zaktualizować test, gdy wymaga tego poprawna
  architektura (świadoma zmiana publicznego API → migracja testu na węższe
  API/snapshot) — pod warunkiem zachowania intencji i pokrycia testu.
- ❌ Nie łącz refaktoru z fixem/feature'em w jednym kroku.
- ❌ Nie „poprawiaj przy okazji" logiki ani nie dodawaj abstrakcji na zapas (YAGNI).
- ❌ Nie przekraczaj ~300 linii w nowym pliku — to sygnał, że podział jest zły.

## Czerwone flagi (z sekcji ryzyk audytu)

- Zmieniona kolejność wywołań w kroku symulacji → zmiana zachowania mimo „tylko
  przeniesienia".
- Inna liczba/kolejność pobrań z RNG → złamany determinizm (`test_match_rng_service`).
- Usunięta publiczna metoda `Match` przed migracją konsumentów → czerwona regresja.
- Przeniesione węzły sceny HUD → zmienione ścieżki `$...`; aktualizuj `@onready`
  atomowo z testami HUD.
- **Cykliczne odwołanie klas** → `Parse Error: Could not find type "X"` i timeout
  124. Powstaje, gdy wydzielony panel/komponent statycznie sięga po stałe/enumy
  swojego hosta (np. `MatchHud.DeveloperAction`), a host ma zarazem typowaną
  referencję do niego. Patrz sekcja niżej.
- **Nowy `class_name`** nie jest widoczny dla regresji, dopóki nie zrobisz skanu
  importu (`godot --headless --path . --import`). Patrz skill
  `godot-headless-testing`.
- `MatchConfig.world_unit_scale` / `to_engine_units` — współdzielone bardzo
  szeroko; migruj konsumentów pojedynczo, nie „wszystkich naraz".
- Brak resetu `Engine.time_scale = 1.0` w `_exit_tree` przy zmianach w `GameRoot`.

## Wydzielanie paneli/komponentów (HUD R9, aktorzy R11–R13)

Te zadania mają powtarzalne pułapki — sprawdzone na R9a (menu deweloperskie):

- **Zadanie grupowe = wiele kroków.** R9 (i podobne) to `R9a, R9b, …` — jeden
  panel = jeden krok = zielona regresja + F5. Nie rób wszystkich paneli naraz
  („big-bang" przy ~95 `@onready` jest zakazany).
- **Dołączaj skrypt do istniejącego węzła, nie przenoś węzłów.** Skrypt panelu
  ląduje na istniejącym węźle sceny (np. `DevToolsPanel`); jego `@onready` używa
  ścieżek względnych. Ścieżki bezwzględne `$...` widziane przez testy zostają
  bez zmian. Przenoszenie węzłów łamie `hud.get_node("...")` w testach.
- **Zachowaj samowystarczalność panelu — zero cyklu.** Panel/komponent NIE sięga
  statycznie po `class_name` hosta. Zamiast tego: własny lokalny `enum` (o tych
  samych wartościach co host, jeśli konsument hosta jeszcze go używa) + wartości
  wstrzykiwane w runtime przez `configure()`/metodę (np. lista przekazana jako
  `Array[float]`, nie `Host.STAŁA`). Host trzyma publiczne API/enumy dla
  niezmigrowanych konsumentów, panel emituje własne sygnały, host je przekazuje.
- **Sprawdź, czego dotyka test, ZANIM wybierzesz cięcie.** Niektóre testy sięgają
  po **prywatne** pola (`hud.get("_match_message_queue")`) i wołają prywatne
  metody (`hud.call("_update_match_message", ...)`). Nie wydzielaj stanu, który
  test czyta po prywatnej nazwie z hosta — albo zostaw ten stan w hoście, albo
  wybierz inny panel na pierwszy krok. Zaczynaj od paneli, których testy używają
  tylko publicznego API + stabilnych ścieżek węzłów.

## Migracja pól przez `replaceAll` (Grupa D — rozbijanie sub-configów)

Przy wydzielaniu pól do sub-configu nowa ścieżka dostępu zawiera starą jako
podłańcuch (np. `base_config.teams` zawiera `config.teams`;
`wave_config.units_per_wave` zawiera `config.units_per_wave`). To pułapka
`replaceAll`:

- **Nie uruchamiaj w jednej partii nakładających się wzorców.** Np. `config.teams`
  i `MATCH_CONFIG.teams` w jednej serii podwoiły prefiks na liniach z
  `MATCH_CONFIG` → `MATCH_CONFIG.base_config.base_config.teams`. Migruj raz, od
  **najbardziej szczegółowego** wzorca.
- **Zawsze zrób grep kontrolny po migracji** — szukaj zarówno pozostałości starej
  ścieżki, jak i zdublowanego prefiksu (`sub_config.sub_config`).

## Pomiar metryk sprzężeń (fan-in / linie)

- **fan-in klas licz z `-CaseSensitive`.** PowerShell `Select-String` jest
  domyślnie case-insensitive, więc wzorzec `\bMatch\b` łapie też słowo kluczowe
  `match` i zawyża fan-in. Użyj `Select-String -CaseSensitive -Pattern '\bMatch\b'`.
- **Linie licz jako niepuste** (metoda audytu): `(Select-String -Path plik
  -Pattern '\S').Count`. To liczby porównywalne z `ARCHITECTURE_AUDIT.md` i tabelą
  hotspotów w `AGENTS.md` (nie `(Get-Content).Count`, które
  zlicza też puste linie).
- **W tym środowisku wrapper zjada `$`** — nie używaj `$_`/zmiennych `$x` w
  jednolinijkowcach `powershell -Command`; buduj wyjście przez konkatenację
  łańcuchów bez zmiennych.

## Definicja ukończenia (Definition of Done)

- [ ] Kod przeniesiony 1:1; brak zmian formuł/warunków/kolejności/RNG.
- [ ] Publiczne API i sygnały nienaruszone (cienkie delegaty tam, gdzie trzeba)
      — **albo** zmienione świadomie, gdy to cel zadania, z migracją wszystkich
      konsumentów (w tym testów) na węższe API/snapshot w tym samym kroku.
- [ ] Wskazane testy + pełna regresja 54/54 zielone.
- [ ] Smoke F5 przechodzi.
- [ ] `.tres` zaktualizowany (jeśli dotyczy — Grupa D).
- [ ] Kryterium ukończenia z zadania Rn spełnione.
- [ ] Żaden nowy plik > ~300 linii.
- [ ] Zaproponowany commit `refactor(scope): ...`.
