# F.1 — Okrążanie mobilnego celu przez jednostki — wersja do nadania przy promocji

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost F.1). Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po
> wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Zależność F jest spełniona. Werdykt
> `balance_analyst`: **OK warunkowo, bez czerwonej flagi balansowej** przy
> zachowaniu fizycznej pojemności pierścieni, rozdzieleniu slotów bojowych od
> oczekujących oraz niezmienionych zasięgach i statystykach ataku. Nie ma
> otwartych pytań produktowych.

## Cel player-facing

Po obraniu mobilnego celu autonomiczne jednostki wykorzystują dostępną
przestrzeń wokół niego zamiast tłoczyć się w małym stożku po stronie, z której
nadchodzą. Jednostki pierwszego pierścienia rozchodzą się wokół celu i nadal
normalnie atakują, a nadmiar czeka w uporządkowanym zewnętrznym pierścieniu oraz
awansuje po zwolnieniu miejsca.

Efekt ma przypominać czytelne otaczanie celu z klasycznych gier RTS, ale nie
zmienia wyboru celu, zasad aggro ani wyniku pojedynczego ataku. RVO pozostaje
warstwą lokalnego unikania kolizji; nowy kontrakt dostarcza mu rozłożone cele
dojścia, których samo avoidance nie potrafi utworzyć.

## Zdiagnozowana przyczyna i granica naprawy

`Footman._set_combat_target()` oraz okresowy repath w
`Footman._process_combat_target()` kierują wszystkich atakujących dokładnie na
`target.global_position`. Analogiczne podejście do środka mobilnego celu
występuje w pościgu `PlayerHero` i `TempestEnvoy`. `NavigationAgent3D` oraz RVO
rozdzielają kolizje na trasie, ale nie przydzielają różnych punktów końcowych,
więc grupa zachowuje wspólny stożek wejścia.

F.1 zmienia wyłącznie **nawigację po tym, gdy istniejący system wybrał legalny
mobilny cel**. Źródłem prawdy dla target selection, aggro, widoczności, LOS,
leasha, attack range, damage, cooldownu oraz legalnych kategorii celu pozostają
obecne systemy.

## Zależności i warunki wejścia

- **F — Komplet Q/W/E/R Tkacza Burz — jest `UKOŃCZONY` jako 0.406.** F.1
  konsumuje gotowy `TempestEnvoy` i kategorię prezentacyjną `SUPPORT`, ale nie
  zmienia zestawu zdolności ani lifecycle summona.
- Niezależność wcześniejszych przyrostów pozostaje bez zmian: E nie zależy od D,
  a F nie zależy od E.
- Istniejące `TargetingService`, `NavigationMovementComponent`, osobne warstwy
  `ArenaNavigationLayers.HERO` i `ArenaNavigationLayers.LINE_UNIT`, RVO oraz
  stuck recovery są fundamentem, nie zakresem przebudowy.
- Wszystkie nowe odległości konfiguracyjne są zapisywane w jednostkach
  projektowych i przechodzą przez wspólną konwersję areny. Nie wolno hardkodować
  `world_unit_scale`.

## Zakres IN

- Stabilne, target-scoped rezerwacje punktów podejścia na pierścieniach wokół
  żywego mobilnego `CombatUnit`.
- Wspólny kontrakt dla:
  - wszystkich autonomicznych `LINE_UNIT` korzystających z aktora `Footman`,
    niezależnie od typu ataku i definicji jednostki, w tym `SuperMinion`;
  - autonomicznego `TempestEnvoy`, prezentowanego jako `SUPPORT`;
  - pościgu `PlayerHero` za mobilnym celem podstawowego ataku, niezależnie od
    tego, czy cel pochodzi z ręcznego rozkazu ataku, auto-aggro gracza, czy
    autonomicznego zachowania bohatera CPU.
- Dobór slotu najbliższego sensownemu kierunkowi wejścia atakującego, z
  deterministycznym przejściem do kolejnych wolnych kątów.
- Osobny promień bojowy zależny od typu ataku, zasięgu oraz fizycznych promieni
  uczestników; jednostka ranged nie jest wciskana w dystans melee.
- Zewnętrzny pierścień oczekiwania dla nadmiarowych atakujących oraz
  deterministyczny awans po zwolnieniu slotu bojowego.
- Podążanie zarezerwowanego punktu za ruchomym celem, projekcja na właściwy
  navmesh i maskę `navigation_layers`, stabilny fallback przy przeszkodzie oraz
  brak thrashingu rezerwacji podczas zwykłego repathu.
- Jawne zwalnianie i cleanup rezerwacji przy zmianie celu, śmierci, despawnie,
  retargetowaniu, usunięciu aktora, restarcie i końcu meczu.
- Integracja z istniejącym stuck recovery i RVO bez zastępowania ich
  odpowiedzialności.
- Skupione testy czystej alokacji oraz aktywnej nawigacji z fizyką przy
  `Engine.time_scale = 1.0`.

## Zakres OUT

- Jakakolwiek zmiana target selection, priorytetów celu, aggro, reassessment,
  detection, leash, FOW, LOS albo legalnych relacji atakujący–cel.
- Zmiana attack range, damage, armor, attack cooldownu, szybkości ruchu,
  ekonomii, nagród lub liczb zdolności.
- Podejście do `BUILDING`, `TeamBase`, T1/T2/T3, Inhibitora oraz innych
  nieruchomych celów. Istniejące route/base approach pozostaje źródłem prawdy.
- Ręczny rozkaz ruchu bohatera, ground-target zdolności, ability approach oraz
  strategiczne komendy ruchu bota. `PlayerHero.issue_move()` zachowuje dokładnie
  wskazane miejsce docelowe i omija sloty walki.
- Zmiana formacji marszu 2×3, spawn slots, przebiegu linii, waypointów,
  powrotu na linię albo szybkości wspólnego marszu.
- Nowy system sterowania armią, selekcja jednostek, focus fire, body blocking
  jako osobna mechanika albo ręczne zarządzanie `SUPPORT`.
- Pełny benchmark tłumu, optymalizacja 250 aktorów i ogólna przebudowa crowd
  simulation. F.1 ma jedynie nie wprowadzić oczywistej pracy kwadratowej na
  każdą klatkę.
- Przebudowa navmesha areny, warstw, RVO, fizycznych kolizji lub ogólnego stuck
  recovery poza wąską integracją z rezerwacją slotu.

## Kontrakt slotu bojowego

### Tożsamość i własność

- Jeden współdzielony `CombatApproachSlotService` posiada pule rezerwacji
  kluczowane match-local `runtime_actor_id` celu. Slot jest unikalny dla pary
  aktywny atakujący → bieżący cel.
- Atakujący identyfikowany jest przez istniejący, nieużywany ponownie w danym
  meczu `runtime_actor_id`. Usługa nie tworzy drugiego systemu identyfikatorów
  i nie używa `get_instance_id()` jako reguły gameplay.
- Rezerwacja zawiera co najmniej: cel, atakującego, rolę
  (`MELEE_ATTACK`/`RANGED_FIRE`/`WAITING`), stabilny indeks kąta, promień,
  maskę nawigacji oraz ostatni legalny endpoint.
- Zwykły repath i przesunięcie celu aktualizują endpoint tej samej rezerwacji,
  nie przydzielają slotu od nowa. Kolejność iteracji słownika nie może wpływać
  na wynik; żądania otrzymują stabilną kolejność FIFO z remisem po
  `runtime_actor_id`.
- Pule są wspólne dla wszystkich drużyn atakujących ten sam cel. Nie ma
  przywileju, limitu ani osobnej przepustowości per team; remisy rozstrzyga
  stabilny porządek `runtime_actor_id`.

### Promień i fizyczna pojemność

Niech:

- `r_target` — promień nawigacyjny mobilnego celu wyrażony w jednostkach
  projektowych;
- `r_i`, `r_j` — promienie nawigacyjne atakujących wyrażone w jednostkach
  projektowych;
- `C = 2` — luz między slotami w jednostkach projektowych;
- `R_i` — legalny attack range atakującego w jednostkach projektowych.

Dla atakującego melee promień slotu bojowego wynosi:

`d_inner = r_target + r_i + C`.

Dla ranged:

`d_inner = max(r_target + r_i + C, R_i - 15)`.

Endpointy dwóch aktywnych rezerwacji muszą zachować co najmniej:

`r_i + r_j + C`

odległości w płaszczyźnie XZ. Pojemność nie jest stałym limitem jednostek —
wynika z obwodu, promieni uczestników, zasięgu i powyższego minimalnego odstępu.
Nowy mały config przechowuje `C = 2` oraz inset ranged `15`; oba parametry są
w jednostkach projektowych. Osobny waiting margin również wynosi `15`
jednostek projektowych; wspólna wartość domyślna nie łączy tych dwóch dźwigni
strojenia. Tolerancja dojścia do slotu przed pierwszym atakiem wynosi `10`
jednostek projektowych i również należy do tego configu.

Dla obecnych danych bazowych kontrakt daje oczekiwane pojemności:

| Atakujący / mobilny cel odniesienia | Sloty bojowe |
|---|---:|
| melee Piechur → Piechur | 6 |
| melee Piechur → bohater | 7 |
| melee Piechur → `TempestEnvoy` | 5 |
| ranged Łucznik → Piechur | 26 |
| ranged Machina → Piechur | 19 |
| ranged `TempestEnvoy` → Piechur | 16 |
| ranged Tkacz Burz → Piechur | 12 |

Wartości są skutkiem jednej formuły, a nie quota per typ. Nowy typ aktora nie
otrzymuje osobnej tabeli wyjątków.

### Kierunek wejścia i deterministyczny fallback

- Preferowany kąt to kierunek w płaszczyźnie XZ od aktualnego środka celu do
  atakującego w chwili pierwszej rezerwacji.
- Kandydaci są badani od najmniejszej bezwzględnej różnicy kątowej. Remis
  clockwise/counter-clockwise rozstrzyga stabilny indeks kąta, następnie
  `runtime_actor_id`; nie wolno losować ani używać globalnego RNG.
- Kandydat jest wolny tylko wtedy, gdy zachowuje minimalne odległości od już
  zarezerwowanych endpointów i ma legalną ścieżkę na warstwie atakującego.
- Pierwszy legalny kandydat staje się sticky. Zmiana na kolejny kąt jest
  dozwolona tylko po potwierdzonej utracie osiągalności, nie po pojedynczym
  pustym wyniku asynchronicznej mapy ani przy każdym repath.
- Zwykłe przesunięcie celu wyłącznie tłumaczy istniejący slot. Fallback jest
  dozwolony dopiero wtedy, gdy rewalidacja potwierdzi, że endpoint stał się
  rzeczywiście nieosiągalny; wybiera wtedy kolejny osiągalny kąt w tej samej
  deterministycznej kolejności i pozostaje przy nim do następnej invalidacji.
- Pierwsze przejście aktora do stanu wykonywania ataku wymaga jednocześnie:
  roli `MELEE_ATTACK` albo `RANGED_FIRE`, normalnego legalnego range/LOS oraz
  odległości najwyżej
  **10 jednostek projektowych** od zarezerwowanego endpointu. Zapobiega to
  zatrzymaniu po wejściu w attack range, zanim jednostka faktycznie rozejdzie
  się do swojego sektora.
- Po rozpoczęciu walki jej kontynuacja zachowuje obecne range, histerezę,
  cooldown i walidację celu. Ruch celu nie wymusza przełączania
  `MOVING` ↔ `FIGHTING`, dopóki istniejący kontrakt kontynuacji ataku pozostaje
  spełniony.

## Pierścień oczekiwania i awans

- Gdy żaden legalny endpoint `MELEE_ATTACK` albo `RANGED_FIRE` nie mieści
  kolejnego atakującego, otrzymuje on rezerwację `WAITING`, nigdy destination
  w środku celu.
- Promień oczekiwania wynosi:

  `d_waiting = max(R_i + 15, d_inner + 2 * r_i + C)`.

  Dzięki temu oczekujący pozostaje fizycznie za pierścieniem bojowym i poza
  własnym legalnym zasięgiem ataku. W razie zapełnienia pierwszego obwodu
  usługa może utworzyć następny koncentryczny pierścień według tej samej
  separacji; nie zmienia to priorytetu awansu.
- `WAITING` jest jawnym stanem logicznym: aktor porusza się do slotu i nigdy
  nie może zakolejkować ataku. Dla roli bojowej normalny check rzeczywistej
  odległości do celu nadal jest ostatecznym autorytetem i nie może zostać
  zastąpiony samą rolą slotu.
- Zwolnienie slotu bojowego promuje dokładnie jednego osiągalnego oczekującego.
  Pierwszeństwo ma globalnie najstarsze oczekujące żądanie w puli celu,
  z remisem po `runtime_actor_id`; numer pierścienia oczekiwania nie zmienia
  FIFO. Pozostałe rezerwacje nie są przepakowywane.
- Awans jest sticky. Jednostka nie wraca na `WAITING`, ponieważ inny atakujący
  chwilowo znalazł się bliżej, a chwilowe ominięcie przez RVO nie zmienia
  własności slotu.
- Brak postępu do slotu bojowego przez istniejące `stuck_timeout = 5 s`, przy
  istniejącym progu `stuck_progress_distance = 3,5` jednostki projektowej,
  demotuje rezerwację do `WAITING` bez zmiany legalnego celu. Wyjątkiem jest
  aktor, który już poprawnie walczy — nie traci slotu wyłącznie dlatego, że
  stoi w miejscu podczas ataku.
- Awans nie resetuje attack cooldownu, aggro, leasha ani bieżącego legalnego
  celu.

## Ruchomy cel, navmesh i kolizje

- Endpoint jest liczony względem bieżącej pozycji celu przy istniejącym rytmie
  repathu, dzięki czemu przesuwa się razem z celem. Stabilne pozostają rodzaj
  pierścienia i kąt, nie bezwzględne współrzędne świata.
- Kandydat przechodzi projekcję i test trasy na mapie atakującego z jego
  dokładną maską `navigation_layers`. `LINE_UNIT` nie może skorzystać z
  hero-only connectora, a `PlayerHero` i `TempestEnvoy` zachowują pełną warstwę
  `HERO`.
- Endpoint po projekcji jest ponownie sprawdzany pod kątem zasięgu, odstępu od
  innych rezerwacji oraz maksymalnej dozwolonej korekty. Odchylenie od punktu
  idealnego nie może przekraczać `0,5 * r_i`. Projekcja wielu kandydatów do
  tego samego narożnika nie może tworzyć pozornie unikalnych slotów.
- Pusta ścieżka zanim region i mapa zakończą synchronizację nie unieważnia
  sticky slotu. Dopiero powtarzalny brak osiągalności uruchamia fallback.
- Brak legalnego kandydata bojowego kończy się `WAITING`; żadna ścieżka błędu
  ani fallback nie może zwrócić `target.global_position`.
- Zmiana iteration ID mapy uruchamia rewalidację, ale zachowuje istniejący slot,
  jeżeli jego endpoint nadal spełnia kontrakt.
- RVO nadal oblicza bezpieczną prędkość, `CharacterBody3D` rozstrzyga kolizje,
  a `NavigationMovementComponent` śledzi trasę. Usługa slotów nie steruje
  velocity i nie omija fizyki.
- Stuck recovery może czasowo skierować jednostkę do helper pointu bez
  zwalniania rezerwacji. Dopiero istniejący finalny retarget po nieudanych
  próbach zwalnia stary slot.
- Pauza zachowuje rezerwacje i zatrzymuje ich obsługę razem z meczem. Resume nie
  może powodować masowego reassignmentu.

## Lifecycle, target switch i FOW/LOS

- Stara rezerwacja jest zwalniana przed przyjęciem nowej przy target switch,
  najpóźniej w następnym physics frame po zmianie.
- Śmierć albo despawn atakującego zwalnia jego slot. Śmierć, despawn lub utrata
  ważności celu atomowo czyści całą jego pulę najpóźniej w następnym physics
  frame. Ten sam limit dotyczy unregister oraz utraty legalności przez
  FOW/LOS/aggro.
- `_exit_tree()`, cleanup lifecycle summona, eliminacja drużyny, restart i
  koniec meczu nie mogą pozostawić rezerwacji ani referencji do zwolnionych
  aktorów. Usługa dodatkowo usuwa invalid/queued-for-deletion wpisy
  defensywnie.
- Usługa nie wyszukuje wrogów i nie może sama rozpocząć targetowania. Otrzymuje
  wyłącznie cel już zaakceptowany przez istniejący kontrakt aktora.
- Utrata FOW/LOS działa dokładnie jak obecnie: target validator aktora zrywa lub
  zachowuje cel według własnych zasad, a usługa jedynie zwalnia rezerwację po
  otrzymaniu tej decyzji. Już zakolejkowany legalny hit zachowuje obecny
  lifecycle: utrata FOW go nie anuluje, a statyczny LOS pozostaje walidowany
  według istniejących reguł. Sloty, kolejka oraz pozycje niewidocznych
  uczestników nie trafiają do snapshotu, HUD ani botów.
- Mieszane drużyny konkurują o fizyczną przestrzeń przez ten sam deterministyczny
  kontrakt, bez ujawniania prywatnych informacji któremukolwiek plannerowi.

## Decyzje balansowe

- F.1 nie zmienia żadnych statystyk. Zysk wynika wyłącznie z usunięcia
  przypadkowego korka przy wspólnym destination i jest symetrycznie dostępny
  wszystkim drużynom.
- Fizyczna pojemność, a nie liczba atakujących w aggro, ogranicza jednoczesny
  melee DPS. Dla bazowych Piechurów przeciw Piechurowi sześć slotów
  `MELEE_ATTACK` daje średnio około **53,33 efektywnego DPS** po obecnej relacji
  i armorze celu; sześciu kolejnych czeka poza zasięgiem.
- Większy mobilny cel może pomieścić więcej atakujących: siedmiu Piechurów wokół
  bohatera podnosi ten surowy punkt odniesienia do około **62,22 DPS**
  (**+16,7%** wobec celu wielkości Piechura). To oczekiwany skutek czytelnego
  footprintu, nie ukryty mnożnik przeciw bohaterom.
- Niedozwolone jest rozszerzenie pierścienia bojowego tylko po to, aby wszyscy
  agresorzy mogli jednocześnie zadawać obrażenia. Dwanaście Piechurów bez limitu
  fizycznego dawałoby około **106,67 DPS**, czyli **+100%** wobec sześciu,
  i naruszałoby warunek werdyktu.
- Ranged zachowuje dystans `R_i - 15`, o ile pozwala na to fizyczny clearance.
  F.1 nie przyciąga ranged do celu i nie daje mu dodatkowego zasięgu.
- Po F5 wolno stroić wyłącznie odstęp `C`, ranged inset, waiting margin oraz
  tolerancję dojścia do slotu w osobnym configu i po ponownej walidacji
  pojemności. Nie stroić jednocześnie attack range, damage, cooldownu ani
  promieni aktorów.

## Seam architektoniczny i ryzyka sprzężenia

- Mały `CombatApproachSlotService` posiada rezerwacje, geometrię pierścieni,
  deterministyczną alokację, projekcję/fallback, promocję i cleanup.
- Osobny `CombatApproachSlotConfig` przechowuje wyłącznie parametry tej
  mechaniki w jednostkach projektowych. Jest wstrzykiwany bez nowych getterów
  fasadowych w `MatchConfig` i bez globalnego singletonu.
- Mały niemutowalny wynik, np. `CombatApproachAssignment`, rozróżnia
  rolę `MELEE_ATTACK`/`RANGED_FIRE`/`WAITING`, tożsamość slotu i legalny
  endpoint. Aktor nie replikuje formuł ani nie interpretuje tablic usługi.
- Wąski request/participant contract przekazuje usłudze wyłącznie istniejące
  runtime IDs, pozycje, promienie nawigacyjne, attack classification/range oraz
  maskę warstwy. Usługa nie wyszukuje dzieci aktora dynamicznym `get_node()`
  i nie rozgałęzia formuł po konkretnym typie jednostki.
- `TargetingService` pozostaje właścicielem rejestru i wyboru celów. Może
  dostarczyć istniejące runtime IDs przez wąski kontrakt, ale nie przejmuje
  logiki slotów.
- `Footman`, `TempestEnvoy` i `PlayerHero` wykonują wyłącznie delegację:
  reserve/update po obraniu mobilnego celu, ustawienie zwróconego destination
  i release we wszystkich ścieżkach kończących target. Nie wolno dopisać do
  tych hotspotów lokalnych tablic kątów ani osobnych wersji algorytmu.
- `match.gd` jedynie komponuje usługę i przekazuje ją przez istniejące serwisy
  tworzące aktorów. Nie dostaje nowych reguł biznesowych ani publicznej fasady
  dla HUD/testów.
- `NavigationMovementComponent` oraz stuck recovery zachowują swoje role.
  Uogólnienie całej wysokopoziomowej orkiestracji ruchu aktorów jest OUT.
- Ryzyko sprzężenia polega na trzech ścieżkach tworzenia uczestników:
  `WaveSpawnService`, `HeroLifecycleCoordinator` i
  `TempestEnvoyLifecycleService`. Zmiany poza serwisem/configiem powinny być
  cienkim DI i delegacją; rozlanie formuł do tych ścieżek blokuje akceptację.

## Kryteria akceptacji automatycznej

### Główny scenariusz aktywnej walki

- Test uruchamia prawdziwy `Match`, pozostawia jego przetwarzanie aktywne,
  ustawia `Engine.time_scale = 1.0` i czeka przez klatki fizyki. Nie wolno
  uznać samej wartości `NavigationAgent3D.target_position` za dowód poprawy.
- Fixture ustawia **12 bazowych melee Piechurów** w jednym sektorze wejścia
  o szerokości najwyżej **60°** oraz jeden nieruchomy, żywy mobilny cel Piechura
  utrzymany przy życiu na czas pomiaru bez zmiany live statystyk.
- Po najwyżej **8 s** symulacji istnieje dokładnie **6 `MELEE_ATTACK`**
  i **6 `WAITING`**. Sześć bojowych slotów zajmuje po jednym z sześciu sektorów
  po **60°**; odstęp kątowy sąsiadów mieści się w **58–62°**, a żaden endpoint
  nie wskazuje środka celu.
- Wszystkie dwanaście rezerwacji ma unikalną tożsamość i endpoint. Każda para
  `MELEE_ATTACK` zachowuje co najmniej **24,4 jednostki projektowej** odstępu;
  wszystkie endpointy są odrębne z epsilonem **1 jednostki projektowej**. Test
  wylicza progi przez config/skalę, nie wpisuje world-unit `2.44` ani `0.1`.
- Przez kolejne **3 s** obserwacji nie zmienia się żadna rola, tożsamość slotu
  ani indeks kąta, a każdy aktor wykonuje najwyżej jedno przejście
  `MOVING` ↔ `FIGHTING`.
- Dokładnie sześć runtime IDs z rolą `MELEE_ATTACK` wykona co najmniej jeden
  podstawowy atak. Żaden `WAITING` nie atakuje, a każdy zakolejkowany atak
  spełnia istniejący legalny attack range; obecna histereza dotyczy wyłącznie
  kontynuacji już rozpoczętej walki.
- Dla celu bazowego Piechura z armorem 2 surowe rzuty 12/13/14 stają się
  11/12/13. Średnia `12 / 1,35 s` daje **8,89 DPS** per źródło, więc zmierzony
  sufit wynosi **53,33 DPS dla sześciu** i nigdy nie osiąga pułapu siedmiu
  (**62,22**) ani dwunastu (**106,67**).
- Match pozostaje aktywny podczas pomiaru, więc test obejmuje rzeczywiste
  śledzenie ścieżki, RVO, `CharacterBody3D`, cooldown i
  `CombatResolver`.

### Ruchomy cel, release i overflow

- W otwartym terenie cel wykonuje prostą translację **60 jednostek
  projektowych przez 3 s**. Endpointy przesuwają się razem z nim, lecz każdy
  atakujący zachowuje rolę, tożsamość slotu i indeks kąta przez wszystkie
  zwykłe repathy. Przy każdej aktualizacji względny promień endpointu odchyla
  się najwyżej o **1 jednostkę projektową**.
- Aktualizacja destination nie przekracza istniejącego rytmu: **5/s** dla
  `Footman` i `TempestEnvoy` (0,20 s) oraz około **6,67/s** dla `PlayerHero`
  (0,15 s). Sam ruch celu nie rezerwuje ponownie ani nie przepakowuje puli.
  Po zatrzymaniu wszyscy osiągalni atakujący wracają do prawidłowego slotu lub
  ataku bez resetu cooldownu.
- Target switch zwalnia stary slot przed przydziałem nowego. Śmierć i despawn
  atakującego zwalniają jeden slot, a śmierć/despawn celu usuwa całą jego pulę
  bez wpisów po kolejnym physics frame.
- Target change, śmierć, unregister oraz utrata legalności przez FOW/LOS/aggro
  zwalniają rezerwację w ciągu najwyżej **jednego physics frame**.
- Po zwolnieniu jednego `MELEE_ATTACK` dokładnie najstarszy oczekujący,
  z remisem po `runtime_actor_id`, awansuje w następnym physics frame.
  Pozostałe sloty zachowują tożsamość i kąt, a wypromowana jednostka zaczyna
  atakować dopiero po wejściu w rzeczywisty legalny zasięg i odległość najwyżej
  10 jednostek projektowych od endpointu. Awans nie resetuje cooldownu ani
  aggro.
- Brak postępu do slotu bojowego przez live `stuck_timeout` demotuje dokładnie
  tę jednostkę do `WAITING` bez target switch; już walczący aktor pozostaje
  właścicielem slotu.
- Cleanup summona, eliminacja, restart, wynik i rewanż pozostawiają zero
  rezerwacji ze starego meczu.

### Navmesh, warstwy i fallback

- Test przy przeszkodzie navmesh ustawia preferowany kąt w miejscu
  nieosiągalnym lub poza właściwym polygonem. Alokator wybiera pierwszy
  deterministyczny, osiągalny fallback, zachowuje go przez repathy i nie
  projektuje wielu slotów do jednego endpointu narożnika.
- Test serwera najpierw czeka, aż
  `NavigationServer3D.region_get_iteration_id(region_rid) > 0`, potem przez
  `physics_frame` czeka na kontrolną trasę mapy. Dopiero następnie wyłącza
  asynchroniczne iteracje, wykonuje `map_force_update()` i sprawdza
  `NavigationServer3D.map_get_path()` z dokładną maską warstwy.
- Dla tego samego układu `LINE_UNIT` otrzymuje niepustą legalną ścieżkę na
  `ArenaNavigationLayers.LINE_UNIT` bez skrótu hero-only, a bohater lub
  `TempestEnvoy` na `ArenaNavigationLayers.HERO`. Endpoint po projekcji nadal
  spełnia range i minimalną separację, a przesunięcie względem ideału nie
  przekracza połowy promienia nawigacyjnego atakującego.
- Nieosiągalne kandydatury są nieobecne w rezerwacjach; przeszkoda może
  wyłącznie zmniejszyć pojemność bojową, nigdy ścisnąć sloty poniżej
  clearance. Jeżeli warstwa oferuje wystarczające pole, wszystkie 12 aktorów
  nadal dostaje unikalny endpoint bojowy albo `WAITING`.
- Pojedynczy pusty wynik podczas asynchronicznej aktualizacji mapy nie zmienia
  slotu. Powtarzalna rzeczywista niedostępność uruchamia dokładnie jeden
  fallback, bez oscylacji.
- W trzysekundowej obserwacji nieruchomego układu nie ma zmiany destination
  większej niż **1 jednostka projektowa** bez ruchu celu/iteration mapy ani
  powtarzalnego thrashingu attack/move.

### Pozostali konsumenci i granice

- Dwunastu Łuczników otrzymuje dwanaście ról `RANGED_FIRE` na pierścieniu
  `R_i - 15` (bazowa pojemność wynosi 26) i zero `MELEE_ATTACK`. Machina,
  `TempestEnvoy` i ranged `PlayerHero` stosują tę samą formułę, zachowują
  legalny zasięg i nie blokują melee przez wspólne destination w środku.
- W mieszanym scenariuszu melee+ranged pojemność melee pozostaje dokładnie taka
  sama jak bez ranged; firing ring nie kradnie slotów `MELEE_ATTACK`.
- `PlayerHero` używa wspólnego slotu przy manualnym i automatycznym pościgu za
  mobilnym `CombatUnit`; obejmuje to bohatera CPU bez osobnego kontraktu bota.
- Ręczny `issue_move()` bohatera zachowuje dokładnie wskazany destination i nie
  tworzy rezerwacji. Ability approach, ruch strategiczny bota, budynki,
  podejście do bazy, waypointy oraz marsz 2×3 pozostają bez zmian.
- Mieszani atakujący z co najmniej dwóch drużyn otrzymują globalnie unikalne
  sloty bez team quota. Powtórzenie fixture z tym samym stanem daje identyczne
  rodzaje pierścieni, kąty i kolejność promocji przy tym samym master seedzie,
  a alokacja nie konsumuje żadnego strumienia RNG.
- Niewidoczny/nielegalny cel nie tworzy nowej rezerwacji. Utrata LOS/FOW
  powoduje dokładnie istniejącą decyzję target validatora, bez danych slotów
  w snapshotach, HUD lub plannerze bota.
- Istniejące skupione regresje formacji marszu, stuck recovery, komend bohatera,
  nawigacji warstwowej, FOW/LOS i `TempestEnvoy` pozostają zielone.

## Ręczna weryfikacja F5

Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz smoke
F5:

1. Przejdź **przygotowanie → start** i przy prędkości dokładnie **1×** wywołaj
   kilka dużych fal z jednego kierunku przeciw jednemu żywemu mobilnemu celowi.
2. Obserwuj melee: pierwszy pierścień ma rozchodzić się wokół celu zamiast
   tworzyć stożek, a nadmiar ma czekać na zewnątrz bez zbiegania do środka.
3. Obserwuj Łuczników, Machiny i `TempestEnvoy`: mają zachować własny dystans
   ataku, unikalne kierunki podejścia i ciągłość ataków.
4. Poruszaj celem, zatrzymaj go przy ścianie i przeszkodzie navmesh. Sloty mają
   podążać bez drżenia, używać osiągalnego fallbacku i nie przepychać
   `LINE_UNIT` przez hero-only connector.
5. Wymuś zmianę celu, śmierć, despawn oraz kolejne zwolnienia slotów bojowych.
   Oczekujący mają awansować pojedynczo, bez masowego przetasowania i korka.
6. Sprawdź ręczny i automatyczny atak bohatera oraz zachowanie CPU. Następnie
   wydaj zwykły ręczny rozkaz ruchu i potwierdź dokładnie wskazany destination
   bez wpływu slotów.
7. Zerwij LOS i widoczność celu; nie może powstać pościg ani informacja spoza
   istniejących zasad FOW. Sprawdź mieszane drużyny walczące o ten sam cel.
8. Włącz pauzę w trakcie otaczania i wróć do gry przy **1×**. Rezerwacje mają
   pozostać stabilne, bez skoku, drżenia i nowego stożka po resume.
9. Dokończ **mecz → wynik → rewanż**. Nowy mecz nie może odziedziczyć żadnego
   slotu ani kolejki poprzedniej instancji.

## Wersjonowanie

- Wersja F.1 zostanie nadana przy indywidualnej promocji. Pole
  `config/version` ustawia agent dev po wdrożeniu F.1, poza lane plan-keepera.
