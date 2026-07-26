# D — Dev tools pod testowanie mechanik — wersja 0.330

> Kontrakt deweloperski JEDNEGO przyrostu („jak"). Roadmapa: `ROADMAP.md` (przyrost D).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).

## Cel (dev-facing)

Wyrównać narzędzia deweloperskie do stanu **AS-IS** — tak, by pokrywały mechaniki, które
już są w grze — i ustanowić **seam**, na którym kolejne przyrosty (E/F/G) dokładają swoje
narzędzia testowe jako element **DoD**. Efekt: szybsze testy manualne (F5) bieżących mechanik
i tani, punktowy przyrost narzędzi w przyszłości.

## Zależności / warunki wejścia

- **C (przeprojektowanie zdobywania XP) — UKOŃCZONY.**

## Stan wyjściowy (AS-IS, do zbudowania na nim)

Istnieją już: menu **DEV TOOLS** (`HudDeveloperMenu`) z akcjami dodatkowa fala / +1000 złota /
zniszcz bazę (per drużyna), wybór time-scale, przełącznik projekcji kamery izo/ortho; panel
diagnostyczny **F3** (`HudDiagnosticsPanel`, read-only). Dziś nowa akcja dev = enum + przycisk
w `HudDeveloperMenu` + relay w `match_hud.gd` + metoda w fasadzie `match.gd` — dotyka dwóch
hotspotów. D to naprawia.

## Zakres IN

- **Seam dev:** dedykowany dev-only serwis komend wykonujący akcje dev. **Migracja 3 istniejących
  akcji** (fala / +złoto / zniszcz bazę) na seam; menu emituje intencje (sygnały), seam je
  wykonuje. Fasada `match.gd` chudnie o logikę akcji dev.
- **Nowe narzędzia AS-IS:**
  1. **Gizmo zasięgów:** wizualizacja promienia **aggro** oraz promienia **uczestnictwa XP**,
     rysowana w świecie w **prawdziwej skali** (world-scaled = odwzorowuje realne zasięgi w grze);
     **wyłącznie prezentacyjne**, nic nie mutuje. Zakres: wszystkie jednostki i/lub wybrana drużyna.
  2. **Set level bohatera (per drużyna):** ustawia bohatera wskazanej drużyny na **dowolny poziom
     obsługiwany przez grę**; zakres poziomów czytany dynamicznie z autorytatywnej konfiguracji
     (max level) — **bez hardkodu**.
  3. **Kill unit:** usuwa **jednostkę liniową** przez klik w świat lub aktualny focus zaznaczenia.
  4. **God mode (per drużyna):** **bohater** wskazanej drużyny niezniszczalny (toggle).
- **Flaga dev** bramkuje widoczność narzędzi; **domyślnie widoczne**.

## Zakres OUT

- Narzędzia specyficzne dla **wież (E)**, **fal/doktryn (F)**, **punktu centralnego (G)** —
  dokładane przy tych przyrostach jako ich DoD, nie w D.
- **Kill unit nie obejmuje bohaterów ani baz** — baza ma osobną akcję „zniszcz bazę".
- **God mode obejmuje tylko bohatera** — nie jednostki liniowe ani bazę.
- **Ukrywanie w buildzie produkcyjnym:** mechanizm flagi istnieje, ale domyślna wartość =
  widoczne; polityka wyłączania na wydanie — poza D.

## Decyzje mechaniki / architektury

- **Wykonanie akcji dev = dedykowany dev-only serwis** (wstrzykiwany przez `configure()`); menu
  emituje sygnały intencji; **zero logiki akcji dev w `match_hud.gd` i fasadzie `match.gd`**.
- **Gizmo:** prezentacja tylko; world-scaled; czyta autorytatywne wartości zasięgów
  (promień aggro/leash oraz `get_hero_experience_participation_radius()`); nic nie mutuje.
- **Granice z konfiguracji, nie magic-number:** zakres „set level" i podobne czyta z
  autorytatywnego źródła (max level) — zmiana reguły w przyszłości nie wymaga edycji dev-toolsów.
- **Determinizm:** mutacje dev (spawn / level / złoto) przechodzą przez te same serwisy i
  strumienie RNG co normalna rozgrywka; **bez globalnego `randf()`/`randi()`**.
- **Refaktor zachowujący zachowanie:** migracja 3 istniejących akcji nie zmienia ich efektu
  1:1 (skill `behavior-preserving-refactor`).
- **Świadome odstępstwo od „zmiany punktowej":** ustanowienie seamu dotyka `match.gd`,
  `match_hud.gd`, `HudDeveloperMenu` i nowego serwisu. To **cel** D (tani przyrost narzędzi
  w E/F/G), dozwolony wg reguł architektury — nie sygnał sprzężenia do zgłaszania.

## Kryterium akceptacji (regresja + F5)

- 3 istniejące akcje (fala / +złoto / zniszcz bazę) działają **identycznie** po migracji na
  seam (regresja zielona; F5).
- **Gizmo aggro/XP:** toggle on/off; odwzorowują **realne** zasięgi; world-scaled; zakresy
  „wszystkie jednostki" oraz „per drużyna"; brak wpływu na rozgrywkę, gdy włączone.
- **Set level:** ustawia poziom bohatera wskazanej drużyny; zakres pokrywa pełny wspierany
  span poziomów; zmiana max level w konfiguracji rozszerza narzędzie **automatycznie**
  (bez zmian w kodzie dev-tools).
- **Kill unit:** usuwa wskazaną jednostkę liniową (klik/focus); brak wpływu na bohaterów i bazy.
- **God mode:** bohater wybranej drużyny niezniszczalny do wyłączenia toggle'a.
- **Flaga dev:** narzędzia domyślnie widoczne; flaga potrafi je ukryć.
- **Testy skupione** tam, gdzie praktyczne (równoważność akcji przez seam; zakres poziomów
  wyprowadzony z konfiguracji). Refaktor istniejących akcji weryfikowany regresją.
- **Smoke F5** (po stronie użytkownika): przygotowanie → start → mecz → wynik → rewanż,
  z użyciem dev-toolsów w trakcie meczu.

## Wersjonowanie

- `config/version` = **0.330** — ustawia agent dev (poza lane plan-keepera).
