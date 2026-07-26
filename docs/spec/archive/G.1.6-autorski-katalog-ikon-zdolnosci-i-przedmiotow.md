# G.1.6 — Autorski katalog ikon zdolności i przedmiotów

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.5 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. G.1.7 pozostaje `ZABLOKOWANY` do ukończenia G.1.6.

## Cel

Obecny build otrzymuje kompletny, autorski katalog ikon dla wszystkich ośmiu
zdolności dwóch grywalnych bohaterów oraz trzynastu przedmiotów sklepu.
Grafiki są spójne stylistycznie, jednoznaczne przy małym rozmiarze i gotowe do
użycia przez G.1.7 bez generowania braków, tekstowych zastępników ani
produkcyjnych placeholderów.

G.1.6 tworzy finalne bitmapy i jedno małe, data-only mapowanie stabilnego
`ability_id` / `item_id` na `Texture2D`. Nie przebudowuje jeszcze przycisków,
slotów, tooltipów ani layoutu HUD-u.

## Zależności, warunki wejścia i niezmienniki

- G.1.5 jest `UKOŃCZONY`; bieżące `ability_id`, `item_id` oraz nazwy PL/EN są
  stabilnym kontekstem katalogu i nie są zmieniane.
- Przyrost nie zmienia gameplayu, liczb, ekonomii, tempa, zdolności, botów ani
  uczciwości, dlatego nie wymaga werdyktu `balance_analyst`.
- Źródłem inwentarza zdolności są wyłącznie loadouty bohaterów osiągalne z
  produkcyjnego `HeroCatalog`: dwa zestawy Q/W/E/R, razem osiem unikalnych
  `ability_id`.
- Źródłem inwentarza przedmiotów jest produkcyjny `ItemCatalog`: dokładnie
  trzynaście unikalnych `item_id`.
- Legacy `resources/abilities/holy_light.tres` nie tworzy dziewiątej ikony:
  nie jest osobnym wpisem aktywnego loadoutu i używa tego samego kanonicznego
  `ability_id` co Święte Światło Strażnika.
- ID, a nie nazwa PL/EN, jest tożsamością grafiki. Zmiana locale nie wybiera
  innego pliku, nie zmienia mapowania i nie powoduje ponownego importu.
- Katalog nie może zawierać locale, tekstu wyświetlanego, opisu, Q/W/E/R,
  poziomu, rangi, ceny, cooldownu, charges ani stanu dostępności.

## Jawny inwentarz — zdolności

Nazwy EN/PL służą wyłącznie jako kontekst autorski. Nie trafiają do nazw plików,
obrazu ani manifestu.

| Slot | Stabilny `ability_id` | Nazwa EN / PL | Prosty motyw wizualny |
|---|---|---|---|
| Q | `ability_vanguard_q_holy_light` | Holy Light / Święte Światło | Otwarta srebrna rękawica podtrzymująca biało-złotą kulę leczniczego światła; pojedyncze zielone iskry i ciemne tło kaplicy bez znaków religijnych. |
| W | `ability_vanguard_w_oath_shield` | Oath Shield / Tarcza Przysięgi | Masywna błękitnostalowa tarcza opasana jednym świecącym złotym pierścieniem przysięgi; mocna jasna krawędź na granatowym tle. |
| E | `ability_vanguard_e_steadfast_formation` | Steadfast Formation / Szyk Niezłomnych | Trzy zachodzące na siebie tarcze ustawione w zwartym klinie, z pionowym bursztynowym blaskiem aury; bez liter i herbów. |
| R | `ability_vanguard_r_repulsion_seal` | Repulsion Seal / Pieczęć Odparcia | Autorski geometryczny krąg pieczęci na kamiennej płycie, z koncentryczną falą odrzutu i kilkoma unoszonymi odłamkami; żadnych czytelnych run. |
| Q | `ability_storm_weaver_q_chain_lightning` | Chain Lightning / Piorun Łańcuchowy | Jedna jasna biało-błękitna błyskawica rozgałęziająca się kolejno między trzema ciemnymi przewodzącymi kryształami. |
| W | `ability_storm_weaver_w_polarity_knot` | Polarity Knot / Węzeł Polaryzacji | Dwie przeciwne wstęgi energii — turkusowa i purpurowa — zaciśnięte w świetlny węzeł wokół matowego metalowego pierścienia. |
| E | `ability_storm_weaver_e_tempest_stride` | Tempest Stride / Krok Nawałnicy | Opancerzona stopa stawiająca dynamiczny krok na ukośnym śladzie błyskawicy, z zawiniętym podmuchem wiatru i czytelnym kierunkiem ruchu. |
| R | `ability_storm_weaver_r_tempest_envoy` | Tempest Envoy / Wysłannik Nawałnicy | Mały, całkowicie autorski bezimienny konstrukt burzy z jasnym rdzeniem, wyłaniający się z pojedynczego wiru chmur; bez podobieństwa do istniejącej postaci z innej marki. |

## Jawny inwentarz — przedmioty

| Stabilny `item_id` | Nazwa EN / PL | Prosty motyw wizualny |
|---|---|---|
| `trifold_signet` | Trifold Signet / Sygnet Trzech Dróg | Złoty sygnet z jednym okrągłym polem podzielonym na trzy zakrzywione inkrustacje: karmazynową, zieloną i błękitną; bez układu trzech osobnych trójkątów. |
| `heartstone_charm` | Heartstone Charm / Kamień Żywotności | Surowy, rubinowy kamień o organicznym sercowatym obrysie, osadzony w prostym żelaznym amulecie i rozświetlony od środka. |
| `roadstep_boots` | Roadstep Boots / Trzewiki Gościńca | Para znoszonych skórzanych trzewików w ujęciu trzy czwarte, z jednym zakręcającym śladem pyłu sugerującym szybki marsz. |
| `guard_loop` | Guard Loop / Obręcz Strażnicza | Gruba stalowa obręcz typu torc z małym, gładkim zapięciem przypominającym tarczę; jasny rim light odcina ją od ciemnego tła. |
| `quickgrip_gloves` | Quickgrip Gloves / Rękawice Szermierza | Jedna dopasowana skórzana rękawica zaciskająca się na prostej rękojeści, z krótkim ukośnym śladem ruchu; bez postaci i herbu. |
| `mind_prism` | Mind Prism / Pryzmat Skupienia | Pojedynczy fioletowo-turkusowy pryzmat unoszący się nad ciemnym piedestałem, skupiający kilka promieni w jeden jasny punkt. |
| `war_spike` | War Spike / Kolec Wojenny | Ciężki, niesymetryczny żelazny kolec ułożony po przekątnej nad czerwonym płótnem, z kilkoma pomarańczowymi iskrami. |
| `crimson_vial` | Crimson Vial / Karmazynowa Fiolka | Niska, okrągła fiolka z gęstym karmazynowym płynem i jasnym korkiem; jeden ciepły refleks, bez etykiety. |
| `azure_vial` | Azure Vial / Lazurowa Fiolka | Wysoka, kanciasta fiolka z wirującym lazurowym płynem i metalowym zamknięciem; sylwetka wyraźnie inna niż fiolki HP. |
| `aegis_draught` | Aegis Draught / Napar Bezkresu | Pękata złocista butelka zamknięta w prostej stalowej klatce ochronnej, z biało-złotą barierą otaczającą naczynie. |
| `veil_flask` | Veil Flask / Flakon Zasłony | Smukły flakon z ciemnofioletowym dymem, którego jedna półprzezroczysta wstęga zasłania część naczynia; tło pozostaje pełne i nieprzezroczyste. |
| `field_mending_scroll` | Field Mending Scroll / Zwój Polowego Opatrunku | Rozwinięty pergamin bez pisma, przewiązany zieloną taśmą, z igłą i jedną świecącą nicią układającą się w łagodny łuk. |
| `revelation_powder` | Revelation Powder / Proszek Ujawnienia | Otwarty mosiężny pojemnik rozsypujący jasny pył; drobiny tworzą abstrakcyjny świetlny zarys oka, bez liter i znaku marki. |

## Kontrakt plastyczny

### Oryginalność i bezpieczna inspiracja

- Każda ikona jest nowym, autorskim obrazem. Inspiracją jest wyłącznie ogólny
  język klasycznych fantasy RTS/MOBA: ręcznie malowana faktura, mocna
  sylwetka, dramatyczne światło i wysoki kontrast.
- Nie kopiujemy ani nie odtwarzamy assetów, postaci, symboli, logotypów,
  emblematów, ram, palet połączonych z konkretną kompozycją ani rozpoznawalnych
  układów z Warcraft, World of Warcraft lub innej marki.
- Prompty generacyjne nie proszą o styl konkretnego żyjącego artysty ani
  konkretnej franczyzy. Nie używają cudzej grafiki jako referencji.
- Na ikonie nie ma tekstu, liter, cyfr, znaków Q/W/E/R, nazw, czytelnych run,
  logotypów, znaków towarowych ani podpisu/watermarku.

### Rozmiar, format i dostarczenie

- Robocze źródło generacyjne: dokładnie **1024×1024 px**, kwadrat, sRGB.
- Finalny asset runtime: dokładnie **512×512 px**, 8-bit PNG, sRGB,
  przeskalowany filtrem wysokiej jakości z roboczego źródła.
- Do repo trafiają wyłącznie finalne pliki 512×512. Robocze źródła 1024×1024
  są przejściowym materiałem generacyjnym poza runtime i nie tworzą drugiego
  katalogu produkcyjnego.
- Tło wypełnia cały kwadrat. Przezroczystość nie jest potrzebna: dozwolone jest
  RGB albo RGBA wyłącznie z alfą 255 dla każdego piksela.
- PNG pozostaje bezstratny. Godot importuje każdy plik jako `Texture2D`; import
  nie zgłasza błędu, nie zmienia wymiarów i nie wymaga ręcznie utrzymywanego
  pliku `.import`.

### Kompozycja, kontrast i obwódka

- Jeden główny motyw zajmuje około 65–80% kadru i ma czytelną sylwetkę w ujęciu
  z przodu lub trzy czwarte. Maksymalnie dwa proste akcenty wspierają motyw;
  unikamy drobnego tła, tłumu i scen narracyjnych.
- Wspólna rodzina: malarskie fantasy, lekko fakturowane pociągnięcia, ciemne
  nasycone tło, skupione światło z górnego lewego kierunku i mocny rim light.
- Główny obiekt musi odcinać się jasnością od tła także w skali szarości.
  Znaczenie nie może zależeć wyłącznie od barwy; podobne przedmioty, zwłaszcza
  dwie fiolki, mają różne sylwetki.
- Wewnętrzna malarska separacja motywu odpowiada co najmniej około 6 px
  ciemnej obwódki albo jasnego rim light przy 512 px. Zewnętrzne 16–24 px może
  tworzyć delikatną ciemną winietę chroniącą czytelność przy krawędzi.
- Nie wypalamy w bitmapę twardej ramki slotu, koloru rzadkości, cooldownu,
  charges, klawisza ani stanu hover/disabled. Ramy i overlaye należą do G.1.7.
- Każdy motyw pozostaje rozpoznawalny i różny od pozostałych przy podglądzie
  **64×64 px** oraz **36×36 px**.

## Ścieżki i nazewnictwo

Finalne pliki mają wyłącznie deterministyczne ścieżki oparte na stabilnym ID:

```text
res://assets/ui/icons/abilities/<ability_id>.png
res://assets/ui/icons/items/<item_id>.png
```

Katalog zawiera więc dokładnie osiem plików w `abilities/` i trzynaście w
`items/`. Nazwy są lowercase ASCII, identyczne z ID, bez prefiksu locale,
wariantu rozdzielczości, numeru wersji, spacji lub ręcznego aliasu. Nie ma
plików dodatkowych, duplikatów, `.DS_Store`, contact sheet ani placeholderów
w katalogach runtime.

## Data-only manifest dla G.1.7

Powstaje jeden mały `UiIconCatalog`:

- skrypt czystego `Resource`: `scripts/data/ui_icon_catalog.gd`;
- instancja: `resources/ui/ui_icon_catalog.tres`;
- `ability_icons: Dictionary[StringName, Texture2D]` — dokładnie 8 wpisów;
- `item_icons: Dictionary[StringName, Texture2D]` — dokładnie 13 wpisów;
- opcjonalne wąskie odczyty `get_ability_icon()` i `get_item_icon()`;
- zero zależności od `Match`, aktora, snapshotu, locale, `UiText`, sceny HUD
  albo stanu gameplay.

Manifest jest jedynym katalogiem obrazów przekazywanym do G.1.7. Ścieżka
każdego `Texture2D` musi odpowiadać jego kluczowi według reguły powyżej.
Brak wpisu lub `null` jest błędem kompletności, nie sygnałem do pokazania
litery, nazwy, znaku zapytania, jednolitego koloru, legacy SVG albo innego
produkcyjnego fallbacku. Rzeczywiście nieznane ID może zwrócić `null` do
diagnostyki, ale żaden znany wpis bieżącego buildu nie może trafić tą drogą.

G.1.6 nie podłącza manifestu do obecnego HUD-u. Istniejący
`assets/ui/abilities/steadfast_formation.svg` nie jest częścią nowego katalogu
i nie może być wpisem manifestu; jego ewentualne usunięcie po migracji
konsumenta należy do G.1.7.

## Wytworzenie assetów przez głównego agenta

- Główny agent generuje grafiki wbudowanym `imagegen`, po jednej finalnej
  kompozycji na stabilne ID, używając wspólnego kontraktu plastycznego i motywu
  z tabeli.
- Każdy wynik jest sprawdzany przed przeniesieniem. Artefakt z tekstem,
  watermarkiem, znakiem marki, nieczytelną sylwetką, przezroczystym tłem lub
  zbyt bliskim podobieństwem do rozpoznawalnej cudzej kompozycji jest
  odrzucany i generowany ponownie.
- Główny agent skaluje zaakceptowane źródło do 512×512 i przenosi finalny PNG
  do deterministycznej ścieżki w workspace. Implementer nie zastępuje
  brakującej grafiki proceduralnym obrazem, literą ani tymczasowym SVG.

## Zakres IN

- 21 finalnych, autorskich i nieprzezroczystych ikon PNG: 8 zdolności oraz
  13 przedmiotów z jawnego inwentarza.
- Deterministyczne foldery i nazwy po stabilnych ID.
- Jeden data-only `UiIconCatalog` mapujący wszystkie i tylko obecne ID na
  finalne `Texture2D`.
- Skupiony test automatyczny kompletności, formatów, wymiarów, importu,
  ścieżek i braku duplikatów.
- Ręczny przegląd contact sheet przy docelowych małych rozmiarach.

## Zakres OUT

- Podłączanie ikon do paska Q/W/E/R, sklepu, ekwipunku, aktywnych efektów,
  setupu, minimapy lub jakiegokolwiek innego widżetu — G.1.7.
- Przebudowa slotów, tooltipów, layoutu, fokusu, hover, disabled, cooldownu,
  charges, rangi, klawiszy, ram i overlayów — G.1.7.
- Zmiana `AbilityDefinition`, `ItemDefinition`, snapshotów, view modeli,
  command stream, lokalizacji, nazw, opisów albo stabilnych ID w celu
  przenoszenia tekstury przez runtime.
- Ikony bohaterów, drużyn, jednostek, budynków, ulepszeń, efektów niezwiązanych
  z ośmioma zdolnościami oraz przyszłych przedmiotów rare/epic.
- Warianty locale, warianty skórki, animowane ikony, atlas, sprite sheet,
  edytor katalogu, generator runtime i zewnętrzna zależność graficzna.
- Nowa logika w `match.gd`, `match_hud.gd`, `match_config.gd` lub dowolnym
  hotspotcie architektury.
- Edycje `.kiro/**`, `.codex/**`, `.agents/**`, `.DS_Store`, `GAME.md`,
  archiwalnych speców albo niepowiązanych assetów.

## Seamy i ryzyko sprzężenia

Największym ryzykiem jest rozlanie tekstur do domeny gameplay lub duplikowanie
mapowań w każdym panelu. `UiIconCatalog` utrzymuje jedną wąską granicę:
prezentacja w G.1.7 rozwiąże stabilne ID do tekstury, natomiast runtime nadal
przenosi wyłącznie ID. Nie dodajemy metod-fasad do `MatchConfig` ani `Match`,
nie skanujemy systemu plików w klatce i nie budujemy ścieżek dynamicznym
`load()` w panelach.

Drugim ryzykiem jest rozjazd katalogu wraz z nową zawartością. Test porównuje
manifest z rzeczywistym produkcyjnym `HeroCatalog` i `ItemCatalog`, dzięki
czemu nowy bohater, zdolność lub przedmiot wymusi jawne dostarczenie ikony,
zamiast cichego placeholdera.

## Testy punktowe

Nowy `TestId` `ui_icon_catalog`, dopisany do `tests/test_manifest.json`,
sprawdza co najmniej:

1. produkcyjny `HeroCatalog` udostępnia dokładnie 8 osiągalnych, niepustych
   i unikalnych `ability_id`, a ich zbiór jest identyczny ze zbiorem kluczy
   `ability_icons`;
2. produkcyjny `ItemCatalog` udostępnia dokładnie 13 niepustych i unikalnych
   `item_id`, a ich zbiór jest identyczny ze zbiorem kluczy `item_icons`;
3. manifest nie zawiera brakujących, dodatkowych ani zduplikowanych ID oraz
   nie liczy legacy `holy_light.tres` jako osobnej zdolności;
4. każda wartość jest niepustym `Texture2D`, ładuje się bez błędu i wskazuje
   dokładnie oczekiwaną ścieżkę `<id>.png`;
5. oba foldery runtime zawierają wyłącznie 21 oczekiwanych PNG — bez aliasów,
   wariantów locale, placeholderów, contact sheet, `.DS_Store` i plików
   o innej nazwie;
6. każdy finalny obraz ma format PNG, dokładnie 512×512 px, RGB albo RGBA
   z pełną alfą 255 oraz importowany rozmiar 512×512;
7. `UiIconCatalog` nie ma pola locale ani tekstowego fallbacku i nie zależy od
   runtime meczu.

Ponieważ nowy `class_name` musi zostać zaimportowany przed regresją, implementer
najpierw wykonuje skan importu Godota, a następnie uruchamia dokładnie:

```text
ui_icon_catalog,
hero_catalog_preview,
base_shop_catalog
```

Pełna regresja headless i smoke F5 pozostają krokiem użytkownika po zielonych
testach punktowych.

## Ręczne QA i contact sheet

Po wygenerowaniu finalnych plików główny agent tworzy poza katalogami runtime
tymczasowy contact sheet w dwóch sekcjach:

1. zdolności w kolejności bohaterów z `HeroCatalog`, a wewnątrz Q/W/E/R;
2. przedmioty w kolejności `ItemCatalog`.

Każda pozycja pokazuje finalny obraz w 128×128 oraz osobne podglądy 64×64
i 36×36. Podpis z ID może leżeć obok kafelka QA, ale nie może być częścią
samego assetu. Contact sheet nie trafia do manifestu ani produkcyjnych folderów.

Ręczny przegląd potwierdza dla wszystkich 21 pozycji:

- zgodność z motywem tabeli i brak pomylenia dwóch ikon;
- czytelną główną sylwetkę przy 64×64 oraz 36×36;
- rozróżnialność także po spojrzeniu na wersję w skali szarości;
- brak tekstu, watermarku, logo, znaku towarowego i rozpoznawalnej cudzej
  kompozycji;
- wspólną malarską jakość, kierunek światła, kontrast i pełne kwadratowe tło;
- brak obciętego motywu, przypadkowej przezroczystości i wypalonej ramki UI.

Nieczytelna lub niespójna pozycja jest poprawiana indywidualnie; akceptacja
większości arkusza nie zwalnia brakującej ikony z kryteriów.

## Kryteria akceptacji

1. W workspace istnieje dokładnie 21 finalnych ikon: 8 dla aktywnych
   `ability_id` i 13 dla produkcyjnych `item_id`.
2. Zbiory ID z aktywnych katalogów danych, manifestu i nazw plików są równe
   1:1; nie ma braków, dodatków, aliasów ani duplikatów.
3. Każdy finalny plik jest nieprzezroczystym PNG 512×512, poprawnie importuje
   się jako `Texture2D` i ma deterministyczną ścieżkę po stabilnym ID.
4. Każda ikona spełnia przypisany motyw, pozostaje rozpoznawalna w 64×64 oraz
   36×36 i jest odróżnialna kształtem, nie wyłącznie kolorem.
5. Wszystkie grafiki tworzą spójny, ręcznie malowany katalog fantasy RTS/MOBA,
   bez tekstu, watermarków, znaków towarowych, cudzych postaci, symboli,
   assetów i rozpoznawalnych kompozycji.
6. Bitmapy mają pełne tło, czytelny kontrast i malarską separację motywu, ale
   nie zawierają wypalonej ramki, cooldownu, charges, rangi ani stanu UI.
7. `UiIconCatalog` zawiera wyłącznie dwa mapowania ID → `Texture2D`, nie zna
   locale, tekstu, gameplayu ani HUD-u i nie oferuje produkcyjnego fallbacku.
8. G.1.6 nie zmienia slotów, tooltipów, layoutu, scen HUD, snapshotów,
   `AbilityDefinition`, `ItemDefinition`, gameplayu ani zachowania botów.
9. Contact sheet wszystkich 21 ikon przechodzi ręczny przegląd bez pozycji
   tymczasowych lub warunkowo zaakceptowanych.
10. `ui_icon_catalog`, `hero_catalog_preview` i `base_shop_catalog` są zielone
    bez osłabienia istniejącego pokrycia.
11. Diff nie zawiera zmian w `GAME.md`, `.kiro/**`, `.codex/**`, `.agents/**`,
    `.DS_Store`, scenach, hotspotach ani niepowiązanych plikach.
12. Ręczny smoke F5 nie wykazuje błędów importu ani regresji pełnej ścieżki
    aplikacji.

## Ręczny smoke F5

Po zielonych testach punktowych i akceptacji contact sheet użytkownik uruchamia
`main.tscn` oraz przechodzi:

**menu główne → przygotowanie → start → mecz → wynik → Zagraj ponownie →
wynik → Powrót do menu**.

Należy potwierdzić brak błędów importu, brak brakujących zasobów, poprawny start
PL i EN oraz niezmienione działanie wyboru bohatera, Q/W/E/R, sklepu,
ekwipunku, aktywnych efektów i przebiegu meczu. Brak nowych ikon w slotach
Q/W/E/R oraz przedmiotów nie jest błędem G.1.6 — ich widoczne podłączenie jest
zakresem G.1.7.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

1. uruchamia skan importu oraz trzy wskazane testy punktowe;
2. przekazuje użytkownikowi contact sheet, pełną regresję i ręczny F5;
3. destyluje wdrożony katalog do `docs/GAME.md`;
4. zmienia wyłącznie status G.1.6 w `docs/ROADMAP.md` na `UKOŃCZONY`;
5. archiwizuje ten plik do `docs/spec/archive/`;
6. pozostawia G.1.7 `ZABLOKOWANY` do osobnej, wyraźnej promocji.

Po akceptacji tego kontraktu G.1.6 jest gotowy dla
`increment_implementer`; główny agent dostarcza finalne assety przez wbudowany
`imagegen`, a implementer utrwala manifest i walidację bez wyjścia poza zakres.
