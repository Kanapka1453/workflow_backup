# E — Wieże liniowe (2/linię/gracz) — wersja 0.340

> Kontrakt deweloperski JEDNEGO przyrostu („jak"). Roadmapa: `ROADMAP.md` (przyrost E).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).

## Cel (player-facing)

Obronne wieże na liniach bramkują natarcie i chronią podejście do bazy — MOBA-owy
progres linii: padają wieże → otwiera się droga do bazy. Sterowanie jednym bohaterem
i autonomiczna armia bez zmian.

## Zależności / warunki wejścia

- **Brak zależności od innych przyrostów wizji.** Wieże opierają się o topologię linii
  z **A** (arena/linie — UKOŃCZONE), więc warunek wejścia jest spełniony.

## Zakres IN

- **24 wieże:** 2 na każdą z 3 linii każdej z 4 drużyn, symetrycznie.
- **Rozmieszczenie** zakotwiczone na grafie topologii linii (parametr `t` wzdłuż własnej
  połowy linii), **NIE** hardkodowane współrzędne; start T2≈0.25, T1≈0.60 (feel/F5).
- **Statyczna wieża bojowa:** auto-atak wrogów w zasięgu (zasięg > jednostki); priorytet
  jednostki; przełączenie na wroga atakującego przyjaznego **bohatera** w zasięgu aggro (MOBA-like).
- **Walka** przez `CombatResolver` + macierz typów/pancerz; własny profil wieży (HP/obrażenia/typ).
- **Bramkowanie:** T1 (zewn.) osłania T2 (wewn.) — T2 niezniszczalna, dopóki stoi T1; baza
  staje się podatna, gdy **którakolwiek** linia jest w pełni oczyszczona (globalna furtka).
- **Zniszczenie trwałe** (bez auto-odbudowy); nagroda = **złoto** dla drużyny z last-hitem; **bez XP**.
- **Minimalna obsługa botów:** respekt zasięgu wieży w decyzji o bezpieczeństwie bohatera
  (bot nie pcha bohatera pod aktywną wieżę).
- **Dev tool „wskrześ wieżę"** (rozszerza `DevCommandService` z D).
- **Minimapa + snapshot** pokazują wieże i ich stan.

## Zakres OUT

- Ulepszanie/kupowanie wież (poza E). Auto-odbudowa. Doktryny/fale (F), centrum (G).
- Pełna taktyka botów wokół wież (→ H).
- XP za wieże (świadomie, spójnie z regułą „budynki bez XP" z C).

## Decyzje mechaniki / architektury (seam — żeby nie rozlać po hotspotach)

- **Nowy aktor Tower:** statyczny; **KOMPONUJ** z `AggroTargetingComponent` + `CombatResolver`;
  bez `NavigationMovementComponent`; nie kopiuj kodu `footman`/`player_hero`.
- **Dane rozmieszczenia** = osobny mały zasób (np. `TowerPlacementConfig` / kotwice na topologii
  linii), wstrzykiwany przez `configure()`; **NIE** dokładać `get_xxx()` do `MatchConfig`.
- **Setup wież** = dedykowany serwis (np. `TowerSetupService`): instancjuje i rejestruje wieże
  w `TargetingService` na starcie meczu; `match.gd` tylko okabluje (bez logiki w fasadzie).
- **Bramkowanie bazy** = mały serwis stanu (np. `LaneFortificationState`): śledzi oczyszczone
  linie, odpowiada „czy baza X podatna"; `CombatResolver`/`Base` pyta go (przez `configure()`),
  a nie `base.gd` sam liczy wieże. Śmierć wieży → sygnał → aktualizacja stanu.
- **Prezentacja** (minimapa/HUD) czyta wieże ze snapshotu; zero nowych metod `match.gd` z HUD.
- **Determinizm** zachowany (walka wież przez istniejące strumienie RNG; bez globalnego `randf()`).

## Kryterium akceptacji (regresja + F5)

- 24 wieże stoją symetrycznie, zakotwiczone na topologii; F5 przechodzi pełną ścieżkę.
- Wieża atakuje jednostki w zasięgu; przełącza się na wroga bijącego przyjaznego bohatera
  w zasięgu; nie rusza się.
- T2 niezniszczalna, dopóki stoi T1; baza niepodatna, dopóki żadna linia nie jest w pełni
  oczyszczona; po oczyszczeniu linii baza przyjmuje obrażenia.
- Zniszczenie wieży daje złoto drużynie z last-hitem; brak XP.
- Boty nie pchają bohatera pod aktywną wieżę (respekt zasięgu); pełna taktyka poza E.
- Dev tool „wskrześ wieżę" przywraca zniszczoną wieżę.
- Skupione testy (bramkowanie, priorytet celu, nagroda last-hit); pełna regresja + smoke F5
  (przygotowanie → start → mecz → wynik → rewanż) = krok po stronie użytkownika.

## Wersjonowanie

- `config/version` = **0.340** — ustawia agent dev (poza lane plan-keepera).
