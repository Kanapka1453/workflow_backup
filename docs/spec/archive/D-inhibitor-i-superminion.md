# D — Inhibitor i `SuperMinion` — wersja do nadania przy wdrożeniu

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost D bieżącej iteracji). Opis wdrożonych mechanik: `GAME.md`
> (aktualizuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** C — trzecia wieża T3 — jest ukończone jako
> wersja 0.403. Zakres, mechanika, parametry i bramki D są zamknięte. Oba audyty
> `balance_analyst` zakończyły się werdyktem `PASS WITH CAVEATS`; re-audyt
> uwzględnił ostateczną decyzję o beneficjencie blokowanym na cały cykl
> zniszczenie → respawn.

## Cel (player-facing)

Każda linia otrzymuje pasywny, odradzający się `Inhibitor`, który domyka łańcuch
obrony `T1 → T2 → T3 → Inhibitor → Baza`. Zniszczenie inhibitora otwiera
90-sekundowe okno ataku na Bazę i automatycznie wzmacnia fale jednej
deterministycznie wybranej drużyny dodatkowym `SuperMinion`.

Bonus nie zmienia płatnego składu 2×3, nie wymaga mikro i nie zależy od
last-hitu. Gracz nadal steruje wyłącznie bohaterem, a armie pozostają
autonomiczne.

## Zależności / warunki wejścia

- **C — trzecia wieża T3 — jest `UKOŃCZONY` jako wersja 0.403.** D aktywuje
  dokładnie 12 fundamentów zamrożonych przez C i rozszerza jego autorytatywny
  stan fortyfikacji.
- A/A.1 pozostają źródłem topologii, symetrii, routingu oraz transformów
  struktur. D nie przebudowuje areny.
- B dostarcza drużynową widoczność, prywatną pamięć budynków, team-safe
  snapshoty i jawne perspektywy omniscient.
- F1/F2 dostarczają `WaveSpawnService`, trwałą płatną kompozycję per linia,
  siatkę 2×3 i ekonomię produkcji. D dokłada bonus obok tego modelu.
- F4 dostarcza uczciwe API gracza i botów oraz istniejący kontrakt zachowania
  jednostek liniowych po eliminacji drużyny.
- Pierwszy audyt balansu oraz re-audyt po zablokowaniu beneficjenta na cały
  cykl dały `PASS WITH CAVEATS`. Parametry poniżej są zatwierdzonym punktem
  startowym, a ich odbiór wymaga obserwacji w F5.

## Zakres IN

- Dokładnie jeden aktywny `Inhibitor` na każdej z trzech linii czterech drużyn.
- Pełny łańcuch `T1 → T2 → T3 → Inhibitor → Baza` per linia oraz globalna
  furtka Bazy typu OR po liniach.
- Pasywna walka, targetowanie, nagroda, kolizja, przeszkoda nawigacyjna,
  zniszczenie, 90-sekundowy respawn i cleanup inhibitorów.
- Jednorazowy wybór beneficjenta przy zniszczeniu według jawnej tabeli 12
  inhibitorów i aktywnych Baz.
- Automatyczny `SuperMinion` poza siatką 2×3, w każdej kwalifikującej się fali.
- Parametry, ulepszenia, nagrody oraz istniejące interakcje `LINE_UNIT`
  dla `SuperMinion`.
- Publiczny stan strategiczny inhibitora, minimapa z licznikami, kontekstowy
  panel encji i komunikaty lifecycle.
- Integracja z mgłą wojny, pamięcią struktur, snapshotami, selekcją, botami,
  DEV oraz istniejącym kontraktem eliminacji armii.

## Zakres OUT

- Podstawowy atak, aura, aktywna zdolność albo regeneracja inhibitora.
- Zmiana topologii, transformów T3/inhibitorów, markerów spawnu fal, padów
  sklepów, przejść lub przebiegu linii.
- Zmiana siatki 2×3, panelu „SKŁAD FAL”, cen, odblokowań, sprzedaży, opłaconej
  kompozycji albo interwału fal.
- Kupowanie, sprzedawanie, wybieranie lub ręczne aktywowanie `SuperMinion`.
- Przenoszenie bonusu na nowego beneficjenta podczas bieżącego cyklu.
- Nowa strategia wieloliniowa botów, finalny art pass struktur/jednostek,
  zdolności E/F albo zmiana zasad zwycięstwa.

## Liczba, rozmieszczenie i rola inhibitora

Powstaje dokładnie 12 inhibitorów — po jednym na każdą linię każdej drużyny.
Każdy wykorzystuje transform fundamentu z C:

- projekcja wzdłuż autorytatywnej trasy: 40 jednostek od Bazy;
- boczne odsunięcie od osi: 10 jednostek, zgodne z odpowiadającą T3;
- nominalny promień footprintu: około 3,5 jednostki;
- spawny fal, T3 i pady sklepów pozostają na pozycjach zamrożonych przez C.

Żywy inhibitor ma kolizję i przeszkodę nawigacyjną, ale nie może zwężać głównej
osi marszu ani zatrzymywać pełnej formacji 2×3. Jest pasywnym celem kategorii
`BUILDING`: nie atakuje, nie skanuje przeciwników, nie ma aury ani zdolności.

## Parametry inhibitora

| Parametr | Wartość |
|---|---:|
| Maksymalne HP | **2200** |
| Pancerz | **8** |
| `vision_range` | **250** |
| Czas respawnu | **90 s** |
| Nagroda złota | **100** |
| XP | **0** |

Inhibitor nie korzysta z Budownictwa ani innych ulepszeń drużynowych. Parametry
są wspólne dla wszystkich drużyn i przechowywane w danych, bez ukrytych
mnożników gracza lub botów.

## Bramkowanie T1 → T2 → T3 → Inhibitor → Baza

Autorytatywny stan fortyfikacji rozstrzyga legalność per drużyna i linia:

1. T1 jest legalnym celem od początku.
2. T2 jest chroniona, dopóki żyje T1 tej samej linii.
3. T3 jest chroniona, dopóki żyje T1 albo T2 tej samej linii.
4. Inhibitor jest chroniony, dopóki żyje T1, T2 albo T3 tej samej linii.
5. Linia otwiera Bazę wyłącznie podczas zniszczenia T1, T2, T3 i inhibitora.
6. Baza jest podatna, jeśli co najmniej jedna z trzech linii jest otwarta.

Każdy legalny wrogi aktor może atakować odsłonięty inhibitor, niezależnie od
tego, która aktywna drużyna zostanie beneficjentem. Last-hit daje atakującej
drużynie 100 złota i 0 XP, ale nigdy nie wpływa na wybór beneficjenta.

Próba PPM, podstawowego ataku albo zdolności na chronionym inhibitorze/Bazie
jest odrzucana z istniejącym feedbackiem niezniszczalności, bez mutacji HP,
many, cooldownu lub celu.

Respawn ponownie zamyka wyłącznie własną linię. Jeżeli inna linia nadal jest
otwarta, globalne OR utrzymuje podatność Bazy.

## Lifecycle inhibitora

- Normalne zniszczenie wyłącza HP/targeting, źródło wizji, kolizję i przeszkodę
  nawigacyjną. Na zamrożonym transformie pozostaje nieblokujący fundament z C.
- Timer 90 s korzysta z autorytatywnego, niepauzowanego czasu symulacji. Pauza
  meczu nie zużywa czasu respawnu.
- Po 90 s inhibitor wraca z pełnym HP. Targetowanie, wizja, kolizja, przeszkoda
  nawigacyjna oraz bramkowanie wracają atomowo w tym samym ticku.
- Przy remisie czasowym respawn jest rozliczany przed zaplanowaną falą. Ta fala
  nie kwalifikuje się już z tego źródła.
- Eliminacja właściciela usuwa wszystkie jego żywe inhibitory bez nagród,
  anuluje ich timery, beneficjentów i przyszłe bonusy. Inhibitory nie
  respawnują po eliminacji Bazy.
- Cleanup, wymuszone usunięcie i DEV nie przyznają 100 złota ani XP.
- DEV destroy/revive musi odtworzyć pełne HP, kolizję, nawigację, wizję,
  targeting i prawidłowe bramkowanie bez pozostawienia starego beneficjenta.

## Wybór i blokada beneficjenta

W chwili normalnego zniszczenia inhibitora system:

1. Odczytuje przypisany, jawny wiersz tabeli poniżej.
2. Wybiera pierwszego kandydata, którego Baza jest w tej chwili aktywna.
3. Zapisuje `recipient_team_id` i `recipient_lane_id` jako snapshot źródła.
4. Blokuje wybór aż do respawnu — bez ponownego przeliczania przed falami.

Last-hit, późniejsza eliminacja innej drużyny, zmiana odległości lub kolejności
aktorów nie zmieniają snapshotu. Brak żywego kandydata oznacza brak
beneficjenta i bonusu w tym cyklu.

Jeżeli beneficjent zostanie wyeliminowany:

- natychmiast przestają powstawać nowe `SuperMinion` z tego źródła;
- bonus nie przechodzi na kolejnego kandydata i nie wraca po DEV revive;
- inhibitor pozostaje zniszczony, a jego timer respawnu biegnie dalej;
- nowy beneficjent może zostać wybrany dopiero przy kolejnym zniszczeniu.

Już utworzone jednostki nie są usuwane. Zachowują istniejący kontrakt
wyeliminowanej armii: kończą bieżącą walkę, dalej pozostają legalnymi celami,
nie zasilają portfela ani progresji wyeliminowanej drużyny i po utracie celu
wybierają najbliższą aktywną wrogą Bazę. Ich zabójca nadal otrzymuje
skonfigurowaną nagrodę jednostki.

## Jawna tabela beneficjentów

Kandydat ma postać `recipient_team_id/recipient_lane_id`. Dla MID pierwszym
kandydatem jest drużyna naprzeciwko, a remis pozostałych dwóch rozstrzyga
jawny, rotacyjny tie-break zgodny z ruchem wskazówek zegara. Implementacja nie
może korzystać z kolejności iteracji słownika, drzewa scen ani listy Baz.

| Inhibitor właściciela | Kolejność kandydatów |
|---|---|
| RED / WEST (`side_left`) | `yellow/side_right → green/side_right → blue/side_right` |
| RED / MID (`diagonal`) | `green/diagonal → blue/diagonal → yellow/diagonal` |
| RED / NORTH (`side_right`) | `blue/side_left → green/side_left → yellow/side_left` |
| BLUE / NORTH (`side_left`) | `red/side_right → yellow/side_right → green/side_right` |
| BLUE / MID (`diagonal`) | `yellow/diagonal → green/diagonal → red/diagonal` |
| BLUE / EAST (`side_right`) | `green/side_left → yellow/side_left → red/side_left` |
| GREEN / EAST (`side_left`) | `blue/side_right → red/side_right → yellow/side_right` |
| GREEN / MID (`diagonal`) | `red/diagonal → yellow/diagonal → blue/diagonal` |
| GREEN / SOUTH (`side_right`) | `yellow/side_left → red/side_left → blue/side_left` |
| YELLOW / SOUTH (`side_left`) | `green/side_right → blue/side_right → red/side_right` |
| YELLOW / MID (`diagonal`) | `blue/diagonal → red/diagonal → green/diagonal` |
| YELLOW / WEST (`side_right`) | `red/side_left → blue/side_left → green/side_left` |

Tabela jest walidowaną konfiguracją 12 źródeł. Każdy wpis musi wskazywać trzy
różne wrogie drużyny i prawidłową linię odbiorcy.

## Reguły `SuperMinion`

Każde kwalifikujące się źródło dodaje automatyczny bonus do zaplanowanych fal
zablokowanego beneficjenta:

- jedna jednostka na każdą kwalifikującą się falę aż do respawnu inhibitora
  albo eliminacji beneficjenta/właściciela;
- bonus może utworzyć samego `SuperMinion`, gdy wszystkie płatne sloty linii
  są puste;
- jednostka powstaje poza siatką 2×3, na osobnej kotwicy front-center przed
  środkowym slotem frontu; nie współdzieli transformu i niczego nie zastępuje;
- bonus nie wymaga techu, zakupu ani opłaty, nie może być sprzedany i nie jest
  pokazywany jako edytowalny slot w panelu „SKŁAD FAL”;
- istniejący `LaneCompositionState` pozostaje niezmieniony;
- atomowy limit wynosi dokładnie jeden `SuperMinion` na
  `(recipient_team_id, recipient_lane_id, scheduled_wave)`.

Gdy kilka zniszczonych inhibitorów kwalifikuje się do tego samego klucza,
powstaje jedna jednostka. Respawn jednego źródła nie wyłącza bonusu, jeżeli co
najmniej jedno inne źródło dla tego klucza nadal jest zniszczone, ma aktywnego
właściciela oraz niewyeliminowanego, zablokowanego beneficjenta.

`SuperMinion` korzysta z normalnego routingu przypisanej linii, targetingu,
widoczności, kolizji, formacji po spawnie oraz autonomicznej walki. Nie ma
limitu życia i pozostaje na mapie do śmierci, cleanupu końca meczu albo
zwykłego zwolnienia instancji.

## Parametry `SuperMinion`

| Parametr | Wartość |
|---|---:|
| Kategoria | `LINE_UNIT` |
| Maksymalne HP | **600** |
| Pancerz | **4** |
| Obrażenia | **18–22** |
| Cooldown ataku | **1,60 s** |
| Profil ataku | `SIEGE` |
| Klasyfikacja ataku | `MELEE` |
| Szybkość ruchu | **100** |
| `vision_range` | **500** |
| Nagroda złota | **15** |
| Nagroda XP | **20** |

`SuperMinion` korzysta z drużynowych ulepszeń Atak i Pancerz na tych samych
zasadach co pozostałe jednostki liniowe. Nie korzysta z Budownictwa.

Jako zwykły `LINE_UNIT` jest legalnym celem istniejących efektów, w tym
`HolyLight` i `ChainLightning`, oraz priorytetów Wież. D nie tworzy wyjątków
tylko dla tej jednostki. Złoto i XP rozliczają istniejące reguły last-hitu,
kill-credit i promienia uczestnictwa.

## Widoczność, pamięć i informacja publiczna

Warstwa aktora respektuje pełny kontrakt B:

- żywy inhibitor zapewnia własnej drużynie wizję 250 i respektuje statyczny LOS;
- zniszczony inhibitor natychmiast przestaje być źródłem wizji;
- bieżący model, HP, selekcja i legalność targetingu wymagają właściwej wiedzy
  drużynowej;
- poza wizją pamięć budynku zachowuje ostatnio widziane HP/model, bez ujawniania
  obrażeń;
- remembered inhibitor jest informacyjny i nie jest legalnym celem;
- omniscient observer i jawny DEV widzą stan pełny.

Oddzielny strategiczny stan inhibitora jest publiczny dla wszystkich drużyn,
niezależnie od mgły:

- aktywny/zniszczony;
- pozostały czas do respawnu;
- zablokowany beneficjent i linia;
- wygaśnięcie bonusu po eliminacji beneficjenta.

Publiczny lifecycle nie ujawnia bieżącego HP poza wizją ani pozycji jednostek.
`SuperMinion` respektuje zwykłą mgłę i nie jest publicznie śledzony po spawnie.

## Minimap, panel i komunikaty

- Każdy z 12 inhibitorów ma czytelną ikonę minimapy z publicznym stanem i
  licznikiem respawnu.
- Panel zaznaczonego lub remembered inhibitora pokazuje last-known HP zgodnie
  z B oraz oddzielny publiczny lifecycle, beneficjenta i countdown.
- Komunikat pojawia się przy normalnym zniszczeniu, utracie beneficjenta oraz
  respawnie.
- Zniszczenie poza wizją może opublikować strategiczny komunikat i timer, ale
  nie pokazuje atakującego ani bieżącej sytuacji wokół struktury.
- Nie powstaje stała lista 12 inhibitorów/timerów w HUD.
- Prezentacja czyta snapshoty i emituje intencje fokusu; nie mutuje symulacji.

## Minimalna obsługa botów

- Beneficjent i spawn bonusu są automatyczne; bot nie podejmuje osobnej decyzji
  ekonomicznej ani nie otrzymuje rabatu/mnożnika.
- Bot otrzymuje ten sam publiczny lifecycle inhibitora co człowiek oraz ten sam
  team-safe actor snapshot.
- Widoczny, odsłonięty inhibitor jest legalnym celem na tych samych zasadach co
  dla gracza. Chroniony albo remembered inhibitor nie jest legalnym celem.
- `SuperMinion` jest zwykłym członkiem fali dla istniejącej eskorty, targetingu
  i oceny zagrożenia.
- D nie dodaje planowania wieloliniowego, przewidywania przyszłego beneficjenta
  ani specjalnej koordynacji pushu.

## Decyzje balansowe i ryzyka

Pierwszy werdykt `PASS WITH CAVEATS` ustalił parametry inhibitora i
`SuperMinion`, limit multi-source, zachowanie pustej siatki, cleanup właściciela
oraz pierwszeństwo respawnu przed falą.

Ostateczna decyzja produktu zastąpiła pierwotną sugestię przeliczania odbiorcy
przed każdą falą snapshotem przy zniszczeniu. Re-audyt ponownie dał
`PASS WITH CAVEATS` bez zmiany parametrów, pod warunkiem:

- braku transferu po eliminacji beneficjenta;
- zatrzymania wyłącznie przyszłych spawnów;
- dalszego biegu timera inhibitora;
- zachowania limitu jednego `SuperMinion` per odbiorca/linia/fala;
- niezależności pozostałych kwalifikujących się źródeł.

Ryzyka do obserwacji w F5:

- liczba dodatkowych aktorów przy wielu jednocześnie zniszczonych inhibitorach;
- tempo domykania meczu i skuteczność ponownego bramkowania po 90 s;
- leczenie 600 HP `SuperMinion` przez `HolyLight`;
- czytelność publicznego lifecycle przy prywatnym actor/HP pod mgłą;
- możliwość zdobycia 100 złota przez drużynę inną niż beneficjent — jest to
  świadoma decyzja i nie może przepisać snapshotu.

## Seam architektoniczny

D nie może rozlać lifecycle, tabeli odbiorców ani modyfikacji fal po hotspotach:

- Mała definicja/config inhibitora przechowuje parametry, respawn i walidowaną
  tabelę 12 źródeł. Nie powstają nowe gettery w `MatchConfig`.
- Dedykowany stan/serwis per `owner_team_id + owner_lane_id` posiada lifecycle,
  timer, zablokowanego beneficjenta i kwalifikację bonusu.
- Autorytatywny stan fortyfikacji rozszerza uporządkowany łańcuch C. Nie
  powstają booleanowe pola inhibitora rozsiane w `match.gd` lub aktorach.
- `WaveSpawnService` widzi wąski, atomowy kontrakt zapytania o bonus dla
  zaplanowanej fali. Nie mutuje ani nie replikuje `LaneCompositionState`.
- Dedykowany arbiter/deduplikator wymusza limit jednego bonusu per
  `(recipient_team_id, recipient_lane_id, scheduled_wave)`.
- `SuperMinion` używa istniejącego parametryzowanego aktora jednostki oraz
  `UnitDefinition`; nie duplikuje ruchu, walki ani zachowania eliminacji.
- Publiczny strategiczny snapshot jest oddzielony od team-safe actor snapshotu.
  HUD, minimapa i boty nie sięgają bezpośrednio do `Match`.
- `match.gd` i `match_hud.gd` pozostają miejscami kompozycji/okablowania bez
  nowej logiki biznesowej.
- Wszystkie rozstrzygnięcia są deterministyczne i nie korzystają z globalnego
  RNG ani kolejności iteracji kontenerów.

## Kryterium akceptacji (testy punktowe + F5)

### Dane, rozmieszczenie i bramkowanie

- Istnieje dokładnie 12 inhibitorów na transformach zamrożonych przez C.
- Pełna formacja 2×3 przechodzi obok żywego i zniszczonego inhibitora bez korka,
  zmiany trasy lub kolejności kolumn.
- Każdy inhibitor ma dokładne parametry z kontraktu i nie otrzymuje ulepszeń
  budynków.
- Testy pokrywają legalność kolejno T1, T2, T3, inhibitor i Baza.
- Chroniony inhibitor/Baza odrzuca atak oraz zdolność bez kosztu.
- Każdy legalny wróg może zniszczyć odsłonięty inhibitor; last-hit daje 100/0
  i nie zmienia beneficjenta.
- Otwarcie jednej linii wystarcza dla Bazy, a respawn zamyka ją ponownie bez
  zamykania innej otwartej linii.

### Lifecycle i cleanup

- Timer trwa dokładnie 90 niepauzowanych sekund.
- Respawn przywraca pełne HP, wizję, targetowanie, kolizję, nawigację i
  bramkowanie atomowo.
- Przy wspólnym timestampie respawn wygrywa z falą.
- Eliminacja właściciela usuwa inhibitory i anuluje bonus/respawn bez nagród.
- DEV destroy/revive i cleanup nie zostawiają starego beneficjenta ani
  niespójnego łańcucha ochrony.

### Beneficjent i tabela

- Każdy z 12 wierszy zwraca właściwą kolejność drużyn oraz linii.
- MID tie-break pozostaje identyczny niezależnie od kolejności Baz, słowników
  i węzłów.
- Beneficjent jest snapshotowany raz przy zniszczeniu i nie jest przeliczany
  przed falami.
- Brak żywego kandydata daje brak bonusu.
- Eliminacja beneficjenta zatrzymuje przyszłe spawny bez transferu, ale nie
  usuwa już istniejących `SuperMinion`.
- Istniejące jednostki wyeliminowanej armii zachowują walkę, retargeting,
  brak własnej progresji i nagrodę dla zabójcy.

### Fale i `SuperMinion`

- Każda kwalifikująca się fala otrzymuje dokładnie jedną dodatkową jednostkę
  na osobnej kotwicy front-center.
- Całkowicie pusta siatka 2×3 nadal może utworzyć samego `SuperMinion`.
- Skład, portfel, odblokowania i panel produkcji nie są mutowane.
- Dwa lub więcej źródeł dla tego samego odbiorcy/linii/fali daje jedną jednostkę.
- Respawn jednego źródła nie wyłącza bonusu z innego kwalifikującego się źródła.
- Jednostka ma dokładne statystyki, dostaje ulepszenia Atak/Pancerz i daje
  15 złota/20 XP według wspólnych reguł.
- `HolyLight`, `ChainLightning`, Wieże, routing i mgła traktują ją jak
  `LINE_UNIT`, bez lokalnych wyjątków.

### Widoczność, HUD i boty

- Żywy inhibitor daje wizję 250, zniszczony zero; `SuperMinion` daje 500.
- Actor/HP/targeting respektują mgłę i pamięć, a publiczny lifecycle, timer
  i beneficjent są identyczne dla wszystkich perspektyw.
- Minimapowe ikony, kontekstowy panel i trzy typy komunikatów są czytelne
  bez stałej listy 12 timerów.
- Publiczny stan nie ujawnia HP poza wizją ani pozycji jednostek.
- Bot używa tego samego snapshotu, targetingu i bonusu co gracz, bez ukrytych
  przewag.

### Walidacja końcowa

- Implementer uruchamia skupione testy rozmieszczenia, bramkowania, lifecycle,
  tabeli, blokady beneficjenta, multi-source, produkcji, nagród, eliminacji,
  mgły, snapshotów, HUD/minimapy i botów.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz
  ręczny smoke F5:
  **menu główne → przygotowanie → start → zniszczenie T1/T2/T3 → zniszczenie
  inhibitora przez drużynę inną niż beneficjent → publiczny countdown → fale
  z `SuperMinion`, także przy pustej siatce → eliminacja beneficjenta → brak
  nowych bonusów przy pozostaniu istniejących jednostek → respawn i ponowne
  zamknięcie linii → wynik → rewanż**.
- W F5 należy ocenić tempo 90-sekundowego okna, liczbę aktorów, czytelność pod
  mgłą oraz siłę leczenia `SuperMinion`.

## Handoff do E

- **E — komplet Q/W/E/R Strażnika** pozostaje `ZABLOKOWANY` do ukończenia D.
- E konsumuje gotową kategorię `LINE_UNIT`, publiczne snapshoty i legalność
  celów budynkowych bez zmiany inhibitorów, bonusu fal lub tabeli beneficjentów.
- Nowe zdolności E muszą respektować bramkowanie i widoczność D przez wspólne
  walidatory, bez wyjątków zapisanych w aktorze inhibitora.

## Wersjonowanie

- Wersja D zostanie nadana przy jego indywidualnym wdrożeniu. Pole
  `config/version` ustawia agent dev, poza lane plan-keepera.
