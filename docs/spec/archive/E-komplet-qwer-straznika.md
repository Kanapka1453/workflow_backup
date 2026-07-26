# E — Komplet Q/W/E/R Strażnika — wersja do nadania przy promocji

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost E). Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po
> wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Werdykt `balance_analyst`: **OK do implementacji,
> wysokie ryzyko techniczne bez czerwonej flagi balansowej.** Ryzyko dotyczy
> fundamentu runtime, nie budżetu mocy. E dostarcza wymagane przekrojowo
> mechaniki **aury i AoE**; przyszły przyrost F ma dostarczyć **summon**.

## Cel player-facing

Strażnik staje się kompletnym frontlinerem wspierającym autonomiczną armię:
leczy wybranego sojuszniczego żołnierza, osłania siebie krótką tarczą, wzmacnia
pancerz pobliskiego szyku i rozbija skupisko przeciwników telegrafowanym AoE ze
spowolnieniem. Gracz otrzymuje pełny, czytelny zestaw Q/W/E/R w stylu MOBA oraz
realny wybór buildu, bo do poziomu 12 nie da się wymaksować wszystkich zdolności.

Przyrost ma jednocześnie sprawdzić i ustabilizować engine w czterech obszarach:
nienauczone rangi 0, pochłanianie obrażeń po mitigation, kompozycyjne aury/statusy
na różnych typach aktorów oraz deterministyczne ground-target AoE zgodne z mgłą
wojny i botami.

## Zależności i warunki wejścia

- E jest samodzielnym przyrostem i zgodnie z decyzją użytkownika **nie zależy od
  D**. Istnienie `SuperMinion` jest konsumowaną integracją, a nie bramką
  rozpoczęcia E.
- Obecne Q Strażnika, `HolyLight`, pozostaje źródłem prawdy dla zachowania Q i
  nie jest projektowane od nowa.
- Istniejące `AbilityDefinition`, `HeroAbilityLoadout`, runtime komend
  zdolności, `CombatResolver`, `EffectResolver`, snapshoty, mgła wojny,
  progresja bohatera i bot Normal są fundamentami do rozszerzenia. Ich obecne
  ograniczenia do Q i rangi co najmniej 1 należą do zakresu E, nie są zewnętrzną
  zależnością.
- Wszystkie odległości w tym kontrakcie są jednostkami projektowymi i muszą być
  konwertowane wspólną ścieżką konfiguracji. Dla audytu punktem odniesienia jest
  obecne `world_unit_scale = 0.1`; nie wolno hardkodować tego współczynnika w
  mechanice.
- Nie ma otwartych pytań produktowych ani balansowych blokujących start.

## Zakres IN

- Pełny loadout Q/W/E/R Strażnika: istniejące `HolyLight` oraz nowe
  `OathShield`, `SteadfastFormation` i `RepulsionSeal`.
- Pierwszoklasowa ranga 0 („nienauczona”) w definicjach, trwałym stanie drużyny,
  runtime, snapshotach, HUD-zie, inputach, botach i walidacji.
- Slot-driven obsługa Q/W/E/R zamiast pól i logiki zakodowanych wyłącznie dla Q.
- Cztery zwykłe rangi Q/W/E oraz trzy rangi ultimate R, z progami poziomów,
  punktami zdolności i ręcznym wyborem buildu.
- Natychmiastowy self-cast W, pasywna aura E i ground-target R z przygotowaniem,
  anulowaniem, ponowną selekcją celów, limitem celów oraz regułami FOW/LOS.
- Centralna tarcza pochłaniająca obrażenia między mitigation a HP oraz poprawne
  raportowanie `shield_absorbed`.
- Kompozycyjne tymczasowe modyfikatory pancerza i prędkości ruchu, wspólne dla
  właściwych aktorów, odporne na przeliczenia ulepszeń armii.
- Uczciwe, deterministyczne uczenie i używanie zestawu przez bota Normal na
  team-safe snapshocie.
- Czytelne sloty, skróty, targeting, tooltipy, telegraphy i stany efektów w
  świecie/HUD-zie, bez wycieku danych przez mgłę.
- Integracja `LINE_UNIT`, w tym `SuperMinion`, z Q i E.
- Testy punktowe, import/parser oraz ręczna ścieżka F5 dla całego zestawu.

## Zakres OUT

- Zdolności W/E/R Tkacza Burz; F jest osobnym, niezależnym przyrostem.
- Summon; wymaganie to należy do F.
- Zmiana istniejących liczb lub legalnych celów `HolyLight`.
- Leczenie Strażnika lub innych bohaterów przez Q.
- Tarcze na sojusznikach, odporność tarczy na statusy albo dodatkowe max HP.
- Kumulowanie równorzędnych aur lub spowolnień.
- Hard CC, gap closer, obrażenia budynków i bezpośrednie przyspieszanie niszczenia
  T1/T2/T3/Inhibitora/Bazy.
- Ogólny system przedmiotów, odporności na kontrolę, cleanse, dispel albo pełna
  biblioteka statusów niewymaganych przez W/E/R.
- Zaawansowana strategia i koordynacja botów poza zamkniętymi regułami zestawu E.
- Przebudowa progresji XP, maksymalnego poziomu 12, regeneracji many lub globalnych
  statystyk bohaterów.
- Strojenie po F5 „na wyczucie”. E wdraża dokładnie zaakceptowane liczby; opisane
  dźwignie wymagają osobnej decyzji po obserwacji.

## Wspólny model rang i punktów zdolności

### Reguły

- `HolyLight` zachowuje `initial_rank = 1`; Q1 jest darmowe na poziomie 1.
- W, E i R zaczynają z `initial_rank = 0`, czyli jako nienauczone.
- Aktywna zdolność rangi 0 jest niedostępna i nie może rozpocząć komendy, pobrać
  many ani uruchomić cooldownu. Pasywna E na randze 0 nie działa.
- Poziomy 2–12 nadal przyznają po jednym punkcie zdolności. Poziom 1 nie
  przyznaje punktu do wydania.
- Zwykłe zdolności mają cztery rangi z progami poziomu bohatera 1/3/5/7.
  Pierwszy punkt W lub E można faktycznie wydać dopiero na poziomie 2, bo na
  poziomie 1 nie ma wolnego punktu.
- Ultimate R ma trzy rangi z progami poziomu 6/9/12.
- Upgrade jest atomowy: wymaga wolnego punktu, legalnego następnego poziomu
  bohatera i niewymaksowanej zdolności; odrzucenie nie zmienia rangi ani punktów.
- Rangi i niewydane punkty są stanem drużyny i przetrwają śmierć/odrodzenie
  efemerycznego aktora bohatera.
- Na poziomie 12 bohater ma łącznie 12 rang: darmowe Q1 oraz 11 wydanych punktów.
  Maksimum całego zestawu wynosi 15 rang, więc brak możliwości wymaksowania
  Q4/W4/E4/R3 jest zamierzonym wyborem buildu.

### Budżet poziomów 1–12

| Poziom | Nowe punkty | Łącznie punktów z level-upów | Legalne nowe progi |
|---:|---:|---:|---|
| 1 | 0 | 0 | darmowe Q1; W1/E1 mają próg 1, ale brak punktu |
| 2 | 1 | 1 | W1 albo E1 |
| 3 | 1 | 2 | Q2, W2, E2 |
| 4 | 1 | 3 | rangi już odblokowane |
| 5 | 1 | 4 | Q3, W3, E3 |
| 6 | 1 | 5 | R1 |
| 7 | 1 | 6 | Q4, W4, E4 |
| 8 | 1 | 7 | rangi już odblokowane |
| 9 | 1 | 8 | R2 |
| 10 | 1 | 9 | rangi już odblokowane |
| 11 | 1 | 10 | rangi już odblokowane |
| 12 | 1 | 11 | R3 |

## Q — Święte Światło / `HolyLight`

`ability_id = ability_vanguard_q_holy_light`

`HolyLight` pozostaje bez zmian względem live-data.

| Ranga | Wymagany poziom | Leczenie | Mana | Cooldown | Zasięg |
|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 200 | 65 | 5 s | 80 |
| 2 | 3 | 250 | 70 | 5 s | 80 |
| 3 | 5 | 300 | 75 | 5 s | 80 |
| 4 | 7 | 350 | 80 | 5 s | 80 |

### Targeting i interakcje Q

- Entity-target, wyłącznie inny żywy, ranny i przyjazny `LINE_UNIT`.
- `SuperMinion` jest legalnym celem.
- Rzucający, inni bohaterowie, budynki, wrogowie, martwi oraz jednostki z pełnym
  HP są odrzucane bez kosztu many i cooldownu.
- Zasięg jest sprawdzany przez istniejący wspólny lifecycle komendy. Q nie
  otrzymuje rozszerzenia na bohaterów ani struktury.

## W — Tarcza Przysięgi / `OathShield`

`ability_id = ability_vanguard_w_oath_shield`

W jest natychmiastowym self-castem bez wskazywania celu. Poprawny rzut nakłada na
Strażnika barierę, która przez 5 s pochłania rozstrzygnięte obrażenia przed
odjęciem HP: dla ataku podstawowego wartość po relacji typów i armorze, a dla
`DIRECT` pełną wartość.

| Ranga | Wymagany poziom | Tarcza | Czas | Mana | Cooldown |
|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 100 | 5 s | 55 | 14 s |
| 2 | 3 | 150 | 5 s | 60 | 13 s |
| 3 | 5 | 200 | 5 s | 65 | 12 s |
| 4 | 7 | 250 | 5 s | 70 | 11 s |

### Rozliczanie i lifecycle W

- Tarcza nie leczy, nie podnosi max HP i nie może wygenerować nadmiarowego HP.
- Absorpcja jest centralna: `mitigated_amount` zostaje rozdzielone na
  `shield_absorbed` i `hp_damage`, a ich suma nie przekracza
  `mitigated_amount`.
- Jeżeli pozostała tarcza jest mniejsza od trafienia, zostaje wyzerowana, a
  nadwyżka trafia w HP w tym samym rozstrzygnięciu.
- `DIRECT` omija armor, ale nie omija aktywnej tarczy.
- Reszta bariery znika po 5 s aktywnego czasu meczu, śmierci bohatera albo
  eliminacji drużyny. Pauza nie zużywa czasu efektu.
- Cooldown i mana są rozliczane od poprawnego natychmiastowego rzutu, nawet gdy
  tarcza zostanie od razu zbita.
- W nie daje odporności na spowolnienie ani żaden inny status.
- Tarcza nie stackuje się. W zwykłej grze cooldown jest dłuższy od czasu
  trwania, więc kolejne legalne nałożenia nie zachodzą na siebie.
- Śmierć i respawn tworzą bohatera bez reszty poprzedniej bariery; trwała ranga W
  pozostaje w stanie drużyny.

### Dowód budżetu W

- Minimalny legalny checkpoint to W1 na L2: 100 tarczy przy 550 HP, czyli 18,2%
  HP.
- W4 na minimalnym legalnym poziomie 7 daje 250 tarczy, czyli 27,8% HP.
- Jest to mocne, pięciosekundowe okno frontlinera, a nie trwały sustain.

## E — Szyk Niezłomnych / `SteadfastFormation`

`ability_id = ability_vanguard_e_steadfast_formation`

E jest pasywną aurą Strażnika o promieniu 90. Wzmacnia wyłącznie żywe,
przyjazne `LINE_UNIT`, w tym `SuperMinion`. Nie działa na rzucającego, innych
bohaterów ani budynki.

| Ranga | Wymagany poziom | Bonus armor | Promień | Mana/Cooldown |
|---:|---:|---:|---:|---|
| 1 | 1 | +1 | 90 | pasywna |
| 2 | 3 | +2 | 90 | pasywna |
| 3 | 5 | +3 | 90 | pasywna |
| 4 | 7 | +4 | 90 | pasywna |

### Reguły aury E

- Ranga 0 nie emituje aury.
- Bonus pojawia się i znika wraz z wejściem/wyjściem z promienia, bez lingeru.
- Aura znika natychmiast po śmierci Strażnika albo eliminacji jego drużyny.
  Wraca po respawnie zgodnie z trwałą rangą E.
- Premia dodaje się do ulepszenia armii `Armor`.
- Aury z tej samej grupy nie sumują się: na aktorze działa wyłącznie najwyższa
  wartość. Odejście źródła najwyższej aury ujawnia następną legalną wartość, jeśli
  takie źródło nadal istnieje.
- `DIRECT` nadal całkowicie omija armor i premię aury.
- E nie mutuje bazowego `CombatProfile.armor`. Efektywny pancerz jest składany
  jako authored armor + army upgrade + aktywne tymczasowe modyfikatory.
- Promień jest liczony względem pozycji aktywnego aktora Strażnika i nie działa
  przez przynależność do fali czy linii; liczy się rzeczywista lokalna obecność.

### Neutralne EHP L0

Wartości wynikają z formuły dodatniego armoru
`EHP = HP × (1 + 0.06 × armor)`.

| Jednostka | Bez aury | E1 | E2 | E3 | E4 |
|---|---:|---:|---:|---:|---:|
| Piechur, 360 HP / 2 armor | 403,2 | 424,8 | 446,4 | 468,0 | 489,6 |
| Łucznik, 260 HP / 0 armor | 260,0 | 275,6 | 291,2 | 306,8 | 322,4 |
| Machina, 320 HP / 1 armor | 339,2 | 358,4 | 377,6 | 396,8 | 416,0 |
| `SuperMinion`, 600 HP / 4 armor | 744,0 | 780,0 | 816,0 | 852,0 | 888,0 |

E4 daje około +19–24% EHP zależnie od typu jednostki. Pełny zakres E1–E4 daje
około +5–24% neutralnego EHP, ale wymaga lokalnej obecności narażonego bohatera
i ma naturalną kontrę w `DIRECT`.

## R — Pieczęć Odparcia / `RepulsionSeal`

`ability_id = ability_vanguard_r_repulsion_seal`

R jest ground-target AoE. Strażnik wskazuje widoczny punkt w zasięgu 110. Po
0,55 s przygotowania pieczęć rozstrzyga obszar o promieniu 70: trafia maksymalnie
sześć wrogich `LINE_UNIT`/`HERO`, zadaje `DIRECT` i spowalnia wyłącznie ich ruch
na 3 s.

| Ranga | Wymagany poziom | Obrażenia/cel | Slow | Czas slow | Mana | Cooldown |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 120 | 30% | 3 s | 110 | 60 s |
| 2 | 9 | 180 | 35% | 3 s | 140 | 55 s |
| 3 | 12 | 240 | 40% | 3 s | 170 | 50 s |

Stałe: cast range 110, radius 70, preparation 0,55 s,
`maximum_targets = 6`.

### Legalność punktu i przygotowanie R

- Punkt musi znajdować się w zasięgu, na polu bitwy, mieć stan `VISIBLE` dla
  drużyny rzucającego i statyczny LOS Strażnik → punkt.
- Próba wskazania punktu niespełniającego warunków zostaje odrzucona bez many i
  cooldownu.
- Podczas przygotowania Strażnik stoi. Ruch, nowy rozkaz albo śmierć anulują R
  bez many i cooldownu.
- Anulowanie przez nowy rozkaz zwalnia lifecycle R; nowy legalny rozkaz może być
  dalej obsłużony zwykłą ścieżką komend.
- Po udanym przygotowaniu punkt pozostaje stałym epicentrum. Dopiero w chwili
  rozstrzygnięcia selektor ponownie ustala cele, więc jednostka może wyjść z AoE.
- Poprawnie zakończony pusty cast zużywa manę i uruchamia cooldown.

### Selekcja celów, FOW i LOS R

- Legalne są wyłącznie żywe, wrogie `LINE_UNIT` i `HERO`.
- Budynki, przyjaciele, martwi i cele ukryte są pomijane.
- Cel musi być aktualnie widoczny dla drużyny rzucającego, spełniać wzajemną
  widoczność wymaganą przez walkę oraz mieć LOS epicentrum → cel.
- Z legalnych kandydatów wybieranych jest maksymalnie sześć najbliższych
  epicentrum. Remis dystansu rozstrzyga niższy `runtime_actor_id`.
- Runtime i dry-run bota korzystają z dokładnie tego samego selektora,
  parametrów, filtrów, sortowania i limitu.
- Targeting, podgląd i ocena bota nie mogą ujawniać pozycji ani istnienia celu
  niedostępnego w team-safe danych. Obserwator zachowuje własne obowiązujące
  reguły widoczności.

### Slow R

- Slow modyfikuje wyłącznie efektywną prędkość ruchu. Nie zmienia attack speed,
  cooldownów, obrotu, obrażeń ani nawigacyjnego celu.
- Mnożniki ruchu wynoszą kolejno `0.70`, `0.65`, `0.60`.
- Grupa `movement_slow` nie sumuje wartości:
  - silniejszy slow zastępuje słabszy;
  - równy slow odświeża czas do maksimum z nowego i pozostałego czasu;
  - słabszy slow nie zastępuje silniejszego i nie skraca jego czasu.
- Slow działa wspólną ścieżką na `Footman`/`SuperMinion` i `PlayerHero`, bez
  nadpisywania bazowej ani formacyjnej prędkości.
- Czas statusu używa aktywnego zegara meczu; pauza go zatrzymuje. Śmierć,
  usunięcie aktora i koniec meczu czyszczą status.

### Dowód budżetu R

- Pełny cap daje 720/1080/1440 surowych obrażeń na R1/R2/R3.
- Na pojedynczej pełnej jednostce R3 odbiera 92,3% HP Łucznika, 66,7% Piechura,
  75% Machiny albo 40% `SuperMinion`; nie zabija żadnej pełnej jednostki jednym
  trafieniem.
- Na poziomie 12 R3 odbiera 28,7% HP Tkacza Burz albo 19,6% HP Strażnika.
- Obecne Q Tkacza Burz zadaje pełnym łańcuchem 693 co 8 s. R1 Strażnika osiąga
  zbliżony burst całkowity, lecz ma cooldown 60 s, telegraph i limit celów.

## Fundament liczbowy i decyzje balansowe

### Stan odniesienia Strażnika

- Bazowe atrybuty: STR/AGI/INT `16/20/17`.
- Przyrosty: `2.7/1.5/1.8`.
- `base_max_health = 100`.
- Profil walki Strażnika: obrażenia 11–17, cooldown 2,20 s, zasięg 45, bazowy
  armor -2.
- Kalkulator zaokrągla atrybut przez
  `floor(start + (level - 1) × growth)`, liczy HP jako
  `base + STR × 25`, manę jako `INT × 15`, a armor jako
  `base + AGI × 0.3`.

| Poziom | HP | Mana | Regeneracja many | Armor |
|---:|---:|---:|---:|---:|
| 2 | 550 | 270 | 0,90/s | 4,3 |
| 6 | 825 | 390 | 1,30/s | 6,1 |
| 12 | 1225 | 540 | 1,80/s | 8,8 |

- Redukcja armoru to
  `reduction = 0.06A / (1 + 0.06|A|)`.
- `DIRECT` omija armor; kalkulator armoru i relacji typów działa dla
  `BASIC_ATTACK`.
- Na L6 combo Q3 + W1 + R1 kosztuje 240/390 many.
- Na L12 botowe Q4 + W3 + R3 kosztuje 315/540 many.
- Pełna sekwencja mieści się w zasobie, lecz regeneracja 1,30–1,80 many/s
  wyklucza spam.

### Werdykt

- Kit jest zaakceptowany. W daje ograniczone okno przeżywalności, E wymaga
  lokalnego deathballu z obecnym Strażnikiem, a R ma telegraph, limit sześciu i
  nie one-shotuje pełnej jednostki.
- Najsilniejsza synergia to E + Q na `SuperMinion`, lecz wymaga eskorty
  bohatera i wielu kosztownych rang. Śmierć Strażnika natychmiast usuwa aurę.
- Zestaw nie przyspiesza bezpośrednio niszczenia T1/T2/T3/Inhibitora/Bazy i nie
  zmienia objective pacing.
- Failure modes, które kontrakt obowiązkowo zamyka:
  - bez rangi 0 R byłoby dostępne na poziomie 1;
  - bez kompozycyjnych modyfikatorów aura rozjechałaby się z ulepszeniem Armor;
  - bez limitowanego wspólnego selektora AoE R tworzyłoby wipe deathballu albo
    rozjazd bota z runtime.

### Dźwignie wyłącznie po F5 i osobnej decyzji

- Deathball za silny: najpierw promień E 90 → 75; dopiero potem armor.
- Tower dive zbyt bezkarny: czas W 5 → 4 s albo wartość tarczy -15–20%.
- R czyści fale zbyt łatwo: `maximum_targets` 6 → 5; następnie obrażenia
  -10–15%.
- R jest martwym przyciskiem: mana -15–20%, bez buffowania globalnej many.
- Strażnik jest zbyt samowystarczalny: obniżyć W, nigdy nie rozszerzać Q na
  bohaterów.
- Aura jest niewyczuwalna: zachować promień i podnieść wyłącznie armor E1/E2;
  E4 +4 już daje czytelne +19–24% EHP.

## Deterministyczny build bota Normal

| Poziom | Zakup | Stan po zakupie |
|---:|---|---|
| 1 | darmowe Q1 | Q1/W0/E0/R0 |
| 2 | W1 | Q1/W1/E0/R0 |
| 3 | Q2 | Q2/W1/E0/R0 |
| 4 | E1 | Q2/W1/E1/R0 |
| 5 | Q3 | Q3/W1/E1/R0 |
| 6 | R1 | Q3/W1/E1/R1 |
| 7 | Q4 | Q4/W1/E1/R1 |
| 8 | W2 | Q4/W2/E1/R1 |
| 9 | R2 | Q4/W2/E1/R2 |
| 10 | E2 | Q4/W2/E2/R2 |
| 11 | W3 | Q4/W3/E2/R2 |
| 12 | R3 | Q4/W3/E2/R3 |

Końcowy build to Q4/W3/E2/R3. Bot korzysta z tych samych punktów, progów,
kosztów i API upgrade'u co gracz; nie otrzymuje rang ani punktów poza wspólną
progresją.

## Używanie zdolności przez bota Normal

- Ocena następuje co istniejące 0,5 s i wyłącznie na team-safe snapshocie.
- Bot nie rzuca aktywnych zdolności w `Recovery`. E pozostaje pasywne.
- Bot nie rezerwuje many na hipotetyczną przyszłość. Gotowe R z kwalifikującym
  obszarem wygrywa swoim miejscem w priorytecie.

Priorytet aktywnych rzutów:

1. W, gdy HP Strażnika ≤35% i widoczny wróg znajduje się w promieniu 140.
2. R, gdy najlepszy legalny obszar zawiera co najmniej 3 cele, albo bohatera i
   co najmniej drugi cel, albo bohatera, którego bieżące HP czyni trafienie
   śmiertelnym.
3. Q według obecnej reguły
   `missing_health >= 0.5 × healing` i obecnych deterministycznych remisów.
4. W, gdy HP Strażnika ≤65% oraz w promieniu 140 jest co najmniej dwóch wrogów
   albo wrogi bohater.

### Wybór centrum R przez bota

- Kandydatami centrów są pozycje widocznych przeciwników.
- Każde centrum jest oceniane wspólnym selektorem runtime/dry-run.
- Porządek preferencji jest leksykograficzny:
  1. śmiertelne trafienie bohatera;
  2. większa liczba trafianych bohaterów;
  3. większa łączna liczba legalnych celów;
  4. większe `Σ min(current_hp, damage)`;
  5. mniejszy dystans Strażnik → centrum;
  6. niższy `runtime_actor_id` aktora będącego kandydatem centrum.
- Bot nie zna ukrytych przeciwników, nie ocenia niewidocznych centrów i po
  podjęciu decyzji używa tego samego API komendy co gracz.

## UI, input i prezentacja

### Slot-driven bar

- `HudAbilityBar` prezentuje cztery stabilne sloty Q/W/E/R w tej kolejności.
  Implementacja jest napędzana kolekcją slotów/snapshotów, a nie czterema
  kopiami pól `ability_q_*`.
- Skróty klawiaturowe Q/W/E/R emitują semantyczny intent właściwego
  `AbilitySlot`. Kliknięcie przycisku używa tej samej ścieżki.
- Q rozpoczyna entity targeting według obecnego kontraktu.
- W rzuca się natychmiast na siebie; nie wchodzi w tryb wyboru celu.
- E pokazuje `PASYWNA`, nie ma aktywacji i na randze 0 pokazuje
  `NIENAUCZONA`.
- R włącza ground targeting. LPM zatwierdza legalny punkt, PPM albo Esc anuluje
  targeting; ponowne R również może anulować zgodnie ze wspólną regułą
  targetingu.
- Aktywne Q/W/R rangi 0 są disabled i czytelnie oznaczone jako
  `NIENAUCZONA`, bez mylącego kosztu/cooldownu.
- Każdy slot pokazuje rangę, maksymalną rangę, koszt, cooldown/stan, wymagany
  poziom następnej rangi i wartości bieżącej/następnej rangi w tooltipie.
- Każdy legalny upgrade ma własny intent z `ability_id`. Etykieta punktów jest
  ogólna („PUNKTY ZDOLNOŚCI”), nie „PUNKTY Q”.
- Spectator `4 CPU` nie otrzymuje kontrolek gracza; widzi światowe efekty według
  obowiązującego widoku obserwatora.

### Feedback świata

- W ma czytelny efekt bariery oraz informację o pozostałej wartości i czasie,
  bez sugerowania dodatkowego HP.
- E komunikuje aktywność aury i objęcie jednostki premią pancerza w sposób
  odróżnialny od ulepszenia Armor; prezentacja nie mutuje statystyk.
- Ground targeting R pokazuje zasięg rzutu i promień obszaru wyłącznie na
  podstawie legalnych team-safe danych.
- Po zatwierdzeniu R pokazuje czytelny telegraph przez pełne 0,55 s, a po
  rozstrzygnięciu impact i trzysekundowy status slow.
- Anulowanie R usuwa telegraph i nie pozostawia efektu. Pusty, ale poprawnie
  rozstrzygnięty R nadal pokazuje impact w legalnym punkcie.
- Efekty ukryte przez FOW nie zdradzają pozycji przeciwnika. Widoczny efekt nie
  może tworzyć interaktywnego UI mutującego symulację bez intencji/komendy.

## Counterplay i brak strategii dominującej

- Strażnik nie ma gap closera ani hard CC, więc można go kite'ować.
- Q nie leczy bohaterów ani struktur i wymaga zasięgu 80.
- W można przeczekać przez 5 s; nie daje odporności na kontrolę.
- E wymaga ciasnej formacji oraz obecności Strażnika. Spacing, focus bohatera i
  `DIRECT` omijające armor są naturalnymi kontrami.
- R ma 0,55 s telegraph, niewielki względem mapy zasięg 110, cap sześciu celów i
  nie działa na budynki.
- Ruch poza promień przed rozstrzygnięciem, rozproszenie formacji oraz przerwanie
  przygotowania ruchem/rozkazem/śmiercią ograniczają wartość R.
- Inwestowanie punktów w W/E ogranicza tempo maksowania Q; pełny ultimate wymaga
  trzech punktów na poziomach 6/9/12.

## Seamy architektoniczne i ryzyka sprzężenia

E jest przekrojowe. `match.gd`, `match_hud.gd` i `player_hero.gd` pozostają
miejscami kompozycji/okablowania; nie mogą przejąć logiki biznesowej zestawu.

- **Rangi/loadout:** `AbilityDefinition` i trwały stan zdolności obsługują rangę
  0 jako pełnoprawny stan. `HeroAbilityLoadout`, lookup slotów, upgrade i runtime
  działają po `AbilitySlot`, bez osobnych ścieżek Q/W/E/R.
- **HUD/snapshot:** view model przekazuje kolekcję niezmiennych modeli slotów.
  Mały reużywalny widget slotu odpowiada za przycisk, status, tooltip i upgrade;
  `HudAbilityBar` koordynuje układ, a `match_hud.gd` jedynie przewodzi intencje i
  focus.
- **Tarcza:** centralny resolver walki pyta wąski kontrakt absorpcji celu po
  obliczeniu mitigation i przed mutacją HP. Komponent/stan tarczy posiada
  wartość i lifecycle W; resolver nie zna `OathShield`, ale wypełnia
  `DamageResult.shield_absorbed`.
- **Armor:** wspólny rejestr modyfikatorów składa authored armor, ulepszenie
  armii i tymczasowe źródła. E używa grupy highest-wins; nie modyfikuje
  `CombatProfile` ani `_unupgraded_armor`.
- **Status ruchu:** współdzielony komponent/rejestr modyfikatorów ruchu dostarcza
  efektywny mnożnik `movement_slow` dla `Footman` i `PlayerHero`, zachowując ich
  bazowe/formacyjne źródła prędkości. Jeden lifecycle obsługuje pauzę, expiry i
  cleanup.
- **Aura:** mały serwis/komponent aury posiada promień, źródło, grupę i legalne
  kategorie. Korzysta z `TargetingService`, dodaje/usuwa własne źródło
  modyfikatora i reaguje na śmierć/respawn; aktorzy nie znają `Match`.
- **AoE:** jeden deterministyczny selektor przyjmuje punkt, promień, cap,
  politykę kategorii, widoczność i LOS, a zwraca posortowane ID. Korzystają z
  niego executor R, preview/targeting w wymaganym zakresie i dry-run bota.
- **Ability executor:** definicje/rangi są danymi. Executor W nakłada barierę, E
  rejestruje pasywne źródło, a R kolejkuje obrażenia/status przez centralne
  resolvery. Prezentacja słucha wyniku/zdarzeń i nie mutuje symulacji.
- **Bot:** planner otrzymuje slot-driven team-safe snapshot i wspólny dry-run;
  nie sięga do aktorów ani omniscient stanu.
- **Konfiguracja:** liczby pozostają w małych definicjach/rangach zdolności.
  Nie dodaje się nowych getterów do `MatchConfig` ani globalnych singletonów.
- **Deterministyka:** brak globalnego RNG. Remisy, batch effectów i selekcja AoE
  opierają się na stabilnym `runtime_actor_id`; czas efektów korzysta z jednego
  aktywnego zegara meczu.

## Kolejność wdrożenia wewnątrz przyrostu

Każdy krok ma pozostawić projekt uruchamialny przez F5, ale status E zmienia się
na `UKOŃCZONY` dopiero po domknięciu całości.

1. **E.1 — sloty i progresja:** ranga 0, slot-driven loadout/runtime/snapshot,
   Q/W/E/R input i generyczny HUD, przy zachowaniu działania obecnego Q.
2. **E.2 — fundament efektów:** absorpcja tarczy w damage pipeline,
   kompozycyjny armor, współdzielony status ruchu i deterministyczny selektor
   AoE/FOW.
3. **E.3 — zestaw Strażnika:** dane i runtime W/E/R, prezentacja, cleanup,
   respawn i integracja `SuperMinion`.
4. **E.4 — bot i domknięcie:** build poziomów 1–12, priorytety castów, wspólny
   dry-run R, testy punktowe oraz pełny scenariusz F5.

## Kryteria akceptacji automatycznej

### Progresja i kontrakty danych

- Import/parser akceptuje wszystkie nowe `class_name`, definicje i zasoby.
- Q zaczyna na randze 1, W/E/R na randze 0. Ranga 0 nie działa i nie zużywa
  zasobów.
- Progi Q/W/E to 1/3/5/7, progi R to 6/9/12; odrzucenia upgrade'u są atomowe.
- L2–L12 przyznają dokładnie 11 punktów, a poziom 12 daje darmowe Q1 + 11 rang;
  nie da się wymaksować 15 rang.
- Śmierć/respawn zachowują rangi i punkty, ale czyszczą efemeryczne efekty.
- Q przechodzi istniejącą regresję bez zmiany liczb i legalnych celów, w tym
  nadal obsługuje `SuperMinion`.

### W

- Każda ranga W ma dokładnie tarczę 100/150/200/250, czas 5 s, manę
  55/60/65/70 i cooldown 14/13/12/11 s.
- W jest instant self-cast, działa bez targetingu i poprawnie odrzuca brak many,
  cooldown, śmierć, Recovery oraz rangę 0.
- Basic attack najpierw przechodzi mitigation, potem tarczę, potem HP.
  `DIRECT` omija armor, ale przechodzi przez tarczę.
- `DamageResult` raportuje dokładne `shield_absorbed` i `hp_damage`, także dla
  pełnej i częściowej absorpcji.
- Tarcza nie leczy, nie podnosi max HP, nie stackuje się i znika po 5 s,
  śmierci, eliminacji oraz końcu meczu. Pauza zatrzymuje czas.

### E

- Każda ranga E daje dokładnie +1/+2/+3/+4 armor w promieniu 90 wyłącznie żywym
  friendly `LINE_UNIT`, w tym `SuperMinion`.
- Caster, inni bohaterowie, budynki, wrogowie, martwi oraz jednostki poza
  promieniem nie otrzymują premii.
- Wejście/wyjście działa bez lingeru; śmierć usuwa aurę, respawn przywraca ją
  według trwałej rangi.
- Aura dodaje się do Armor upgrade, nie zostaje nadpisana przez jego
  przeliczenie i nie mutuje bazowego profilu.
- Dwie aury tej samej grupy stosują najwyższą wartość, bez sumowania.
  `DIRECT` daje identyczne obrażenia z aurą i bez niej.
- Automatyczny test potwierdza neutralne EHP z tabeli dla podstawowych jednostek
  i `SuperMinion`.

### R, statusy, FOW i determinizm

- Każda ranga R ma dokładnie damage 120/180/240, slow 30/35/40% przez 3 s,
  manę 110/140/170 i cooldown 60/55/50 s.
- Stałe R to range 110, radius 70, preparation 0,55 s i cap sześciu celów.
- Nielegalny punkt, niewidoczny punkt, punkt poza mapą/range albo bez LOS jest
  odrzucony za darmo.
- Ruch, nowy rozkaz lub śmierć podczas przygotowania anulują R bez many/CD.
- Poprawnie rozstrzygnięty pusty R pobiera manę i uruchamia cooldown.
- Rozstrzygnięcie ponownie selekcjonuje maksymalnie sześć legalnych celów.
  Najbliższe epicentrum wygrywają, a remis rozstrzyga `runtime_actor_id`.
- Ukryty cel, brak wzajemnej widoczności albo brak LOS epicentrum → cel
  wykluczają aktora. Budynki nigdy nie otrzymują damage ani slow.
- Runtime i bot dry-run zwracają tę samą listę ID dla tego samego team-safe
  stanu; kolejność nie zależy od kolejności rejestracji/wejścia tablicy.
- Slow daje mnożniki 0.70/0.65/0.60, stosuje highest-wins, równe odświeżenie i
  brak skracania przez słabszy status. Działa na bohatera i jednostki liniowe,
  respektuje pauzę i cleanup.
- Cały zestaw nie zadaje obrażeń strukturom i nie zmienia bramkowania
  T1/T2/T3/Inhibitor/Baza.

### Bot, HUD i prezentacja

- Bot kupuje dokładnie W1, Q2, E1, Q3, R1, Q4, W2, R2, E2, W3, R3 na poziomach
  2–12 i kończy Q4/W3/E2/R3 bez darmowych przewag.
- Co 0,5 s stosuje dokładny priorytet W awaryjne → R → Q → W presja,
  nie używa aktywnych zdolności w Recovery i nie zna ukrytych aktorów.
- R bota spełnia pełny leksykograficzny porządek centrów oraz korzysta ze
  wspólnego selektora.
- HUD działa slot-driven dla Q/W/E/R, poprawnie pokazuje rank 0, `PASYWNA`,
  koszty, cooldowny, punkty i legalne upgrade'y. Q/W/E/R z klawiatury i kliknięć
  trafiają do wspólnego API.
- Telegraph, bariera, aura, impact i slow są czytelne, czyszczą się razem ze
  stanem runtime i nie przeciekają przez FOW.
- Układ i focus pozostają używalne przy 1600×900 oraz skalowaniu 720p–4K;
  spectator `4 CPU` nie dostaje aktywnych kontrolek.

## Ręczna weryfikacja F5

Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz smoke F5:

1. **Przygotowanie → start:** wybierz Strażnika, uruchom mecz i potwierdź cztery
   sloty Q/W/E/R: Q1, W0, E0, R0 oraz brak aktywności rang 0.
2. Wbij poziomy 2–12 normalnie lub przez DEV i sprawdź ręczny wybór rang,
   wymagania 1/3/5/7 oraz 6/9/12 i niemożność wymaksowania całego zestawu.
3. Rzuć Q na rannych Piechura i `SuperMinion`; potwierdź odrzucenie bohatera,
   budynku, wroga, martwego oraz pełnego HP.
4. Rzuć W przed basic attack i `DIRECT`; potwierdź absorpcję, częściowe
   przebicie w HP, pięciosekundowe wygaśnięcie, brak odporności na slow oraz
   cleanup po śmierci/respawnie.
5. Naucz E i przeprowadź friendly jednostki przez granicę promienia 90.
   Potwierdź natychmiastową zmianę armoru, współpracę z Armor upgrade,
   `SuperMinion`, brak wpływu na bohaterów/budynki i zniknięcie po śmierci.
6. Użyj R na legalnym skupisku, rozprosz cele podczas 0,55 s i potwierdź
   ponowną selekcję, cap sześciu, damage, slow oraz czytelny telegraph.
7. Anuluj R ruchem, nowym rozkazem i śmiercią — bez kosztu. Następnie wykonaj
   poprawny pusty cast — z kosztem i cooldownem.
8. Sprawdź R przy granicy zasięgu, przeszkodzie LOS i mgle. Ukryte cele nie mogą
   zostać ujawnione, trafione ani użyte przez bota do wyboru centrum.
9. Uruchom wariant `4 CPU`; potwierdź build Q4/W3/E2/R3, uczciwe priorytety
   W/R/Q, brak aktywnych castów w Recovery i brak kontrolek gracza.
10. Dokończ pełną ścieżkę:
    **przygotowanie → start → mecz z Q/W/E/R → wynik → rewanż**. Nowy mecz nie
    może odziedziczyć tarcz, aur, slowów, targetingów ani cooldownów poprzedniego.

## Wersjonowanie i domknięcie

- Wersja E zostanie nadana dopiero przy jego indywidualnej promocji. Pole
  `config/version` ustawia agent dev po wdrożeniu, poza lane plan-keepera.
- Po implementacji agent dev uruchamia testy punktowe, destyluje działający
  kontrakt do `GAME.md`, zmienia status E na `UKOŃCZONY` i archiwizuje ten plik
  bez zmiany zakresu F.
