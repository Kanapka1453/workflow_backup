# F.2 — Czytelność zdolności i aktywnych efektów

## Status i zależności

- Status: `GOTOWY`.
- Docelowa wersja: **0.407**.
- Warunek wejścia: F jest `UKOŃCZONY` jako 0.406.
- F.2 jest niezależny od gotowego, lecz niewdrożonego F.1.
- Werdykt `balance_analyst`: **OK warunkowo**. Dokładny skutek aktywnego efektu
  może być publiczny na aktualnie widocznym przeciwniku, ale nie może ujawniać
  ukrytego źródła, buildu, rang ani prywatnych cooldownów i musi zniknąć
  natychmiast po utracie wizji.

## Cel biznesowy

Pierwsza tura testów kompletnych zestawów bohaterów ujawniła trzy bariery:

1. rozstrzygnięcie `RepulsionSeal` tworzy efekt, którego animacja crashuje grę;
2. pasek Q/W/E/R nie tłumaczy pełnej progresji zdolności, szczególnie pasywnej
   aury `SteadfastFormation`;
3. aktywne buffy i debuffy nie są widoczne w panelu wybranej jednostki.

Po F.2 gracz ma bezpiecznie używać R Strażnika, poznać działanie każdej rangi
zdolności z poziomu HUD i odczytać bieżące efekty wybranej jednostki w układzie
inspirowanym panelem jednostki z Warcraft III.

## Zakres IN

### 1. Stabilny efekt `RepulsionSeal`

- `RepulsionSealEffect` zachowuje obecny promień, czas życia, kolor, ekspansję
  i początkową przezroczystość.
- Fade zmienia kanał alfa materiału `StandardMaterial3D.albedo_color`; kod nie
  odwołuje się do nieistniejącego `MeshInstance3D.modulate`.
- Alfa maleje od autorskiej wartości początkowej do zera, po czym efekt kończy
  dotychczasowy lifecycle przez `queue_free()`.
- Użycie poprawnego R nie może generować błędu skryptu ani crashować meczu.

### 2. Pełne tooltipy Q/W/E/R własnego bohatera

- Cała powierzchnia każdego kafelka Q/W/E/R udostępnia ten sam tooltip:
  przycisk aktywacji, podpis statusu, pozostała powierzchnia slotu oraz
  nakładający się przycisk awansu.
- Tooltip działa również dla zdolności `disabled`, `PASSIVE`, nienauczonej,
  przygotowywanej, będącej na cooldownie i niedostępnej z powodu stanu bohatera.
- Zawartość pochodzi z `AbilityPreviewFactory` i autorytatywnych definicji:
  nazwa, opis, tryb i legalne cele, przygotowanie, anulowanie oraz wszystkie
  rangi 1–4 dla Q/W/E i 1–3 dla R.
- Każda ranga pokazuje wymagany poziom bohatera, koszt many, cooldown i komplet
  `AbilityPreviewValue` tej rangi. Dane są wieloliniowe; wartości nie są
  duplikowane ani hardkodowane w HUD.
- Bieżąca ranga ma jednoznaczny marker `AKTUALNA`. Ranga 0 jest opisana jako
  `NIENAUCZONA`; żadna przyszła ranga nie jest wtedy oznaczana jako bieżąca.
- Pełne tabele dotyczą wyłącznie player-only paska zdolności własnego bohatera.
  Panel obserwowanego przeciwnika nie pokazuje jego buildu, rang ani cooldownów.

### 3. Pasek aktywnych efektów wybranej jednostki

- Dolna krawędź panelu wybranej encji zawiera stały, wyśrodkowany
  `HudActiveEffectsBar` w stylu Warcraft III.
- Efekt jest kompaktowym kafelkiem z czytelnym symbolem, kolorem polaryzacji,
  bieżącą wartością i — jeżeli efekt jest czasowy — pozostałym czasem.
- Hover kafelka pokazuje polską nazwę, opis działania, dokładną wartość i czas.
- Minimalny obsługiwany katalog:
  - `SteadfastFormation` na faktycznym beneficjencie: dodatni pancerz i stan
    `AKTYWNA`, bez fikcyjnego odliczania;
  - `OathShield`: pozostała wartość tarczy i czas;
  - `RepulsionSeal`: procent spowolnienia i czas;
  - `PolarityKnot`: unieruchomienie i czas;
  - `TempestStride`: procent przyspieszenia i czas.
- Pasek pokazuje efekty aktualnie wybranego, żywego `CombatUnit`, w tym aktualnie
  widocznego przeciwnika. Nie rozszerza legalnych beneficjentów żadnej zdolności.
- `god mode` jest narzędziem deweloperskim, nie buffem gameplayowym, i nie trafia
  do paska.

### 4. Granica danych i FOW

- Runtime publikuje niemutowalne, semantyczne snapshoty statusów zawierające
  co najmniej `effect_id`, polaryzację, wartość liczbową i opcjonalny pozostały
  czas. Nie zawierają tekstów prezentacyjnych.
- `CombatModifierState`/`CombatUnit` pozostają jednym źródłem aktualnego efektu;
  builder snapshota kopiuje te dane bez sięgania do executorów zdolności.
- `BattlefieldActorSnapshot` udostępnia statusy wyłącznie w stanie `CURRENT`.
  UI mapuje semantyczne ID na polskie nazwy, opisy, symbole i kolory.
- Widoczny wróg ujawnia rzeczywisty skutek efektu. Jest to publiczna informacja
  o bieżącym stanie, nie publikacja jego buildu lub cooldownu.
- Utrata widoczności czy stan `LAST_KNOWN` natychmiast czyści pasek. HUD nie
  odlicza dalej czasu, nie zapamiętuje statusów i nie ujawnia źródła w FOW.
- Obserwator widzi tylko dane dopuszczone przez jego aktualny snapshot; tryb
  publiczny nie otrzymuje dostępu do prywatnych danych drużyn.

### 5. Stabilność HUD

- Kolejność kafelków jest deterministyczna.
- Kontrolki są uzgadniane po `effect_id`: zmiana samej wartości lub czasu
  aktualizuje istniejący kafelek in-place.
- HUD nie usuwa i nie tworzy kafelków ponownie co tick; hover nie migocze i nie
  resetuje się podczas odliczania.
- Układ mieści się w istniejącym dolnym panelu przy 1280×720, bazowym 1600×900
  i 4K, bez nakładania na sąsiednie sekcje.

## Zakres OUT

- Zmiany liczb, formuł, stackingów, czasów, kosztów, cooldownów, progów rang,
  legalnych celów, AI botów albo zasad FOW.
- Enemy ability bar, publikowanie rang/buildów przeciwnika, prywatnych cooldownów
  lub ukrytego źródła efektu.
- Nowe mechaniki dispel/cleanse, stosy efektów, encyklopedia lub log walki.
- Dedykowane assety ikon; F.2 używa kompaktowych symboli zgodnych z obecnym HUD.
- Prezentowanie `god mode` jako efektu gameplayowego.
- Nowa logika w `match.gd` albo `match_hud.gd`.
- Implementacja F.1 i jakiekolwiek zmiany pathfindingu.

## Granice architektoniczne

- Mały, niemutowalny model statusu należy do warstwy danych.
- Wspólny stan modyfikatorów eksportuje semantyczne wartości bez tekstów UI.
- Team-safe snapshot aktora przenosi wyłącznie dane dozwolone przez widoczność.
- Osobny `HudActiveEffectsBar` prezentuje i stabilnie aktualizuje kafelki pod
  kontrolą `HudEntityPanel`.
- Formatowanie tabel rang pozostaje przy `HudAbilityBar` lub w małym formatterze
  używanym wyłącznie przez ten panel.
- Nie wolno wiązać paska z konkretnym executorem ani dodawać fasady do `Match`.

## Kryteria akceptacji automatycznej

1. Test prezentacji `RepulsionSealEffect` tworzy i konfiguruje efekt, obserwuje
   malejącą alfę materiału, brak błędu przez cały czas życia oraz usunięcie node'a.
2. Test HUD sprawdza Q/W/E/R obu loadoutów: wszystkie rangi i wszystkie
   `AbilityPreviewValue`, wymagany poziom, manę, cooldown, marker `AKTUALNA`,
   `NIENAUCZONA` dla rank 0 oraz ten sam tooltip na buttonie, slocie, podpisie
   statusu i przycisku awansu.
3. Tooltip pasywnego `SteadfastFormation` pozostaje dostępny mimo braku możliwości
   aktywacji.
4. Snapshoty i pasek pokazują poprawną polaryzację, wartość i czas dla tarczy,
   aury, slow, root i haste; aura nie pokazuje countdownu.
5. Wygaśnięcie efektu usuwa odpowiedni kafelek, a wyjście beneficjenta z aury
   usuwa aurę bez opóźnienia.
6. Samo odliczanie aktualizuje tekst i tooltip bez zmiany liczby oraz
   `instance_id` kontrolek.
7. Wybrany wróg w stanie `CURRENT` pokazuje publiczny efekt. Po utracie wizji lub
   dla `LAST_KNOWN` pasek jest pusty; żaden czas nie jest dalej ujawniany.
8. `god mode` nie pojawia się w semantycznym snapshocie ani na pasku.
9. Test layoutu potwierdza brak przepełnienia i nakładania dolnego HUD w
   obsługiwanych rozdzielczościach.

Sugerowany pakiet punktowy:

- rozszerzony `hud_ability_bar`;
- nowy `repulsion_seal_effect_presentation`;
- nowy `hud_active_effects`;
- istniejące `battlefield_snapshot`, `fog_ui` i `hud_layout` w zakresie
  bezpośrednio zmienionych kontraktów.

## Weryfikacja ręczna F5

1. Strażnik: nauczyć i użyć R, potwierdzić brak crasha, rozszerzenie i fade efektu.
2. Strażnik i Tkacz Burz: najechać na każdy fragment Q/W/E/R w stanach
   nienauczona, pasywna, gotowa, przygotowanie i cooldown; sprawdzić komplet rang.
3. Wybrać kolejno własne, sojusznicze i widoczne wrogie jednostki z każdym z pięciu
   wymaganych efektów; sprawdzić kafelki, wartości, czasy i tooltipy.
4. Wyjść beneficjentem z aury, poczekać na expiry statusu i utracić wizję wroga;
   pasek ma aktualizować się bez migotania i bez informacji z FOW.
5. Sprawdzić 1280×720, 1600×900 i 4K oraz ścieżkę:
   przygotowanie → start → mecz → wynik → rewanż.

## Domknięcie przyrostu

Po zielonych testach punktowych implementer:

- ustawia wersję 0.407;
- destyluje wdrożone zachowanie do `docs/GAME.md`;
- przełącza F.2 na `UKOŃCZONY`;
- przenosi ten kontrakt do `docs/spec/archive/`.

Pełna regresja oraz smoke F5 pozostają bramką użytkownika.
