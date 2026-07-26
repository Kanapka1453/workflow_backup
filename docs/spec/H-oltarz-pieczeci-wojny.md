# H — Ołtarz Pieczęci Wojny: centralny cel i Runiczne Natarcie — wersja do nadania przy promocji

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md` (przyrost H).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: ZABLOKOWANY.** Decyzje mechaniki są zamknięte, ale implementacja
> nie może ruszyć przed ukończeniem przyrostów A–G bieżącej iteracji. Historyczne
> zależności F2, F3.2, F4, F4.1, F4.2 i F4.3 pozostają ukończonym fundamentem.
> Konkretne wartości, docelowy techniczny model ochrony `RunicAssault` oraz
> odniesienia do placu centralnego po A zostaną zsynchronizowane przed promocją H
> do statusu `GOTOWY`.

## Cel (player-facing)

Okresowo budzący się na centralnym hubie **Ołtarz Pieczęci Wojny** tworzy jawny punkt
konfliktu dla bohaterów. Autonomiczne armie na linii diagonalnej pomagają wywalczyć
przestrzeń, lecz nie przejmują celu za gracza. Zwycięzca zamienia kontrolę centrum
w jednorazowy, czytelny push na świadomie wybranej linii bocznej, bez wydawania
rozkazów istniejącym jednostkom i bez zmiany ich tras.

Oprawa jest autorskim high fantasy: zdobyta **Pieczęć Natarcia** (`AssaultSigil`)
przemienia jedną przyszłą falę w **Runiczne Natarcie** (`RunicAssault`).

## Zależności / warunki wejścia

- **Przyrosty A–G bieżącej iteracji — muszą być `UKOŃCZONE`.** H konsumuje gotową
  topologię, widoczność, struktury, zdolności i rozwój; nie przebudowuje ich w
  swoim zakresie. Kontrakt zostanie zsynchronizowany z ich wynikami przed
  promocją H do `GOTOWY`.
- **F2 — odblokowania/tech + ekonomia jednostek — musi być `UKOŃCZONY`.** H wzmacnia falę
  faktycznie utworzoną po rozliczeniu reguł F2; nie może zakładać, że każdy
  zaplanowany spawn zawiera jednostki.
- **Docelowy model statystyk i audyt balansu walki — ukończone jako osobny warunek
  wejścia przed H.** Ta praca nie należy do zakresu H.
- **F4 — obsługa wdrożonych mechanik przez boty — musi być `UKOŃCZONY`.** F4
  stabilizuje zachowanie botów wobec mechanik istniejących przed H; minimalna,
  uczciwa obsługa nowego ołtarza i wyboru linii nadal należy do zakresu H.
- **F4.1 — stabilizacja HUD, minimapy i trybu obserwatora — musi być `UKOŃCZONY`.**
  H rozpoczyna się dopiero po zamknięciu regresji prezentacji i obserwacji
  wykrytych po F4.
- **F4.2 — menu meczu i sterowanie sesją — musi być `UKOŃCZONY`.** H czeka na
  zamknięcie sterowania lokalną sesją i trwałych ustawień kamery/rozdzielczości.
- **F4.3 — ekran główny i menu aplikacji — musi być `UKOŃCZONY`.** H rozpoczyna
  się po ustabilizowaniu pełnej ścieżki wejścia do aplikacji.
- Przed zmianą statusu H na `GOTOWY` niniejszy kontrakt musi zostać uzupełniony o:
  - docelową reprezentację defensywnej ochrony `RunicAssault` zgodną z nowym modelem
    statystyk;
  - wartości rytmu wydarzenia, promienia strefy, postępu/cofania/zaniku przejęcia
    oraz aktywnego okna;
  - wartość i sposób strojenia ochrony jednej fali.

Dopóki te warunki nie są spełnione, spec służy jako zamknięty kontrakt mechaniki,
a nie polecenie rozpoczęcia implementacji.

## Zakres IN

- Jeden neutralny, nieatakowalny Ołtarz Pieczęci Wojny na centralnym hubie.
- Stały, przewidywalny cykl według niezależnego zegara meczu: uśpienie → zapowiedź
  → aktywne przejmowanie → zdobycie albo wygaśnięcie → ponowne uśpienie.
- Przejmowanie wyłącznie przez żywych bohaterów aktywnych drużyn; równa siła
  przejmowania niezależnie od bohatera, poziomu i statystyk.
- Prywatna preselekcja `side_left` albo `side_right`, blokowana w chwili zdobycia
  i wtedy ujawniana wszystkim drużynom.
- Jedna oczekująca `AssaultSigil` per drużyna, związana z wybraną linią boczną.
- Automatyczne zużycie pieczęci przez pierwszą faktycznie niepustą falę utworzoną
  później na związanej linii.
- Widoczne, defensywne `RunicAssault` obejmujące wyłącznie jednostki tej jednej fali.
- Stan świata, HUD, minimapa i komunikaty pokazujące cykl celu, postęp, zwycięzcę,
  ujawnioną linię i wzmocnioną falę; dostępność przez kolor oraz symbol drużyny.
- Minimalna, uczciwa obsługa celu i wyboru linii przez boty.
- Deterministyczne rozstrzyganie stanu oraz remisów decyzyjnych botów.

## Zakres OUT

- Przebudowa statystyk, ich wartości oraz pełny audyt balansu — osobny warunek
  wejścia przed H.
- Trwały właściciel ołtarza, ciągły bonus, pasywny dochód, złoto albo XP za zdobycie.
- Bezpośredni bonus obrażeń, obrażenia zadawane przez ołtarz, wyłączanie wież lub
  omijanie bramkowania T1 → T2 → baza.
- Wzmocnienie linii `diagonal`, całej armii albo więcej niż jednej fali z jednej
  pieczęci.
- Dynamiczne przekierowanie istniejących jednostek, wybór ich celu, selekcja armii
  lub globalne rozkazy.
- Neutralny boss, specjalna jednostka nagrody albo nowy roster jednostek.
- Losowa/półlosowa kadencja wydarzenia.
- Pełna strategia botów wokół centrum i koordynacja wielu celów — przyrost M.
- Przebudowa topologii linii; ołtarz i jego prezentacja nie mogą blokować istniejącej
  nawigacji przez hub.

## Cykl wydarzenia

1. **Uśpienie (`DORMANT`)** — ołtarz jest nieaktywny; jawne odliczanie informuje,
   kiedy rozpocznie się zapowiedź następnego wydarzenia.
2. **Zapowiedź (`WARNING`)** — świat, HUD i minimapa sygnalizują nadchodzącą
   aktywację. Gracz może ustawić lub zmienić prywatną preferencję linii bocznej.
3. **Aktywność (`ACTIVE`)** — bohaterowie mogą naliczać postęp przejęcia według
   reguł poniżej. Zwykłe sterowanie, walka i zdolności pozostają dostępne; nie ma
   osobnego przycisku ani kanałowania.
4. **Zdobycie (`CLAIMED`)** — pierwsza drużyna, która wypełni postęp, kopiuje swoją
   bieżącą preferencję do nowej `AssaultSigil`. Związana linia zostaje publicznie
   ujawniona, a aktywna faza natychmiast się kończy.
5. **Wygaśnięcie (`EXPIRED`)** — jeśli aktywne okno kończy się bez zwycięzcy,
   wydarzenie nie przyznaje nagrody.
6. Po zdobyciu albo wygaśnięciu ołtarz wraca do uśpienia i rozpoczyna kolejny stały
   cykl.

Cykl respektuje stan uruchomienia i pauzy meczu oraz kończy się wraz z wynikiem
meczu. Nie korzysta z RNG.

## Przejmowanie i kontestowanie

- Do obecności liczy się wyłącznie żywy bohater aktywnej, niewyeliminowanej drużyny
  znajdujący się w strefie ołtarza.
- Jednostki liniowe, wieże i bazy nie naliczają, nie cofają i nie zamrażają postępu.
  Nadal normalnie walczą w centrum, więc linia diagonalna pełni rolę autonomicznej
  eskorty i zagrożenia bojowego.
- Drużyna bez wybranej preferencji `side_left`/`side_right` nie może naliczać
  postępu. Podczas zapowiedzi i aktywności HUD jednoznacznie wskazuje brak wyboru.
- Gdy w strefie jest dokładnie jedna uprawniona drużyna:
  - jeśli nie ma pretendenta, zostaje nim obecna drużyna i rozpoczyna postęp;
  - jeśli jest tym samym pretendentem, zwiększa swój postęp;
  - jeśli pretendentem jest inna drużyna, obecna drużyna najpierw cofa jego postęp
    do zera; dopiero potem zostaje nowym pretendentem i buduje własny postęp.
- Obecność bohaterów co najmniej dwóch różnych drużyn zamraża bieżący postęp:
  żadna drużyna go nie zwiększa ani nie cofa.
- Pusta strefa powoduje stopniowy zanik postępu aktualnego pretendenta. Po zejściu
  do zera ołtarz ponownie nie ma pretendenta.
- Otrzymanie obrażeń nie resetuje przejęcia samo w sobie. Śmierć lub opuszczenie
  strefy wpływają na nie wyłącznie przez zmianę obecności.
- Upływ aktywnego okna zawsze kończy wydarzenie bez nagrody, nawet jeśli częściowy
  postęp pozostaje na pasku.

## Preselekcja linii i jawność informacji

- Każda aktywna drużyna ma prywatną preferencję celu: `side_left`, `side_right`
  albo brak wyboru. `diagonal` nigdy nie jest prawidłowym celem.
- Gracz ustawia preferencję przez dedykowany element HUD. Prezentacja emituje
  intencję; nie mutuje stanu meczu bezpośrednio.
- Preferencję można zmieniać do chwili zdobycia. Zdobycie kopiuje jej aktualną
  wartość do pieczęci; późniejsze zmiany preferencji nie przenoszą oczekującej
  nagrody na inną linię.
- Sama preferencja pozostaje prywatna. Dopiero zdobyta pieczęć, jej właściciel
  i związana linia są jawne dla wszystkich przez snapshot, HUD, minimapę oraz
  prezentację świata.
- Bot ustawia preferencję przez dokładnie to samo API co gracz.

## Pieczęć Natarcia i Runiczne Natarcie

- `AssaultSigil` jest stanem drużyny, a nie efemerycznego aktora bohatera. Przetrwa
  śmierć i odrodzenie bohatera, ale znika po eliminacji drużyny lub utracie aktywnej
  bazy.
- Pieczęci nie można ręcznie aktywować, przenieść na inną linię ani zachować w celu
  wybrania dogodnego momentu.
- Próba spawnu wybranej linii, która po wszystkich regułach F2 tworzy zero jednostek,
  nie zużywa pieczęci. Pozostaje ona związana z tą samą linią do jej pierwszej
  faktycznie niepustej fali.
- Pierwsza późniejsza, niepusta fala tej linii zużywa pieczęć atomowo i oznacza
  wszystkie faktycznie utworzone w niej jednostki jako jedno `RunicAssault`.
- Jednostki już istniejące na mapie nigdy nie otrzymują efektu wstecznie. Efekt nie
  przechodzi na kolejną falę ani na jednostki innych linii.
- Drużyna może mieć najwyżej jedną oczekującą pieczęć. Ponowne zdobycie ołtarza
  zastępuje starą pieczęć nową, związaną z preferencją obowiązującą przy nowym
  zdobyciu; efektów nie kumuluje się.
- `RunicAssault` zapewnia wyłącznie wyraźnie widoczną przewagę defensywną. Docelowy
  model ochrony, jej wartość i czas działania są wynikiem osobnego warunku statystyk
  i muszą zostać dopisane przed promocją H do `GOTOWY`.

## Minimalna obsługa botów

- Podczas zapowiedzi bot wybiera spośród `side_left` i `side_right` linię z najlepszą
  bieżącą szansą na skuteczny push, korzystając wyłącznie z publicznego snapshotu.
  Remis rozstrzyga deterministycznie.
- Zdrowy, dostępny bohater bota może rotować do aktywnego ołtarza. Istniejące reguły
  odwrotu, odnowy i bezpieczeństwa pod wieżą zachowują pierwszeństwo — bot nie
  otrzymuje odporności ani ukrytej przewagi na potrzeby celu.
- Bot przejmuje i kontestuje z identyczną szybkością oraz przez te same reguły co
  gracz. Nie zna prywatnych preferencji innych drużyn.
- Pełna ocena kosztu rotacji, blefowanie, przewidywanie przeciwników i koordynacja
  centrum z wieloma frontami pozostają w M.

## Decyzje balansowe

- Docelowy czas przeciętnego meczu to **30–40 minut**. Rytm ma tworzyć kilka
  znaczących, przewidywalnych momentów konfliktu, ale konkretna kadencja zostanie
  ustalona dopiero po przebudowie statystyk i audycie balansu.
- Inwestycja w linię diagonalną pomaga zdobyć centrum, lecz nagroda jest eksportowana
  wyłącznie na jedną linię boczną. Zapobiega to pętli „wygrywam centrum → wzmacniam
  centrum → łatwiej wygrywam następne centrum”.
- Nagroda ma istotnie wspierać push, ale nie może automatycznie rekompensować utraty
  wieży ani całkowitego zaniedbania obu linii bocznych.
- Jedna pieczęć = jedna linia boczna = jedna niepusta fala. Brak dodatkowego złota,
  XP, obrażeń i trwałego wzrostu statystyk drużyny.
- Wszystkie wartości celu i efektu są jawnymi danymi strojenia, wspólnymi dla gracza
  i botów. W tym kontrakcie świadomie nie zapisuje się liczb opartych na obecnych
  placeholderach.

## Seam architektoniczny

H jest przekrojowe, dlatego nie wolno rozlewać logiki po `match.gd`, `match_hud.gd`
ani aktorach jednostek:

- Dedykowany serwis (np. `CentralObjectiveService`) posiada maszynę stanów, obecność,
  postęp, rozstrzygnięcie i cykl ołtarza.
- Osobny mały zasób (np. `CenterObjectiveConfig`) przechowuje przyszłe parametry
  i jest wstrzykiwany bez dokładania nowych getterów do `MatchConfig`.
- Preferencja oraz oczekująca pieczęć są trwałym stanem drużyny, komponowanym z
  `TeamRuntimeState`, a nie stanem bohatera.
- `WaveSpawnService` widzi wyłącznie wąski kontrakt sprawdzenia i atomowego zużycia
  pieczęci przy faktycznie niepustym spawnie. Nie oblicza zasad ołtarza.
- Snapshot przenosi dane potrzebne światu, HUD, minimapie i botom. Prezentacja czyta
  dane i emituje intencje; nie sięga do wnętrza `Match` ani nie mutuje symulacji.
- Logika decyzji centrum bota trafia do osobnego planera; nie rozbudowuje istniejącego
  planera odwrotu o stan całej mechaniki.
- `match.gd` pozostaje miejscem okablowania zależności i sygnałów, bez nowej logiki
  biznesowej.

## Kryterium akceptacji (regresja + F5)

- Ołtarz przechodzi deterministycznie przez pełny, stały cykl i poprawnie wygasa bez
  nagrody, gdy nikt go nie zdobędzie.
- Testy punktowe pokrywają: samotne przejmowanie, cofanie przez nowego pretendenta,
  zamrożenie przy wielu drużynach, zanik pustej strefy, brak wpływu jednostek
  liniowych oraz koniec aktywnego okna.
- Brak preselekcji blokuje naliczanie postępu. `side_left` i `side_right` działają,
  `diagonal` jest odrzucane; preferencja jest prywatna, a zdobyta linia publiczna.
- Pieczęć przetrwa odrodzenie bohatera, nie zużyje się na pustej próbie spawnu,
  zostanie zużyta przez pierwszą niepustą falę właściwej linii i nie zadziała
  wstecznie ani na inną linię.
- Nowa pieczęć zastępuje starą bez kumulacji; eliminacja drużyny usuwa oczekującą
  nagrodę.
- `RunicAssault` jest jednoznacznie widoczne w świecie i obejmuje dokładnie jedną
  falę. Nie przyznaje złota/XP, nie wzmacnia `diagonal` i nie zmienia bramkowania wież.
- Bot wybiera najlepszą szansę pushu, rotuje tylko zgodnie ze wspólnymi regułami
  bezpieczeństwa i używa tego samego API oraz tempa przejmowania co gracz.
- HUD, minimapa i świat pokazują fazę, odliczanie, pretendenta/postęp, zwycięzcę,
  ujawnioną linię i wzmocnioną falę z czytelnym symbolem drużyny.
- Skupione testy obejmują także konsumpcję pieczęci, cleanup po eliminacji, snapshot
  oraz deterministyczną decyzję bota.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję i ręczny smoke
  F5: **przygotowanie → start → zapowiedź i walka o centrum → zdobycie → pierwsza
  niepusta fala `RunicAssault` na wybranej linii → wynik → rewanż**.

## Wersjonowanie

- Wersja H zostanie nadana przy jego indywidualnej promocji; **0.400** należy do
  przyrostu A. Pole `config/version` ustawia agent dev po wdrożeniu H, poza lane
  plan-keepera.
