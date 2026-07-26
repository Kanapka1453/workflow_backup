# Dev-spec: A — Resize mapy (większa arena)

> **Rola pliku:** kontrakt deweloperski JEDNEGO przyrostu (JAK ma działać).
> Wysokopoziomowe „co/kiedy" jest w `ROADMAP.md` (przyrost A). Po wdrożeniu esencja
> trafia do `GAME.md` (wdrożone mechaniki), a ten plik jest archiwizowany
> (`docs/spec/archive/`) — historia w gicie.
>
> Status: GOTOWY do implementacji. Powiązanie: `ROADMAP.md` → A (i „Granice i
> założenia 1.0").
> Wartości liczbowe są **startowe** („feel"), do dostrojenia na F5 — nie są
> zamrożonym balansem.

## 1. Cel

Powiększyć arenę i przeskalować świat symetrycznie, aby powstała przestrzeń pod
wieże (E), przyszłą junglę (park) i punkt centralny (G), oraz aby linie były
dłuższe (MOBA-owe tempo natarcia). Jednostki i budynki mają pozostać czytelne
przy większej mapie (odniesienie: Warcraft III przy maksymalnym zoomie).

## 2. Stan wyjściowy (dziś)

- `resources/arena_config.tres`: `arena_size = Vector2(240, 240)`,
  `world_unit_scale = 0.1`, `lane_topology → lane_topology.tres`.
- `resources/lane_topology.tres`: 5 grafów — 4 linie krawędziowe łączące sąsiednie
  bazy narożne + graf centralny (4 szprychy do huba w `(0,0,0)`). Bazy w narożnikach:
  red `(-78,0,-78)`, blue `(78,0,-78)`, green `(78,0,78)`, yellow `(-78,0,78)`.
  Każda baza leży na 3 liniach (2 krawędziowe + szprycha do huba).
- Geometria jest data-driven: `ArenaConfig` + `LaneTopologyDefinition`; `match.gd`
  waliduje topologię i buduje klastry minimapy; nawigacja skaluje przez
  `ArenaConfig.to_engine_units()`.

## 3. Wymagania (kontrakt)

### 3.1 Geometria areny
- `arena_size` 240×240 → **480×480** (jednostki projektowe). `world_unit_scale`
  bez zmian (0.1) — rozmiar w jednostkach silnika rośnie proporcjonalnie.
- Wszystkie współrzędne w `lane_topology.tres` przeskalowane **×2** i spójne:
  bazy narożne z ±78 → **±156**, hub pozostaje `(0,0,0)`, punkty krawędzi i
  szprych przeliczone tak, by zachować symetrię i ciągłość tras.
- Pozycje spawnów i punktów startowych fal przeskalowane spójnie z topologią.

### 3.2 Struktura (niezmienna — „Granice i założenia 1.0")
- Zostają: 4 bazy w narożnikach, symetria, 3 linie na bazę (2 krawędziowe +
  szprycha do huba), hub w środku. **Zmieniamy wyłącznie skalę**, nie liczbę ani
  układ linii/baz.

### 3.3 Skala jednostek i budynków
- Powiększyć wizualnie i fizycznie jednostki oraz budynki: **mesh + promień
  nawigacji/kolizji** (spójnie), tak by przy maksymalnym zoomie kamery były nieco
  większe niż dziś (cel: czytelność „WC3-like").
- Współczynnik skali jednostek/budynków jest **mniejszy** niż współczynnik mapy
  (mapa ×2), żeby arena stała się realnie bardziej otwarta. Wartość startowa:
  **~1.4×** (do dostrojenia na F5).
- Dotyka aktorów: `actors/footman.gd`, `actors/base.gd`, `actors/player_hero.gd`
  (rozmiar mesha + promień agenta nawigacji/kolizji). Preferowany seam: sterować
  skalą przez dane/konfigurację, nie hardkodować w wielu miejscach.

### 3.4 Minimapa
- Minimapa odwzorowuje nowe wymiary 480×480 (proporcje, pozycje baz/linii,
  klastry) bez zniekształceń.

## 4. Zakres OUT (świadomie później)
- Rzut izometryczny i granice pan/zoom kamery — przyrost **B**. Ostateczna
  kalibracja „nieco większe jednostki przy max zoom" (3.3) domyka się razem z B.
- Przeprojektowanie zasięgów zdobywania XP i aggro oraz tempa ruchu — przyrost **C**.
- Wieże (E), ulepszalne fale i nowe jednostki (F), punkt centralny (G).
- Jungla/korytarze między liniami — park (przyszłość). W A jedynie **rezerwujemy
  footprint**: poszerzone przerwy między liniami krawędziowymi a szprychami.

## 5. Kryteria akceptacji (testy)

### 5.1 Regresja headless
- Testy asertujące konkretne współrzędne/wymiary aktualizujemy do nowej skali:
  `test_lane_topology`, `test_minimap`, `test_lane_route_continuation`,
  `test_front_analysis` (i inne, jeśli twardo kodują ±78 / 240). To zmiana danych
  odniesienia, nie osłabianie testów — intencja i pokrycie bez zmian.
- Cała regresja zielona po zmianie.

### 5.2 F5 (ręczne)
- Mecz przechodzi end-to-end na mapie 480×480: spawn, marsz fal wzdłuż wydłużonych
  linii, walka, wynik, restart — bez błędów walidacji topologii.
- Symetria wizualna 4 baz i 12 linii; minimapa poprawna.
- Jednostki/budynki czytelne (nieco większe); brak przenikania/zablokowania ruchu
  wynikającego z nowych promieni kolizji. Ostateczny „feel" skali potwierdzany
  wspólnie z B (max zoom).

## 6. Definition of Done
- Wymagania 3.1–3.4 spełnione; zakres OUT nietknięty.
- 5.1 (regresja zielona) i 5.2 (F5) potwierdzone.
- Efekt zdestylowany do `GAME.md` (opis wdrożonej, większej areny); ten dev-spec
  przeniesiony do `docs/spec/archive/`.

## 7. Otwarte punkty (do rozstrzygnięcia na F5)
- Docelowy rozmiar mapy (480 to strzał startowy — weryfikujemy w odbiorze).
- Docelowy współczynnik skali jednostek/budynków (~1.4× startowo).
- Szerokość zarezerwowanego footprintu jungli (pochodna finalnych wymiarów).
