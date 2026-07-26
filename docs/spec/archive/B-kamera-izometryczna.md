# Dev-spec: B — Kamera izometryczna (jak WC3)

> **Rola pliku:** kontrakt deweloperski JEDNEGO przyrostu (JAK ma działać).
> Wysokopoziomowe „co/kiedy" jest w `ROADMAP.md` (przyrost B). Po wdrożeniu esencja
> trafia do `GAME.md` (wdrożone mechaniki), a ten plik jest archiwizowany
> (`docs/spec/archive/`) — historia w gicie.
>
> Status: GOTOWY do implementacji. Powiązanie: `ROADMAP.md` → B (i „Granice i
> założenia 1.0"). Wersja aplikacji po wdrożeniu: **0.310**.
> Wartości liczbowe są **startowe** („feel"), do dostrojenia na F5 — nie są
> zamrożonym balansem.

## 1. Cel

Dać widok „jak WC3" czytelny na powiększonej arenie 480×480: stały, wysoki kąt
patrzenia z góry, wygodne przesuwanie i zoom w granicach mapy oraz szybki powrót
kamery na bohatera. Przyrost domyka też „feel" skali jednostek z A (kalibracja
max-zoom wspólnie z A). Sterowanie pozostaje: gracz prowadzi jednego bohatera,
kamera jest obserwacyjna (nie zmienia logiki rozgrywki).

## 2. Stan wyjściowy (dziś)

`scripts/camera/camera_rig.gd` (`class_name ObserverCameraRig`) +
`scenes/camera/camera_rig.tscn` — kamera **już jest ortograficzna** i większość
mechaniki istnieje:
- `Camera3D`: `projection = 1` (ortho), `rotation_degrees = (-50, 0, 0)`
  (pitch -50°, brak yaw/roll), `size = 52`, `near = 0.5`, `far = 250`.
- Ruch klawiaturą WASD/strzałki (`_move_from_keyboard`), pan przeciąganiem
  środkowym przyciskiem (`_move_from_mouse_drag`), zoom kółkiem
  (`_change_zoom`, min 24 / max 78 / step 5), płynny zoom przez `move_toward`.
- Clamp do obrysu areny (`_clamp_to_arena`) — **bez marginesu**.
- `focus_position(world_position)` centruje rig na punkcie (i clampuje) —
  istnieje, ale **brak akcji wejścia** wołającej to dla bohatera.
- `configure(config: MatchConfig)` czyta `config.arena_config.arena_size` oraz
  `config.observer_camera_config` (`camera_move_speed`, `camera_initial_zoom`,
  `camera_min_zoom`, `camera_max_zoom`, `camera_zoom_step`, `camera_zoom_speed`).

Wniosek: B to **dostrojenie i drobne dodatki**, nie budowa od zera.

## 3. Wymagania (kontrakt)

### 3.1 Kąt i rzut (decyzja: rzut ortograficzny, kąt najbliższy WC3)
- Rzut pozostaje **ortograficzny** (bez perspektywy/FOV).
- **Uwaga inżynierska:** WC3 realnie używa perspektywy (FOV ~70, angle of attack
  ≈ patrzenie w dół ~55° od poziomu). Przy rzucie ortograficznym nie odwzorujemy
  perspektywy 1:1 — odwzorowujemy **kąt**. Pitch z -50° → **~-55°** (od poziomu),
  wartość startowa do dostrojenia na F5.
- Brak obrotu kamery — orientacja stała (yaw/roll = 0).

### 3.2 Przesuwanie (pan) — edge-scroll + WASD
- **Nowe:** edge-scroll — gdy kursor jest przy krawędzi ekranu (w marginesie
  `camera_edge_scroll_margin`, px, wartość startowa F5), kamera przesuwa się w tym
  kierunku z prędkością spójną z ruchem klawiatury (`camera_move_speed`,
  skalowaną zoomem jak dziś).
- **Istnieje, zostaje:** WASD/strzałki.
- **Istnieje, zostaje bez zmian:** pan przeciąganiem środkowym przyciskiem
  (działający kod niezwiązany z zakresem — nie usuwamy).

### 3.3 Powrót na bohatera (hotkey center-on-hero)
- Nowa akcja wejścia `camera_center_hero`, domyślnie **Spacja** — centruje kamerę
  na bohaterze gracza (jednorazowy skok przez istniejące `focus_position`; **bez**
  trwałego podążania — kamera pozostaje swobodna).
- **Seam (utrzymać zmianę punktową):** rig potrzebuje referencji do pozycji
  bohatera gracza. Wstrzyknąć ją przez setter/rozszerzenie `configure` (np.
  `set_hero_focus_target(hero)`), okablowane tam, gdzie powstają kamera i bohater
  (RuntimeHost/Match przy starcie meczu). Obsługa wejścia i centrowanie **zostają
  w rigu**. **Nie** dokładać metod zapytań do `match.gd` ani HUD.

### 3.4 Clamp + margines
- Clamp przesuwania do obrysu areny **plus konfigurowalny margines**
  `camera_clamp_margin` (jednostki projektowe, wartość startowa F5) — tak, by cel
  kamery nie wychodził poza mapę na żadnej krawędzi. Rozszerza istniejące
  `_clamp_to_arena`.

### 3.5 Rekalibracja pod arenę 480×480 (F5)
- Zakres i start zoomu (`camera_min_zoom` / `camera_max_zoom` /
  `camera_initial_zoom`) dobrane do 480×480 — obecne 24/78/52 były strojone pod
  starą (mniejszą) mapę. Kalibracja max-zoom **wspólnie z A** (czytelność „WC3-like"
  przy maksymalnym oddaleniu).
- Jeśli przy oddaleniu na dużej mapie daleka krawędź jest przycinana — zwiększyć
  `far` kamery odpowiednio. Wartości startowe, dostrajane na F5.

## 4. Zakres OUT (świadomie później / poza 1.0)
- Perspektywa i FOV (świadomie rezygnujemy — decyzja 1=a).
- Obrót kamery (yaw) — **park** (poza 1.0).
- Trwałe podążanie kamery za bohaterem (mamy tylko jednorazowe centrowanie).
- Przeprojektowanie zasięgów XP/aggro i tempa ruchu — przyrost **C**.
- Wieże (E), ulepszalne fale/jednostki (F), punkt centralny (G).
- Zmiany minimapy — zrealizowane w A.
- Wstrząsy kamery, cinematiki, ustawienia czułości w menu.

## 5. Kryteria akceptacji (testy)

### 5.1 Regresja headless
- Cała regresja zielona po zmianie.
- Jeśli istnieje test kamery twardo kodujący pitch/clamp/zoom — zaktualizować
  wartości odniesienia do nowego kąta i marginesu (zmiana danych odniesienia, nie
  osłabianie testów). Jeśli praktyczne, dodać skupiony test na clamp z marginesem
  (cel kamery nie przekracza `half_size + margin` na każdej osi).

### 5.2 F5 (ręczne)
- Pełna ścieżka: przygotowanie → start → mecz → wynik → rewanż — bez błędów.
- Kamera ortograficzna pod stałym kątem ~55°, brak obrotu.
- Edge-scroll (kursor przy krawędzi) i WASD/strzałki przesuwają kamerę; zoom
  kółkiem działa w zakresie; pan środkowym przyciskiem nadal działa.
- Spacja centruje kamerę na bohaterze gracza.
- Pan nie wychodzi poza arenę na żadnej z 4 krawędzi (clamp + margines działa).
- Na arenie 480×480 widok czyta się „WC3-like" przy min i max zoomie; brak
  przycinania dalekiej krawędzi.

## 6. Definition of Done
- Wymagania 3.1–3.5 spełnione; zakres OUT nietknięty; zmiana zamknięta w
  `scripts/camera/camera_rig.gd`, `scenes/camera/camera_rig.tscn`, zasobie
  `observer_camera_config` i jednej akcji wejścia (`camera_center_hero`) plus
  minimalne okablowanie referencji bohatera.
- 5.1 (regresja zielona) i 5.2 (F5) potwierdzone.
- `config/version` w `project.godot` ustawione na **0.310** (agent dev).
- Efekt zdestylowany do `GAME.md`; ten dev-spec przeniesiony do
  `docs/spec/archive/`; status B w `ROADMAP.md` → `UKOŃCZONY`.

## 7. Otwarte punkty (do rozstrzygnięcia na F5)
- Docelowy pitch (~55° startowo) i „feel" względem WC3.
- Zakres i start zoomu oraz ewentualny `far` pod 480×480.
- Margines edge-scroll (px) i `camera_clamp_margin` (jednostki projektowe).
- Ostateczne domknięcie skali jednostek/budynków z A przy max zoom.
