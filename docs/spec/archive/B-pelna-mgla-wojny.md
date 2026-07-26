# B — Pełna mgła wojny — wersja 0.402

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost B bieżącej iteracji). Opis wdrożonych mechanik: `GAME.md`
> (aktualizuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** A.1 jest ukończony. Decyzje produktu, model
> informacji i granice B są zamknięte; C pozostaje zablokowany do ukończenia B.

## Cel (player-facing)

Wprowadzić pełną, drużynową mgłę wojny bez nieodkrytej mapy. Arena i jej stała
geometria są znane od początku, lecz aktualne informacje o przeciwnikach wynikają
wyłącznie z wizji zapewnianej przez własne encje i ograniczanej przez statyczne
occludery A.

Człowiek i bot korzystają z tego samego uczciwego modelu wiedzy. Ruchomy wróg
znika natychmiast po utracie wizji, struktury T1/T2 pozostawiają kontrolowaną
pamięć ostatniego rozpoznania, a Baza zachowuje publiczne HP bez ujawniania
modelu lub legalnego celu. Obserwator i jawny tryb deweloperski mają osobną,
wyraźnie oznaczoną wszechwiedzę.

## Zależności / warunki wejścia

- **A.1 — korekta topologii — jest `UKOŃCZONY` w wersji 0.401.** B konsumuje
  przywrócone trasy, korytarze, przejścia i wspólne statyczne occludery.
- Istniejący line-of-sight pozostaje autorytatywną regułą geometrii dla działań
  bojowych. B rozszerza go o drużynową wiedzę i widoczność, zamiast tworzyć drugi
  rozbieżny opis przeszkód.
- Istniejące snapshoty pola walki, minimapa, selekcja, targeting, boty i tryb
  obserwatora są punktami integracji. B filtruje informacje, ale nie zmienia
  ekonomii, statystyk ani strategii meczu.
- B musi zostać ukończony przed C — trzecią wieżą T3.

## Słownik stanów i perspektyw

- `VISIBLE` — obszar aktualnie widziany przez co najmniej jedno aktywne źródło
  wizji danej drużyny, z uwzględnieniem statycznych occluderów.
- `FOGGED` — znany teren poza bieżącą wizją drużyny. Jest przyciemniony, ale nie
  staje się nieodkryty.
- Nie istnieje stan `UNEXPLORED` ani trwała maska odkrywania terenu.
- **Perspektywa drużynowa** — własne pełne dane, obecnie widoczni przeciwnicy,
  prywatna pamięć T1/T2 oraz publiczne dane Baz.
- **Perspektywa omniscient** — aktualny, niefiltrowany stan wszystkich encji,
  drużyn i systemów strategicznych; dostępna tylko obserwatorowi `4 CPU`,
  obserwatorowi po eliminacji człowieka oraz przez jawny tryb DEV.

## Zakres IN

- Drużynowa maska `VISIBLE`/`FOGGED` dla świata i minimapy.
- Źródła wizji oraz `vision_range` jako jawne dane encji.
- Przycinanie promieni wizji przez statyczne occludery A.
- Filtrowanie wrogich jednostek, bohaterów, budynków, danych strategicznych,
  selekcji, targetingu, prezentacji świata, minimapy i wiedzy botów.
- Prywatna per drużyna pamięć ostatnio widzianego stanu T1/T2.
- Publiczne, aktualne HP Baz bez ujawniania ich modeli i legalności interakcji.
- Ruch w mgłę oraz bezpieczna interpretacja kliknięcia ukrytej encji jako
  rozkazu ruchu do terenu.
- Wzajemna widoczność źródła i celu przy rozpoczynaniu ofensywnej akcji, bez
  mechaniki `reveal on attack`.
- Omniscientny obserwator `4 CPU`, jawny przełącznik DEV oraz przejście człowieka
  do omniscientnej obserwacji po eliminacji jego drużyny.
- Zachowanie dostępu do pełnych `DEV TOOLS`, w tym tempa gry, podczas dalszej
  obserwacji po porażce.

## Zakres OUT

- `UNEXPLORED`, trwałe odkrywanie mapy i czarne, nieznane obszary.
- Stealth, niewidzialność, true sight, wardy, skanowanie, flary oraz czasowe
  ujawnienie po ataku.
- Last-known ghosty, dokładne markery ostatniej pozycji albo pamięć ruchomych
  jednostek i bohaterów.
- Pełna strategia botów wykorzystująca mgłę, blef, przewidywanie ruchu lub
  koordynację zwiadu — pozostaje w M.
- Zmiana statystyk, ekonomii, rozwoju, zasięgów ataków, zasięgów zdolności,
  zachowania fal albo zasad zwycięstwa.
- T3, inhibitory, `SuperMinion`, Ołtarz, sklepy, przedmioty, jungla i nowe
  elementy topologii.
- Multiplayer sieciowy oraz zabezpieczenia informacji dla zdalnych klientów.
- Finalny art pass mgły, dźwięku i oświetlenia; B wymaga czytelnej, funkcjonalnej
  prezentacji zgodnej ze skalowaniem 720p–4K.

## Źródła i geometria wizji

Wizję drużynie zapewniają wszystkie jej aktywne encje:

- żywy bohater;
- żywe jednostki liniowe;
- niezniszczone T1/T2;
- aktywna, niezniszczona Baza.

Martwy bohater, martwa jednostka, zniszczona wieża i wyeliminowana Baza nie
zapewniają wizji. Własne encje są zawsze widoczne i mają aktualne dane dla swojej
drużyny, niezależnie od sposobu prezentowania maski terenu.

Aktualna wizja drużyny jest sumą promieni jej źródeł. Każdy promień jest
przycinany przez te same statyczne ściany, grzbiety i masywne ruiny, których A
używa do line-of-sight. Obszar za pełnym occluderem pozostaje `FOGGED`, nawet gdy
jego odległość od źródła jest mniejsza niż `vision_range`. Otwarte przejście
przepuszcza wizję zgodnie z geometrią.

Widoczność jest liczona osobno dla każdej z czterech drużyn. Unia wizji jednej
drużyny nigdy nie jest przekazywana innej drużynie ani botowi przeciwnika.

## Dane i początkowe zasięgi wizji

`vision_range` jest niezależnym parametrem danych, a nie aliasem zasięgu ataku,
aggro lub zdolności:

| Źródło | Początkowy `vision_range` |
|---|---:|
| Piechur | 250 |
| Łucznik | 250 |
| Machina | 250 |
| Strażnik | 250 |
| Tkacz Burz | 250 |
| T1/T2 | 260 |
| Baza | 250 |

Każda definicja jednostki liniowej przechowuje własny parametr mimo początkowej
równości. Obaj bohaterowie również mają wartość w swoich definicjach, a budynki
w odpowiednich danych budynków. Przyszły balans może różnicować te wartości bez
zmiany modelu widoczności.

Wartości są w jednostkach projektowych i przechodzą przez istniejącą konwersję
`to_engine_units()`. Niedozwolony jest nowy hardkodowany współczynnik skali ani
wyprowadzanie wizji z aktualnego attack/detection range.

## Teren i prezentacja maski

- Cała statyczna geometria mapy — podłoże, ściany, grzbiety, przejścia, plac
  centralny i nieaktywne rezerwy — jest znana od początku.
- Teren `FOGGED` pozostaje renderowany, ale jest jednoznacznie przyciemniony.
- Nie występują czarne pola, sekwencja odkrywania ani pamięć wcześniej odwiedzonego
  terenu; zmienia się wyłącznie bieżąca maska `VISIBLE`/`FOGGED`.
- Granica wizji musi być czytelna w obu trybach kamery i na rozdzielczościach
  720p–4K. Dokładna miękkość oraz intensywność przyciemnienia są strojone
  prezentacyjnie bez zmiany reguł symulacji.
- Perspektywa omniscient nie stosuje maski ograniczającej informacje; może nadal
  opcjonalnie pokazywać diagnostyczny overlay zasięgów, ale nie ukrywa encji.

## Reguły informacji o encjach

### Własne encje

- Są zawsze widoczne dla swojej drużyny i przekazują aktualny stan.
- Ich HP, mana, poziom, cooldowny, rozwój i pozostałe prywatne dane nie są przez B
  ograniczane właścicielowi.

### Wrogie jednostki liniowe i bohaterowie

- Pojawiają się w świecie, minimapie, selekcji i snapshotach drużyny wyłącznie
  podczas `VISIBLE`.
- Po utracie wizji znikają natychmiast. Nie pozostaje model, sylwetka, ikona,
  last-known marker, pozycja, kierunek, HP ani inna aktualizowana informacja.
- Jeśli ruchomy przeciwnik był zaznaczony, fokus i panel danych są natychmiast
  czyszczone.
- Po ponownym wejściu pod wizję encja pojawia się z aktualnym stanem; nie odtwarza
  ruchu ani zmian, które zaszły poza wizją.

### Wrogie T1/T2

- Ich stałe pozycje i początkowy pełny stan są znane od początku meczu.
- Podczas `VISIBLE` pamięć danej drużyny aktualizuje model stanu, żywa/zniszczona
  oraz dokładne bieżące i maksymalne HP.
- Po utracie wizji pozostaje wyraźnie przygaszony model pamięci, ikona minimapy
  i ostatnio zaobserwowane HP. Dane są zamrożone.
- Obrażenia, zniszczenie, wskrzeszenie DEV ani cleanup po eliminacji Bazy nie
  aktualizują pamięci drużyny bez wizji i nie generują dla niej komunikatu
  zdradzającego zmianę.
- Ponowne rozpoznanie aktualizuje pamięć do rzeczywistego stanu. Rozpoznana
  zniszczona wieża pozostaje potem zapamiętana jako zniszczona.
- Zapamiętaną T1/T2 można zaznaczyć wyłącznie informacyjnie. Panel jednoznacznie
  oznacza stan jako ostatnio widziany i nieaktualizowany.
- Zapamiętana struktura nie jest legalnym celem ataku ani zdolności. PPM w jej
  pozycji jest rozkazem ruchu do terenu.

### Wroga Baza

- Dokładne bieżące i maksymalne HP każdej Bazy jest zawsze publiczne w globalnym
  stanie Baz. Pośrednie wywnioskowanie poziomu Budownictwa z maksimum HP jest
  świadomie akceptowane.
- Publiczne HP nie ujawnia modelu Bazy, ikony minimapy, jej obecności w selekcji
  ani legalnego celu.
- Model, minimapowa ikona, panel encji i możliwość interakcji istnieją dla wrogiej
  drużyny wyłącznie podczas jej bieżącej wizji oraz przy spełnieniu LOS.
- Po utracie wizji Baza nie pozostawia modelu pamięci ani zaznaczenia. Jej globalne
  HP nadal aktualizuje się bez ujawniania miejsca walki.
- Eliminacja Bazy i wynikający z niej stan drużyny są publiczne, ponieważ wpływają
  na regułę zakończenia meczu.

## Selekcja i rozkazy w mgłę

- Lewy klik nie może wybrać ukrytej jednostki, bohatera ani Bazy.
- Utrata wizji ruchomego zaznaczonego przeciwnika lub Bazy natychmiast czyści
  zaznaczenie. T1/T2 może przejść w opisany tryb nieinteraktywnej pamięci.
- PPM w `FOGGED`, także w miejscu faktycznie zajmowanym przez ukrytą encję, jest
  rozkazem ruchu do punktu terenu, nie rozkazem ataku.
- Próba użycia zdolności celowanej na ukrytej encji jest odrzucana bez many,
  cooldownu i zmiany aktywnego celu.
- Po drodze do `FOGGED` bohater zachowuje zwykłą nawigację. Jeżeli przeciwnik
  wejdzie pod wizję, dalsza reakcja wynika ze standardowych reguł sterowania i
  aggro, a nie z wcześniejszej wiedzy o ukrytej pozycji.

## Targeting, ataki i zdolności

Widoczność drużynowa i statyczny LOS są osobnymi, łącznymi warunkami legalności.
Sama obecność w promieniu wizji nie pozwala działać przez occluder, a sam otwarty
LOS nie ujawnia celu poza `vision_range`.

- Automatyczne aggro, ręczny targeting, utrzymanie celu, wieże, podstawowe ataki
  i wrogie zdolności celowane rozważają wyłącznie cele `VISIBLE` dla drużyny
  źródła.
- Ofensywna akcja może rozpocząć się tylko wtedy, gdy drużyna źródła widzi cel
  oraz drużyna celu widzi źródło. Zapobiega to legalnemu atakowi z niewidocznego
  źródła bez tworzenia czasowego ujawnienia.
- Wzajemna widoczność jest sprawdzana przy rozpoczęciu akcji. Poprawnie rozpoczęty
  atak lub cast może dokończyć się po późniejszej utracie wizji, zgodnie z
  istniejącymi regułami śmierci, zasięgu, przerwania i LOS.
- Atak nie nadaje źródłu osobnego statusu reveal i nie przedłuża jego widoczności.
- Utrata wizji przed rozpoczęciem akcji odrzuca ją bez kosztu zasobów i cooldownu.

`ChainLightning` zachowuje cast range **500**. Pełny nominalny dystans jest
legalny tylko wtedy, gdy jakaś aktywna encja drużyny celu zapewnia wizję Tkacza
Burz. Niewidoczny dla drużyny celu Tkacz nie może rozpocząć castu, nawet jeżeli
sam widzi pierwszy cel przez wizję sojusznika. Odrzucenie nie zużywa many ani
cooldownu.

Pierwszy cel `ChainLightning` musi być widoczny dla drużyny rzucającego i mieć
legalny LOS. Każdy kolejny kandydat skoku również musi być aktualnie widoczny dla
drużyny rzucającego oraz mieć dotychczas wymagany LOS od poprzedniego trafionego
celu. Raz poprawnie rozpoczęty łańcuch nie tworzy reveal i nie udostępnia botowi
pozycji innych ukrytych przeciwników.

`HolyLight` zachowuje obecne legalne cele i LOS. Własne jednostki są zawsze
widoczne swojej drużynie, więc B nie dodaje do niego nowego kosztu informacyjnego.

## Ukryta walka i brak przecieków prezentacyjnych

- Drużyna nie otrzymuje tracerów, efektów, tekstów obrażeń, wskaźników, markerów
  ani komunikatów, które ujawniałyby pozycję całkowicie ukrytego źródła lub celu.
- Jeżeli własna encja otrzymuje legalnie rozpoczęte obrażenia po utracie wizji
  źródła, jej autorytatywne HP pozostaje aktualne, ale prezentacja nie rysuje
  linii prowadzącej do ukrytej pozycji.
- Zniszczenie T1/T2 poza wizją nie generuje globalnego komunikatu dla drużyny,
  która go nie widziała. Drużyny mają niezależną wiedzę o tym samym zdarzeniu.
- Publiczne HP i eliminacja Bazy są jedynym wyjątkiem dla zdarzeń struktur poza
  wizją. Nie pokazują jednak miejsca atakujących ani efektów walki.
- DEV omniscience oraz omniscientny obserwator widzą pełną prezentację zdarzeń.

## Minimapa i HUD

### Perspektywa drużynowa

- Maska minimapy odpowiada tej samej wizji co świat.
- Własne encje są zawsze pokazane.
- Wrogie jednostki i bohaterowie są pokazani wyłącznie podczas `VISIBLE` i nie
  zostawiają last-known markerów.
- T1/T2 używają prywatnej ikony ostatnio widzianego stanu.
- Wroga Baza ma ikonę wyłącznie podczas `VISIBLE`; publiczne HP pozostaje w
  globalnym stanie Baz poza minimapą.
- Panel widocznej wrogiej encji może pokazywać aktualne HP/max HP, manę, poziom
  oraz wynikowe statystyki bojowe. Pośrednie rozpoznanie skutków rozwoju jest
  dozwolone.
- Panel zapamiętanej T1/T2 wyraźnie rozróżnia stan ostatnio widziany od danych
  aktualnych i nie oferuje akcji bojowej.

### Prywatność strategiczna

Dla zwykłej perspektywy przeciwnika ukryte pozostają:

- poziomy Ataku, Pancerza i Budownictwa;
- odblokowania typów jednostek;
- plan i obsada produkcji fal;
- portfel, przychód i decyzje zakupowe;
- prywatne cooldowny, plany i dane botów nieobserwowalne przez widoczną encję.

Widoczna faktycznie utworzona jednostka ujawnia własny typ i aktualne statystyki.
Pełne strategiczne dane wszystkich drużyn są dostępne wyłącznie w perspektywie
omniscient.

## Boty i uczciwa wiedza

- Każdy bot otrzymuje perspektywę swojej drużyny przez ten sam filtr widoczności,
  pamięci struktur i prywatności strategicznej co człowiek.
- Bot zna pełny stan własnej drużyny, obecnie widocznych przeciwników, publiczne
  HP Baz oraz ostatnio rozpoznany stan T1/T2.
- Po utracie wizji jednostki lub bohatera bot natychmiast usuwa jego pozycję, HP
  i referencję celu. Nie otrzymuje dokładnego last-known markera i wraca do
  zwykłego planera.
- Bot może wykorzystywać pamięć statycznej T1/T2 do wyboru znanej otwartej linii,
  ale nie może wydać ataku na zapamiętaną strukturę przed odzyskaniem wizji.
- Bot nie zna prywatnego rozwoju, ekonomii, odblokowań ani produkcji przeciwnika.
- Snapshot omniscient obserwatora nigdy nie jest współdzielony z kontrolerami
  botów.
- B nie dodaje zaawansowanej strategii zwiadu ani przewidywania ruchu.

## Obserwator, DEV i eliminacja człowieka

### Obserwator `4 CPU`

- Użytkownik jest omniscient: widzi wszystkie encje, aktualne dane, rozwój,
  ekonomię, świat i minimapę bez filtracji drużynowej.
- Omniscience jest wyłącznie warstwą obserwatora. Każdy z czterech botów nadal
  korzysta z własnej drużynowej perspektywy.

### Jawny tryb DEV

- `DEV TOOLS` otrzymuje osobny przełącznik omniscience, domyślnie wyłączony w
  meczu z człowiekiem.
- Aktywna omniscience ma stały, czytelny wskaźnik i nie może zostać włączona przez
  samo otwarcie menu DEV.
- Przełącznik daje pełny świat, minimapę, selekcję i strategiczne dane wszystkich
  drużyn, ale nie zmienia wiedzy ani decyzji botów.
- Istniejąca polityka widoczności całego menu DEV pozostaje bez zmian; B określa
  zachowanie przełącznika, gdy narzędzia są dostępne.

### Obserwacja po eliminacji drużyny człowieka

Jeżeli Baza drużyny człowieka zostanie wyeliminowana, a mecz innych drużyn nadal
trwa:

- użytkownik automatycznie przechodzi do perspektywy omniscientnego obserwatora;
- sterowanie bohaterem, zakupy, rozwój i inne zwykłe intencje drużyny pozostają
  wyłączone;
- kamera, minimapa, selekcja, pauza, diagnostyka i całe dostępne `DEV TOOLS`
  pozostają aktywne;
- w szczególności nadal można zmieniać tempo gry oraz wykonywać legalne komendy
  deweloperskie;
- komenda wymagająca nieistniejącego lub nielegalnego celu jest odrzucana przez
  dotychczasową walidację, bez zamykania narzędzi;
- przejście nie zatrzymuje symulacji, botów ani zegarów i trwa do końcowego wyniku.

Rewanż i nowy mecz resetują perspektywę, maski oraz pamięć struktur. Mecz z
człowiekiem ponownie zaczyna bez omniscience DEV, a `4 CPU` jako omniscientny
obserwator.

## Seam architektoniczny

B jest przekrojowe i nie może rozlać warunków widoczności po aktorach oraz
hotspotach:

- Dedykowany serwis (np. `TeamVisibilityService`) posiada źródła, maski per
  drużyna, zapytania `is_visible_to_team()` i integrację z occluderami A.
- Prywatna pamięć budynków per drużyna jest osobnym stanem informacyjnym (np.
  `LastKnownBuildingState`), bez przechowywania żywej referencji jako źródła
  aktualnych danych poza wizją.
- Jeden builder tworzy filtrowany snapshot dla wskazanej perspektywy drużynowej.
  Osobny, jawny tryb budowy snapshotu obsługuje obserwatora/DEV; bot nie może
  przypadkiem dostać tego wariantu.
- Targeting i walidacja akcji zależą od wąskiego kontraktu widoczności oraz
  istniejącego kontraktu LOS. Nie powstają lokalne, rozbieżne raycasty i flagi.
- Świat, minimapa, HUD i efekty czytają snapshot oraz emitują intencje; nie pytają
  aktorów o ukryty stan i nie mutują symulacji.
- `vision_range` żyje w definicjach źródeł. Nie dodaje się kolejnych getterów
  fasady `MatchConfig`; potrzebne dane są wstrzykiwane do serwisu wąskim API.
- `match.gd` ogranicza się do kompozycji serwisu, pamięci i builderów snapshotów.
  `match_hud.gd`, `player_hero.gd` i `footman.gd` nie otrzymują nowej logiki
  biznesowej mgły.
- Przejście po eliminacji człowieka jest zmianą perspektywy prezentacji i praw
  wejścia, nie przekazaniem botom ani wyeliminowanej drużynie pełnych danych.

## Kryterium akceptacji (testy punktowe + F5)

### Wizja i geometria

- Każde źródło używa zakontraktowanego `vision_range`; trzy typy jednostek mają
  początkowo 250 z osobnymi polami danych.
- Unia kilku źródeł poprawnie rozszerza wizję jednej drużyny i nie rozszerza
  wiedzy przeciwnika.
- Pełny occluder blokuje wizję, a otwarte przejście ją przepuszcza. Wynik świata,
  minimapy, targetingu i snapshotu jest zgodny.
- Śmierć lub zniszczenie źródła usuwa jego wkład; odrodzony bohater i nowa fala
  ponownie zapewniają wizję zgodnie ze swoimi danymi.
- Własne encje pozostają aktualne i widoczne.

### Encje, pamięć i prywatność

- Ruchomy przeciwnik znika natychmiast ze świata, minimapy, selekcji i snapshotu
  bez ghosta; ponowne rozpoznanie pokazuje wyłącznie aktualny stan.
- Cztery drużyny utrzymują niezależną pamięć tej samej T1/T2.
- Damage, zniszczenie i cleanup T1/T2 poza wizją nie aktualizują pamięci ani nie
  wysyłają przeciekającego komunikatu; ponowne rozpoznanie aktualizuje stan.
- Zapamiętana T1/T2 jest czytelnie oznaczona, informacyjnie zaznaczalna i
  nielegalna jako cel.
- HP/max HP Bazy aktualizuje się publicznie, ale jej model, minimapowa ikona,
  zaznaczenie i legalność celu nadal zależą od bieżącej wizji oraz LOS.
- Zwykły snapshot i HUD nie ujawniają ekonomii, rozwoju, odblokowań ani produkcji
  przeciwnika; widoczna encja zachowuje pełne bieżące dane bojowe.

### Rozkazy i walka

- PPM w ukrytą encję lub zapamiętaną strukturę wydaje ruch do terenu, nie atak.
- Automatyczne i ręczne cele znikają po utracie wizji zgodnie z regułami typu
  encji; odrzucona akcja nie zużywa zasobów ani cooldownu.
- Podstawowy atak, wieża i `ChainLightning` nie rozpoczynają działania, jeśli
  źródło jest niewidoczne dla drużyny celu.
- Poprawnie rozpoczęta akcja może się rozliczyć po późniejszej utracie wizji bez
  utworzenia reveal i bez efektu zdradzającego ukrytą pozycję.
- `ChainLightning` zachowuje range 500, wymaga wzajemnej widoczności przy castcie,
  a każdy skok wybiera tylko aktualnie widocznego i legalnego przez LOS kandydata.
- `HolyLight`, wieże, aggro i ręczne rozkazy zachowują dotychczasowe koszty,
  zakresy i reguły inne niż nowa widoczność.

### Boty, obserwator i DEV

- Bot widzi dokładnie filtrowaną perspektywę swojej drużyny, traci ruchomy cel bez
  pamięci pozycji i może korzystać wyłącznie z pamięci statycznych struktur.
- Obserwator `4 CPU` widzi wszystko, podczas gdy każdy bot nadal ma prywatną
  perspektywę.
- DEV omniscience jest domyślnie wyłączona w meczu człowieka, ma stały wskaźnik i
  nie zmienia snapshotów botów.
- Po eliminacji człowieka kamera, minimapa, selekcja, pauza i pełne `DEV TOOLS`
  pozostają dostępne; zmiana prędkości działa do końca meczu.
- Zwykłe akcje bohatera i ekonomii wyeliminowanej drużyny pozostają odrzucone.
- Rewanż usuwa stare maski, pamięć struktur i automatyczną perspektywę po porażce.

### Walidacja końcowa

- Implementer uruchamia skupione testy widoczności, occluderów, filtrowania
  snapshotów, pamięci T1/T2, publicznego HP Bazy, targetingu, minimapy, botów,
  obserwatora oraz praw wejścia po eliminacji.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz ręczny
  smoke F5:
  **menu główne → przygotowanie → start → wejście i wyjście przeciwników z wizji
  przy otwartym terenie i occluderze → ruch w FOGGED → damage T1/T2 pod wizją i
  poza nią → ponowne rozpoznanie → próba ataku i `ChainLightning` z widocznego
  oraz ukrytego źródła → eliminacja drużyny człowieka → dalsza omniscientna
  obserwacja i zmiana tempa w DEV TOOLS → końcowy wynik → rewanż**.
- Osobny przebieg `4 CPU` potwierdza pełny widok obserwatora i brak przecieku tej
  wiedzy do decyzji botów.
- Prezentacja `VISIBLE`/`FOGGED` jest czytelna w obu trybach kamery od 720p do 4K.

## Wersjonowanie

- `config/version` = **0.402** — ustawia agent dev przy wdrożeniu B, poza lane
  plan-keepera.
