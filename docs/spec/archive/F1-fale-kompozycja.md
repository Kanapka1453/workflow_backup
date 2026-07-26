# F1 — Cykliczne fale: roster jednostek + kompozycja per-linia — wersja 0.350

> Kontrakt deweloperski JEDNEGO przyrostu („jak"). Roadmapa: `ROADMAP.md` (przyrost F1).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).

## Cel (player-facing)

Gracz kształtuje autonomiczną armię bez mikro: wybiera **skład fali** na każdej z 3 linii
z rostera typów o wzajemnych kontrach. Mniej schematu, więcej decyzji; jednostka oblężnicza
to odpowiedź na ufortyfikowane linie (wieże z E).

## Zależności / warunki wejścia

- **E (wieże liniowe) UKOŃCZONY** (zarchiwizowany: `docs/spec/archive/E-wieze-liniowe.md`) →
  warunek wejścia spełniony, **F1 = GOTOWY**.
  Racjonał zależności: Siege = anty-`FORTIFIED`; jego wartość ujawnia się wobec wież (E).

## Zakres IN

- **Roster 3 typów** przez istniejący system walki (`CombatProfile` + macierz + `CombatResolver`):
  - **Footman** — `STANDARD` / `MELEE` / `MEDIUM` (bez zmian).
  - **Łucznik** — `PIERCING` / `RANGED` / `LIGHT`.
  - **Siege** — `SIEGE` / `RANGED` / `MEDIUM`.
- **Generalizacja** jednostki liniowej: `Footman → LineUnit` sterowany nowym `UnitDefinition`
  (katalog typów); `WaveSpawnService` dobiera typ per slot.
- **Kompozycja per-linia per-gracz:** grid **2 rzędy × 3 = 6 slotów** (front/back), sufit 6.
  - Front = pozycje `MELEE` wysuwane, back = `RANGED` z tyłu → **lekka formacja spawnu**
    (front wychodzi z przodu, back za nim), **bez** logiki „tankowania".
  - Sloty mogą być **puste** (pusty = brak jednostki, mniejsza fala). W F1 obsadzanie jest
    darmowe (ekonomia/koszt = F2), więc realnie gracz wypełnia do 6 → pułap ~6/linię.
  - **Domyślnie** świeży mecz: 2 Footmany w rzędzie front (≈ dzisiejsza liczność), reszta pusta.
- **Paleta:** wszystkie 3 typy dostępne od razu (bramkowanie odblokowań = F2).
- **Panel HUD kompozycji:** siatka per linia, **drag-and-drop** typu z palety na slot;
  czyta/pisze wspólny model danych.
- **Wspólny model danych gracz/bot:** per-linia tablica `slot → typ` (front/back); bot zapisuje
  ją prostą heurystyką (min. obsługa; pełna taktyka w H).
- **Minimalna obsługa bota:** sensowny skład (np. front Footman, Siege gdy wróg ma wieże,
  Łucznik jako wypełniacz).
- **Prezentacja** czyta skład ze snapshotu; zero nowych metod `match.gd` wołanych z HUD.

## Zakres OUT

- Odblokowania/tech/build order, koszt/upkeep jednostki, rozmiar/kadencja fal → **F2**.
- Doktryny/archetypy → **osobny późniejszy inkrement**.
- Pełne **6×3 = 18 „wysoko customowe linie"** → **parking-lot** (przyszłe rozszerzenie F1).
- Pełna taktyka botów wokół składu → **H**.
- Zmiana macierzy „od zera" — macierz **istnieje**; tu tylko przypisanie typów + tuning.

## Decyzje mechaniki / architektury (seam — nie rozlewać po hotspotach)

- Nowy `UnitDefinition` (+ katalog): scena, `CombatProfile`, preferencja front/back; wstrzykiwany
  przez `configure()`; **NIE** dokładać `get_xxx()` do `MatchConfig`.
- `Footman → LineUnit`: **kompozycja** (zachować `NavigationMovementComponent`,
  `AggroTargetingComponent`, `EntityMaterialFactory`), nie kopiowanie.
- Dane kompozycji = osobny stan per drużyna+linia (`slot → typ`), np. `LaneCompositionState`;
  **NIE** w `match.gd`.
- `WaveSpawnService` dobiera typ per slot z kompozycji; **determinizm** zachowany (bez globalnego RNG).
- **Nowy panel HUD** (nie dokładać do `match_hud.gd`); intencja sygnałem, mutację składu wykonuje
  serwis/stan, nie prezentacja.
- Zmiana składu obowiązuje od **następnej fali** (bieżące jednostki bez zmian).

## Balans (współpraca z balance-analyst)

- Przypisanie `attack_type` / `armor_type` / klasyfikacji 3 typom + walidacja/tuning istniejącej
  macierzy pod trójkę (Footman/Łucznik/Siege).
- Pułap 6/linię = ~72 jedn./fala (4 drużyny) → dostroić interwał/liczności, by mieścić się
  w budżecie (~250 aktorów).
- Werdykt `balance-analyst` przed implementacją liczb.

## Kryterium akceptacji (regresja + F5)

- Panel kompozycji per linia: drag-drop 3 typów na grid 2×3; zmiana obowiązuje od następnej fali.
- Fala danej linii spawnuje jednostki zgodnie ze slotami (typ + front/back formacja spawnu);
  puste sloty = brak jednostki.
- 3 typy działają przez istniejący `CombatResolver`/macierz (Siege realnie łamie `FORTIFIED`,
  Łucznik kruchy anty-`LIGHT`).
- Bot ustawia sensowny skład przez ten sam model danych.
- Domyślny świeży mecz ≈ dzisiejsza liczność (2 Footmany front/linię).
- Skupione testy (dobór typu per slot; front/back spawn; bot pisze skład); pełna regresja
  + smoke F5 (przygotowanie → start → mecz → wynik → rewanż) = krok po stronie użytkownika.

## Wersjonowanie

- `config/version` = **0.350** — ustawia agent dev (poza lane plan-keepera).
