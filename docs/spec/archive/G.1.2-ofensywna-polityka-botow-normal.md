# G.1.2 — Bardziej ofensywna polityka botów Normal

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.1 jest `UKOŃCZONY`, a ręczny smoke F5
> obejmujący G.1.0–G.1.1 został potwierdzony jako poprawny.

## Cel

Bot Normal ma krócej pozostawać w pasywnych stanach i częściej podtrzymywać
presję razem z własną falą, bez otrzymywania przewagi liczbowej nad graczem.
Zmiana dotyczy wyłącznie polityki decyzji: tego, kiedy bohater wraca do walki,
czy może zostać pod wieżą z eskortą, jak blisko podąża za falą, kiedy dobrowolnie
idzie do sklepu oraz w jakiej kolejności wybiera istniejące zdolności.

Statystyki, ekonomia, zestawy zakupów, interwały decyzji i reguły świata
pozostają identyczne.

## Zależności i decyzja balansowa

- G.1.1 jest `UKOŃCZONY`.
- Obowiązuje zatwierdzony werdykt `balance_analyst` zapisany w niniejszym
  kontrakcie. Implementer nie stroi wartości „na oko” podczas wdrożenia.
- Brak dostępnego załącznika diagnostycznego dla 200 jednostek oznacza, że
  niniejszy spec nie deklaruje żadnego zmierzonego baseline'u wydajności ani
  zachowania.
- Pasma A/B są progami przyszłej akceptacji, a nie opisem już uzyskanego wyniku.
- G.1.3 pozostaje zablokowany do ukończenia G.1.2.

## Zakres IN

- Wyłącznie polityka decyzji profilu Normal:
  - progi `Recovery`;
  - warunkowy tower dive z eskortą;
  - dystans eskortowania fali;
  - dobrowolny objazd do sklepu;
  - priorytety aktywnych zdolności Strażnika i Tkacza Burz.
- Trzy nowe parametry ryzyka w `BotDifficultyProfile`:
  - `tower_dive_minimum_health_ratio`;
  - `tower_dive_minimum_allied_line_units`;
  - `escort_follow_distance_ratio`.
- Punktowe testy graniczne i deterministyczne porównanie A/B na tych samych
  seedach.

## Zakres OUT

- Zmiana statystyk bohaterów, jednostek, wież, budynków, przedmiotów lub
  zdolności.
- Zmiana ekonomii, cen, refundów, dochodu, zapasów, buildów rozwoju, buildów
  zdolności lub sześcioprzedmiotowych buildów sklepu.
- Zmiana `strategic_decision_interval`, `combat_reaction_interval` albo
  któregokolwiek istniejącego interwału decyzji.
- Zmiana globalnego aggro, targetingu aktorów, `Base Defense` albo
  `Open Base Assault`.
- Zmiana reguł świata pod wieżą lub przyznanie botom odporności, bonusów,
  dodatkowej wiedzy albo innego API niż gracz.
- Nowy poziom trudności, adaptacyjna AI, koordynacja drużyn lub pełna głębia
  botów z przyrostu M.
- Zmiana działania sklepu, przedmiotów, cooldownów lub faz zdolności.
- Infrastruktura sieciowa wynikająca z G.1.1: RPC, lobby, serializery, command
  envelope, gateway, replikacja, predykcja, rollback albo lockstep.
- Nowe globalne systemy telemetryczne lub trwały raport A/B.
- Realizacja G.1.3–G.1.7.

## Dane profilu Normal

`BotDifficultyProfile` pozostaje jedynym źródłem progów ryzyka wspólnych dla
wszystkich botów Normal. Produkcyjny profil ma dokładnie:

```text
retreat_health_ratio = 0.25
reengage_health_ratio = 0.40
tower_dive_minimum_health_ratio = 0.40
tower_dive_minimum_allied_line_units = 2
escort_follow_distance_ratio = 0.50
```

- `tower_dive_minimum_health_ratio` jest skończonym ratio w zakresie `0..1`.
- `tower_dive_minimum_allied_line_units` jest dodatnią liczbą całkowitą.
- `escort_follow_distance_ratio` jest skończonym, dodatnim ratio.
- Walidacja profilu nadal wymaga
  `reengage_health_ratio > retreat_health_ratio`.
- Planner nie hardkoduje tych trzech nowych wartości i nie wyprowadza ich z
  profilu bohatera, wieży ani jednostki.
- Profil pozostaje wspólny i symetryczny dla wszystkich CPU.

## Recovery

- Bot wchodzi do `Recovery` przy
  `health_ratio <= retreat_health_ratio`, czyli dokładnie przy `0.25`.
- Stan pozostaje zatrzaśnięty dla każdej wartości poniżej
  `reengage_health_ratio`; `0.3999` nadal oznacza `Recovery`.
- Bot wychodzi z `Recovery` przy
  `health_ratio >= reengage_health_ratio`, czyli dokładnie przy `0.40`.
- Priorytet `Recovery`, anchor Bazy, reissue/hold, blokowanie aktywnych castów
  oraz pozostały lifecycle nie zmieniają się.

## Tower dive i TOWER_SAFETY

W zwykłej ścieżce `ESCORT` bot może pozostać w zasięgu deterministycznie
wybranej wrogiej wieży tylko wtedy, gdy oba warunki są spełnione jednocześnie:

- HP bohatera jest co najmniej
  `tower_dive_minimum_health_ratio = 0.40`;
- pod zasięgiem tej samej wieży żyją co najmniej
  `tower_dive_minimum_allied_line_units = 2` sojusznicze aktory kategorii
  `LINE_UNIT`.

Jednostka liczy się tylko wtedy, gdy jest aktualna, należy do drużyny bota, ma
`current_health > 0` i jej pozycja leży w `basic_attack_range` dokładnie tej
wieży. Bohater, summon spoza `LINE_UNIT`, martwa jednostka i jednostka pod inną
wieżą nie spełniają progu.

Przy dokładnie `0.40` HP i dwóch legalnych jednostkach bot pozostaje przy
eskorcie. Jedna jednostka albo HP poniżej `0.40` uruchamia dotychczasowy lokalny
odwrót `TOWER_SAFETY`. Utrata wsparcia jest oceniana ponownie w następnym
istniejącym cyklu decyzji.

Ta zmiana nie dotyczy `OPEN_BASE_ASSAULT`: jego obecny priorytet i świadome
ominięcie `TOWER_SAFETY` pozostają bez zmian.

## Dystans eskorty

Docelowy dystans za falą wynosi:

```text
escort_follow_distance =
    hero_basic_attack_range * escort_follow_distance_ratio
```

Dla Normal:

```text
escort_follow_distance = hero_basic_attack_range * 0.5
```

Ta sama wartość zasila istniejące wyznaczenie pozycji za falą i hold distance.
Nie zmienia bazowego zasięgu ataku bohatera, ruchu fali ani aggro.

## Sklep podczas Recovery

- `BotShopPlanner` może zwrócić dobrowolne `MOVE_TO_SHOP` wyłącznie wtedy, gdy
  bohater jest już w `Recovery`.
- Poza `Recovery` brak zasięgu sklepu kończy plan bez dobrowolnego objazdu.
- Jeżeli bot już znajduje się w zasięgu sklepu, legalny zakup pozostaje
  dozwolony także poza `Recovery`.
- Istniejące buildy, ceny, dostępność, priorytety chronionej ekonomii i użycie
  przedmiotów pozostają bez zmian.
- Sklep nie może przez ruch ani zakup przerwać zdolności w fazie
  `PREPARING` lub `RESOLVING`. Planner nie emituje wtedy `MOVE_TO_SHOP`, a
  istniejąca bramka akcji nadal rozstrzyga legalność zakupu.

## Strażnik — priorytet aktywnych zdolności

Kolejność decyzji Strażnika jest dokładnie:

```text
emergency W -> R -> pressure W -> Q
```

- Wszystkie obecne warunki emergency W pozostają bez zmian.
- Legalne R zachowuje pierwszeństwo przed pressure W.
- Pressure W zachowuje dotychczasowe progi i warunki, ale wyprzedza Q.
- Q zachowuje obecną selekcję leczenia i jest rozważane po pressure W.
- R zachowuje obecne warunki AoE/lethal, a dodatkowo może celować w jednego
  aktualnie widocznego bohatera, gdy jego
  `target.health_ratio <= 0.50`.
- Samotny bohater z ratio powyżej `0.50` nie uzyskuje legalności R przez nową
  regułę.
- Widoczność, zasięg, mana, faza, cooldown i deterministyczne tie-breaki
  pozostają wymagane.

## Tkacz Burz — pressure E

- Próg własnego HP dla pressure E zmienia się z `0.65` na dokładnie `0.50`.
- Przy `health_ratio = 0.50` pressure E jest legalne.
- Przy `health_ratio = 0.4999` pressure E jest nielegalne.
- Istniejące okno celu `100–220` oraz warunek braku wroga bliżej niż `90`
  pozostają bez zmian.
- Emergency E i wszystkie pozostałe priorytety Tkacza pozostają bez zmian.
- Test granicy pressure E nie tworzy osobnego emergency targetu, aby nie mylić
  dwóch istniejących powodów użycia E.

## Minimalne seamy implementacyjne

- `BotDifficultyProfile` oraz produkcyjny profil Normal są właścicielami pięciu
  wartości danych opisanych powyżej.
- `BotHeroPlanner` konsumuje nowe dane wyłącznie dla `Recovery`, sprawdzenia
  wsparcia pod wybraną wieżą i wyliczenia dystansu eskorty.
- `BotShopPlanner` wykorzystuje już przekazywany stan `hero_retreating` oraz
  fazy zdolności z team-safe snapshotu; nie potrzebuje nowego odwołania do
  `Match` ani aktora.
- `BotAbilityPlanner` pozostaje właścicielem kolejności i warunków decyzji
  zdolności.
- `BotController` i `BotOrchestrator` zachowują rolę harmonogramu/wykonawcy.
  Nie przenosi się do nich polityki opisanej w tym specu.
- `match.gd`, `player_hero.gd`, `MatchHud`, systemy walki i snapshot builder
  pozostają bez nowej logiki. Jeżeli implementacja wymaga rozszerzenia
  snapshotu, najpierw należy wykazać brak obecnych pól kategorii, HP, pozycji,
  zasięgu i faz; nie wolno dodać bezpośredniego gettera do `Match`.
- Nie tworzy się wspólnego „AI policy framework”, flagi A/B runtime ani warstwy
  gotowości sieciowej.

## Testy punktowe

Implementer aktualizuje istniejące testy:

- `match_setup_validation` — nowe pola profilu, dokładne wartości Normal i
  odrzucenie nieprawidłowych danych;
- `bot_hero_retreat` — granice `Recovery`, tower dive, utrata jednego
  eskortującego `LINE_UNIT`, HP poniżej progu, dokładne `attack_range * 0.5`,
  deterministyczność oraz brak zmian `Base Defense`/`Open Base Assault`;
- `bot_shop_planner` — brak `MOVE_TO_SHOP` poza `Recovery`, legalny zakup już
  w zasięgu oraz brak przerwania `PREPARING`/`RESOLVING`;
- `bot_ability_planner` — priorytety Strażnika, samotny widoczny bohater R
  `<= 0.50` oraz granice pressure E Tkacza `0.50/0.4999`;
- `bot_economy_runtime` — niezmienione buildy, ceny, wspólny portfel i
  priorytety chronionej ekonomii;
- `bot_match_measurement_tracker` — niezmienione przyjmowanie naturalnych,
  deterministycznych przebiegów bez dev-tools wpływających na wynik.

Uruchomić dokładnie:

```text
match_setup_validation,
bot_hero_retreat,
bot_shop_planner,
bot_ability_planner,
bot_economy_runtime,
bot_match_measurement_tracker
```

Po zielonych testach punktowych użytkownik uruchamia pełną regresję.

## Diagnostyczna bramka A/B

Przed zmianą implementer utrwala wariant A, a po zmianie wariant B. Oba warianty
wykorzystują dokładnie ten sam zestaw **3–5 różnych seedów**, tryb `4 CPU`,
profil Normal i naturalny wynik bez komend lub dev-tools wpływających na
zachowanie, ekonomię albo rezultat.

Porównanie agreguje te same seedy i stosuje następujące pasma akceptacji:

| Wskaźnik B względem A | Pasmo akceptacji |
|---|---:|
| Czas pasywnego `TOWER_SAFETY` | co najmniej `-25%` |
| Aktywny kontakt / ofensywne casty | co najmniej `+15%` |
| Śmierci bohatera | nie więcej niż `+50%` |
| Długość meczu | w zakresie `±20%` |
| Powtórzenie tego samego seeda | wynik i ślad decyzji identyczne |

Są to **względne pasma przyszłej akceptacji**, nie zmierzony baseline. Brak
załącznika diagnostycznego dla 200 jednostek nie pozwala wpisać tutaj żadnych
liczb bezwzględnych.

Pomiar korzysta z istniejących reason codes, stanów strategicznych, wyników
castów i rezultatu meczu. Nie dodaje trwałej telemetrii ani graczowego UI.
Ofensywne casty obejmują decyzje oznaczone istniejącymi ofensywnymi reason codes;
emergency W/E nie są do nich wliczane. Aktywny kontakt oznacza istniejący,
legalny cel walki bohatera, a nie samo przemieszczanie po linii.

Jeżeli pasmo nie zostanie spełnione, implementer raportuje wynik i zatrzymuje
zamknięcie G.1.2. Nie zmienia zatwierdzonych progów poza specem.

## Kryteria akceptacji

- `Recovery`: wejście przy `0.25`, pozostanie przy `0.3999`, wyjście przy
  `0.40`.
- Tower dive: dwa żywe sojusznicze `LINE_UNIT` pod tą samą wieżą i HP dokładnie
  `0.40` utrzymują eskortę; jedna jednostka albo HP `< 0.40` powodują
  `TOWER_SAFETY`.
- Dystans eskorty wynosi dokładnie `basic_attack_range * 0.5`.
- Poza `Recovery` bot nie wybiera dobrowolnego `MOVE_TO_SHOP`; legalny zakup
  w zasięgu nadal działa, a sklep nie przerywa `PREPARING`/`RESOLVING`.
- Strażnik wybiera pressure W przed Q oraz R przed pressure W.
- R Strażnika może objąć samotnego widocznego bohatera przy ratio `<= 0.50`.
- Pressure E Tkacza przechodzi przy własnym HP `0.50` i odpada przy `0.4999`,
  przy zachowaniu okna `100–220` i wykluczenia `< 90`.
- Profil Normal ma dokładnie pięć wartości zapisanych w sekcji danych i
  odrzuca nieprawidłową konfigurację.
- Statystyki, ekonomia, ceny, interwały, buildy, globalne aggro,
  `Base Defense` i `Open Base Assault` pozostają niezmienione.
- Wszystkie boty korzystają z tych samych danych, informacji i API co gracz;
  brak ukrytych mnożników lub wiedzy.
- Ten sam seed daje identyczny wynik i ślad decyzji.
- Skupione testy i pełna regresja są zielone, a diagnostyczne A/B mieści się we
  wszystkich zatwierdzonych pasmach.

## Ręczny smoke F5

Użytkownik uruchamia `main.tscn` i przechodzi:

**menu główne → przygotowanie `4 CPU` → start → obserwacja Recovery, eskorty,
wież, sklepu i aktywnych zdolności → mecz → wynik → rewanż → powrót**.

Należy potwierdzić, że boty częściej podtrzymują presję, nadal wycofują się bez
wsparcia lub poniżej progów, nie porzucają aktywnej zdolności dla sklepu i nie
otrzymują widocznej przewagi liczbowej.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

- uruchamia wskazane testy punktowe;
- przekazuje użytkownikowi pełną regresję, bramkę A/B i ręczny F5;
- aktualizuje `docs/GAME.md` o wdrożoną politykę oraz wartości Normal;
- zmienia status wyłącznie G.1.2 na `UKOŃCZONY`;
- archiwizuje ten kontrakt do `docs/spec/archive/`;
- nie zmienia statusu G.1.3 bez osobnego polecenia.
