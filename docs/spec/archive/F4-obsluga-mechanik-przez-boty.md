# F4 — Obsługa wdrożonych mechanik przez boty — wersja 0.359

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost F4). Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev
> po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** F3.2 jest ukończony. Zakres funkcjonalnego bota
> Normal — wraz z konfiguracją uczestników, stałym planem ekonomii, priorytetami
> bohatera, użyciem Q i bramkami pomiarowymi — został zatwierdzony i przyrost może
> przejść do implementacji.

## Cel (player-facing)

Bot profilu Normal ma uczciwie korzystać z wdrożonych mechanik zamiast pozostawać
przy sześciu darmowych Piechurach i pasywnym bohaterze. Każda drużyna bota rozwija
stały, czytelny skład fal, używa wspólnego portfela do produkcji i ulepszeń,
prowadzi bohatera wraz z armią, broni zagrożonej Bazy oraz rozwija i legalnie
wykorzystuje Q.

Bot nie ma grać perfekcyjnie. Jego ograniczona częstotliwość decyzji, stały plan
i brak adaptacyjnych kontr pozostają świadomymi cechami profilu Normal. Celem F4
jest wiarygodny przeciwnik korzystający z tej samej pętli co gracz oraz uzyskanie
reprezentatywnego pomiaru pełnego meczu przed rozpoczęciem G.

F4 pozwala też skonfigurować każdy z czterech slotów drużyn jako `HUMAN` albo
`CPU`. Domyślny mecz pozostaje układem jednego człowieka i trzech botów, ale
użytkownik może uruchomić pełny mecz `4 CPU` i obserwować go bez przejmowania
kontroli nad którąkolwiek drużyną.

## Zależności / warunki wejścia

- **F3.2 — docelowe statystyki i audyt balansu walki — `UKOŃCZONY`.**
- Ceny, statystyki, liniowe ulepszenia, kategorie celów i dane Q z F3.2 pozostają
  bez zmian.
- Mecz zachowuje cztery stałe sloty drużyn. Każdy slot jest konfigurowany jako
  `HUMAN` albo `CPU`; F4 dopuszcza zero lub jednego człowieka, a jedynym profilem
  CPU jest Normal.
- Bot korzysta z tego samego portfela, punktów zdolności, many, cooldownów,
  prywatnego snapshotu i team-scoped API transakcji co gracz.
- Istniejące progi Recovery profilu Normal, `30%` do rozpoczęcia odwrotu i `65%`
  do powrotu, są autoryzowanym punktem wejścia i nie są przestrajane.
- Wszystkie zachowania niewymienione w tym kontrakcie zachowują bieżące działanie.

## Punkt wyjścia

F4 rozwija istniejący fundament zamiast tworzyć równoległą AI:

- bot potrafi już kupować Attack, Armor i Construction ze wspólnego portfela;
- decyzja ekonomiczna jest wykonywana co `0.5 s`;
- `LaneCompositionPlanner` nie wykonuje jeszcze płatnej produkcji i utrzymuje
  wyłącznie sześciu darmowych Piechurów;
- prywatny snapshot zawiera skład linii, odblokowania i ceny, a istniejące API
  udostępnia team-scoped próby odblokowania typu, zakupu i sprzedaży slotu;
- bohater bota zna wyłącznie cykl Recovery i nie prowadzi natarcia;
- bot nie rozwija ani nie używa Q;
- przygotowanie meczu zakłada obecnie stały układ jednej drużyny człowieka i
  trzech drużyn botów.

Te fakty określają miejsce rozszerzenia. Nie są zgodą na duplikowanie portfela,
transakcji, kalkulatorów ani walidacji legalnego celu.

## Zakres IN

- Jeden deterministyczny arbiter wspólnego budżetu produkcji i ulepszeń drużyny.
- Odblokowanie Łucznika i Machiny oraz płatne uzupełnienie wszystkich trzech linii.
- Stały docelowy skład `3 Piechurów / 2 Łuczników / 1 Machina` per linia.
- Chronione pakiety tech + pierwsza jednostka i awaryjne Construction.
- Automatyczne wydawanie legalnych punktów na Q.
- Nieperfekcyjne, legalne używanie `HolyLight` i `ChainLightning`.
- Maszyna priorytetów bohatera: Recovery, obrona Bazy, bezpieczeństwo Wieży
  i eskorta.
- Stała kolejność linii bez porównywania siły frontów.
- Respektowanie zasięgów Wież i bramkowania T1 → T2 → Baza.
- Konfiguracja typu `HUMAN`/`CPU` na każdym z czterech slotów drużyn, z
  domyślnym układem `1 HUMAN + 3 CPU` i prawidłowym wariantem `4 CPU`.
- Obserwacja meczu `4 CPU` przez swobodną kamerę, zaznaczanie encji i read-only
  kontekst Czerwonej drużyny bez przejmowania jej sterowania.
- Dev-only diagnostyka decyzji, zakupów, Q, eliminacji i czasu meczu.
- Skupione testy plannerów i konfiguracji uczestników oraz pomiar co najmniej
  trzech pełnych meczów `4 CPU`.

## Zakres OUT

- Sprzedaż jednostek, przebudowa zajętych slotów i counter-buildy.
- Adaptacyjny wybór najlepszego frontu, porównywanie siły armii i oportunistyczne
  przeskakiwanie między liniami.
- Kiting, uniki, ręczne focus fire, mikrosterowanie jednostkami i koordynacja
  z pozostałymi botami.
- Przewidywanie decyzji gracza, planowanie many pod przyszłe zdolności i globalna
  optymalizacja łańcucha `ChainLightning`.
- Implementacja albo używanie W/E/R.
- Nowy poziom trudności, ukryte mnożniki, darmowe zasoby, darmowe rangi lub inne
  przewagi niedostępne graczowi.
- Więcej niż jeden uczestnik `HUMAN`, lokalny multiplayer i sieciowy multiplayer;
  obsługa do czterech ludzi będzie osobnym, dużym przyrostem poza F4.
- Wybór bohatera osobno dla każdego CPU oraz opcja `RANDOM` dla CPU i człowieka.
- Pełna adaptacyjna AI, zaawansowana strategia i koordynacja botów — zakres H.
- Ołtarz, `AssaultSigil`, `RunicAssault` i pozostały zakres G.
- Zmiana docelowych statystyk i ekonomii F3.2 w celu sztucznego osiągnięcia czasu
  meczu. Wynik poza bramką wymaga jawnej ponownej decyzji balansowej.

## Wspólne reguły decyzji

- Decyzje ekonomii i użycia Q są oceniane co `0.5 s` czasu symulacji. Profil
  Normal nie skraca tego interwału przy dostępności celu.
- F4 nie używa RNG do wyboru linii, zakupów, celów strategicznych ani celów Q.
- Każdy nierozstrzygnięty remis kończy stabilny `runtime_actor_id` albo stabilny
  identyfikator danych/slotu, zależnie od domeny.
- Planner najpierw czyta autorytatywny snapshot, potem zwraca intencję. Mutację
  wykonuje istniejące API domenowe; planner nie zapisuje bezpośrednio do portfela,
  składu, statystyk ani aktora.
- Odrzucona intencja nie zużywa złota, punktu zdolności, many ani cooldownu.
  W następnym cyklu bot ponownie uzgadnia plan z bieżącym snapshotem.
- Stan już osiągnięty inną legalną ścieżką, np. przez narzędzie developerskie,
  jest pomijany. Bot nie kupuje ponownie techu, poziomu ani obsadzonego slotu.

## Konfiguracja uczestników i mecz `4 CPU`

### Konfiguracja slotów

- Ekran przygotowania pokazuje na każdym z czterech slotów drużyn wybór
  `HUMAN`/`CPU`.
- Prawidłowa konfiguracja zawiera zero albo jednego uczestnika `HUMAN`.
  Wybranie `HUMAN` na innym slocie automatycznie przełącza dotychczasowy slot
  człowieka na `CPU`; nie powstaje przejściowy stan z dwoma ludźmi.
- Przełączenie jedynego `HUMAN` na `CPU` daje prawidłowy układ `4 CPU`, dla
  którego przycisk rozpoczęcia meczu pozostaje dostępny.
- Pierwsze przygotowanie po uruchomieniu aplikacji domyślnie ustawia Czerwoną
  drużynę jako `HUMAN`, a trzy pozostałe jako `CPU`.
- `Zagraj ponownie` zachowuje pełną konfigurację uczestników. `Zmień wybór`
  wraca do tej samej konfiguracji i pozwala ją edytować. Dopiero nowe
  uruchomienie aplikacji przywraca domyślny układ `1 HUMAN + 3 CPU`.
- Slot `CPU` korzysta z profilu Normal i istniejącej reguły przydziału bohatera.
  Istniejący wybór bohatera człowieka dotyczy wyłącznie aktualnego slotu
  `HUMAN`; F4 nie dodaje wyboru bohatera per CPU ani opcji `RANDOM`.
- Przy starcie każdy slot `CPU`, niezależnie od koloru drużyny, otrzymuje pełną
  obsługę bota: ekonomię, rozwój Q i sterowanie bohaterem według reguł F4.

### Obserwacja bez ludzkiej drużyny

- Mecz `4 CPU` nie ma drużyny ani bohatera sterowanych przez człowieka.
  Standardowe wejście gracza nie może wydawać żadnemu botowi rozkazów ruchu,
  ataku ani użycia zdolności.
- Swobodna kamera, zaznaczanie encji, minimapa, diagnostyka i normalna prezentacja
  meczu pozostają dostępne.
- HUD używa prywatnego snapshotu Czerwonej drużyny jako kontekstu obserwacji,
  ale jest dla zwykłych akcji read-only: nie emituje zakupów, sprzedaży,
  odblokowań, rozwoju ani rzutów zdolności. Kontekst obserwacji nie nadaje
  Czerwonej drużynie typu `HUMAN` i nie przerywa decyzji jej bota.
- Dev tools zachowują dotychczasowe, jawnie deweloperskie działanie, ale ich użycie
  dyskwalifikuje przebieg z bramki czasu meczu.
- Wynik, ekran rezultatu, rewanż i powrót do przygotowania działają tak samo jak
  dla domyślnego meczu; zwycięzcą może zostać dowolna drużyna CPU.

## Ekonomia i wspólny budżet

### Docelowy skład linii

Każda z trzech linii ma ostatecznie ten sam układ:

```text
przód: Piechur | Piechur | Piechur
tył:   Łucznik | Machina | Łucznik
```

- Dwa darmowe Piechury startowe pozostają na swoich przednich slotach.
- Bot dokupuje trzeciego Piechura na wolny przedni slot.
- Machina zajmuje środkowy tylny slot, a Łucznicy oba tylne skrzydła.
- Pierwszy Łucznik trafia na stabilnie pierwszy tylny slot skrzydłowy; drugi na
  pozostały. Kolejność nie zależy od orientacji kamery ani pozycji świata.
- Pełny skład jest celem, nie sugestią. Bot nie zastępuje go inną kompozycją F4.

Od darmowego stanu wejściowego pełne trzy linie wymagają 3 dodatkowych Piechurów,
6 Łuczników, 3 Machin oraz obu techów. Łączny koszt wynosi `3450` złota. Razem
z trzema pełnymi gałęziami ulepszeń za `3150` pełny rozwój kosztuje `6600` złota.

### Jeden arbiter wydatków

Wszystkie zakupy produkcji i ulepszeń przechodzą przez jeden arbiter. Istniejący
zakup ulepszeń nie może niezależnie wydać złota zarezerwowanego przez plan składu,
a `LaneCompositionPlanner` nie mutuje portfela samodzielnie. W jednym cyklu
arbiter wybiera najwyżej jedną akcję planu, z wyjątkiem zatwierdzonego atomowego
pakietu tech + pierwsza jednostka.

### Chronione pakiety tech + pierwsza jednostka

- Łucznik jest odblokowywany dopiero po zgromadzeniu `650` złota i potwierdzeniu
  wolnego docelowego slotu: `500` na tech oraz `150` na pierwszego Łucznika.
- Machina jest odblokowywana dopiero po zgromadzeniu `1250` złota i potwierdzeniu
  wolnego docelowego slotu: `1000` na tech oraz `250` na pierwszą Machinę.
- Walidacja obejmuje cały pakiet przed pierwszą mutacją. Pomiędzy odblokowaniem
  a zakupem jednostki inny planner nie może wydać złota.
- Sukces pakietu pozostawia odblokowany typ i obsadzony pierwszy slot w ramach
  jednej decyzji ekonomicznej. Nie powstaje stan „kupiony tech bez środków na
  pierwszą jednostkę”.
- Jeśli pełna walidacja nie przejdzie, pakiet nie mutuje żadnego stanu.
- Jeśli tech był już legalnie odblokowany, bot pomija jego koszt i realizuje
  wyłącznie brakujący krok składu po zgromadzeniu ceny jednostki.

### Bazowa kolejność wydatków

Dla świeżego meczu plan przebiega następująco:

1. Zachowaj startowe `200` złota i oszczędzaj do pakietu Łucznika za `650`.
2. Atomowo kup Archer tech i pierwszego Łucznika na tylnym skrzydle `diagonal`.
3. Kup Attack L1 za `150`.
4. Oszczędzaj do pakietu Machiny za `1250`.
5. Atomowo kup Siege tech i Machinę na środkowym tylnym slocie `diagonal`.
6. Dokup trzeciego Piechura na przedni slot `diagonal`.
7. Dokup drugiego Łucznika na pozostałe tylne skrzydło `diagonal`.
8. Kup Armor L1.
9. Rozbuduj linie boczne parami, zawsze najpierw `side_left`, potem
   `side_right`:
   1. trzeci Piechur na obu liniach;
   2. pierwszy Łucznik na obu liniach;
   3. Machina na obu liniach;
   4. drugi Łucznik na obu liniach.
10. Po osiągnięciu `3/2/1` na wszystkich liniach kupuj gałąź o najniższym
    aktualnym poziomie. Remis rozstrzyga kolejność Attack → Armor → Construction.

Po osiągnięciu L3 we wszystkich gałęziach i docelowego składu bot zachowuje dalsze
złoto. F4 nie tworzy zastępczego wydatku ani sprzedaży.

### Uzgadnianie planu z bieżącym stanem

Kolejność jest planem stanu docelowego, a nie bezwarunkową listą komend. Przed
każdą decyzją bot:

1. pomija już odblokowane typy;
2. pomija już obsadzone właściwym typem sloty;
3. uwzględnia aktualne poziomy wszystkich gałęzi;
4. wybiera pierwszy brakujący krok, który nie jest przesłonięty awaryjnym
   Construction;
5. przy odrzuceniu transakcji zachowuje stan i ponawia plan po kolejnym snapshocie.

Nieprawidłowy obcy skład utworzony narzędziem developerskim nie jest sprzedawany
ani automatycznie przebudowywany. Planner realizuje tylko legalne puste sloty,
a rozbieżność pozostaje widoczna w diagnostyce.

### Awaryjne Construction

- Próg jest oceniany na podstawie bieżącego procentu HP Bazy.
- Przy HP Bazy **poniżej 60%** następny legalny poziom Construction wyprzedza
  zwykły zakup slotu albo ulepszenia.
- Próg poniżej 60% nie przerywa już rozpoczętego chronionego oszczędzania na pakiet
  `650` albo `1250`. Po domknięciu pakietu priorytet wraca do Construction.
- Przy HP Bazy **poniżej 35%** Construction może przerwać również chronioną
  rezerwę i wykorzystać zgromadzone złoto.
- Jeśli złota jest za mało, arbiter oszczędza na następny legalny poziom zamiast
  wykonywać niższy priorytet, z wyjątkiem chronionego pakietu przy HP 35–60%.
- Kupowany jest najwyżej jeden poziom Construction w cyklu, po czym stan jest
  oceniany ponownie. Jeśli Baza nadal pozostaje pod progiem, bot może dojść do L3.
- Po osiągnięciu L3 awaryjny priorytet wygasa i bot wraca do bazowego planu.
- Przy HP równym dokładnie 60% próg nie działa; przerwanie rezerwy wymaga wartości
  ściśle mniejszej niż 35%.

### Zakaz sprzedaży

F4 nie wywołuje sprzedaży i nie przebudowuje obsadzonych slotów. Sprzedaż pozostaje
legalną mechaniką gracza, ale jej strategiczne użycie przez boty należy do H.

## Maszyna priorytetów bohatera

Priorytety są rozłączne i oceniane od góry. Wyższy stan zawsze przerywa niższy:

1. **Śmierć/eliminacja** — martwy bohater ani wyeliminowana drużyna nie podejmują
   decyzji. Po normalnym odrodzeniu maszyna zaczyna ponowną ocenę od Recovery.
2. **Recovery** — przy HP `≤30%` bohater rozpoczyna odwrót do własnej Bazy i nie
   opuszcza tego stanu przed osiągnięciem HP `≥65%`.
3. **Obrona Bazy** — uprawnione zagrożenie przerywa natarcie i prowadzi bohatera
   do obrony.
4. **Bezpieczeństwo Wieży** — wejście w zasięg żywej wrogiej Wieży powoduje
   lokalny odwrót do najbliższego bezpiecznego punktu, nie pełny powrót do Bazy.
5. **Eskorta** — w pozostałych przypadkach bohater podąża za własną falą na
   bieżącej linii priorytetowej i walczy przez istniejące auto-aggro.

Przejście do Recovery nie kasuje bieżącej linii strategicznej. Po odnowie,
obronie albo lokalnym odwrocie bohater wraca do wcześniej zapamiętanego planu,
o ile cel linii nadal istnieje.

## Obrona Bazy

### Warunek wejścia

Zagrożeniem jest żywy wrogi `LINE_UNIT` albo `HERO`, który na dowolnej własnej
linii:

- przekroczył geometryczną linię pozycji własnej T2 w kierunku Bazy; albo
- znajduje się w istniejącej strefie Bazy.

Geometryczny próg T2 pozostaje punktem obrony także po zniszczeniu samej Wieży.
Budynek nie jest ruchomym zagrożeniem i nie uruchamia obrony.

### Wybór zagrożenia i wyjście

- Pierwszeństwo ma zagrożenie o najmniejszej odległości do Bazy.
- Remis rozstrzyga mniejsza odległość do bohatera, następnie
  `runtime_actor_id`.
- Bohater przemieszcza się do wybranego zagrożenia lub punktu przechwycenia,
  ale walkę nadal wykonuje istniejące auto-aggro. F4 nie wydaje ręcznego focus
  fire ani rozkazów innym jednostkom.
- Dopóki istnieje co najmniej jedno uprawnione zagrożenie, obrona trwa.
- Po usunięciu ostatniego zagrożenia działa histereza `2 s`. Nowe zagrożenie
  zeruje licznik. Dopiero pełne 2 s bez zagrożenia przywraca poprzednią linię.
- Recovery ma pierwszeństwo nad obroną nawet wtedy, gdy Baza jest atakowana.

## Bezpieczeństwo Wieży

- Żywa wroga Wieża jest strefą zagrożenia według swojego autoryzowanego zasięgu
  ataku. Zniszczona Wieża nie wpływa na decyzję.
- Bohater poza Recovery nie wraca automatycznie aż do Bazy tylko dlatego, że
  znalazł się w zasięgu Wieży.
- Najpierw szuka osiągalnego punktu za własną falą na bieżącej linii, który leży
  poza zasięgiem wszystkich istotnych żywych wrogich Wież.
- „Za falą” oznacza stronę bliższą własnej Bazie względem kierunku natarcia.
- Jeśli na linii nie ma żywej własnej fali, bohater wychodzi najkrótszą osiągalną
  drogą poza zasięg w kierunku własnej Bazy i utrzymuje bezpieczny punkt do czasu
  nadejścia kolejnej fali.
- Po odzyskaniu bezpieczeństwa wraca do eskorty. Spadek HP do `≤30%` w dowolnym
  momencie przełącza go do Recovery.
- Planner nie wybiera chronionej T2 ani chronionej Bazy jako legalnego celu
  ataku. Korzysta z tej samej autorytatywnej walidacji bramkowania co gracz.

## Eskorta i stała kolejność linii

Kolejność priorytetów jest team-local i stała:

```text
diagonal → side_left → side_right
```

- Bot rozpoczyna od `diagonal`.
- Wieże T1 i T2 są celami pośrednimi, nie warunkiem zmiany linii.
- Bot pozostaje przy bieżącej linii aż do eliminacji Bazy/drużyny, do której ta
  linia prowadzi.
- Jeśli docelowa drużyna została wcześniej wyeliminowana, bot pomija tę linię
  i przechodzi do kolejnej.
- Obrona Bazy, Recovery i bezpieczeństwo Wieży nie zmieniają indeksu linii.
- Na linii bohater podąża za najbliższą osiągalną własną falą/grupą
  `LINE_UNIT`, utrzymując pozycję po bezpiecznej stronie jej kierunku natarcia.
- Przy braku własnych jednostek nie naciera samotnie pod aktywną Wieżę. Czeka na
  bezpiecznym punkcie linii i dołącza do kolejnej fali.
- Kontakt bojowy, zmiana celu w walce i obrażenia pozostają odpowiedzialnością
  istniejącego auto-aggro i resolverów.
- F4 nie ocenia, która linia jest łatwiejsza, silniejsza ani bliższa zwycięstwa.

## Poprawki anti-stalemate

Ten podpunkt jest korektą zakresu F4 po pomiarze meczu `4 CPU`, który ujawnił
brak konwersji otwartej linii na eliminację Bazy. W razie rozbieżności z
wcześniejszym opisem maszyny priorytetów bohatera reguły tego podpunktu mają
pierwszeństwo. Nie zmieniają pozostałej ekonomii ani parametrów balansu F3.2.

### Rosnący czas odrodzenia

- Czas odrodzenia jest ustalany autorytatywnie w chwili śmierci bohatera jako:

  ```text
  respawn_delay = min(40.0, 10.0 + floor(match_elapsed_seconds / 60.0))
  ```

- `match_elapsed_seconds` oznacza niepauzowany czas symulacji od startu meczu.
  Wynik daje `10 s` na starcie, `20 s` od 10. minuty, `30 s` od 20. minuty i
  `40 s` od 30. minuty.
- Wyliczona wartość pozostaje stała dla bieżącego odliczania. Przekroczenie
  kolejnego progu czasu meczu po śmierci nie wydłuża już rozpoczętego respawnu.
- Reguła obowiązuje identycznie bohatera `HUMAN` i każdego `CPU`; nie zależy od
  profilu bota, poziomu, zabójcy ani przyczyny śmierci.
- Odrodzenie nadal przywraca pełne HP i manę oraz zachowuje trwały poziom,
  punkty i kupione rangi zdolności drużyny.

### `OPEN_BASE_ASSAULT`

`OPEN_BASE_ASSAULT` jest nowym stanem pomiędzy bezpieczeństwem Wieży a zwykłą
eskortą. Pełna kolejność priorytetów bohatera wynosi:

```text
death/elimination → recovery → base defense → tower safety → open base assault → escort
```

- Linia kwalifikuje się do otwartego natarcia, gdy jej wroga T1 i T2 są
  zniszczone, a Baza, do której prowadzi, pozostaje aktywna.
- Bot wybiera pierwszą kwalifikującą się linię w stałej, team-local kolejności:
  `diagonal → side_left → side_right`. Nie porównuje siły frontów, HP Bazy ani
  odległości; remisy nie używają RNG.
- W tym stanie bohater eskortuje najbliższą osiągalną własną falę/grupę
  `LINE_UNIT` na wybranej linii, utrzymując bezpieczną stronę jej kierunku
  natarcia. Kontakt bojowy nadal prowadzi istniejące auto-aggro.
- Bez własnej fali bohater czeka w bezpiecznym punkcie tej linii. Nie atakuje
  Bazy samotnie i nie dostaje dodatkowego rozkazu, odporności ani premii.
- `Recovery`, `Base Defense` i `Tower Safety` zawsze przerywają otwarte
  natarcie. Po ustaniu przerwania bohater wraca do zapamiętanego
  `OPEN_BASE_ASSAULT`, o ile jego docelowa Baza nadal jest aktywna i linia
  pozostaje otwarta.
- Po eliminacji docelowej Bazy bot wybiera następną otwartą linię według tej
  samej kolejności. Gdy żadna linia nie jest otwarta, wraca do wcześniejszego
  planu zwykłej eskorty i jego stałej kolejności linii.
- Stan nie omija bramkowania T1 → T2 → Baza. Kwalifikacja wymaga już obu
  zniszczonych Wież na tej samej linii, a wykonanie ataku nadal korzysta z
  istniejącej autorytatywnej legalności celu.

### Niezmienniki korekty

Poza powyższymi regułami bez zmian pozostają: dochód, ceny, skład fal,
`wave_interval`, HP i pancerz struktur, nagrody za bohatera oraz wartości i
legalność Q. Korekta nie wprowadza ukrytych mnożników ani osobnych reguł dla
botów.

### Dodatkowe kryteria akceptacji

- Śmierć na progach 0/10/20/30 minut ustala odpowiednio czas odrodzenia
  10/20/30/40 s; rozpoczęty licznik nie zmienia się po przekroczeniu kolejnego
  progu i działa tak samo dla `HUMAN` oraz `CPU`.
- Wśród kilku otwartych linii bot wybiera zawsze pierwszą w kolejności
  `diagonal → side_left → side_right`, eskortuje na niej falę, a bez fali nie
  naciera samotnie na Bazę.
- Recovery, obrona Bazy i lokalne bezpieczeństwo Wieży przerywają
  `OPEN_BASE_ASSAULT`; po ich zakończeniu bot wraca do zapamiętanej otwartej
  linii. Eliminacja jej Bazy wybiera kolejną otwartą linię albo przy braku
  kwalifikacji przywraca zwykłą eskortę.
- F5 `4 CPU` obejmuje obserwację rosnących odrodzeń oraz konwersji otwartej
  linii na natarcie Bazy, bez zmiany ekonomii, fal, Q i parametrów struktur.

## Rozwój Q

- Bot korzysta z tych samych punktów zdolności i tego samego legalnego API zakupu
  rangi co gracz.
- Kupuje kolejne rangi Q na poziomach bohatera `1/3/5/7`.
- Jeśli poziom zostanie podniesiony skokowo, np. `1 → 7`, podczas najbliższej
  oceny kupuje po kolei wszystkie legalne rangi, na które posiada punkty.
- W/E/R pozostają niedostępne. Pozostałe punkty nie są wydawane.
- Bot nie otrzymuje darmowej rangi, punktu, many ani pominięcia wymagań poziomu.
- Odrodzenie nowej instancji bohatera korzysta z trwałej progresji drużyny;
  nie przyznaje rang ponownie i nie traci już kupionych.

## Wspólne reguły używania Q

- Możliwość rzucenia Q jest oceniana co `0.5 s`.
- Bot nie rzuca Q w stanie Recovery. Może używać jej podczas obrony Bazy,
  bezpieczeństwa Wieży i eskorty, jeśli wszystkie pozostałe warunki są legalne.
- Runtime przed rzuceniem sprawdza rangę, cooldown, manę, zasięg, życie celu,
  relację drużynową i kategorię celu.
- Bot nie rezerwuje many na W/E/R ani na hipotetyczną przyszłą sytuację.
- Odrzucona próba nie zużywa many ani cooldownu.

## `HolyLight`

Bot rozważa wyłącznie legalny, żywy, ranny i przyjazny `LINE_UNIT` w zasięgu.
Bohater, budynek, wróg, martwy cel, pełne HP i rzucający pozostają nielegalni
zgodnie z F3.2.

Kandydat musi mieć rzeczywiste brakujące HP co najmniej równe `50%` wartości
leczenia bieżącej rangi:

```text
missing_health >= 0.50 * healing_for_current_rank
```

Dla R1 i leczenia 200 minimalne brakujące zdrowie wynosi 100. Efektywne leczenie
kandydata jest liczone jako:

```text
effective_healing = min(missing_health, healing_for_current_rank)
```

Wybór celu:

1. największe `effective_healing`;
2. niższy procent bieżącego HP;
3. mniejsza odległość od rzucającego;
4. niższy stabilny `runtime_actor_id`.

Bot nie czeka na pełne wykorzystanie leczenia, ale nie wydaje Q na kosmetyczne
obrażenia poniżej progu 50%.

## `ChainLightning`

### Warunek rzucenia

Bot rozważa legalny wrogi `LINE_UNIT` albo `HERO` w zasięgu rzucenia i używa Q,
gdy co najmniej jeden warunek jest prawdziwy:

- zwykły łańcuch rozpoczynający się od kandydata trafi co najmniej dwa legalne
  cele, licząc pierwszy cel;
- pierwsze trafienie bieżącej rangi jest lethalem dla kandydata;
- kandydat jest wrogim bohaterem z HP `≤50%`.

Lethal oznacza, że zatwierdzone obrażenia pierwszego trafienia `DIRECT` są co
najmniej równe bieżącemu HP celu. Pancerz ani relacje podstawowych ataków nie są
do tego porównania dodawane.

### Sucha ocena łańcucha

- Planner wykonuje bezstanową ocenę od każdego kandydata przy użyciu dokładnie
  tego samego deterministycznego selektora kolejnych skoków co runtime.
- Ocena nie zadaje obrażeń, nie rezerwuje celów, nie zużywa many/cooldownu i nie
  przesuwa RNG.
- Bot nie analizuje wszystkich permutacji ani nie szuka globalnego maksimum
  obrażeń.
- Budynek pozostaje nielegalnym pierwszym celem i jest pomijany przy skokach.

### Priorytet pierwszego celu

1. wrogi bohater zabijany pierwszym trafieniem;
2. inny legalny cel zabijany pierwszym trafieniem;
3. wrogi bohater z HP `≤50%`;
4. najbliższy cel rozpoczynający łańcuch co najmniej dwóch trafień.

W obrębie tej samej kategorii wygrywa mniejsza odległość od rzucającego, a potem
`runtime_actor_id`. Lethal albo bohater z HP ≤50% pozwalają rzucić Q również wtedy,
gdy istnieje tylko jeden legalny cel.

## Diagnostyka dev-only

Diagnostyka jest read-only i nie wpływa na wybór ani wynik decyzji. Dla każdego
bota udostępnia co najmniej:

- bieżący stan maszyny bohatera;
- linię priorytetową i bieżący cel strategiczny;
- wybrane zagrożenie Bazy albo punkt bezpieczeństwa Wieży, jeśli występuje;
- aktualny krok ekonomiczny, cel oszczędzania i wartość chronionej rezerwy;
- skład i odblokowania istotne dla bieżącego kroku;
- poziomy Attack/Armor/Construction;
- rangę Q, ostatnio wybrany cel, ostatni wynik decyzji i liczbę udanych rzutów;
- czasy techów, zakupów jednostek i ulepszeń;
- czasy eliminacji drużyn oraz bieżący/końcowy czas meczu.

Dane są przenoszone przez dedykowany snapshot do istniejącej warstwy diagnostyki.
HUD wyłącznie je prezentuje; nie oblicza planu, legalności, ekonomii ani czasu.
Końcowe podsumowanie zachowuje dane potrzebne do zapisania wyniku pomiaru po
przejściu do ekranu rezultatu.

## Bramka czasu meczu

F4 ma twardą bramkę przeciętnego czasu meczu `30–40 minut`:

- próba obejmuje minimum trzy pełne mecze `4 CPU` zakończone naturalnym wynikiem;
- wszystkie cztery drużyny używają profilu Normal, a przebiegi korzystają z
  różnych seedów meczu;
- użytkownik nie wydaje poleceń drużynom i nie używa dev-komend, zmiany tempa,
  god mode ani innych interwencji wpływających na balans;
- mierzony jest autorytatywny czas symulacji od startu meczu do wyniku, bez czasu
  pauzy;
- diagnostyka zapisuje czas każdego przebiegu i średnią arytmetyczną;
- kryterium przechodzi, gdy `30 min ≤ średnia ≤ 40 min`.

Koszt pełnego rozwoju `6600` i wynikający z dochodu orientacyjny czas wydawania
złota są hipotezą balansową, nie substytutem tej próby. Wynik poza przedziałem
blokuje ukończenie F4 i wymaga jawnej analizy przyczyny; nie uprawnia do ukrytego
mnożnika bota ani cichej zmiany wartości F3.2.

## Seam architektoniczny

F4 przecina przygotowanie meczu, ekonomię, sterowanie bohatera, zdolności i
diagnostykę, dlatego musi zachować wąskie odpowiedzialności:

- Konfiguracja typów uczestników jest jednym typowanym kontraktem danych per
  drużyna, przekazywanym z przygotowania do runtime i zachowywanym przez rewanż.
  Ekran przygotowania nie tworzy kontrolerów ani nie mutuje meczu bezpośrednio.
- Tożsamość drużyny `HUMAN` jest opcjonalna i niezależna od read-only kontekstu
  obserwacji. Uprawnienie do wydawania komend jest jawne; kod nie wyprowadza go
  z koloru Czerwonego ani z samego snapshotu HUD.
- `BotOrchestrator` tworzy i utrzymuje `BotController` dla każdego slotu `CPU`
  na podstawie konfiguracji, bez wyjątków opartych na kolorze drużyny.
- `BotController` pozostaje koordynatorem cyklu i zależności. Nie przejmuje reguł
  zakupów, wyboru linii, Q ani oceny zagrożenia.
- Jeden arbiter ekonomii wybiera akcję i posiada rezerwę budżetową. Planner składu
  oraz planner ulepszeń dostarczają mu intencje, a nie konkurencyjne mutacje.
- Atomowy pakiet tech + jednostka korzysta z wąskiego kontraktu transakcyjnego nad
  istniejącym team-scoped API. Nie omija walidacji `WaveProductionService`.
- Priorytety bohatera i wybór strategicznego celu należą do osobnego planera;
  aktor bohatera otrzymuje zwykłe intencje ruchu i walki.
- Selekcja Q należy do osobnego, bezstanowego planera korzystającego z legalności
  runtime. Nie duplikuje efektów, kosztów ani selektora skoków.
- Sucha ocena `ChainLightning` współdzieli selektor kolejnych skoków z wykonaniem,
  aby predykcja i runtime nie rozjechały się.
- Diagnostyka czyta snapshoty i zdarzenia. Nie sięga do wnętrza plannerów i nie
  może mutować ich stanu.
- `main.gd`, `match.gd`, `match_hud.gd`, `player_hero.gd` i `footman.gd`
  pozostają cienkimi koordynatorami/delegatami. Nowa logika konfiguracji,
  uprawnień i obserwacji nie trafia do tych hotspotów.
- Nie dodajemy pojedynczych getterów do `MatchConfig`. Planner otrzymuje wyłącznie
  potrzebne dane przez mały kontrakt/snapshot i `configure()`.
- Wszystkie odległości korzystają z istniejącej konwersji danych projektowych;
  F4 nie hardkoduje współczynnika skali świata.

## Kryterium akceptacji (testy punktowe + regresja + F5)

### Konfiguracja uczestników

- Świeże uruchomienie pokazuje dokładnie Czerwoną drużynę jako `HUMAN` i trzy
  pozostałe drużyny jako `CPU`.
- Każdy slot udostępnia oba typy. Wybranie nowego `HUMAN` automatycznie zmienia
  poprzedniego na `CPU`, a przełączenie ostatniego człowieka pozwala uruchomić
  prawidłowy mecz `4 CPU`.
- W układzie `4 CPU` wszystkie drużyny, w tym Czerwona, otrzymują profil Normal,
  istniejąco przydzielonego bohatera i pełny cykl decyzji F4.
- Standardowe wejście gracza nie steruje żadnym bohaterem ani ekonomią w meczu
  `4 CPU`; Czerwony kontekst HUD pozostaje read-only i nie odbiera kontroli botowi.
- `Zagraj ponownie` zachowuje typy wszystkich slotów, `Zmień wybór` wraca do ich
  bieżącego układu, a nowe uruchomienie aplikacji przywraca domyślne `1+3`.
- Domyślny mecz `1 HUMAN + 3 CPU` zachowuje dotychczasowe sterowanie: człowiek
  kontroluje wyłącznie własną drużynę, a pozostałe trzy prowadzą boty.

### Ekonomia

- Bot używa jednego portfela i tego samego API co gracz; nie otrzymuje złota,
  techów, slotów ani ulepszeń bez zapłaty.
- Test świeżego stanu potwierdza dokładną kolejność: pakiet Łucznika → Attack L1
  → pakiet Machiny → domknięcie `diagonal` → Armor L1 → pary `side_left`/
  `side_right` → równoważenie ulepszeń.
- Każda linia osiąga układ przedni `3× Piechur` i tylny
  `Łucznik/Machina/Łucznik` bez sprzedaży.
- Pakiety 650/1250 nie pozostawiają samego techu po odrzuconej transakcji i nie
  pozwalają innemu zakupowi naruszyć rezerwy.
- Planner poprawnie pomija już osiągnięty stan i nie wykonuje podwójnego zakupu.
- Construction reaguje dokładnie poniżej 60%/35%, respektuje chronioną rezerwę
  i może dojść do L3 bez składania liniowych wartości na poprzednim poziomie.
- Po pełnym składzie poziomy są równoważone, a remisy rozstrzyga
  Attack → Armor → Construction.

### Bohater i struktury

- Priorytety zawsze zachowują kolejność: śmierć/eliminacja → Recovery → obrona
  Bazy → bezpieczeństwo Wieży → eskorta.
- Recovery rozpoczyna się przy `≤30%`, kończy przy `≥65%` i nie jest przerywane
  przez obronę ani Q.
- Każdy żywy wrogi `LINE_UNIT`/`HERO` za progiem T2 lub w strefie Bazy uruchamia
  obronę; wybór celu i histereza 2 s są deterministyczne.
- Zdrowy bohater wychodzi z zasięgu wrogiej Wieży do punktu za falą, a bez fali
  cofa się lokalnie w kierunku Bazy zamiast rozpoczynać Recovery.
- Bot nie atakuje chronionej T2/Bazy i nie omija istniejącego bramkowania.
- Bohater przechodzi `diagonal → side_left → side_right` dopiero po eliminacji
  docelowych drużyn, wracając po przerwaniach na zapamiętaną linię.
- Eskorta korzysta z istniejącego auto-aggro; F4 nie wprowadza focus fire,
  kitingu ani sterowania armią.

### Q

- Bot kupuje legalne rangi Q na poziomach 1/3/5/7 i poprawnie nadrabia rangi po
  skoku poziomu bez darmowych punktów.
- Interwał oceny Q wynosi `0.5 s`, a Recovery blokuje rzut.
- `HolyLight` odrzuca kandydatów poniżej 50% wykorzystania i wybiera cel dokładnie
  według efektywnego leczenia, procentu HP, odległości i `runtime_actor_id`.
- `ChainLightning` rzuca się przy co najmniej dwóch trafieniach, lethalu albo
  bohaterze z HP ≤50%; priorytet pierwszego celu odpowiada kontraktowi.
- Sucha ocena i rzeczywisty łańcuch używają tego samego selektora, budynki nie są
  legalne, a ocena nie mutuje stanu.
- Bot nie używa W/E/R i nie zachowuje na nie many.

### Determinizm, diagnostyka i zamknięcie

- Te same snapshoty wejściowe prowadzą do tych samych intencji ekonomii, ruchu
  i Q; wszystkie testowane remisy mają stabilny wynik bez RNG.
- Diagnostyka pokazuje zatwierdzone stany i zdarzenia, pozostając read-only.
- Skupione testy konfiguracji uczestników, trybu `4 CPU`, ekonomii, maszyny
  bohatera, struktur, obu Q, snapshotu i deterministycznych remisów są zielone.
- Następnie użytkownik uruchamia pełną regresję i ręczny smoke F5.
- Minimum trzy pełne przebiegi `4 CPU` spełniają bramkę średniego czasu
  30–40 minut.

Ścieżka F5 obejmuje oba obsługiwane układy:

1. **Konfiguracja i domyślne `1 HUMAN + 3 CPU`:** świeże przygotowanie pokazuje
   Czerwonego człowieka → wybranie `HUMAN` na innym slocie automatycznie zmienia
   poprzedni na `CPU` → przywrócenie Czerwonego jako `HUMAN` → start → człowiek
   steruje wyłącznie Czerwoną drużyną, a trzy pozostałe prowadzą boty.
2. **Pełne `4 CPU`:** przełączenie Czerwonego na `CPU` → start bez blokady →
   swobodna kamera i zaznaczanie przy read-only Czerwonym kontekście HUD →
   obserwacja oszczędzania i atomowego zakupu Łucznika → Attack L1 → atomowy
   zakup Machiny → skład 3/2/1 na `diagonal` i liniach bocznych → awaryjne
   Construction poniżej 60% i 35% → rozwój oraz legalne użycie Q → eskorta,
   lokalny odwrót spod Wieży, obrona Bazy i Recovery → eliminacje → wynik →
   kontrola diagnostyki i czasu → rewanż zachowujący `4 CPU`. Osobny powrót przez
   „Zmień wybór” również pokazuje zachowany układ i pozwala go edytować.

Pełny przebieg `4 CPU` jest powtarzany do uzyskania minimum trzech naturalnie
zakończonych meczów potrzebnych do policzenia średniej. Pełna regresja i F5
pozostają krokiem użytkownika zgodnie z workflow projektu.

## Wersjonowanie

- `config/version` = **0.359** — ustawia agent dev po wdrożeniu F4 i przejściu
  wymaganych bramek zamknięcia.
