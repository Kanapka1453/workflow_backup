# C — Trzecia wieża T3 — wersja 0.403

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost C bieżącej iteracji). Opis wdrożonych mechanik: `GAME.md`
> (aktualizuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** B — pełna mgła wojny — jest ukończony jako
> wersja 0.402. Decyzje mechaniki, progresja statystyk, bramkowanie i granice C
> są zamknięte. D pozostaje zablokowany do ukończenia C.

## Cel (player-facing)

Każda z trzech linii drużyny otrzymuje trzecią, najgłębiej położoną Wieżę T3.
Atakujący przełamuje odtąd czytelny łańcuch obrony `T1 → T2 → T3 → Baza`, a
kolejne tiery stają się wyraźnie trwalsze i groźniejsze bez zmiany podstawowych
zasad walki Wież.

C zamraża również przestrzenny draft przyszłych inhibitorów i usuwa kolizję ich
rezerw z przyszłymi padami sklepów. Inhibitory pozostają nieaktywną architekturą;
ich HP, bramkowanie, odradzanie oraz `SuperMinion` należą wyłącznie do D.

## Zależności / warunki wejścia

- **B — pełna mgła wojny — jest `UKOŃCZONY` jako wersja 0.402.** C konsumuje
  drużynową widoczność, prywatną pamięć Wież, team-safe snapshoty oraz jawne
  perspektywy omniscient bez zmiany ich zasad.
- A/A.1 dostarczyły autorytatywną topologię, po 12 rezerw T3 i inhibitorów,
  osobny routing fal oraz statyczne occludery. C nie przebudowuje tras.
- Obecne T1/T2, bramkowanie dowolnej otwartej linii do Bazy, priorytet bojowy
  Wież, cleanup po eliminacji i DEV revive są punktem odniesienia rozszerzanym
  przez C.
- C musi zostać ukończony przed D. D aktywuje inhibitor na transformach
  zamrożonych przez ten kontrakt; nie projektuje ponownie przestrzeni przy Bazie.

## Zakres IN

- Dokładnie jedna T3 na każdej z trzech linii czterech drużyn — 12 nowych Wież,
  36 Wież łącznie.
- Odrębne dane i statystyki T1, T2 oraz T3.
- Uporządkowane bramkowanie `T1 → T2 → T3 → Baza` per linia.
- Zachowanie globalnej furtki Bazy: kompletne oczyszczenie dowolnej jednej linii
  wystarcza do odsłonięcia Bazy.
- Rozmieszczenie T3 z istniejących danych topologii, bez ręcznych współrzędnych.
- Pełna integracja T3 z walką, nawigacją, mgłą wojny, pamięcią struktur,
  minimapą, selekcją, snapshotami, botami, nagrodami, cleanupem i DEV revive.
- Prosty, czytelny wyróżnik wizualny tieru przy zachowaniu wspólnej sceny i
  footprintu Wieży.
- Dwanaście nieaktywnych fundamentów przyszłych inhibitorów na podłużnych
  rezerwach tras, z tym samym bocznym odsunięciem co odpowiadające im T3.
- Symetryczne przeniesienie czterech przyszłych padów sklepów poza kolizję z
  diagonalnymi inhibitorami.

## Zakres OUT

- Aktywny actor `Inhibitor`, jego HP, walka, targeting, wizja, minimapa,
  odradzanie i bramkowanie — przyrost D.
- `SuperMinion` i jakakolwiek zmiana fal wynikająca z inhibitora — D.
- Sprzedawca, interakcja, UI, asortyment albo ekonomia sklepu — I.
- Ulepszanie Wież przez Budownictwo.
- Nowa taktyka oblężenia, koordynacja wielu linii lub pełna głębia botów.
- Zmiana przebiegu linii, przejść, placu centralnego, rozmiaru areny lub pozycji
  Baz, T1 i T2.
- Zmiana interwału fal, składu produkcji, cen jednostek, ekonomii pasywnej,
  statystyk bohaterów albo zasad zwycięstwa.
- Finalny model i art pass Wież lub inhibitorów.

## Liczba, role i nazewnictwo Wież

Każda drużyna ma po wdrożeniu dziewięć Wież: T1, T2 i T3 na każdej z trzech
linii. Łącznie na arenie istnieje 36 Wież.

- **T1** — zewnętrzna, najsłabsza i pierwsza legalna Wieża linii.
- **T2** — środkowa, zachowująca dotychczasowy profil odniesienia.
- **T3** — bazowa, najtrwalsza i ostatnia Wieża przed przyszłym inhibitorem oraz
  Bazą.

Player-facing nazwy jednoznacznie zawierają tier (`Wieża T1`, `Wieża T2`,
`Wieża T3`). Identyfikator tieru jest częścią danych Wieży, a nie wnioskiem z jej
położenia lub nazwy węzła.

## Statystyki i progresja tierów

Wszystkie odległości są zapisane w jednostkach projektowych i konwertowane przez
istniejące `to_engine_units()`. Każdy tier przechowuje własne dane, także gdy
początkowe wartości są równe.

| Parametr | T1 | T2 | T3 |
|---|---:|---:|---:|
| Maksymalne HP | **1500** | **1800** | **2200** |
| Pancerz | **6** | **8** | **10** |
| Obrażenia podstawowego ataku | **24–30** | **28–34** | **32–38** |
| Cooldown ataku | **1,10 s** | **1,10 s** | **1,10 s** |
| `attack_range` | **260** | **260** | **260** |
| `detection_range` | **260** | **260** | **260** |
| `vision_range` | **780** | **780** | **780** |
| `gold_reward` | **100** | **100** | **100** |
| XP | **0** | **0** | **0** |

Wszystkie tiery:

- zachowują kategorię `BUILDING`, profil podstawowego ataku `NORMAL` i
  klasyfikację `RANGED`;
- korzystają z obecnego priorytetu MOBA-like: przeciwnik atakujący przyjaznego
  bohatera wyprzedza pasywną jednostkę liniową;
- respektują drużynową widoczność i statyczny LOS;
- nie otrzymują bonusów gałęzi Budownictwa;
- nie dostają nowych zdolności, regeneracji ani efektów obszarowych.

Nagroda jest obowiązkowo definiowana per tier. Początkowa równość 100/100/100 nie
może być realizowana przez jeden globalny parametr wymagający później zmiany
kodu w celu zróżnicowania nagród.

## Decyzje balansowe

Dla dodatniego pancerza obecna formuła daje efektywną wytrzymałość
`HP × (1 + 0,06 × armor)`:

| Tier | Orientacyjne EHP | Wzrost względem poprzedniego tieru |
|---|---:|---:|
| T1 | **2040** | — |
| T2 | **2664** | około +30,6% |
| T3 | **3520** | około +32,1% |

Przy fali L0 `3 Piechurów + 2 Łuczników + 1 Machina`, gdy cała fala atakuje bez
strat i przerw, orientacyjny TTK wynosi około 26 s dla T1, 34 s dla T2 i 44 s dla
T3. Razem to około 104 s idealnego ostrzału. Rzeczywisty czas jest dłuższy,
ponieważ Wieże eliminują jednostki z atakującej fali.

Progresja ma wzmacniać znaczenie głębi obrony, ale nie dodaje wzrostu zasięgu ani
szybkości ataku. T3 pozostaje celem dla eskortowanej fali, a nie strukturą, którą
bohater powinien efektywnie niszczyć samotnie.

Dwanaście nowych T3 dodaje maksymalnie 1200 złota do puli nagród struktur. Droga
przez jedną linię do zniszczenia Bazy daje po C `3 × 100 + 300 = 600` złota
zamiast dotychczasowych 500. Jest to zaakceptowany punkt startowy; dane per tier
pozwalają później stroić snowball bez zmiany reguł.

## Rozmieszczenie T3

- T3 korzysta z istniejącej rezerwy położonej **75 jednostek od Bazy** wzdłuż
  autorytatywnej trasy.
- Właściwa Wieża zachowuje boczne odsunięcie **10 jednostek** od osi trasy, tak
  jak T1/T2. Dystans 75 dotyczy punktu na centerline przed odsunięciem.
- Pozycja, kierunek i kopie dla czterech drużyn wynikają ze wspólnych danych
  topologii i symetrii D4. Nie wolno utrzymywać dwunastu ręcznych współrzędnych.
- T1 i T2 pozostają na obecnych pozycjach.
- T3 nie może zwężać alei, punktu spawnu ani dziedzińca Bazy i nie może powodować
  trwałego postoju pełnej sześcioslotowej formacji.
- Okrąg `attack_range` T3 nie może obejmować głównego przebiegu sąsiedniej linii.
  Szturm jedną linią nie może wymagać zniszczenia T3 innej linii.
- Trzy T3 jednej drużyny mogą nakładać wizję, ale nie mogą wzajemnie blokować
  nawigacji ani tworzyć jednego wspólnego pola ognia przez kilka linii.

## Bramkowanie T1 → T2 → T3 → Baza

Legalność przyjmowania obrażeń jest rozstrzygana przez jeden autorytatywny stan
fortyfikacji per drużyna i linia:

1. T1 jest legalnym celem od początku meczu.
2. T2 jest chroniona, dopóki żyje T1 tej samej linii.
3. T3 jest chroniona, dopóki żyje którakolwiek wcześniejsza Wieża tej linii.
4. Linia jest oczyszczona dopiero po zniszczeniu jej T1, T2 i T3.
5. Baza staje się podatna, gdy co najmniej jedna z trzech linii drużyny jest
   całkowicie oczyszczona.

Zniszczenie T1 nie otwiera T3. Zniszczenie T1 i T2 otwiera T3, ale nie Bazę.
Wieże innych linii nie wpływają na kolejność bieżącej linii.

Próba PPM, podstawowego ataku lub zdolności na chronionej T2/T3/Bazie jest
odrzucana przez dotychczasowy kontrakt niezniszczalności i pokazuje przyczynę.
Odrzucenie nie zużywa many, cooldownu ani nie mutuje HP lub celu.

DEV revive wszystkich Wież drużyny odtwarza pełny łańcuch ochrony. Cleanup po
eliminacji Bazy niszczy wszystkie pozostałe T1/T2/T3 bez nagród i nie może
ponownie zmienić wyniku meczu.

## Walka, nagrody i nawigacja

- Każda T3 używa istniejącego targetingu, `CombatResolver`, statycznego LOS oraz
  reguł widoczności bez lokalnych wyjątków.
- Normalne zniszczenie dowolnego tieru daje drużynie z last-hitem skonfigurowane
  `gold_reward` danego tieru i 0 XP.
- Cleanup, `kill_immediately()` oraz inne usunięcie bez legalnego atakującego nie
  przyznają złota.
- Zniszczenie albo DEV revive aktualizuje przeszkodę nawigacyjną i stan świata
  tak samo dla wszystkich tierów.
- Rozszerzenie do 36 Wież nie zmienia częstotliwości skanowania celu ani formuły
  obrażeń. C nie tworzy osobnego systemu walki T3.

## Mgła wojny i pamięć T3

T3 dziedziczy pełny kontrakt T1/T2 z B:

- jej pozycja oraz początkowy pełny stan są znane od początku;
- podczas `VISIBLE` pamięć drużyny aktualizuje model, tier, HP/max HP i stan
  żywa/zniszczona;
- poza wizją pozostaje przygaszony model i ikona ostatnio widzianego stanu, a HP
  jest zamrożone;
- obrażenia, zniszczenie, cleanup oraz DEV revive poza wizją nie aktualizują
  pamięci danej drużyny i nie generują przecieku komunikatem;
- remembered T3 jest zaznaczalna wyłącznie informacyjnie i nie jest legalnym
  celem ataku ani zdolności;
- PPM na remembered T3 jest rozkazem ruchu do terenu;
- zniszczona T3 natychmiast przestaje być źródłem wizji;
- obserwator omniscient i jawny tryb DEV widzą stan aktualny;
- team-safe snapshoty botów i człowieka przenoszą identyczną wiedzę o T3.

Publiczne HP Bazy oraz pozostałe decyzje informacyjne B pozostają bez zmian.

## Minimalna obsługa botów

- Bot respektuje zasięg widocznej, aktywnej T3 tak samo jak T1/T2.
- Bot nie otrzymuje aktualnego stanu T3 poza wizją; korzysta wyłącznie z prywatnej
  pamięci swojej drużyny.
- Linia nie jest dla bota znana jako otwarta, dopóki jego pamięć nie zawiera
  zniszczonych T1, T2 i T3 tej linii.
- Remembered T3 nie może być bezpośrednim celem rozkazu ataku.
- Własna T3 zastępuje T2 jako najbliższa Bazie defensywna kotwica i punkt
  oczekiwania bohatera bez własnej fali.
- C nie dodaje oceny wieloliniowego oblężenia, przewidywania stanu ukrytej T3 ani
  nowej koordynacji armii.

## Draft architektury inhibitorów

C tworzy dokładnie 12 nieaktywnych fundamentów przyszłych inhibitorów:

- po jednym na każdą linię każdej drużyny;
- punkt referencyjny leży **40 jednostek od Bazy wzdłuż autorytatywnej trasy**;
  wartość 40 oznacza podłużną projekcję na centerline, a nie bezpośredni dystans
  euklidesowy środka fundamentu od Bazy;
- finalny środek fundamentu otrzymuje **10 jednostek bocznego odsunięcia od osi**,
  wyznaczone tym samym tangensem trasy i w tym samym kierunku co odpowiadająca T3;
- bezpośredni dystans środka od Bazy wynosi dzięki temu około **41,2 jednostki**,
  a odstęp środek–środek inhibitor–T3 pozostaje około **35 jednostek**, ponieważ
  obie struktury leżą na tym samym bocznym shoulderze linii;
- nominalny promień footprintu wynosi około **3,5 jednostki**;
- odsunięty footprint pozostawia główną oś marszu wolną dla pełnej formacji
  2×3 i nie może wymuszać rozdzielenia kolumn, zamiany kolejności ani trwałego
  postoju jednostek;
- prezentacja to niska fundamentowa bryła greybox lub równoważny czytelny marker
  architektoniczny;
- fundament nie ma collision body, nav-obstacle, HP, drużyny, targetingu, wizji,
  minimapy, selekcji, pamięci budynku, sygnałów walki ani runtime ID aktora;
- jest częścią znanej statycznej architektury mapy i może być jedynie wizualnie
  przyciemniany razem z terenem `FOGGED`;
- nie może blokować bohaterów, fal, odnowy ani dostępu do Bazy.

Istniejące markery spawnu fal pozostają przy Bazie. C nie przenosi ich na
fundament ani przed przyszły inhibitor: zachowuje w ten sposób dotychczasowy
start formacji oraz możliwość naturalnego podjęcia obrony Bazy przez świeżo
utworzone jednostki.

D używa tych samych transformów i zamrożonego footprintu do utworzenia aktywnego
`Inhibitor`. Dopiero D rozstrzyga jego statystyki, kolizję, bramkowanie,
odradzanie, czas zniszczenia i reguły `SuperMinion`, ale nie może ponownie
wycentrować inhibitora na osi ani przenieść spawnu fali w celu obejścia kolizji.

## Korekta rezerw sklepów

Pierwotny centerline draft umieszczał pad sklepu Czerwonych około
`(-300, -300)` niemal na diagonalnym inhibitorze około
`(-298,72, -298,72)` — odległość środków wynosiła około 1,8 jednostki.
Boczne odsunięcie inhibitora usuwa bezpośrednie pokrycie środków, ale nie daje
trwałej rezerwy na footprint, przyszłą kolizję i dostęp do obu obiektów.
Problem występuje symetrycznie przy wszystkich Bazach.

C zachowuje inhibitor na bocznym shoulderze linii i przenosi pady sklepów:

- pad leży za Bazą, po zewnętrznej stronie względem centrum areny;
- nominalny punkt powstaje przez przesunięcie od środka Bazy o około
  **28 jednostek w kierunku od centrum**;
- dla Czerwonych punktem startowym jest około `(-347, -347)`;
- pozostałe pozycje wynikają z tej samej symetrii, nie z ręcznego strojenia;
- niewielka symetryczna korekta jest dozwolona wyłącznie dla zachowania pełnego
  footprintu wewnątrz areny i braku kolizji;
- pad pozostaje dostępny, lecz nie przecina Bazy, strefy odnowy, spawnów, trzech
  tras, T3 ani inhibitorów;
- C nie dodaje sprzedawcy, interakcji, kolizji, ikony ani UI sklepu.

## Prezentacja świata, minimapy i HUD

- T1/T2/T3 korzystają z jednej bazowej sceny i tego samego footprintu.
- Tier jest czytelny przez nazwę oraz prosty wyróżnik greybox, np. ring, segment
  korony lub oznaczenie. Nie zwiększa on kolizji i nie sugeruje nowej zdolności.
- Aktualna i remembered prezentacja świata oraz minimapy rozróżnia wszystkie trzy
  tiery.
- Panel chronionej T2/T3 pokazuje status `NIEZNISZCZALNA` i właściwy powód.
- Prezentacja działa w obu trybach kamery i nie przecieka przez mgłę.
- Fundament inhibitora nie używa ikony budynku ani panelu encji, aby nie wyglądał
  jak aktywny cel.

## Seam architektoniczny

C nie może utrwalić założenia „dokładnie dwie Wieże” kolejnymi booleanami i
warunkami rozsianymi po aktorach:

- Dedykowana, wąska definicja danych tieru (np. `TowerTierDefinition`) posiada
  identyfikator, nazwę, maksymalne HP, `CombatProfile`, zasięg detekcji, wizję i
  nagrodę.
- `Tower` otrzymuje definicję tieru przez `configure()` i nie wyprowadza statystyk
  z instrukcji `if tier == ...`.
- Autorytatywny stan fortyfikacji przechowuje uporządkowane tiery per drużyna i
  linia oraz odpowiada na dwa pytania: czy wskazany tier jest chroniony i czy
  linia jest oczyszczona.
- Nie powstają osobne pola `outer_alive`, `inner_alive`, `third_alive` ani lokalne
  liczenie siblingów przez aktora.
- `TowerSetupService` konsumuje dane topologii i tierów; T3 korzysta z rezerwy,
  nie z hardkodowanych współrzędnych.
- T3 i odpowiadający jej fundament inhibitora konsumują jedną autorytatywną
  regułę kierunku oraz wartości bocznego odsunięcia. Nie wolno osobno odtwarzać
  znaku tangensa ani przechowywać dwunastu ręcznych pozycji fundamentów.
- Pamięć budynków, snapshoty, boty, minimapa i DEV operują na identyfikatorze
  tieru zamiast enumerować wyłącznie T1/T2.
- Nagroda jest odczytywana z pokonanej Wieży/definicji tieru; nie z jednego
  globalnego `tower_gold_reward`.
- Fundament inhibitora jest prezentacją danych rezerwy, nie częściowo aktywnym
  aktorem D.
- `match.gd`, `match_hud.gd`, `player_hero.gd` i `footman.gd` pozostają miejscami
  kompozycji lub konsumpcji wąskich kontraktów, bez nowej logiki tierów.

## Kryterium akceptacji (testy punktowe + F5)

### Dane, liczba i rozmieszczenie

- Powstaje dokładnie 36 Wież: po 9 na drużynę i po T1/T2/T3 na każdą linię.
- Każdy tier ma dokładne statystyki, zasięgi i nagrodę z tabeli kontraktu.
- Wszystkie kopie tego samego tieru są symetryczne i mają identyczne parametry.
- T1/T2 zachowują dotychczasowe pozycje; T3 znajduje się 75 jednostek od Bazy
  wzdłuż trasy z odsunięciem 10 od osi.
- T3 nie obejmuje atakiem głównej osi sąsiedniej linii.
- Pełna fala przechodzi obok T3 bez trwałego postoju, zmiany trasy i korka.

### Bramkowanie, walka i nagrody

- Testy punktowe pokrywają legalność kolejno: T1 od startu, T2 po T1, T3 po
  T1+T2 oraz Baza po T1+T2+T3 jednej linii.
- Chroniona T2/T3/Baza nie traci HP, nie przyjmuje targetu i zwraca poprawny
  feedback.
- Oczyszczenie jednej linii otwiera Bazę mimo żywych Wież dwóch pozostałych linii.
- Zniszczenie Wieży w innej kolejności przez DEV nie pozostawia niespójnego stanu.
- Normalny last-hit T1/T2/T3 daje odpowiednio 100 złota i 0 XP.
- Cleanup po eliminacji Bazy nie daje nagrody i usuwa wszystkie pozostałe tiery.
- DEV revive odtwarza HP, kolizję, widoczność i pełne bramkowanie wszystkich
  tierów.

### Mgła, snapshoty i boty

- T3 zapewnia wizję 780 tylko podczas życia i respektuje statyczne occludery.
- Każda drużyna niezależnie aktualizuje i zamraża pamięć T3 tak jak T1/T2.
- Zniszczenie lub revive T3 poza wizją nie przecieka do pamięci, HUD ani minimapy.
- Remembered T3 jest informacyjna, nieinteraktywna i nielegalna jako cel.
- Snapshot drużynowy i bot nie zawierają aktualnego ukrytego stanu T3; omniscient
  zawiera stan pełny.
- Bot respektuje widoczną T3, używa własnej T3 jako defensywnej kotwicy i uznaje
  linię za otwartą dopiero po rozpoznaniu trzech zniszczonych tierów.

### Draft mapy

- Istnieje dokładnie 12 fundamentów inhibitorów: ich projekcja wzdłuż trasy
  wynosi 40 od Bazy, boczne odsunięcie 10 jest zgodne z odpowiadającą T3,
  bezpośredni dystans od Bazy wynosi około 41,2, a odstęp od T3 około 35.
- Footprint promienia 3,5 wraz z wymaganym prześwitem mieści się na shoulderze
  linii szerokości 30 i nie przecina głównego korytarza pełnej formacji 2×3.
- Markery spawnu pozostają przy Bazie, a pełna fala przechodzi obok fundamentu
  bez rozdzielenia kolumn, zmiany kolejności, zmiany trasy i trwałego postoju.
- Fundamenty są widoczną architekturą greybox, ale nie mają kolizji, targetingu,
  runtime actor snapshotu, wizji, minimapy ani wpływu na nawigację.
- Cztery pady sklepów są przeniesione symetrycznie za Bazy i nie przecinają
  inhibitorów, Baz, odnowy, spawnów ani tras.
- Topologia A/A.1, przejścia, statyczny LOS i maska B nie mają regresji.

### Walidacja końcowa

- Implementer uruchamia skupione testy danych tierów, liczby i rozmieszczenia,
  bramkowania, nagród, cleanupu/revive, fog memory, snapshotów, botów oraz rezerw
  inhibitorów i sklepów.
- C nie wymaga sztywnej serii długich symulacji `4 CPU`; wpływ na tempo jest
  obserwowany w smoke teście i późniejszym audycie balansu.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz ręczny
  smoke F5:
  **menu główne → przygotowanie → start → inspekcja T1/T2/T3 i fundamentów →
  obserwacja przejścia pełnej formacji 2×3 obok fundamentu bez rozbicia szyku →
  próba ataku na chronione T2/T3/Bazę → zniszczenie T1, T2 i T3 jednej linii →
  atak na Bazę → utrata i odzyskanie wizji T3 → obserwacja zachowania bota →
  eliminacja → wynik → rewanż**.
- Ostateczna akceptacja czytelności progresji, położenia T3, tempa oblężenia i
  draftu architektury należy do użytkownika.

## Handoff do kolejnych przyrostów

- **D — Inhibitor i `SuperMinion`** aktywuje budynki na zamrożonych, bocznie
  odsuniętych fundamentach, rozszerza bramkowanie zgodnie z własnym kontraktem
  i nie przesuwa T3, inhibitora, spawnu fali ani sklepu.
- **I — Podstawowy sklep przy Bazie** wykorzystuje przeniesione pady bez ponownego
  projektowania dziedzińca.
- **H** oraz późniejsze cele mapy konsumują gotowy rytm struktur i nie zmieniają
  łańcucha T1/T2/T3 przy okazji.

## Wersjonowanie

- `config/version` = **0.403** — ustawia agent dev przy wdrożeniu C, poza lane
  plan-keepera.
