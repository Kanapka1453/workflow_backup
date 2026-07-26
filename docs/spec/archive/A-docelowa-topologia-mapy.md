# A — Docelowa topologia mapy: korytarze 2.5D i przejścia między alejami — wersja 0.400

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md` (przyrost A).
> Opis wdrożonych mechanik: `GAME.md` (aktualizuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** F4.3 jest ukończony, decyzje mechaniki i granice
> zakresu A są zamknięte. Przyrost rozpoczyna nową iterację oznaczaną literami A, B,
> C… i po wdrożeniu ustawia `config/version` na **0.400**.

## Cel (player-facing)

Otwarta, płaska arena zostaje zastąpiona czytelną topologią korytarzy 2.5D, która
zachowuje trzy istniejące role linii, ale dodaje bohaterom świadome decyzje o
rotacji i flankowaniu. Przestrzenne grzbiety, ruiny i ściany wyznaczają fronty,
blokują ruch oraz walkę przez teren, natomiast przejścia między alejami pozwalają
zmienić obszar działania bez wydawania rozkazów autonomicznym armiom.

A stabilizuje geometrię, na której później oprą się mgła wojny, T3, inhibitory,
Ołtarz Pieczęci Wojny, sklep i strzeżone lokacje przedmiotów. Nie wdraża żadnego
z tych systemów i nie zmienia obecnego rytmu ekonomii ani fal.

## Zależności / warunki wejścia

- **F4.3 — ekran główny i menu aplikacji — jest `UKOŃCZONY`.** A jest pierwszym
  przyrostem nowej iteracji i nie ma innego nieukończonego poprzednika.
- Istniejące trzy role tras, pozycje Baz, T1/T2, bramkowanie struktur, formacje fal,
  nawigacja bohaterów i jednostek liniowych oraz obecny model targetingu są
  zachowywanym punktem odniesienia.
- A musi zostać ukończony przed B — pełną mgłą wojny. Kolejne przyrosty konsumują
  gotową topologię; nie należą do zakresu A.

## Zakres IN

- Zachowanie areny **739×739** jednostek oraz czterech Baz w pozycjach
  `(±327, ±327)`.
- Czterokrotnie symetryczna topologia z trzema niezmienionymi rolami tras:
  `side_left`, `side_right` i `diagonal`.
- Łagodne wygięcie linii bocznych do wnętrza areny oraz prawie proste szprychy
  `diagonal` prowadzące do otwartego placu centralnego.
- Osiem przejść `diagonal ↔ side_left/side_right`: po jednym z każdej strony
  każdej z czterech szprych, wpiętych w obie trasy między T2 i T1.
- Jedna, nienakładająca się warstwa chodzenia z przestrzennymi, nieprzekraczalnymi
  grzbietami, ruinami i ścianami.
- Przebudowa danych tras, navmesha, kolizji oraz położeń istniejących T1/T2 tak,
  aby nadal wynikały z topologii i zachowywały dotychczasowe bramkowanie.
- Statyczne occludery walki oraz wspólna reguła line-of-sight dla automatycznego
  targetingu, ręcznych rozkazów, podstawowych ataków, wież i zdolności celowanych.
- Rezerwy przestrzeni pod T3, inhibitory, Ołtarz, cztery przyszłe strzeżone
  lokacje przedmiotów i po jednym bezpiecznym padzie sklepu przy każdej Bazie.
- Stabilny greybox 3D: docelowa geometria gameplayowa, proste spójne materiały
  oraz czytelne odróżnienie podłoża, barier i obszarów niedostępnych.
- Zachowanie działania obecnych kamer, minimapy, selekcji, botów i pełnej pętli
  meczu na nowej geometrii.

## Zakres OUT

- Mosty, tunele pod trasami, nakładające się kondygnacje, chodzenie po wysokich
  platformach lub jakakolwiek walka między piętrami.
- Pełna mgła wojny, drużynowa widoczność, ukrywanie encji, zmiany minimapy zależne
  od widoczności i ograniczanie informacji strategicznej botów — przyrost B.
- T3, inhibitory, `SuperMinion`, Ołtarz Pieczęci Wojny, sklep, przedmioty,
  strażnicy lokacji albo pełna jungla.
- Dynamiczne przekierowywanie fal, świadoma zmiana linii przez jednostki liniowe,
  selekcja armii lub globalne rozkazy.
- Nowa strategia botów dotycząca rotacji, flankowania, centrum albo przyszłych
  celów mapy.
- Zmiana rozmiaru areny, położeń Baz, interwału fal, ekonomii, cen, nagród,
  statystyk jednostek, statystyk budynków, prędkości ruchu lub zasad walki innych
  niż legalność celu wynikająca z line-of-sight.
- Finalne assety środowiska, dekoracyjne zagęszczenie mapy, końcowy art pass,
  finalne oświetlenie i kosmetyczne wypełnianie przyszłych obszarów.

## Role linii i routing

- `side_left` i `side_right` pozostają krótszymi liniami nacisku między
  sąsiednimi Bazami.
- `diagonal` pozostaje dłuższą linią prowadzoną przez centrum. Autonomiczne fale
  nadal walczą na placu centralnym i w przyszłości będą tworzyć przestrzeń wokół
  Ołtarza, ale nie przejmą go za bohatera.
- Każda jednostka liniowa od spawnu do końca życia pozostaje przypisana do jednej
  trasy. Jej punkty prowadzące wymuszają właściwą aleję; sam navmesh nie może
  pozwolić jej skrócić drogi przejściem ani świadomie zmienić linii.
- Bohater człowieka może swobodnie przechodzić między alejami przez nowe przejścia.
- Bohaterowie CPU korzystają z tego samego navmesha i mogą przejść łącznikiem,
  jeżeli zwykłe wyznaczenie drogi do istniejącego celu prowadzi tamtędy. A nie
  dodaje botom osobnej decyzji „rotuj” ani nowej oceny taktycznej.
- Nie ma bezpośredniego skrótu `side_left ↔ side_right` poza istniejącym
  dziedzińcem własnej Bazy.

## Geometria linii bocznych i szprych

Arena zachowuje obecny footprint. Linie boczne są łagodnie odginane od granicy do
wnętrza, aby utworzyć miejsce na przejścia bez radykalnego wydłużenia marszu.
Referencyjny przebieg północnej linii w płaszczyźnie `(x, z)`:

```text
(-327, -327)
→ (-230, -285)
→ (-120, -235)
→ (0, -220)
→ (120, -235)
→ (230, -285)
→ (327, -327)
```

Pozostałe trzy kopie powstają przez rotację, a nie przez niezależne ręczne
strojenie. Współrzędne powyżej są punktem startowym greyboxa, nie niezmiennym
kontraktem. Wiążące są symetria, funkcjonalna szerokość, brak korków i limit
wydłużenia trasy.

- Obecna linia boczna ma około **654** jednostek. Nominalny łuk ma około **695**,
  czyli około 6,3% więcej.
- Żaden typ trasy nie może wydłużyć się o więcej niż **10%** względem swojego
  przebiegu sprzed A.
- Szprycha Baza–centrum zachowuje długość zbliżoną do obecnych około **462**
  jednostek, a pełna trasa `diagonal` przez centrum — do około **925**. Szprychy
  pozostają prawie proste; korekty służą wyłącznie wejściom, placowi centralnemu
  i bezkolizyjnemu prowadzeniu formacji.
- Wszystkie cztery kopie tego samego typu trasy mają identyczną długość w granicy
  technicznej precyzji pomiaru.

## Przejścia między alejami

Każda z czterech szprych `diagonal` otrzymuje dwa łączniki: jeden do
`side_left` i jeden do `side_right`. Daje to dokładnie osiem przejść.

- Oba końce każdego przejścia wpadają w odpowiednie aleje między ich T2 i T1.
  Łącznik nie może topologicznie omijać T2, przyszłej T3 ani bezpośrednio otwierać
  wejścia do dziedzińca Bazy.
- Nominalna szerokość przejścia wynosi **14–16** jednostek i nigdy nie spada
  trwale poniżej **14**.
- Przejście sąsiedniego bohatera między alejami powinno zajmować około **8–10 s**
  przy niezmienionych obecnych prędkościach ruchu.
- Referencyjne połączenie dla Czerwonej prowadzi z punktu linii bocznej około
  `(-120, -235)` do punktu szprychy około `(-145, -145)`. Długość około **93**
  jednostek jest punktem strojenia, a nie sztywną współrzędną kontraktu.
- Wejścia nie tworzą trwałych zwężeń głównych linii i nie przecinają punktów
  postoju ani footprintów wież.

## Wymiary przestrzeni i struktury

Wartości nominalne mogą zostać lokalnie skorygowane podczas greyboxu, jeżeli
wszystkie wiążące kryteria symetrii, czasu przejścia, długości i drożności nadal
są spełnione.

| Element | Wartość nominalna |
|---|---:|
| Szerokość głównej alei | 30 |
| Szerokość przejścia | 14–16 |
| Promień otwartego placu centralnego | 55 |
| Rezerwa inhibitora od Bazy, wzdłuż linii | około 35–45 |
| Rezerwa T3 od Bazy, wzdłuż linii | około 70–80 |

Główna aleja o szerokości około 30 musi pomieścić pełną formację sześciu jednostek,
avoidance oraz istniejącą wieżę odsuniętą od osi trasy. Punktem odniesienia jest
obecna szerokość trzykolumnowej formacji około **8,24**, odstęp kolumn **3,0**,
promień nawigacyjny **1,12**, `avoidance_neighbor_distance = 6.0` i odsunięcie
wieży około **10**. Dane te uzasadniają minimalną przestrzeń, ale A nie zmienia
ich wartości.

T1 i T2 są ponownie osadzane na przebiegu swoich linii. Zachowują profile bojowe,
zasięgi, nagrody i bramkowanie T1 → T2 → Baza. Przejście wpada między struktury,
lecz nie zastępuje wymaganej kolejności ich niszczenia.

## Plac centralny

- Centrum jest otwartym placem o nominalnym promieniu około **55** z czterema
  szerokimi wejściami szprych `diagonal`.
- Środek pozostaje wolny i zarezerwowany pod przyszły Ołtarz. W A nie pojawia się
  tam interaktywny obiekt ani kolizja blokująca fale.
- Plac mieści jednocześnie czterech bohaterów oraz przechodzące fale i nie tworzy
  wąskiego gardła na żadnej szprysze.
- Żadna T1 ani inna istniejąca wieża nie obejmuje placu centralnego swoim zasięgiem.
  Położenie struktur ma potwierdzić tę regułę niezależnie od nominalnych wartości.
- `diagonal` zachowuje przejazd przez centrum; plac nie jest rondem wymuszającym
  zmianę przypisanej trasy.

## Rezerwy przyszłej zawartości

- Na osiach kardynalnych rezerwowane są cztery symetryczne footprinty w pobliżu
  `(0, -135)`, `(135, 0)`, `(0, 135)` i `(-135, 0)` pod przyszłe strzeżone
  lokacje przedmiotów.
- W A ich wejścia są zamknięte albo wyłączone z aktywnego navmesha. Nie prowadzą
  gracza do pustych ślepych zaułków, nie mają strażników, nagród, interakcji,
  ikon minimapy ani sugestii aktywnego celu.
- T3 i inhibitor otrzymują wyłącznie wolny footprint wzdłuż każdej linii. Nie ma
  modeli zastępczych, kolizji ani bramkowania tych przyszłych struktur.
- Przy każdej Bazie pozostaje jeden bezpieczny, dostępny pad przyszłego sklepu,
  wkomponowany w dziedziniec tak, aby nie blokował spawnu, odnowy ani ruchu fal.
  Pad nie ma sprzedawcy, interakcji ani markera UI.
- Teren między aktywnymi alejami pozostaje nieprzekraczalny i może rezerwować
  przestrzeń pod późniejszą junglę. A nie otwiera ani nie projektuje pełnej sieci
  jungli.

## Model terenu 2.5D

- Cały gameplay używa jednej, nienakładającej się warstwy chodzenia. Chodliwe
  powierzchnie mogą mieć przestrzenną formę, ale nie tworzą osobnych kondygnacji
  ani sytuacji, w której dwie encje znajdują się nad sobą na różnych trasach.
- Grzbiety, masywne ruiny i ściany są nieprzekraczalnymi bryłami oddzielającymi
  korytarze. Ich geometria jasno komunikuje, gdzie ruch jest niemożliwy.
- Nie powstają mosty, tunele pod trasami, chodliwe mury ani wysokie platformy.
- Dekoracja nie może tworzyć niewidocznych blokad, szczelin navmesha ani lokalnych
  pułapek, z których aktor nie potrafi wrócić na legalny obszar.
- Relief nie daje premii wysokości, zasięgu, obrażeń ani widoczności. A wprowadza
  wyłącznie geometrię, routing i statyczne zasłanianie linii widzenia.

## Statyczne line-of-sight

Nieprzekraczalny teren rozdzielający korytarze jest również autorytatywnym
occluderem walki. Sama blokada navmesha nie wystarcza.

- Wróg za pełnym grzbietem, ścianą lub masywną ruiną nie jest legalnym celem
  automatycznego aggro ani wyszukiwania najbliższego przeciwnika.
- Line-of-sight jest sprawdzane także przy utrzymywaniu już wybranego celu. Po
  utracie widoczności aktor zrywa cel i wraca do zwykłej trasy, reasekcji albo
  oczekiwania; nie obchodzi przeszkody wyłącznie po to, aby ścigać zasłonięty cel.
- Wieże nie wykrywają i nie atakują przez occluder. Podstawowy atak nie może się
  rozpocząć ani rozliczyć, jeżeli atakujący i cel nie mają line-of-sight.
- Ręcznie wskazany cel za occluderem jest nielegalny. Rozkaz zostaje odrzucony,
  bez automatycznego obchodzenia ściany w ramach rozkazu ataku.
- Wszystkie obecne zdolności celowane używają tej samej reguły. `HolyLight`
  wymaga widoczności rzucający → sojusznik; odrzucenie nie zużywa many ani
  cooldownu. `ChainLightning` wymaga widoczności rzucający → pierwszy cel, a
  każdy kolejny skok — widoczności poprzedni trafiony cel → następny cel. Brak
  legalnego kolejnego celu kończy łańcuch bez przeskoku przez teren.
- Occludery dotyczą obu stron jednakowo i nie zależą od drużyny, bohatera,
  poziomu ani bota.
- Do czasu B świat, encje i minimapa pozostają globalnie widoczne, a encję za
  przeszkodą można nadal zaznaczyć. Line-of-sight ogranicza legalność działań
  bojowych, nie renderowanie ani informację strategiczną. B doda widoczność
  drużynową, korzystając z tego samego autorytatywnego źródła statycznych barier.

## Decyzje balansowe

- Nie zmienia się rozmiar areny ani częstotliwość fal. Ograniczenie długości tras
  do +10% chroni liczbę jednocześnie żywych fal i tempo oblężenia.
- Linie boczne pozostają krótsze od pełnej `diagonal`; przejścia nie zastępują
  głównych tras nacisku.
- Rotacja 8–10 s jest użyteczna, ale opuszczenie linii pozostaje realnym kosztem
  czasowym.
- Przejścia między T2 i T1 pozwalają flankować bez topologicznego pomijania
  obrony Bazy.
- Otwarty plac centralny przygotowuje neutralny cel H, lecz pozostaje poza
  zasięgiem wież i nie daje żadnej nagrody w A.
- W A nie zmieniają się ekonomia, statystyki, interwał fal, nagrody, kompozycja
  fal ani profile struktur. Ewentualny późniejszy regres balansu jest osobnym
  zadaniem, a nie powodem do rozszerzania A.

## Seam architektoniczny

A jest przekrojowe, ale nie może rozlać wiedzy o mapie po `match.gd`,
`player_hero.gd`, `footman.gd` i systemach zdolności.

- Trasy, punkty struktur, przejścia i rezerwy pozostają jawnymi danymi topologii,
  a nie współrzędnymi kopiowanymi do aktorów. Czterokrotna symetria wynika ze
  wspólnego źródła i rotacji.
- Dane A korzystają z wąskich zasobów topologii/areny. Nie powstają kolejne
  gettery fasady `MatchConfig` tylko po to, aby aktorzy pytali o geometrię.
- Statyczne occludery mają jedno autorytatywne źródło. Dedykowany, wąski kontrakt
  line-of-sight (np. `LineOfSightService`) wykonuje zapytanie i jest wstrzykiwany
  do systemów, które walidują cele. Przyszły B konsumuje te same bariery zamiast
  tworzyć drugi, rozjeżdżający się zestaw przeszkód.
- `TargetingService` filtruje kandydatów przez line-of-sight. Legalność ataków,
  wież i zdolności korzysta z tego samego kontraktu, a nie z lokalnych raycastów
  o różnych regułach.
- Jednostka liniowa zna swoją trasę i punkty prowadzące, ale nie zna przejść ani
  całej mapy. Bohater korzysta ze zwykłego systemu nawigacji bez logiki topologii
  wpisanej w aktora.
- `match.gd` ogranicza się do kompozycji i wstrzyknięcia zależności. Nie przejmuje
  obliczania widoczności, tras ani reguł targetingu.
- Prezentacja greyboxa komunikuje dane świata; nie mutuje symulacji i nie staje
  się źródłem zasad walki niezależnym od autorytatywnych kolizji/occluderów.

## Kryterium akceptacji (testy punktowe + F5)

### Topologia i nawigacja

- Wszystkie cztery kopie każdego typu trasy mają identyczną długość, a żadna
  trasa nie jest dłuższa o więcej niż 10% od odpowiednika sprzed A.
- Pierwszy kontakt równocześnie utworzonych fal na symetrycznych liniach różni
  się najwyżej o około 1 s.
- Bohater przechodzi każdym typem łącznika, a typowa rotacja trwa około 8–10 s.
- Pełna fala sześciu jednostek przechodzi obok T1/T2 i wejść do przejść bez
  trwałego postoju, rozdzielenia trasy ani narastającego korka.
- Jednostki liniowe nigdy nie wybierają przejścia i nie zmieniają przypisanej
  linii. Ich marsz, walka, śmierć i kolejne fale działają jak przed A.
- Plac centralny pozostaje drożny i poza zasięgiem wszystkich istniejących wież.
- Zamknięte rezerwy lokacji przedmiotów są niedostępne; pad sklepu i wolne
  footprinty przyszłych struktur nie blokują obecnego gameplayu.

### Line-of-sight

- Testy punktowe potwierdzają, że pełny occluder blokuje nabycie i utrzymanie celu,
  autoatak jednostki, autoatak wieży oraz ręczny rozkaz ataku, a otwarte wejście
  przywraca normalną legalność celu.
- `HolyLight` nie przechodzi przez occluder i po odrzuceniu nie zużywa many ani
  cooldownu.
- Pierwszy cel i każdy skok `ChainLightning` respektują właściwy odcinek
  line-of-sight; łańcuch kończy się, gdy jedyny kolejny kandydat jest zasłonięty.
- Bot i człowiek podlegają identycznym regułom. Brak line-of-sight nie powoduje
  utknięcia aktora próbującego bez końca walczyć przez ścianę.
- Brak occludera zachowuje dotychczasowe zasięgi, priorytety, obrażenia i legalne
  cele. Widoczność świata, selekcja i minimapa pozostają globalne przed B.

### Walidacja końcowa

- Implementer uruchamia skupione testy zmienionych scenariuszy topologii,
  nawigacji i line-of-sight. A nie wymaga trzech pełnych przebiegów `4 CPU` ani
  innej sztywnej serii długich symulacji.
- Użytkownik uruchamia pełną regresję, a następnie ręczny smoke F5:
  **przygotowanie → start → przejście bohaterem między alejami → obserwacja fal
  na liniach bocznych i `diagonal` → próba targetingu/ataku/zdolności przez
  occluder i po przejściu przez otwarcie → walka na placu centralnym → wynik →
  rewanż**.
- Greybox jest czytelny w obu istniejących trybach kamery, nie wprowadza nowych
  martwych stref ruchu i zachowuje pełną pętlę sesji.
- Ostateczna akceptacja geometrii i odczucia rotacji należy do użytkownika.
  Ewentualne regresje wykryte po przyjęciu A są adresowane osobnymi fixami, bez
  dopisywania nieokreślonej bramki długich meczów do tego kontraktu.

## Handoff do kolejnych przyrostów

- **B — pełna mgła wojny** korzysta z autorytatywnych statycznych occluderów A i
  dodaje widoczność drużynową świata, minimapy, selekcji, legalności celów oraz
  informacji botów.
- **C/D** osadzają T3 i inhibitory w zarezerwowanych footprintach bez ponownego
  projektowania przebiegu linii.
- **H — Ołtarz Pieczęci Wojny** konsumuje gotowy, otwarty plac centralny. Przed
  promocją H jego zablokowany kontrakt musi zostać zsynchronizowany z wynikiem A;
  H nie przebudowuje już topologii.
- **I/L** wykorzystują odpowiednio pady sklepów i zamknięte rezerwy strzeżonych
  lokacji dopiero w swoich przyrostach.

## Wersjonowanie

- `config/version` = **0.400** — ustawia agent dev przy wdrożeniu A, poza lane
  plan-keepera.
