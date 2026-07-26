# A.1 — Korekta topologii: zachowanie pierwotnego przebiegu linii — wersja 0.401

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost A.1). Opis wdrożonych mechanik: `GAME.md` (aktualizuje agent dev po
> wdrożeniu).
>
> **Status kontraktu: GOTOWY.** A jest ukończony. A.1 koryguje wyłącznie
> nieautoryzowaną deformację pierwotnych tras wprowadzoną przez A i zachowuje
> pozostałe rezultaty tego przyrostu. B pozostaje zablokowany do ukończenia A.1.

## Cel (player-facing)

Przywrócić przebieg wszystkich linii ze stanu bezpośrednio sprzed A, aby nowe
korytarze, przejścia i bariery wzbogacały znaną arenę, zamiast zmieniać geometrię
jej głównych tras. Linie boczne nie są wyginane do wnętrza mapy, a trasy
`diagonal` nie są lokalnie przesuwane w celu dopasowania terenu.

Gracz zachowuje osiem przejść między alejami, czytelne korytarze 2.5D, statyczne
zasłanianie line-of-sight i otwarty plac centralny. To teren oraz przejścia mają
zostać dopasowane do pierwotnych linii — nigdy odwrotnie.

## Zależności / warunki wejścia

- **A — docelowa topologia mapy — jest `UKOŃCZONY`.** A.1 jest korektą jego
  geometrii, a nie ponowną implementacją całego przyrostu.
- Punktem odniesienia jest ostatni działający stan bezpośrednio sprzed rozpoczęcia
  A: arena **739×739**, Bazy w `(±327, ±327)` oraz ówczesne osie, waypointy i
  długości tras `side_left`, `side_right` i `diagonal`.
- Autorytatywnym technicznym źródłem współrzędnych jest ostatnia rewizja Git sprzed
  pierwszej zmiany topologii wykonanej w A. Trasy nie mogą być rekonstruowane
  „na oko” z obecnego łukowego układu.
- A.1 musi zostać ukończony przed B — pełną mgłą wojny. B konsumuje dopiero
  skorygowaną geometrię oraz zachowane occludery A.

## Decyzje wiążące

- Zachowywany jest **dokładny przebieg linii ze stanu bezpośrednio sprzed A**, a nie
  tylko ich ogólna rola lub przybliżony kształt.
- W pierwszym i obecnie autoryzowanym wariancie pozostają: arena **739×739**, Bazy
  `(±327, ±327)`, pierwotne waypointy, kolejność odcinków i długości tras.
- Nie wolno wyginać, wygładzać, przesuwać ani wydłużać linii w celu utworzenia
  miejsca na przejście, barierę, plac lub przyszły footprint.
- Pozostają dokładnie **8** przejść `diagonal ↔ side_left/side_right`, osobny
  routing armii, korytarze i bariery 2.5D, statyczne occludery, otwarty plac
  centralny oraz rezerwy przyszłych struktur, sklepów i strzeżonych lokacji.
- Jeżeli element terenu lub rezerwa koliduje z pierwotną trasą, zmieniany jest ten
  element, nie trasa. Korekta zachowuje czterokrotną symetrię.
- Jednolite przeskalowanie całego pierwotnego układu jest wyłącznie planem
  awaryjnym. Implementer nie może uruchomić go samodzielnie.

## Zakres IN

- Odtworzenie ze stanu sprzed A wszystkich osi i waypointów tras
  `side_left`, `side_right` oraz `diagonal` dla czterech drużyn.
- Przywrócenie wynikających z tych tras położeń spawnów, punktów prowadzących fal
  oraz T1/T2, bez zmiany profili lub bramkowania struktur.
- Usunięcie łagodnych łuków linii bocznych, referencyjnych punktów łuku i każdej
  lokalnej korekty szprych, która nie występowała przed A.
- Dopasowanie geometrii korytarzy, ścian, grzbietów, ruin, navmesha i kolizji do
  przywróconych tras.
- Zachowanie dokładnie ośmiu przejść dla bohaterów, z końcami wpiętymi w
  odpowiednie aleje między T2 i T1, bez deformowania osi głównych tras.
- Zachowanie osobnej nawigacji jednostek liniowych, która uniemożliwia wybór
  przejść oraz zmianę przypisanej linii.
- Zachowanie wspólnej reguły statycznego line-of-sight dla targetingu, wież,
  podstawowych ataków i zdolności celowanych.
- Utrzymanie otwartego placu centralnego i nieaktywnych rezerw pod T3,
  inhibitory, Ołtarz, sklepy i cztery strzeżone lokacje. Ich greybox ma ustąpić
  pierwotnym trasom i może zostać przesunięty minimalnie oraz symetrycznie, jeśli
  jest to konieczne do usunięcia kolizji.
- Aktualizacja minimapy oraz danych świata tak, aby odzwierciedlały przywrócone
  linie bez rozjazdu z nawigacją i prezentacją.

## Zakres OUT

- Nowe projektowanie przebiegu linii, alternatywne łuki, skróty lub zmiana liczby
  i ról tras.
- Samodzielne powiększenie areny, przesunięcie Baz albo jednolite przeskalowanie
  układu bez osobnej akceptacji użytkownika.
- Usunięcie przejść, zmiana ich liczby albo otwarcie bezpośredniego skrótu
  `side_left ↔ side_right`.
- Zmiana zasad line-of-sight, docelowego routingu armii lub mechanik wdrożonych
  przez A, które nie wynikają bezpośrednio z przywrócenia tras.
- Pełna mgła wojny, T3, inhibitory, `SuperMinion`, Ołtarz, sklep, przedmioty,
  strażnicy lokacji albo jungla.
- Zmiana ekonomii, fal, statystyk, zasięgów, prędkości ruchu, walki, botów lub
  zasad meczu.
- Finalne assety środowiska, końcowe oświetlenie i art pass.

## Autorytatywny baseline tras

Baseline A.1 jest stanem projektu bezpośrednio przed pierwszą zmianą topologii A,
po wcześniejszym powiększeniu areny do 739×739. Dla każdej trasy należy odzyskać:

- pełną uporządkowaną listę waypointów;
- osie i kierunki odcinków;
- długość całej trasy;
- powiązane spawny i punkty prowadzące fal;
- położenia T1/T2 wynikające z tej trasy;
- czterokrotną symetrię kopii.

Nie wystarcza zachowanie prostego wyglądu. Dane po A.1 mają odpowiadać baseline’owi
liczbowo, z tolerancją wyłącznie na precyzję obliczeń zmiennoprzecinkowych. Jeżeli
obecna geometria korytarza przecina odzyskaną oś, należy przesunąć lub przebudować
geometrię korytarza.

## Przejścia, routing i teren

- Każda z czterech szprych `diagonal` zachowuje dwa przejścia: jedno do
  `side_left` i jedno do `side_right` — łącznie dokładnie osiem.
- Oba końce przejścia wpadają między T2 i T1 odpowiednich tras. Przejście nie
  omija T2, przyszłej T3 ani nie otwiera bezpośrednio dziedzińca Bazy.
- Zachowane zostają parametry A: nominalna szerokość **14–16** jednostek, bez
  trwałego spadku poniżej **14**, oraz docelowa rotacja bohatera około **8–10 s**.
- Parametry przejścia stroi się przez jego własny przebieg i otaczający teren,
  nie przez zmianę linii głównej.
- Wejście nie może zwężać głównej alei, przecinać footprintu wieży ani powodować
  postoju pełnej sześcioslotowej formacji.
- Jednostka liniowa pozostaje od spawnu do śmierci na przypisanej trasie. Jej
  nawigacja nie udostępnia przejść, nawet jeżeli byłyby geometrycznie krótsze.
- Bohater człowieka i bohaterowie CPU korzystają z tych samych przejść i navmesha.
  A.1 nie dodaje nowej strategii rotacji botów.
- Bariery nadal jednoznacznie oddzielają korytarze, blokują ruch i są wspólnymi
  statycznymi occluderami walki. Nie mogą nachodzić na odzyskane trasy.

## Plac centralny i rezerwy

- Plac centralny pozostaje otwarty, drożny i zarezerwowany pod przyszły Ołtarz.
  Przebieg `diagonal` przez centrum odpowiada baseline’owi; plac dopasowuje się
  do niego bez tworzenia ronda ani objazdu.
- Plac pozostaje poza zasięgiem T1/T2 i mieści bohaterów oraz przechodzące fale.
- Footprinty T3 i inhibitorów pozostają wolne wzdłuż właściwych linii, ale nie
  mogą wymuszać ich przesunięcia.
- Cztery nieaktywne rezerwy strzeżonych lokacji i cztery pady przyszłych sklepów
  pozostają symetryczne, nie blokują bieżącego gameplayu i nie sugerują aktywnej
  zawartości.
- Jeżeli zachowanie obecnej pozycji rezerwy koliduje z baseline’em, rezerwę można
  przesunąć minimalnie i symetrycznie. Nie wolno w tym celu ruszyć linii, Bazy ani
  aktywnej struktury.

## Warunkowa bramka powiększenia mapy

Implementacja zaczyna się i ma zostać ukończona na arenie 739×739. Powiększenie
nie jest częścią obecnie autoryzowanego zakresu.

Jeżeli implementer stwierdzi, że wszystkich wiążących warunków nie da się spełnić
jednocześnie bez deformacji tras, musi zatrzymać implementację przed zmianą
rozmiaru i przedstawić użytkownikowi:

1. konkretną kolizję lub ograniczenie, którego nie da się usunąć przez zmianę
   przejścia, terenu albo rezerwy;
2. minimalny proponowany jednolity współczynnik skali całego pierwotnego układu;
3. wynikające pozycje Baz, wymiary areny i długości tras;
4. wpływ na czas marszu fal, rotację bohatera, kamerę i minimapę.

Dopiero osobna akceptacja użytkownika pozwala zaktualizować ten kontrakt i
zastosować jednolite skalowanie. Niedozwolone są lokalne przesunięcia, rozciąganie
pojedynczych tras oraz rozszerzenie wykonane „przy okazji”.

## Relacja do archiwalnego A

`docs/spec/archive/A-docelowa-topologia-mapy.md` pozostaje historycznym kontraktem
wdrożonego A i nie jest przepisywany wstecznie. A.1 jawnie zastępuje w nim tylko:

- wymaganie łagodnego wygięcia linii bocznych;
- referencyjny łuk i jego współrzędne;
- dopuszczenie wydłużenia lub lokalnego przesuwania tras w celu zmieszczenia
  przejść, placu albo terenu;
- kryteria akceptacji zależne od tego zmienionego przebiegu.

Pozostałe rezultaty A pozostają obowiązujące, o ile nie kolidują z zasadą
pierwszeństwa baseline’u tras. Po wdrożeniu A.1 agent dev aktualizuje `GAME.md`,
aby opis działającej gry nie przypisywał liniom bocznym łukowego przebiegu.

## Seam architektoniczny

A.1 jest korektą danych i geometrii, nie pretekstem do nowej warstwy systemowej:

- Trasy, spawny, struktury i przejścia pozostają w autorytatywnych danych
  topologii; współrzędne nie są kopiowane do aktorów.
- Geometria korytarzy, navmesh armii, navmesh bohaterów i minimapa konsumują to
  samo źródło tras zamiast utrzymywać rozbieżne ręczne kopie.
- Jednostki liniowe nadal znają własną trasę, ale nie znają przejść ani całej mapy.
- Wspólny kontrakt line-of-sight i istniejące occludery pozostają bez zmian zasad.
- `match.gd`, `player_hero.gd`, `footman.gd` i `match_hud.gd` nie otrzymują nowej
  logiki topologii. Jeżeli korekta wymaga jej dopisania w którymś z hotspotów,
  implementer ma najpierw wydzielić wąski seam albo zgłosić problem sprzężenia.

## Kryterium akceptacji (testy punktowe + F5)

### Baseline i symetria

- Arena ma 739×739, a Bazy pozostają w `(±327, ±327)`.
- Każda lista waypointów, kolejność odcinków i długość trasy odpowiada stanowi
  bezpośrednio sprzed A z tolerancją wyłącznie na precyzję obliczeń.
- Linie boczne nie mają łuków wprowadzonych przez A, a `diagonal` nie zawiera
  lokalnych korekt nieobecnych w baseline’ie.
- Cztery kopie tego samego typu trasy pozostają dokładnie symetryczne.
- Spawny oraz T1/T2 znajdują się w położeniach wynikających z przywróconych tras;
  bramkowanie T1 → T2 → Baza działa bez zmian.

### Nawigacja i przejścia

- Bohater przechodzi każdym z ośmiu przejść, a typowa rotacja trwa około 8–10 s.
- Pełna fala sześciu jednostek przechodzi obok T1/T2 i wejść do przejść bez
  trwałego postoju, rozdzielenia trasy ani narastającego korka.
- Jednostki liniowe nigdy nie wybierają przejścia, nie skracają trasy i nie
  zmieniają przypisanej linii.
- Żadne przejście nie omija wymaganej struktury ani nie tworzy bezpośredniego
  skrótu między dwiema liniami bocznymi.

### Zachowanie rezultatów A

- Statyczny occluder nadal blokuje nabycie i utrzymanie celu, ataki jednostek i
  wież, ręczny rozkaz ataku oraz właściwe odcinki `HolyLight` i
  `ChainLightning`; otwarte wejście zachowuje normalną legalność celu.
- Plac centralny jest drożny i poza zasięgiem istniejących wież.
- Rezerwy przyszłych struktur, sklepów i lokacji pozostają nieaktywne oraz nie
  blokują spawnu, fal, odnowy ani bohaterów.
- Minimapa, selekcja, oba tryby kamery, boty i pełna pętla meczu działają na
  przywróconej geometrii.
- Przed B świat, selekcja i minimapa pozostają globalnie widoczne.

### Walidacja końcowa

- Implementer uruchamia skupione testy baseline’u tras, symetrii, routingu,
  przejść, struktur i line-of-sight.
- Jeżeli wariant 739×739 nie spełnia kontraktu, implementer zatrzymuje pracę na
  bramce powiększenia; nie obchodzi kryterium deformacją tras.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz ręczny
  smoke F5:
  **menu główne → przygotowanie → start → marsz fal wszystkimi typami tras →
  przejście bohaterem między alejami → walka i targeting przy occluderach → plac
  centralny → zniszczenie struktur i Bazy → wynik → rewanż**.
- Ostateczna akceptacja geometrii i ewentualnej potrzeby skalowania należy do
  użytkownika.

## Wersjonowanie

- `config/version` = **0.401** — ustawia agent dev przy wdrożeniu A.1, poza lane
  plan-keepera.
