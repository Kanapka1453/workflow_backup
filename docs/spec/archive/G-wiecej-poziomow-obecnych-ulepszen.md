# G — Więcej poziomów obecnych ulepszeń — wersja 0.410

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md`. Opis wdrożonych mechanik: `docs/GAME.md` (utrzymuje agent
> dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Zależności wejściowe są ukończone, decyzje
> mechaniki i balansu zostały zatwierdzone, a przyrost może przejść do
> implementacji.

## Cel (player-facing)

Rozszerzyć istniejące gałęzie drużynowego rozwoju — Atak, Pancerz i
Budownictwo — z L3 do L5. Poziomy L4–L5 tworzą późną specjalizację i miejsce
wydawania nadwyżki złota, a nie obowiązkowy pełny build każdej drużyny.

Gracz może rozwijać wszystkie trzy gałęzie. Nie istnieje mechaniczna blokada,
wyłączność ani nieodwracalny wybór ścieżki; specjalizacja wynika wyłącznie z
kosztu alternatywnego.

## Zależności / warunki wejścia

- **F.1 — Okrążanie mobilnego celu przez jednostki — `UKOŃCZONY`.**
- **F.2 — Czytelność zdolności i aktywnych efektów — `UKOŃCZONY`.**
- **I — Podstawowy sklep przy Bazie — `UKOŃCZONY`.** I nie jest nową formalną
  zależnością kolejności G, lecz jego wspólny portfel i priorytety zakupów botów
  są obowiązującym stanem kompatybilności.
- `SuperMinion` korzysta z Ataku i Pancerza armii i musi obsługiwać L4–L5.
- Wysłannik Nawałnicy (`TempestEnvoy`) nie korzysta z ulepszeń armii i pozostaje
  poza zakresem odbiorców G.
- H konsumuje wynik G, ale nie jest zależnością wejściową. Pozostaje
  `ZABLOKOWANY` do ukończenia G i późniejszej synchronizacji własnego kontraktu.
- Werdykt `balance_analyst`: **warunkowo zielony** dla pakietu P1. Warunki
  spełnia zatwierdzona krzywa cen, umiarkowany capstone L5, zachowanie obecnej
  semantyki HP Budownictwa oraz diagnostyczna obserwacja botów.

## Zakres IN

- Maksymalny poziom L5 dla Ataku, Pancerza i Budownictwa.
- Wspólna tabela cen `150/300/600/900/1200` dla każdej gałęzi.
- Zachowanie liniowych wartości L1–L4 oraz umiarkowany primary capstone P1 na
  L5.
- Jeden autorytatywny kalkulator skumulowanych bonusów, używany przez runtime,
  preview HUD i testy kontraktowe.
- Obsługa L4–L5 przez stan drużyny, transakcje, istniejące i przyszłe jednostki,
  Bazę, snapshoty, HUD i boty.
- Jawna reguła opt-in `receives_army_upgrades` dla odbiorców Ataku i Pancerza.
- Jawne przedstawienie poziomu, maksimum, kolejnej ceny, bieżącego bonusu i
  przyrostu następnego poziomu w panelu rozwoju.
- Jawne wyjaśnienie semantyki bieżącego HP przy zakupie Budownictwa.
- Zachowanie prywatności rozwoju rywali oraz read-only podglądu omniscient.
- Skupione testy poziomów, cen, odbiorców efektów, atomowości, resetu,
  prezentacji i zachowania botów.
- Diagnostyczna obserwacja minimum trzech naturalnych meczów `4 CPU`.

## Zakres OUT

- Nowe gałęzie rozwoju, wybór klasy specjalizacji albo blokowanie pozostałych
  gałęzi.
- Zmiana cen lub skumulowanych efektów L1–L4.
- Secondary capstone: dodatkowa szybkość ataku, HP jednostek, regeneracja Bazy
  albo inne nowe osie statystyk.
- Diminishing returns, nowe zdolności lub dodatkowe efekty progowe.
- Wzmacnianie bohaterów, summonów zdolności, Wysłannika Nawałnicy, Wież,
  Inhibitorów lub sklepu przez obecne gałęzie.
- Automatyczne przyznanie ulepszeń przyszłym summonom wyłącznie dlatego, że mają
  kategorię `LINE_UNIT`. Ewentualny opt-in przyszłego summona wymaga jego
  osobnego kontraktu i oceny balansu.
- Zmiana bazowych statystyk jednostek, bohaterów, Bazy, Wież lub Inhibitorów.
- Zmiana dochodu, nagród, cen produkcji, techów, przedmiotów albo sprzedaży.
- Świadoma lub adaptacyjna specjalizacja botów; należy do M.
- Nowa mechanika anti-stalemate. Szybsze oblężenie wynikające z Ataku L5 jest
  skutkiem istniejącego profilu walki, nie osobnym systemem.
- Mechaniki H, w tym Ołtarz, `AssaultSigil` i `RunicAssault`.
- Twarda bramka średniego czasu meczu albo wymóg naturalnego osiągnięcia L5.
- Nowy trwały system telemetrii, raport gracza lub zapis diagnostyki między
  sesjami.

## Kontrakt poziomów, cen i skumulowanych bonusów

Tabela jest identyczna cenowo dla każdej z trzech gałęzi. Kolumny bonusów
pokazują skumulowaną wartość względem L0:

| Poziom | Koszt wejścia | Atak | Pancerz | Budownictwo: HP | Budownictwo: pancerz | Baza |
|---|---:|---:|---:|---:|---:|---:|
| L0 | — | +0% | +0 | +0% | +0 | 5000 HP / 5 |
| L1 | 150 | +10% | +2 | +5% | +1 | 5250 HP / 6 |
| L2 | 300 | +20% | +4 | +10% | +2 | 5500 HP / 7 |
| L3 | 600 | +30% | +6 | +15% | +3 | 5750 HP / 8 |
| L4 | 900 | +40% | +8 | +20% | +4 | 6000 HP / 9 |
| L5 | 1200 | **+55%** | **+11** | **+30%** | **+5** | **6500 HP / 10** |

- Pełna jedna gałąź L0→L5 kosztuje `3150` złota.
- Pełne trzy gałęzie kosztują `9450` złota.
- Cena zależy wyłącznie od bieżącego poziomu kupowanej gałęzi. Zakup Ataku nie
  zmienia ceny Pancerza ani Budownictwa.
- Na L5 nie istnieje kolejna cena. Availability zwraca `MAXIMUM_LEVEL`, a próba
  zakupu nie mutuje poziomu, portfela, statystyk ani sygnałów sukcesu.
- Produkcyjna konfiguracja ma jedno autorytatywne, uporządkowane źródło cen.
  Dalsze wyprowadzanie ceny jako `base_cost × 2^level` nie należy do kontraktu G.
- Walidacja danych odrzuca brak ceny dla któregokolwiek legalnego poziomu,
  wartości niedodatnie, rozjazd capu z tabelą albo poziom poza `0..5`.

## Autorytatywny kalkulator skumulowanych bonusów

L5 nie jest liniową kontynuacją L4. Jeden kalkulator rozwoju drużyny zwraca
skumulowane wartości dla poziomu na podstawie jednego kontraktu danych:

```text
attack_damage_bonus:       [0%, 10%, 20%, 30%, 40%, 55%]
army_armor_bonus:          [0, 2, 4, 6, 8, 11]
construction_health_bonus: [0%, 5%, 10%, 15%, 20%, 30%]
construction_armor_bonus:  [0, 1, 2, 3, 4, 5]
```

- Runtime i preview HUD konsumują wynik kalkulatora; nie rekonstruują własnych
  formuł.
- Nie powstają rozproszone wyjątki `if level == 5` w aktorach, serwisie zakupu,
  HUD ani botach.
- Test kalkulatora używa jawnych oczekiwanych checkpointów. Testy integracyjne
  potwierdzają zgodność runtime i prezentacji, ale nie wyliczają oczekiwań przez
  drugi, równoległy model.
- L1–L4 zachowują dotychczasowe wartości. Wyłącznie L4→L5 ma większy przyrost:
  `+15 pp` Ataku, `+3` Pancerza oraz `+10 pp` HP / `+1` pancerza Budownictwa.

## Atak

```text
line_unit_damage = damage_at_L0 * (1 + cumulative_attack_bonus(level))
```

- L1–L4 dają skumulowane `+10/+20/+30/+40%`.
- L5 daje `+55%` obrażeń L0, czyli przyrost L4→L5 wynosi `+15 pp`.
- Efekt nie składa się procentowo na wyniku poprzedniego poziomu.
- Dotyczy wyłącznie aktorów z authored
  `CombatProfile.receives_army_upgrades = true`.
- Obecni odbiorcy to Piechur, Łucznik, Machina i `SuperMinion`.
- Dotyczy żywych jednostek już istniejących oraz jednostek utworzonych później.
- Nie wzmacnia bohaterów, summonów zdolności, Wysłannika Nawałnicy, budynków,
  zdolności, leczenia, nagród, szybkości ani cooldownu ataku.
- `SuperMinion` otrzymuje P1 L5 i zachowuje wszystkie istniejące relacje swojego
  profilu `SIEGE`, także przeciw Wieżom i Inhibitorom.

## Pancerz

```text
line_unit_armor = armor_at_L0 + cumulative_army_armor_bonus(level)
```

- L1–L4 dają skumulowane `+2/+4/+6/+8`.
- L5 daje `+11`, czyli przyrost L4→L5 wynosi `+3`.
- Odbiorcy i lifecycle są identyczne jak dla Ataku.
- Efekt nie zmienia bieżącego ani maksymalnego HP jednostki.
- Nie obejmuje bohaterów, summonów zdolności, Wysłannika Nawałnicy ani żadnego
  budynku.

## Granica armii liniowej i summonów

- `LINE_UNIT` jest kategorią walki i targetingu, a nie uprawnieniem do
  dziedziczenia rozwoju drużyny.
- Jedyną granicą Ataku/Pancerza jest authored capability
  `receives_army_upgrades`.
- Summony bohaterów i zdolności domyślnie nie dziedziczą rozwoju armii.
- `TempestEnvoyStats` zachowuje `entity_category = LINE_UNIT`, ale
  `receives_army_upgrades = false`. Istniejący, ponownie przywołany i zastąpiony
  Wysłannik pozostaje poza Atakiem/Pancerzem L1–L5.
- Przyszły summon może otrzymać `true` wyłącznie w swoim osobnym kontrakcie,
  wraz z oceną balansu; G nie zmienia domyślnej polityki.
- `SuperMinion` zachowuje `receives_army_upgrades = true`. Walidacja konfiguracji
  Inhibitora nadal wymaga tego opt-in.
- `SuperMinion` otrzymuje Atak/Pancerz P1 L5, ale nigdy Budownictwo.

## Budownictwo

```text
base_max_health = base_max_health_at_L0 * (
    1 + cumulative_construction_health_bonus(level)
)
base_armor = base_armor_at_L0 + cumulative_construction_armor_bonus(level)
```

- L1–L4 zachowują skumulowane `+5/+10/+15/+20%` HP oraz `+1/+2/+3/+4`
  pancerza.
- L5 daje skumulowane `+30%` bazowego HP i `+5` pancerza.
- Baza ma na L4 dokładnie 6000 HP / 9 pancerza, a na L5
  6500 HP / 10 pancerza.
- Budownictwo wzmacnia wyłącznie aktywną Bazę drużyny. Nie obejmuje T1/T2/T3,
  Inhibitorów, sklepu, jednostek ani summonów.
- Zniszczona lub niedostępna Baza nadal blokuje zakup zgodnie z obecnym result
  enumem.

### Bieżące HP przy zakupie

Budownictwo zachowuje absolutną liczbę brakujących HP:

```text
missing_health = old_max_health - current_health
new_current_health = clamp(new_max_health - missing_health, 0, new_max_health)
```

Przy produkcyjnych wartościach:

- L3→L4 zwiększa bieżące i maksymalne HP o 250;
- L4→L5 zwiększa bieżące i maksymalne HP o 500;
- L3→L5 daje łącznie `+750` bieżącego i maksymalnego HP oraz `+2` pancerza.

Jest to zatwierdzona, legalna ostatnia linia obrony, a nie błąd ani osobne
leczenie. Transakcja pozostaje dostępna na tych samych zasadach dla gracza i
botów. Tooltip Budownictwa musi tę semantykę komunikować.

## Transakcje i lifecycle

- Każda drużyna rozpoczyna świeży mecz na `0/5` we wszystkich gałęziach.
- Rozwój pozostaje stanem drużyny i trwa do końca jednego meczu.
- Restart, rewanż i nowa sesja tworzą świeży stan `0/5`.
- Zakup nadal wymaga aktywnego meczu, legalnej drużyny, aktywnej Bazy, aktywnego
  portfela, poziomu poniżej maksimum i wystarczającego złota.
- Jedna udana transakcja waliduje pełny stan, zwiększa dokładnie jedną gałąź o
  jeden, stosuje efekt, pobiera dokładną cenę raz i publikuje zatwierdzony stan.
- Odrzucona lub cofnięta transakcja nie zmienia portfela, poziomu, statystyk ani
  sygnałów sukcesu.
- Istniejąca ochrona przed reentrancy per drużyna pozostaje.
- Równoległa transakcja innej drużyny pozostaje niezależna.
- Zakup korzysta z tego samego wspólnego `GoldWallet` co produkcja i sklep.

## Snapshoty i bezpieczeństwo informacji

- Własny team-safe snapshot nadal przenosi bieżące poziomy, maksimum, następną
  cenę i availability potrzebne do zakupu.
- Publiczny snapshot nie ujawnia prywatnego rozwoju rywala.
- Omniscientny obserwator `4 CPU` może oglądać poziomy wszystkich drużyn tylko
  do odczytu.
- G nie dodaje graczowi podglądu portfela, planu zakupowego ani prywatnych danych
  innych drużyn.
- L4/L5 nie wymagają nowej metody fasadowej `Match`; istniejące typowane
  snapshoty pozostają granicą prezentacji i botów.

## HUD

- Panel rozwoju pokazuje dynamicznie `Poziom X/5`.
- Dla L0–L4 pokazuje dokładną cenę, przyrost i skumulowany efekt następnego
  poziomu.
- Preview L4→L5 pokazuje:
  - Atak: `+15 pp`, łącznie `+55%`;
  - Pancerz: `+3`, łącznie `+11`;
  - Budownictwo: `+10 pp HP / +1 pancerza`, łącznie `+30% / +5`.
- Na L5 panel pokazuje stan maksimum i nie emituje intencji zakupu.
- Tooltip Budownictwa wyjaśnia zachowanie liczby brakujących HP, w tym wzrost o
  500 bieżącego i maksymalnego HP przy L4→L5.
- Panel statystyk jednostki/Bazy prawidłowo prezentuje poziomy L4/L5 i wynikające
  bonusy.
- Wysłannik Nawałnicy nie pokazuje bonusów ulepszeń armii, mimo kategorii
  `LINE_UNIT`; `SuperMinion` pokazuje właściwy poziom i bonus.
- Obcy zwykły podgląd pozostaje prywatny, a omniscience read-only.
- Układ pozostaje czytelny i obsługiwalny klawiaturą/myszą przy 1280×720 oraz
  3840×2160.
- G nie dodaje pełnej tabeli pięciu cen, nowego ekranu ani nowego panelu.

## Bot Normal

- Bot korzysta z tych samych cen, capu, portfela, availability i API co
  człowiek. Nie otrzymuje darmowych poziomów ani ukrytych mnożników.
- Dotychczasowa kolejność przed pełnym składem pozostaje bez zmian, w tym Atak
  L1, Pancerz L1, pakiety tech + pierwsza jednostka i rozbudowa trzech linii.
- Po osiągnięciu pełnego składu bot wybiera gałąź o najniższym poziomie.
- Remis rozstrzyga stale: Atak → Pancerz → Budownictwo.
- W zwykłej ścieżce bot wyrównuje wszystkie gałęzie do L4, zanim kupi pierwszy
  L5. Od świeżego stanu wymaga to 7050 złota wydanego na sam rozwój:
  L4/L4/L4, a następnie Atak L5.
- Świadomie akceptujemy, że bot zwykle nie osiąga capstone w typowym meczu.
  Capstone pozostaje przede wszystkim specjalizacją gracza albo rzadkim zakupem
  bota w bardzo długim meczu.
- Awaryjne Budownictwo zachowuje obecne progi i może dojść do L5 wcześniej niż
  zwykła ścieżka, najwyżej po jednym poziomie na cykl i z ponowną oceną po
  każdym zakupie.
- Chronione pakiety produkcji oraz awaryjne Budownictwo zachowują dotychczasową
  przewagę nad zakupami sklepu.
- Legalny i aktualnie dostępny zakup sklepu nadal może wyprzedzić zwykły,
  niechroniony zakup składu albo ulepszenia.
- Po L5/L5/L5 planner rozwoju nie emituje kolejnej intencji; pozostałe systemy
  ekonomii działają dalej.
- Adaptacyjna specjalizacja i counter-buildy pozostają zakresem M.

## Decyzje balansowe

- Dalsza krzywa podwajania została odrzucona: L4 za 1200 i L5 za 2400 tworzyłyby
  martwe poziomy.
- Zatwierdzona krzywa `150/300/600/900/1200` zachowuje L1–L3 i pozwala
  traktować jedną gałąź L5 jako realną inwestycję, bez oczekiwania pełnego
  L5/L5/L5 w typowym meczu.
- Pakiet P1 daje przy L4→L5 około 8–12,6% skoku DPS/EHP. Mocniejszy pakiet P2
  został odrzucony ze względu na skok 14–17% i ryzyko snowballu.
- Symetryczny TTK fali przeciw Bazie pozostaje po P1 niemal bez zmian.
- Atak L5 obejmuje `SuperMinion` i przyspiesza oblężenie Wież oraz Inhibitorów.
  Budownictwo nie wzmacnia tych struktur.
- Natychmiastowy wzrost bieżącego HP uszkodzonej Bazy przez zachowanie brakującego
  HP jest świadomie zaakceptowaną korzyścią defensywną.
- Trzy mecze `4 CPU` są diagnostyczne. Nie obowiązuje twarda średnia `30–40 min`
  ani minimalna liczba naturalnych L5.

## Seam architektoniczny

- Autorytatywna tabela cen i skumulowanych bonusów należy do jednego wąskiego
  kontraktu danych rozwoju drużyny. Runtime, HUD, bot i testy nie duplikują
  modelu.
- Cap, ceny i tabele skumulowanych bonusów muszą być wzajemnie walidowane.
- `TeamDevelopmentState` przechowuje poziomy i waliduje zakres; nie oblicza
  statystyk.
- Istniejący serwis zakupów pozostaje jedynym właścicielem legalności, ceny,
  atomowej mutacji i rollbacku.
- Jeden kalkulator jest jedynym źródłem skumulowanych bonusów Ataku, Pancerza i
  Budownictwa.
- Capability `receives_army_upgrades` jest jedynym źródłem eligibility
  Ataku/Pancerza. Żaden konsument nie wyprowadza go z `LINE_UNIT`, klasy aktora
  ani nazwy jednostki.
- Snapshoty przenoszą dane; HUD i boty emitują intencje, ale nie obliczają ceny
  ani statystyk.
- Bot zachowuje regułę wyboru najniższej gałęzi w swoim plannerze; serwis zakupu
  nie poznaje strategii bota.
- `match.gd`, `match_hud.gd`, `player_hero.gd` i `footman.gd` pozostają
  koordynatorami/delegatami. G nie dokłada do nich nowej logiki biznesowej.
- Nie dodaje się nowych getterów per cena lub poziom do `MatchConfig`.
- Jeżeli implementacja wymaga osobnych warunków L5 w serwisie, aktorach, HUD i
  plannerze, należy najpierw skonsolidować je w kalkulatorze zamiast rozlewać
  wyjątki po hotspotach.

## Kryteria akceptacji

### Dane, kalkulator i ceny

- Wszystkie trzy gałęzie mają cap L5 i identyczne ceny
  `150/300/600/900/1200`.
- Suma jednej gałęzi wynosi 3150, a trzech 9450.
- L1–L4 zachowują wcześniejsze wartości.
- Kalkulator zwraca dokładnie `+55%`, `+11` i `+30%/+5` na L5.
- L4→L5 daje dokładnie `+15 pp`, `+3` i `+10 pp/+1`.
- Konfiguracja odrzuca niepełne tabele, niedodatnie ceny, ujemne albo
  niemonotoniczne bonusy i rozjazd z capem.
- Na L5 cena nie jest naliczana, a kolejny zakup zwraca `MAXIMUM_LEVEL`.

### Atak, Pancerz i granica summonów

- Istniejący Piechur, Łucznik, Machina i `SuperMinion` natychmiast otrzymują
  poprawne L4/L5.
- Jednostki tych typów utworzone po zakupie startują z aktualnym poziomem
  drużyny.
- Atak L5 daje dokładnie 1,55× obrażeń L0.
- Pancerz L5 daje dokładnie +11 względem L0.
- Obce drużyny, bohaterowie i budynki pozostają niezmienione.
- Zakup nie zmienia bieżącego HP jednostki.
- Wysłannik istniejący przed zakupem L4/L5 nie zmienia obrażeń, pancerza ani
  runtime upgrade level.
- Wysłannik przywołany albo zastąpiony po zakupie L5 nadal używa własnych
  statystyk bez ulepszeń armii.
- Negatywny fixture `LINE_UNIT` z `receives_army_upgrades = false` nie skaluje
  się przez samą kategorię.
- `SuperMinion` istniejący podczas zakupu otrzymuje P1, a utworzony później
  startuje z P1; jego definicja i walidacja Inhibitora zachowują opt-in `true`.
- Budownictwo nie wpływa na `SuperMinion` ani Wysłannika.

### Budownictwo

- Baza ma na L4 dokładnie 6000 HP / 9 pancerza, a na L5
  6500 HP / 10 pancerza.
- Uszkodzona Baza zachowuje dokładną liczbę brakujących HP.
- L3→L4 dodaje 250 current/max HP, L4→L5 dodaje 500, a L3→L5 łącznie 750.
- Wieże, Inhibitory, sklep, jednostki i summony pozostają niezmienione.
- Zniszczona Baza nadal blokuje zakup.

### Transakcje, snapshot i reset

- Każdy zakup pobiera dokładną cenę raz i zwiększa jedną gałąź o jeden.
- Brak złota, maximum, nieprawidłowy typ, niedostępna Baza, nieaktywny portfel,
  zakończony mecz i reentrancy nie mutują stanu.
- Własny snapshot i omniscience pokazują L4/L5, maksimum i następną cenę
  poprawnie; view model prezentuje skumulowane preview z kalkulatora, a zwykły
  obcy snapshot nie ujawnia prywatnego rozwoju.
- Restart i rewanż przywracają wszystkie gałęzie do `0/5`.

### HUD

- Panel pokazuje `0/5` do `5/5`, ceny `150/300/600/900/1200` oraz maksimum.
- Preview L4→L5 pokazuje wartości P1, nie dawną liniową kontynuację.
- Tooltipy nie zawierają starego maksimum L3 ani ceny wynikającej z podwajania.
- Semantyka brakującego HP Budownictwa jest jawna.
- Wysłannik nie pokazuje ulepszeń armii, a `SuperMinion` pokazuje prawidłowy
  poziom i bonus.
- Panel i focus są poprawne przy 720p oraz 4K.
- Przycisk nie traci legalnego kliknięcia podczas odświeżenia stanu.

### Boty

- Plan sprzed pełnego składu pozostaje bez zmian.
- Po pełnym składzie bot wybiera najniższy poziom i rozstrzyga remis
  Atak → Pancerz → Budownictwo także dla L4/L5.
- Zwykły planner osiąga L4/L4/L4 przed pierwszym Atakiem L5.
- Awaryjne Budownictwo może dojść do L5 zgodnie z istniejącymi progami.
- Priorytety chronionych pakietów, awaryjnego Budownictwa i legalnego sklepu
  pozostają zgodne z kontraktami F4/I.
- Bot płaci dokładne ceny i nie kupuje powyżej L5.
- Bot nie otrzymuje nowej świadomej ani adaptacyjnej specjalizacji.

## Skupione testy

Implementer aktualizuje lub dodaje małe testy pokrywające co najmniej:

- `army_attack_upgrade` — dokładną tabelę cen, L4, capstone `+55%`, maksimum,
  istniejące i przyszłe jednostki;
- `armor_building_upgrades` — Pancerz L4/L5, capstone `+11`, Bazę
  6000/9 i 6500/10 oraz zachowanie brakującego HP dla L3→L4, L4→L5 i L3→L5;
- `team_development_api` — kalkulator skumulowanych bonusów, atomowość, rollback,
  niezależność drużyn i cap L5;
- `inhibitor_super_minion` — P1 dla istniejącego i przyszłego `SuperMinion`,
  wymagany opt-in oraz brak Budownictwa na nim i Inhibitorze;
- skupione testy Wysłannika — brak wpływu Ataku/Pancerza/Budownictwa przed i po
  przywołaniu, zastąpieniu oraz przy aktywnym L5;
- `bot_economy_planner` i `bot_economy_runtime` — wszystkie zwykłe L4 przed
  Atakiem L5, tie-break, awaryjne Budownictwo do L5 i brak zakupu ponad cap;
- `bot_shop_planner` — zachowanie relacji sklep kontra zwykły rozwój oraz
  wyższych priorytetów chronionych;
- `combat_stats_presentation`, `attack_upgrade_button_responsiveness` i
  `hud_accessibility` — prezentację `X/5`, ceny, skumulowane wartości, delta
  L4→L5, granicę Wysłannik/`SuperMinion`, tooltipy i focus;
- `battlefield_snapshot`, `fog_snapshot` i `spectator_mode` — prywatność oraz
  omniscientny read-only podgląd L4/L5;
- `match_restart_reset` — świeże `0/5` po restarcie i rewanżu.

Nowy `TestId` jest dopuszczalny, jeśli wydzielenie kalkulatora, capstone albo
granicy summonów będzie czytelniejsze niż dalsze rozbudowanie istniejących
testów. Nie osłabia się dotychczasowych asercji L1–L4.

Po zielonych testach punktowych użytkownik uruchamia pełną regresję headless.

## Diagnostyka trzech meczów `4 CPU`

Użytkownik uruchamia minimum trzy naturalne mecze `4 CPU` z różnymi seedami,
bez wydawania komend drużynom i bez dev-komend wpływających na ekonomię lub
wynik.

Dla każdego przebiegu należy odnotować w podsumowaniu zadania:

- autorytatywny czas meczu;
- czas i gałąź pierwszego L4;
- czas i gałąź pierwszego L5 albo informację, że L5 nie wystąpił;
- dla L5: zwykłą ścieżkę albo awaryjne Budownictwo;
- wydatki w kategoriach sklep / produkcja armii / rozwój;
- końcowe poziomy Ataku/Pancerza/Budownictwa zwycięzcy.

Dane są sesyjne i diagnostyczne; nie wymagają nowego trwałego pliku ani
interfejsu gracza. Brak L5 albo średnia poza `30–40 min` nie blokują
automatycznie G. Niepokojący wynik jest raportowany jako obserwacja do
ewentualnego osobnego audytu, bez cichej zmiany wartości przyrostu.

## Ręczny smoke F5

Uruchomić `main.tscn` i przejść pełną ścieżkę:

**przygotowanie → start → własna Baza i panel rozwoju → zakupy L1–L5 wybranej
gałęzi → kontrola statystyk istniejącej i nowej fali → uszkodzona Baza i zakup
Budownictwa → podgląd Wysłannika i `SuperMinion` → omniscientny podgląd `4 CPU`
→ mecz → wynik → rewanż**.

Sprawdzić co najmniej:

- start `0/5`, poprawne ceny i niezależność gałęzi;
- L4, capstone P1 L5 oraz stan `MAKS. 5/5`;
- skumulowany Atak/Pancerz dla zwykłych jednostek i `SuperMinion`;
- brak efektu na bohaterze, Wysłanniku, Wieżach i Inhibitorach;
- wzrost bieżącego i maksymalnego HP uszkodzonej Bazy przy zachowaniu brakującego
  HP;
- czytelność preview/tooltipów oraz brak starego maksimum `3`;
- wspólny portfel sklepu, produkcji i rozwoju;
- read-only omniscience oraz brak prywatnych danych w zwykłym podglądzie;
- świeże `0/5` po rewanżu.

Do szybkiej kontroli L4/L5 można użyć istniejącego tempa developerskiego lub
kontrolowanego fixture/testu. G nie dodaje osobnej dev-komendy przyznawania
złota.

## Zamknięcie przyrostu

Po implementacji agent dev:

- uruchamia wskazane testy punktowe;
- aktualizuje `docs/GAME.md` o L5, ceny, capstone P1, semantykę HP, granicę
  summonów i zachowanie botów;
- ustawia wersję przy indywidualnej promocji;
- po wymaganych bramkach zmienia status G na `UKOŃCZONY`;
- archiwizuje ten kontrakt do `docs/spec/archive/`.

Pełną regresję, smoke F5 i diagnostyczne mecze `4 CPU` wykonuje użytkownik
zgodnie z workflow projektu.
