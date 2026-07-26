# Dev-spec: B1 — Czytelność UI w świecie (overlaye nad jednostkami)

> **Rola pliku:** kontrakt deweloperski JEDNEGO przyrostu (JAK ma działać).
> Wysokopoziomowe „co/kiedy" jest w `ROADMAP.md` (przyrost B1). Po wdrożeniu esencja
> trafia do `GAME.md`, a ten plik jest archiwizowany (`docs/spec/archive/`).
>
> Status: GOTOWY do implementacji. Powiązanie: `ROADMAP.md` → B1. Przyrost
> naprawczy (polish) między literami wizji — wersja aplikacji po wdrożeniu: **0.315**.
> Wartości liczbowe są **startowe** („feel"), do dostrojenia na F5.

## 1. Cel

Elementy informacyjne wiszące nad jednostkami (paski HP/many, etykiety, teksty
nagród) mają być czytelne niezależnie od zoomu i trybu kamery — koniec z
kurczeniem się przy oddaleniu i puchnięciem ponad rozmiar jednostki przy
przybliżeniu (problem widoczny po wdrożeniu B). Standard docelowy: **stały rozmiar
ekranowy**, jak w RTS/MOBA (WC3, SC2, LoL).

## 2. Stan wyjściowy (dziś)

Elementy renderowane w świecie 3D (skalują się z kamerą — źródło problemu):
- `scenes/ui/world_health_bar.tscn` (`scripts/ui/world_health_bar.gd`): `Node3D`
  + 2 `QuadMesh` (tło 3×0.42, wypełnienie 2.7×0.24), `StandardMaterial3D` z
  `billboard_mode = 1`, `no_depth_test`. Instancjonowany jako `HealthBar`
  (Footman, PlayerHero) i `ManaBar` (PlayerHero, ze `scale`). Rozmiar w
  jednostkach świata → skaluje się z zoomem (billboard tylko obraca ku kamerze,
  nie utrzymuje stałego rozmiaru ekranowego).
- `Label3D` (billboard, `pixel_size` w świecie → skalują się z zoomem):
  - `scenes/actors/base.tscn`: `TeamLabel`, `HealthLabel`, `RecoveryZoneLabel`.
  - `scenes/actors/player_hero.tscn`: `NameLabel`, `RecoveryActiveLabel`.
- `scripts/ui/floating_reward_text.gd`: transientny tekst nagrody (world-space).

Diegetyczne markery naziemne — reprezentują **realne dystanse/pozycje** w świecie:
- `scripts/ui/battlefield_focus_indicator.gd` (ring zaznaczenia),
  `scripts/ui/battlefield_aggro_indicator.gd` (ringi zasięgu aggro/zdolności/
  odnowy), `scripts/ui/battlefield_command_marker.gd` (marker rozkazu ruchu).

## 3. Wymagania (kontrakt)

### 3.1 Model rozmiaru — stały rozmiar ekranowy (decyzja 2)
- Elementy w zakresie (3.2 IN) utrzymują **~stały rozmiar w pikselach** niezależnie
  od zoomu i trybu kamery (perspektywiczny izometryczny **oraz** klasyczny ortho).
- Mechanizm pozostaje decyzją dev. Dwa poprawne warianty: (a) kompensacja skali w
  świecie — dystansem kamery (perspektywa) / `camera.size` (ortho); (b) overlay
  ekranowy pozycjonowany rzutem world→screen. **Rekomendacja:** wariant (a) jako
  mniejsza zmiana punktowa, bo elementy już są dziećmi aktorów (billboard) —
  wystarczy współdzielone zachowanie skalujące, bez przenoszenia do warstwy HUD.

### 3.2 Zakres elementów (decyzja 1=c, doprecyzowana)
- **IN** (overlaye informacyjne nad jednostkami): `world_health_bar` (paski HP i
  many), `Label3D` (`TeamLabel`, `HealthLabel`, `RecoveryZoneLabel`, `NameLabel`,
  `RecoveryActiveLabel`), `floating_reward_text`.
- **OUT** (diegetyczne markery naziemne — muszą zostać world-scaled, bo kodują
  realny dystans/pozycję): `battlefield_focus_indicator`,
  `battlefield_aggro_indicator`, `battlefield_command_marker`. Zmiana ich rozmiaru
  na stały ekranowy zafałszowałaby odczyt zasięgów — dlatego zostają bez zmian.

### 3.3 Clamp maksymalny (decyzja 4)
- Element nigdy szerszy niż jednostka, nad którą wisi — górny limit rozmiaru
  ekranowego odniesiony do szerokości footprintu jednostki (wartość startowa F5).

### 3.4 Widoczność (decyzja 3)
- **Zawsze widoczne** (jak WC3) — bez ukrywania przy oddaleniu i bez „pokaż tylko
  uszkodzone". (Wygaszanie/LOD przy max zoom → OUT.)

### 3.5 Oba tryby kamery (decyzja 5)
- Zachowanie identyczne w trybie perspektywicznym izometrycznym i klasycznym ortho
  (uwzględnić różnicę: zoom perspektywy = dystans, zoom ortho = `size`).

## 4. Zakres OUT (świadomie)
- Diegetyczne markery naziemne (3.2 OUT).
- LOD/ukrywanie, wygaszanie przy oddaleniu, „pokaż tylko uszkodzone/zaznaczone".
- Nowe elementy UI (np. dedykowane liczby obrażeń — dziś nie istnieją, nie dodajemy).
- Zmiany w HUD ekranowym (panele encji, pasek zdolności, minimapa).
- Zmiany zachowania kamery (B jest zamknięte).

## 5. Kryteria akceptacji (testy)

### 5.1 Regresja headless
- Cała regresja zielona. Jeśli praktyczne, dodać skupiony test na logikę „stały
  rozmiar ekranowy" (np. przy dwóch różnych zoomach docelowa skala/rozmiar
  ekranowy overlaya jest w przybliżeniu stała, z uwzględnieniem clampu).

### 5.2 F5 (ręczne)
- W obu trybach kamery i na obu skrajach zoomu: paski HP/many, etykiety i teksty
  nagród mają ~stały rozmiar ekranowy (nie kurczą się do zniknięcia, nie puchną).
- Żaden pasek nie jest szerszy niż jednostka, nad którą wisi (clamp działa).
- Diegetyczne markery naziemne (ringi zasięgu/zaznaczenia, marker ruchu) nadal
  skalują się ze światem — bez regresji.
- Pełna ścieżka: przygotowanie → start → mecz → wynik → rewanż, bez błędów.

## 6. Definition of Done
- Wymagania 3.1–3.5 spełnione; zakres OUT nietknięty.
- Zmiana punktowa: współdzielone zachowanie skalujące dla overlayów świata —
  **bez** dokładania logiki do `scripts/ui/match_hud.gd` (hotspot) ani `match.gd`.
- 5.1 (regresja zielona) i 5.2 (F5) potwierdzone.
- `config/version` w `project.godot` → **0.315** (agent dev).
- Efekt zdestylowany do `GAME.md`; ten dev-spec przeniesiony do
  `docs/spec/archive/`; status B1 w `ROADMAP.md` → `UKOŃCZONY`.

## 7. Otwarte punkty (do rozstrzygnięcia na F5)
- Docelowy rozmiar ekranowy pasków i etykiet (px) oraz limit clampu względem
  szerokości jednostki.
- Czy `floating_reward_text` wymaga własnego, nieco innego rozmiaru niż paski.
