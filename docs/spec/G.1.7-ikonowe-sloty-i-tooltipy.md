# G.1.7 — Ikonowe sloty i tooltipy

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.6 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. Zamknięcie G.1.7 zamyka agregat G.1, ale nie promuje
> automatycznie przyrostu H.

## Cel

Zdolności i przedmioty są rozpoznawane przede wszystkim po autorskich,
kwadratowych ikonach z katalogu G.1.6. Nazwa i opis nie zajmują stale miejsca
w setupie ani HUD-zie: pojawiają się dopiero w lokalizowanym tooltipie po
najechaniu na ikonę. Stałe informacje potrzebne do obsługi — na przykład
klawisz, ranga, cooldown, koszt many, cena, stock i charges — pozostają
czytelnymi badge'ami, overlayami albo krótkim tekstem operacyjnym.

Przyrost obejmuje wszystkie obecne reprezentacje tych treści: podgląd
bohatera przed meczem, pasek Q/W/E/R, aktywne efekty pochodzące ze zdolności,
katalog i sprzedaż sklepu, sześć slotów ekwipunku oraz podgląd przenoszonego
przedmiotu. Nie zmienia działania zdolności, przedmiotów ani transakcji.

## Zależności, warunki wejścia i niezmienniki

- G.1.6 jest `UKOŃCZONY`. Istnieje jeden kompletny, data-only
  `UiIconCatalog` w `resources/ui/ui_icon_catalog.tres`, mapujący 8 obecnych
  `ability_id` i 13 obecnych `item_id` na finalne `Texture2D`.
- G.1.4 i G.1.5 dostarczyły przełączanie `pl` / `en`, `UiText`,
  `ApplicationShellTextPresenter`, `ShopTextPresenter` i odświeżanie
  istniejących widżetów po zmianie locale. Te granice pozostają źródłem tekstu
  i nie są zastępowane.
- Przyrost nie zmienia gameplayu, liczb, ekonomii, tempa, zdolności, botów,
  FOW ani uczciwości, dlatego nie wymaga werdyktu `balance_analyst`.
- `ability_id`, `item_id`, slot Q/W/E/R, `effect_id`, `group_id`, kody
  dostępności i indeksy ekwipunku pozostają stabilnymi danymi maszynowymi.
  Tekstura i zlokalizowany tekst istnieją wyłącznie w prezentacji.
- Zmiana locale nie mutuje snapshotu, runtime, cooldownu, charges, stocku,
  ekwipunku, carry, selekcji, fokusu, scrolla ani aktywnego tooltipu.
- `UiIconCatalog` jest jedynym produkcyjnym źródłem ikon zdolności i
  przedmiotów. Nie powstaje drugi katalog, alias, dynamicznie budowana ścieżka
  `load()` ani kopia mapowania w `MatchConfig`, `Match`, snapshocie lub view
  modelu.
- Nie dodajemy logiki do hotspotów `match.gd`, `match_hud.gd`,
  `match_config.gd`, `player_hero.gd` ani `footman.gd`.

## Wspólny kontrakt wizualny

### Kwadratowa ikona jako główna reprezentacja

- Każda znana zdolność i każdy znany przedmiot pokazuje właściwy wpis
  `Texture2D` z `UiIconCatalog`, wybrany wyłącznie przez stabilne ID.
- Widoczny obszar grafiki zachowuje proporcje 1:1. Obraz nie jest rozciągany,
  kadrowany, kolorowany per locale ani zastępowany tekstem.
- Ramka, fokus, disabled, targeting, blokada zakupu, polarity efektu,
  cooldown i wybór są rysowane przez kontrolkę UI nad lub wokół bitmapy.
  Nie modyfikują pliku PNG i nie tworzą wariantu assetu.
- Przy bazowej skali UI minimalny czytelny bok grafiki wynosi:
  - 64 px w podglądzie bohatera;
  - 48 px na pasku Q/W/E/R oraz w sklepie i ekwipunku;
  - 36 px dla badge'a aktywnego efektu.
  Kontrolka może mieć większy obszar klikalny, ale sama grafika pozostaje
  kwadratowa. Istniejące skalowanie `canvas_items` obsługuje 720p–4K.
- Stan nie może zależeć wyłącznie od koloru. Obramowanie, przyciemnienie,
  overlay lub symbol operacyjny rozróżnia co najmniej ready, disabled,
  targeting/selected, cooldown oraz dodatni i negatywny efekt.

### Nazwa i opis wyłącznie w tooltipie

- Żaden zajęty slot nie renderuje na stałe nazwy ani opisu zdolności lub
  przedmiotu. Dotyczy to również wierszy katalogu, sprzedaży, ekwipunku i
  podglądu carry.
- Tooltip całej powierzchni wpisu zawiera co najmniej lokalizowaną nazwę i
  opis. Overlay nie może przechwycić hovera bez udostępnienia tego samego
  tooltipu.
- Obecne szczegóły mechaniczne nie znikają. Tooltip zachowuje pełne tabele
  rang, legalne cele, manę i cooldown zdolności; wartość i czas efektu; ceny,
  zwrot, stock, charges, cooldown oraz przyczynę blokady przedmiotu.
- Tooltip działa także dla kontrolki disabled, zdolności pasywnej lub
  nienauczonej, przedmiotu niedostępnego, pustego stocku i widoku read-only.
- Mysz pokazuje tooltip dopiero po hoverze. Fokus klawiatury i widoczny outline
  istniejących kontrolek interaktywnych pozostają bez regresji; ta sama nazwa
  i opis są zapisane w `tooltip_text`/metadanych dostępności kontrolki, ale nie
  są stale wyświetlane tylko dlatego, że kontrolka istnieje.
- Zmiana `pl ↔ en` przelicza tooltip z bieżącego ID i danych mechanicznych.
  Jeżeli tooltip jest otwarty, aktualizuje jego tekst w miejscu; nie odbudowuje
  slotu, nie przesuwa fokusu i nie restartuje timera.

Krótkie informacje operacyjne są dozwolone poza tooltipem, o ile nie
powtarzają nazwy lub opisu treści. Dopuszczone są: Q/W/E/R, numer slotu,
ranga, `+`, stan gotowości, czas cooldownu/efektu, mana, cena, wartość
sprzedaży, rodzaj i stock, charges, stan pusty/prywatny oraz przyczyna
niedostępności.

## Kontrakt poszczególnych powierzchni

### 1. Podgląd bohatera przed meczem

- Sekcja zdolności pokazuje cztery stabilne kafelki w kolejności Q/W/E/R.
  Każdy kafelek zawiera kwadratową ikonę oraz badge slotu.
- Stały nagłówek `Q — <nazwa>` i wieloliniowy opis/rangi znikają z layoutu.
  Pełna dotychczasowa zawartość `_format_ability_preview()` przechodzi do
  tooltipu ikony: nazwa, opis, tryb i legalne cele, przygotowanie, anulowanie
  oraz komplet rang i wartości.
- Zmiana podglądanego bohatera podmienia cztery ID i tekstury bez tworzenia
  runtime meczu. Odświeżenie locale zachowuje podglądanego i wybranego
  bohatera, scroll oraz fokus.
- Brak definicji może pokazać lokalizowany stan „niedostępne”, ponieważ nie
  reprezentuje znanej zdolności. Produkcyjny loadout obu bohaterów nie może
  trafić tą drogą.

### 2. Pasek zdolności Q/W/E/R

- Przycisk aktywacji jest zdominowany przez właściwą kwadratową ikonę.
  Q/W/E/R, ranga, upgrade `+`, cooldown i bieżący stan/mana pozostają
  czytelnymi overlayami albo krótkim podpisem poza ikoną.
- Dotychczasowy pełny tooltip z `AbilityPreviewFactory` pozostaje wspólny dla
  przycisku, powierzchni slotu, statusu i przycisku awansu.
- Ready, targeting, command pending, preparing, resolving, cooldown,
  not enough mana, passive, unlearned, dead hero, match finished oraz
  unavailable nie zmieniają ID tekstury ani nie przebudowują kontrolki.
- Kliknięcie, Q/W/E/R z klawiatury, toggle targetingu, zakup rangi i
  istniejący focus graph działają identycznie jak przed zmianą prezentacji.

### 3. Badge aktywnego efektu pochodzącego ze zdolności

- Pięć obecnych statusów zachowuje stabilne mapowanie prezentacyjne do źródła:
  `armor_bonus` grupy `steadfast_formation`, `shield`, `movement_slow`,
  `movement_root` i `movement_haste` używają odpowiednio ikon E/W/R
  Strażnika oraz W/E Tkacza Burz.
- Tekstura pochodzi z `UiIconCatalog` przez wynikowy `ability_id`, nie z
  `AbilityDefinition.icon`, legacy SVG ani preładowanej definicji zdolności.
- Badge pozostaje kwadratowy; wartość, czas i polarity są overlayem/ramką.
  Tooltip zawiera nazwę i opis źródłowej zdolności oraz bieżącą wartość i czas
  efektu, jeżeli są dostępne.
- Uzgadnianie po `effect_id`, stabilny `instance_id`, brak migotania przy
  odliczaniu oraz reguły `CURRENT` / `LAST_KNOWN` i FOW z F.2 nie zmieniają
  się.

### 4. Katalog i sprzedaż sklepu

- Każdy z 13 wierszy katalogu pokazuje ikonę przedmiotu. Nazwa i opis nie są
  stałym tekstem wiersza; pozostają w tooltipie całej powierzchni.
- Cena zakupu, typ, stock, czas dostępności/odnowienia oraz blokada pozostają
  stale czytelne. Przycisk zakupu nadal jest jedynym emitentem typowanej
  intencji i zachowuje dotychczasowy stan disabled/read-only.
- Każdy zajęty wiersz sprzedaży pokazuje tę samą ikonę co katalog. Stale mogą
  być widoczne numer slotu, charges oraz cena sprzedaży, ale nie nazwa i opis.
- Tooltip katalogu i sprzedaży zachowuje nazwę, opis, ceny, stock/charges oraz
  aktualną przyczynę blokady. Hover działa także nad nieaktywnym przyciskiem.

### 5. Sześć slotów ekwipunku i carry preview

- Każdy zajęty slot pokazuje ikonę `item_id`; numer slotu, charges i cooldown
  są badge'ami/overlayami. Nazwa i opis znikają ze stałego tekstu przycisku.
- Tooltip zajętego slotu zawiera nazwę, opis, charges, zwrot, cooldown i
  przyczynę blokady użycia. Pusty/prywatny slot zachowuje własny lokalizowany
  komunikat, ponieważ nie reprezentuje przedmiotu.
- Lewy klik/use, skróty 1–6, prawy klik/pickup/drop, Escape, utrata fokusu okna
  oraz typowany `InventoryMoveCommand` pozostają bez zmian.
- Carry preview pokazuje kwadratową ikonę przenoszonego `item_id` oraz
  opcjonalny badge charges. Nie pokazuje nazwy ani opisu, nie przechwytuje
  myszy i zachowuje przywracanie poprzedniego systemowego kursora.

### 6. Usunięcie legacy źródła ikony

Po migracji wszystkich konsumentów `UiIconCatalog` jest jedynym źródłem
tekstur. Pole `AbilityDefinition.icon`, przypisanie
`vanguard_steadfast_formation.tres` i nieużywany
`assets/ui/abilities/steadfast_formation.svg` zostają usunięte wraz z testem
oczekującym legacy assetu. Nie zmienia to identyfikatora, opisu ani działania
`SteadfastFormation`.

## Granica kompozycji i przepływ danych

Produkcja wstrzykuje ten sam `UiIconCatalog` deklaratywnie na granicy scen UI:

- `HeroPreviewPanel`;
- `HudAbilityBar`;
- `HudActiveEffectsBar`;
- `HudShopPanel`;
- `HudInventoryPanel`.

Leaf panel ma typowaną, eksportowaną referencję i rozwiązuje wyłącznie ID,
które już otrzymuje w swoim modelu lub snapshocie. Sceny kompozycji przypisują
jedną instancję `res://resources/ui/ui_icon_catalog.tres`; test może wstrzyknąć
fixture. `HudInventoryPanel` przekazuje do `HudInventoryCarryCursor` już
rozwiązaną teksturę i dane badge'a.

Kontenery `GameRoot`, `MatchHud`, `HudBottomDock`, `HudEntityPanel` i
`HudEntityContextPanel` nie wykonują lookupu, nie przechowują mapowania i nie
otrzymują logiki ikon. W szczególności:

- nie zmieniamy `MatchConfig`, snapshotów, view modeli, komend ani runtime;
- nie przenosimy `Texture2D`, locale lub lokalizowanego tekstu przez granicę
  symulacji;
- nie skanujemy folderów i nie konstruujemy ścieżek zasobów w klatce;
- nie preloadujemy produkcyjnego katalogu w każdym skrypcie;
- nie uzależniamy interakcji ani autoryzacji akcji od obecności tekstury.

Wspólny mały helper prezentacyjny jest dopuszczony wyłącznie wtedy, gdy usuwa
duplikację przypisania tekstury, proporcji i diagnostyki. Nie może stać się
drugim katalogiem, ownerem lokalizacji ani uniwersalnym frameworkiem UI.

## Brakujące i nieznane ID

- Dla wszystkich 21 znanych produkcyjnych ID brak wpisu lub `null` jest
  błędem kompletności wykrywanym automatycznie. Nie wolno pokazać litery,
  nazwy, znaku zapytania, jednolitej pseudoikony, proceduralnej tekstury,
  legacy SVG ani ikony innej treści.
- Runtime prezentacji pozostaje odporny na syntetyczne nieznane ID: nie
  crashuje, pozostawia pusty obszar grafiki z jednoznaczną ramką
  diagnostyczną i emituje jedno ostrzeżenie per rodzaj+ID zamiast spamować
  co tick.
- Tooltip nie udaje znanej treści. Korzysta z istniejącego diagnostycznego
  zachowania lokalizacji (`ability.<id>...` / `item.<id>...` jako surowy
  klucz), a techniczne ID trafia do logu. Brak tekstury nie zmienia legalności
  akcji ani stanu symulacji.

## Zakres IN

- Podłączenie 8 ikon zdolności i 13 ikon przedmiotów do wszystkich sześciu
  powierzchni wymienionych w tym kontrakcie.
- Kwadratowy, responsywny layout ikon oraz overlaye stanów operacyjnych.
- Przeniesienie stałych nazw i opisów do tooltipów bez utraty dotychczasowych
  szczegółów mechanicznych i przyczyn blokad.
- Natychmiastowe odświeżanie tooltipów PL/EN z zachowaniem stanu.
- Zachowanie wejścia myszy, klawiatury, fokusu, interakcji disabled/read-only,
  FOW i prywatności snapshotów.
- Deklaratywne wstrzyknięcie jednego `UiIconCatalog` do leaf paneli.
- Usunięcie legacy pola/assetu ikony zdolności po migracji ostatniego
  konsumenta.
- Skupione testy prezentacji, lokalizacji, dostępności i layoutu 720p–4K.

## Zakres OUT

- Nowe lub poprawiane bitmapy, atlas, sprite sheet, animowane ikony, ramki
  wypalone w PNG, ikony bohaterów/drużyn/jednostek/budynków/ulepszeń albo
  przyszłych przedmiotów rare/epic.
- Zmiana nazw, opisów, tłumaczeń merytorycznych, stabilnych ID, loadoutów,
  rang, wartości, cooldownów, kosztów, stocku, charges, efektów, transakcji,
  sterowania, AI, FOW lub balansu.
- Enemy ability bar, ujawnianie cudzych rang, ekwipunku, stocku, cooldownów
  albo ukrytego źródła efektu.
- Przebudowa ogólnego layoutu HUD, nowy system skórek, edytor katalogu,
  proceduralne fallbacki lub zewnętrzna zależność UI.
- Nowa logika w `GameRoot`, `MatchHud`, `Match`, aktorach, snapshotach,
  presenterach runtime albo `MatchConfig`.
- Promocja H, zmiana jego kontraktu, edycje `.kiro/**`, `.codex/**`,
  `.agents/**`, `.godot/**`, `.DS_Store` lub niepowiązanych plików.

## Ryzyka sprzężenia i zabezpieczenia

1. **Rozlanie tekstur do symulacji.** Zabezpieczenie: lookup wyłącznie w leaf
   panelach, deklaratywna referencja sceny i test braku pól tekstury/locale
   w snapshotach.
2. **Pięć rozbieżnych lookupów.** Zabezpieczenie: jeden `UiIconCatalog`,
   identyczne stabilne ID i ewentualnie jeden mały helper bez własnych map.
3. **Utrata treści podczas odchudzania UI.** Zabezpieczenie: testy porównują
   tooltip z istniejącymi presenterami, pełnymi preview rang i reason codes.
4. **Hover blokowany przez overlay.** Zabezpieczenie: overlay ma
   `MOUSE_FILTER_IGNORE` albo ten sam tooltip co powierzchnia slotu.
5. **Migotanie i utrata fokusu.** Zabezpieczenie: sloty są uzgadniane in-place;
   tick i zmiana locale aktualizują teksturę, overlay i tooltip bez
   rekonstrukcji kontrolek.
6. **Przepełnienie na 720p.** Zabezpieczenie: layout zachowuje istniejące
   scrolle, skalowanie dolnego HUD-u oraz automatyczne testy 1280×720,
   1600×900 i 3840×2160.

## Testy punktowe

Implementer aktualizuje istniejące testy bez osłabiania ich intencji:

1. `ui_icon_catalog` — nadal wymusza komplet 8+13 i brak fallbacków; po
   migracji potwierdza brak produkcyjnego użycia legacy SVG/pola
   `AbilityDefinition.icon`.
2. `match_setup_screen` — oba loadouty pokazują cztery właściwe ikony Q/W/E/R,
   bez stałej nazwy/opisu; hover PL/EN zawiera pełne preview.
3. `match_setup_layout` — kafelki i tooltipy pozostają osiągalne od 1280×720
   do 3840×2160, bez naruszenia scrolla i focus graphu.
4. `hud_ability_bar` — wszystkie stany obu bohaterów zachowują właściwą ikonę,
   overlay, pełny tooltip, interakcje Q/W/E/R i stabilny `instance_id`.
5. `hud_active_effects` — pięć statusów używa nowych ikon z katalogu, pokazuje
   wartość/czas/polarity, zachowuje FOW i odświeża tooltip PL/EN in-place.
6. `base_shop_snapshot_ui` — 13 ikon katalogu, zajęte wiersze sprzedaży,
   sześć slotów, use/move/sale/purchase i ikonowy carry preview działają
   wyłącznie z maszynowych snapshotów.
7. `hud_accessibility` — interaktywne ikony zachowują focus, outline,
   kolejność oraz niepusty lokalizowany tooltip także w stanie disabled.
8. `hud_layout` i `bottom_hud_scale` — ikony pozostają kwadratowe, czytelne
   i nie nachodzą na panele/overlaye w całym wspieranym zakresie skali.
9. `match_hud_localization` — nowe tooltipy i teksty operacyjne mają komplet
   PL/EN, a UI nie renderuje raw znanych kluczy ani literałów z danych.

Po skanie importu należy uruchomić dokładnie:

```text
ui_icon_catalog,
match_setup_screen,
match_setup_layout,
hud_ability_bar,
hud_active_effects,
base_shop_snapshot_ui,
hud_accessibility,
hud_layout,
bottom_hud_scale,
match_hud_localization
```

Pełna regresja headless jest końcową bramką automatyczną całego agregatu G.1.
Ręczny F5 następuje po jej zielonym wyniku.

## Kryteria akceptacji

1. Wszystkie 8 znanych zdolności i 13 znanych przedmiotów używa dokładnie
   właściwego `Texture2D` z `UiIconCatalog` na każdej objętej powierzchni.
2. W podglądzie bohatera, HUD-zie, efektach, sklepie, sprzedaży, ekwipunku
   i carry nie ma stałej nazwy ani opisu zajętej treści.
3. Hover całej reprezentacji pokazuje lokalizowany tooltip z co najmniej nazwą
   i opisem; dotychczasowe dane mechaniczne i przyczyny blokad nie znikają.
4. Pre-match pokazuje oba kompletne loadouty Q/W/E/R bez tworzenia runtime,
   a pełne rank preview jest dostępne w tooltipie.
5. Pasek Q/W/E/R zachowuje aktywację, targetowanie, upgrade, disabled,
   passive, unlearned, cooldown, manę, śmierć, koniec meczu i focus graph.
6. Pięć aktywnych efektów korzysta z ikon źródłowych zdolności, zachowuje
   wartość/czas/polarity, stabilne kontrolki i reguły FOW.
7. Katalog/sprzedaż sklepu zachowują ceny, stock, dostępność, reason codes,
   read-only i typowane intencje, ale nie pokazują stale nazwy/opisu.
8. Sześć slotów zachowuje use 1–6, prawy klik move, charges, cooldown,
   Escape/focus loss i prywatność; carry preview pokazuje właściwą ikonę bez
   nazwy.
9. `pl ↔ en` zmienia wszystkie objęte tooltipy i tekst operacyjny w miejscu,
   bez zmiany ID, tekstury, scrolla, fokusu, slotu carry ani danych meczu.
10. Znany brak ikony oblewa test kompletności; syntetyczne nieznane ID nie
    crashuje, nie dostaje fałszywej ikony i nie spamuje ostrzeżeniami.
11. `UiIconCatalog` jest wstrzykiwany na granicy kompozycji do leaf paneli;
    snapshoty, view modele, runtime i hotspoty nie otrzymują tekstur ani
    lokalizacji.
12. `AbilityDefinition.icon`, legacy przypisanie i
    `steadfast_formation.svg` nie mają już produkcyjnego konsumenta i zostają
    usunięte.
13. Ikony zachowują proporcje 1:1 i rozpoznawalność w 1280×720, 1600×900,
    1920×1080, 2560×1440 i 3840×2160; overlaye nie zasłaniają głównego motywu
    ani siebie nawzajem.
14. Wszystkie 10 wskazanych TestId są zielone bez usunięcia asercji
    chroniących interakcje, prywatność, lokalizację lub layout.
15. Pełna regresja agregatu G.1 przechodzi bez błędów skryptu, importu,
    brakujących zasobów i player-facing raw znanych kluczy.

## Ręczny smoke F5

Po zielonej pełnej regresji użytkownik uruchamia `main.tscn` i wykonuje:

1. W `pl` otwiera przygotowanie, przełącza podgląd między Strażnikiem i Tkaczem
   Burz, sprawdza właściwe Q/W/E/R i hover pełnych tooltipów bez stałych nazw
   oraz opisów.
2. Rozpoczyna mecz 1 człowiek + 3 CPU, zaznacza bohatera i sprawdza ikony
   Q/W/E/R w stanach ready, targeting, preparing, cooldown, insufficient mana,
   unlearned/passive i po zakupie rangi.
3. Wywołuje pięć obsługiwanych efektów, wybiera beneficjenta i sprawdza ikonę,
   polarity, wartość, czas oraz tooltip. Następnie sprawdza expiry, wyjście
   z aury i utratę wizji przeciwnika.
4. Otwiera sklep, przewija komplet 13 ikon, sprawdza ceny, stock, blokady
   i tooltipy; kupuje przedmiot stały i zużywalny, używa skrótu 1–6,
   przenosi prawym klikiem, sprawdza ikonowy carry preview i sprzedaje.
5. Przy otwartym sklepie/ekwipunku oraz aktywnych cooldownach przełącza
   `pl → en → pl`. Nazwy/opisy w tooltipach zmieniają język, a fokus, scroll,
   ceny, stock, charges, sloty, carry i timery pozostają bez zmian.
6. Uruchamia `4 CPU`, potwierdza brak prywatnego ekwipunku i poprawne publiczne
   badge efektów tylko dla danych `CURRENT`.
7. Powtarza kontrolę layoutu w 1280×720, 1600×900 i 3840×2160, po czym
   przechodzi pełną ścieżkę:
   **przygotowanie → start → mecz → wynik → Zagraj ponownie → wynik →
   Powrót do menu**.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

1. wykonuje skan importu, dziesięć wskazanych testów punktowych i pełną
   regresję wymaganą dla końca agregatu;
2. destyluje wdrożony ikonowy interfejs do `docs/GAME.md`;
3. zmienia status G.1.7 oraz agregatu G.1 w `docs/ROADMAP.md` na `UKOŃCZONY`;
4. archiwizuje ten plik do `docs/spec/archive/`;
5. pozostawia H `ZABLOKOWANY` do osobnej synchronizacji i promocji;
6. przekazuje użytkownikowi listę ręcznych scenariuszy F5 dopiero po zielonej
   pełnej regresji.

Po akceptacji tego kontraktu G.1.7 jest gotowy dla
`increment_implementer`.
