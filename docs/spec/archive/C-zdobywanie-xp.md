# C — Przeprojektowanie zdobywania XP (kill-credit + promień) — wersja 0.320

> Kontrakt deweloperski JEDNEGO przyrostu („jak"). Roadmapa: `ROADMAP.md` (przyrost C).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).

## Cel (player-facing)

Na powiększonej mapie (480×480) dotychczasowe XP „z bliskości" nagradza samą obecność
bohatera przy dowolnej śmierci jednostki — także takiej, w której jego drużyna nie brała
udziału. Nowa reguła sprawia, że XP nagradza **realny udział drużyny bohatera** w zabójstwie,
w **mniejszym, celowym promieniu** — czytelniejsza progresja i mniej „darmowego" XP.

## Zależności / warunki wejścia

- **B (kamera) — UKOŃCZONY.**
- Brak zależności od przyszłego przyrostu tempa/fal (F) — C ich nie tyka.

## Zakres IN

- Nowa reguła zdobywania XP przez bohatera — **oba warunki muszą być spełnione naraz**:
  1. **Kill credit drużyny:** wroga **jednostka** ginie z ręki jednostki **z drużyny bohatera**
     (killerem może być dowolna jednostka tej drużyny, w tym sam bohater).
  2. **Promień:** bohater jest w promieniu **R** od zdarzenia (miejsca śmierci jednostki).
- **Promień R:** niezależny parametr w danych, **mniejszy niż promień aggro**, strojony
  **osobno** (własne pole; brak sprzężenia z aggro).
- Kwota XP za jednostkę **pozostaje** (dziś 20 XP) — liczba do fine-tuningu na F5.

## Zakres OUT

- **Budynki / bazy: brak XP** — zniszczenie wrogiego budynku nie nagradza XP, nawet gdy
  bohater jest w zasięgu. (Przyszła nagroda złota za budynki — poza C.)
- **Aggro / leash: bez zmian** — aggro jest tu wyłącznie referencyjnym punktem odniesienia
  („R mniejszy niż aggro"); mechaniki aggro nie ruszamy.
- **Złoto: bez zmian** — last-hit jednostki 8 g dla dobijającego, dobicie bazy 500 g.
- **Tempo fal / ruchu:** poza C.

## Decyzje mechaniki (ustalone w wywiadzie)

- **Killer = dowolna jednostka drużyny bohatera** (nie tylko sam bohater).
- **Zabita encja licząca się do XP = tylko wroga jednostka** (nie budynek).
- **R niezależny od aggro** — dwa osobne pola, żeby dało się je balansować niezależnie
  w przyszłości. Nie wyrażać R jako procentu aggro.
- **Wartości „feel"** — dobierane ręcznie na F5. Punkt startowy: R wyraźnie mniejszy niż
  obecny promień XP/aggro; dokładna liczba strojona na F5.

## Wytyczne architektoniczne dla implementera

> Obecna ścieżka przydziału XP nie została zweryfikowana na etapie speca — potraktuj poniższe
> jako wymóg do sprawdzenia i utrzymania, nie jako opis stanu kodu.

- Przydział XP ma pozostać **punktową zmianą w warstwie walki/nagród**: `CombatResolver`
  zna zabójcę i jego drużynę → **centralny serwis nagród** przydziela XP. **Zero logiki XP
  w HUD ani w aktorze.**
- Zachowaj spójność z `AGENTS.md`: jednokierunkowy przepływ dane → runtime → prezentacja,
  komunikacja przez sygnały, brak nowych metod-fasad w `match.gd`, determinizm (bez globalnego
  `randf()`/`randi()`), skalowanie odległości przez `config.to_engine_units(...)` — R w danych
  w jednostkach projektowych.
- Zweryfikuj obecny sposób przyznawania XP „w promieniu" i zamień go na regułę kill-credit +
  promień, bez rozlewania edycji poza warstwę nagród.

## Kryterium akceptacji (regresja + F5)

- Bohater **NIE** dostaje XP, gdy wroga jednostka ginie z ręki **obcej** drużyny, mimo bliskości.
- Bohater **dostaje** XP, gdy jednostka jego drużyny (lub on sam) zabije wroga w promieniu R.
- Bohater **NIE** dostaje XP **poza** promieniem R, nawet przy kill credit jego drużyny.
- **Zniszczenie wrogiej bazy nie daje XP.**
- Złoto bez zmian (last-hit 8 g, baza 500 g).
- **Skupione testy** pokrywające: bramkowanie kill-credit, bramkowanie promieniem, wykluczenie
  budynków z XP.
- **Smoke F5** (po stronie użytkownika): przygotowanie → start → mecz → wynik → rewanż.

## Wersjonowanie

- `config/version` = **0.320** — ustawia agent dev (poza lane plan-keepera).
