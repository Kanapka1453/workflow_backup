# E1 — Powiększenie areny i przestrojenie rozstawienia wież — wersja 0.341

> Kontrakt deweloperski JEDNEGO przyrostu („jak"). Roadmapa: `ROADMAP.md` (przyrost E1).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).

## Po wdrożeniu — rzeczywisty zakres (wyrównanie z GAME.md/ROADMAP)

Wdrożenie wyszło **poza pierwotny (węższy) kontrakt** opisany niżej. Faktyczny stan:
- Arena: bok 480 → **739** (≈ ×1.54, nie ×1.4/672); bazy ±212 → **±327**; węzły topologii
  linii przeskalowane; re-derywacja kamery/minimapy/spawnów.
- **Rozstawienie wież przestrojone** (pierwotnie w „Zakres OUT"): wieże alei środkowej
  rozstawione względem pełnej szprychy baza→hub i bliżej centrum mapy; wieże alej krawędziowych
  cofnięte ku bazie dla większego odstępu między wrogimi T1. **Zasięg wież bez zmian** (260).

Sekcje poniżej to **pierwotny kontrakt** (empiryczny krok ×1.4, rozstawienie wież = OUT),
zachowany jako rekord historyczny.

## Cel (player-facing)

Zniwelować ciasnotę pola po wejściu wież: powiększyć arenę o 40% boku i ocenić
przestronność na F5 przed dalszym strojeniem wież/zasięgu.

## Zależności / warunki wejścia

- A (arena) i E (wieże) UKOŃCZONE. Krok fundamentowy przed F1 (F1 zostaje GOTOWY).

## Zakres IN

- Skala całej geometrii świata ×1.4 (symetria ×4 zachowana):
  - `arena_size` 480 → 672 (`resources/arena_config.tres`),
  - `base_position` każdej drużyny ×1.4 (±212 → ±297; `resources/teams/*.tres`),
  - pozycje węzłów topologii linii ×1.4 (`resources/lane_topology.tres`).
- Rozstawienie wież podąża za topologią (parametr `t`) — bez zmiany `t` w tym kroku.
- Re-derywacja: granice/zoom kamery (clamp + margines), minimapa do nowego rozmiaru, spawny.

## Zakres OUT (ten krok)

- Zmiana zasięgu wieży (260 zostaje), zmiana `outer_gate`/`inner_gate`, skala jednostek/budynków.
- Rozwiązanie nakładania zasięgów T1 i „pasa ziemi niczyjej" → następny krok tuningu
  (knob: `outer_gate`/zasięg), decyzja po F5 tego kroku.
- Treść F1.

## Decyzje / uwagi

- Skalujemy WSPÓŁRZĘDNE (bazy, węzły linii), nie tylko `arena_size` — geometria jest
  w danych absolutna, więc sam `arena_size` nie przesunąłby baz/linii.
- Krok empiryczny: po F5 człowiek ocenia przestronność i decyduje o kolejnym knobie.
- Świadome ograniczenie: przy niezmienionym `outer_gate=0.9` zasięgi T1 nadal będą się
  nakładać — ten krok mierzy ogólny feel przestrzeni, nie rozwiązuje jeszcze nakładania.

## Kryterium akceptacji (regresja + F5)

- Mecz przechodzi end-to-end na mapie 672; symetria baz/linii/spawnów ×4 zachowana.
- Minimapa i clamp/zoom kamery zgodne z nową areną; brak regresji ścieżki
  (przygotowanie → start → mecz → wynik → rewanż).
- Ocena feel: przestronność względem dzisiejszej ciasnoty (wejście do decyzji o dalszym tuningu).

## Wersjonowanie

- `config/version` = 0.341 — ustawia agent dev (poza lane plan-keepera).
