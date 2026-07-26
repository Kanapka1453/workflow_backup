# F — Komplet Q/W/E/R Tkacza Burz — wersja do nadania przy promocji

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost F). Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po
> wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Werdykt `balance_analyst`: **OK do
> implementacji, wysokie ryzyko techniczne bez czerwonej flagi balansowej.**
> Ryzyko dotyczy przede wszystkim pierwszego pełnego summona i jego integracji
> z walką, nawigacją, nagrodami, mgłą wojny, snapshotami i cleanupem. Nie ma
> otwartych pytań produktowych ani balansowych.

## Cel player-facing

Tkacz Burz staje się kompletnym ranged/controllerem. Zachowuje żywy Piorun
Łańcuchowy, unieruchamia wybranego wroga bez odbierania mu możliwości walki,
tworzy krótkie okno mobilności dla siebie i swojego przywołańca oraz sprowadza
czasowego Wysłannika Nawałnicy. Zestaw pozwala ustawiać dystans i lokalną
przewagę liczebną, ale nie daje bezpośredniej przewagi oblężniczej: summon nie
atakuje budynków, ma leash do właściciela i może zostać zabity za nagrodę.

Przyrost dostarcza też reużywalny, lecz wąski fundament summona: osobny aktor i
lifecycle, jawne pochodzenie usunięcia, integrację z pełnym navmeshem bohatera,
widocznością, snapshotem `SUPPORT`, informacyjną selekcją oraz botem. Nie jest to
ogólny system armii sterowanej przez gracza ani spekulacyjna biblioteka summonów.

## Zależności i warunki wejścia

- F jest samodzielnym przyrostem i zgodnie z decyzją użytkownika **nie zależy od
  E**. Obecny wspólny runtime po E jest zastanym fundamentem integracyjnym, a
  nie warunkiem wejścia ani elementem zakresu F.
- Obecne Q Tkacza Burz, `ChainLightning`, pozostaje źródłem prawdy dla liczb,
  legalnych celów, spadku obrażeń, opóźnień skoków i lifecycle. F rozszerza
  integrację Q wyłącznie o nowy rodzaj aktora `SUPPORT`.
- Istniejące sloty Q/W/E/R, ranga 0, progresja poziomów 1–12, wspólny runtime
  komend, `CombatResolver`, `EffectResolver`, `TargetingService`, team-safe
  snapshoty, mgła wojny i bot Normal są fundamentami do rozszerzenia.
- Wszystkie odległości zapisane niżej są jednostkami projektowymi i przechodzą
  przez wspólną konwersję konfiguracji. Nie wolno hardkodować
  `world_unit_scale`.
- Werdykt balansowy jest kompletnym handoffem: **OK, high technical risk / no
  balance red flag**. Implementer nie stroi liczb „na wyczucie”.

## Zakres IN

- Pełny loadout Q/W/E/R Tkacza Burz: żywe `ChainLightning` oraz nowe
  `PolarityKnot`, `TempestStride` i `TempestEnvoy`.
- Cztery rangi Q/W/E, trzy rangi R, ranga 0 dla W/E/R, punkty zdolności
  poziomów 2–12 oraz ręczny wybór buildu.
- Entity-target W z podejściem, krótkim przygotowaniem i translacyjnym rootem.
- Natychmiastowy self-cast E, który zachowuje bieżący ruch i autoatak, oraz
  opcjonalnie wzmacnia już aktywnego przywołańca w lokalnym promieniu.
- Ground-target R z pełną walidacją punktu, przygotowaniem, dokładnie jednym
  aktywnym summonem per drużyna i atomowym zastąpieniem poprzedniego.
- Osobny, mały aktor `TempestEnvoy` i dedykowany lifecycle: własność, limit,
  rejestracja, expiry, cleanup, pochodzenie śmierci oraz nagrody.
- Autonomiczne podążanie za właścicielem, leash, walka wyłącznie z jednostkami
  i bohaterami oraz deterministyczny wybór celu.
- Integracja `SUPPORT` z walką, Q/W Tkacza, Q/E/R Strażnika, FOW, snapshotem,
  minimapą, panelem encji, dev-tools god mode i botami.
- Kompozycyjne grupy root/haste, które zachowują istniejący slow Strażnika.
- Uczciwy deterministyczny build i priorytety castów bota Normal na team-safe
  danych.
- Testy punktowe, import/parser oraz pełna ręczna ścieżka F5.

## Zakres OUT

- Zmiana liczb, spadku obrażeń, legalnych celów albo priorytetów live
  `ChainLightning`, poza uznaniem `SUPPORT` za walczący odpowiednik
  `LINE_UNIT`.
- Atakowanie T1/T2/T3/Inhibitora/Bazy przez `TempestEnvoy`.
- Sterowanie summonem, zaznaczanie go jako aktywnej jednostki gracza, osobne
  rozkazy ruchu/ataku, panel komend albo globalne rozkazy armii.
- Więcej niż jeden aktywny summon tej zdolności per drużyna, trwała armia
  summonów, przywołanie po śmierci właściciela albo dziedziczenie przez respawn.
- Regeneracja summona, wpływ ulepszeń Atak/Pancerz, ekwipunek, levelowanie,
  zdolności własne, odporność na kontrolę albo osobna ekonomia.
- Hard disable ataku, obrotu lub rzucania zdolności przez root.
- Invulnerability, cleanse, przechodzenie przez ściany, attack speed albo
  damage buff w `TempestStride`.
- Ogólny system cleanse/dispel/diminishing returns/status resistance.
- Zmiana statystyk bazowych Tkacza Burz, maksymalnego poziomu 12, ekonomii,
  regeneracji many lub globalnych mnożników zdolności.
- Zaawansowana koordynacja summonów i drużyn CPU poza zamkniętymi regułami F.
- Strojenie po F5 bez osobnej decyzji produktowej.

## Wspólny model rang i punktów zdolności

- `ChainLightning` zachowuje `initial_rank = 1`; Q1 jest darmowe na poziomie 1.
- W, E i R mają `initial_rank = 0`. Ranga 0 nie może rozpocząć komendy, pobrać
  many, uruchomić cooldownu ani zastosować efektu.
- Poziomy 2–12 nadal dają dokładnie po jednym punkcie zdolności. Poziom 1 nie
  daje punktu do wydania.
- Q/W/E mają cztery rangi z progami poziomu bohatera 1/3/5/7. Pierwszy płatny
  punkt W albo E można wydać na poziomie 2.
- R ma trzy rangi z progami 6/9/12.
- Upgrade jest atomowy i korzysta z tego samego slot-driven API co Strażnik.
  Odrzucenie nie mutuje rangi ani liczby punktów.
- Rangi i niewydane punkty są stanem drużyny: przetrwają śmierć i odrodzenie
  efemerycznego aktora bohatera.
- Na poziomie 12 dostępne są darmowe Q1 oraz 11 punktów z level-upów, czyli
  łącznie 12 rang z możliwych 15. Brak pełnego Q4/W4/E4/R3 jest zamierzonym
  wyborem buildu.

| Poziom | Nowe punkty | Łącznie z level-upów | Legalne nowe progi |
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

## Q — Piorun Łańcuchowy / `ChainLightning`

`ability_id = ability_storm_weaver_q_chain_lightning`

Q pozostaje bez zmian względem live-data. F nie zmienia żadnej poniższej
wartości ani istniejącego lifecycle.

| Ranga | Wymagany poziom | Pierwszy hit | Cele | Promień skoku | Mana | Cooldown |
|---:|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 100 | 3 | 60 | 60 | 8 s |
| 2 | 3 | 140 | 4 | 70 | 70 | 8 s |
| 3 | 5 | 180 | 5 | 80 | 80 | 8 s |
| 4 | 7 | 210 | 6 | 90 | 90 | 8 s |

Stałe: cast range 500, preparation 0,2 s, jump delay 0,15 s.
Live mnożniki trafień pozostają odpowiednio:

- Q1: `[1, 0.70, 0.45]` — pełny surowy łańcuch 215;
- Q2: `[1, 0.75, 0.50, 0.35]` — pełny surowy łańcuch 364;
- Q3: `[1, 0.75, 0.55, 0.40, 0.30]` — pełny surowy łańcuch 540;
- Q4: `[1, 0.75, 0.55, 0.40, 0.30, 0.30]` — pełny surowy łańcuch 693.

Q nadal:

- trafia żywych wrogich `LINE_UNIT` i `HERO`, a po F również widocznego
  `SUPPORT`, którego profil walki ma kategorię `LINE_UNIT`;
- nigdy nie wybiera budynku jako pierwszego celu ani kolejnego skoku;
- wykorzystuje wspólne reguły wzajemnej widoczności i statycznego LOS;
- wybiera kolejne skoki deterministycznie według dystansu, potem
  `runtime_actor_id`;
- rozlicza `DIRECT`, opóźnienia skoków, anulowanie, manę i cooldown dokładnie
  jak przed F.

## W — Węzeł Polaryzacji / `PolarityKnot`

`ability_id = ability_storm_weaver_w_polarity_knot`

W jest entity-targetem z `APPROACH_TARGET`. Tkacz podchodzi do legalnego celu,
a po wejściu w zasięg przygotowuje cast przez 0,35 s. Rozstrzygnięcie nakłada
root blokujący wyłącznie translację.

| Ranga | Wymagany poziom | Root | Mana | Cooldown | Zasięg |
|---:|---:|---:|---:|---:|---:|
| 1 | 1 | 1,00 s | 65 | 14 s | 160 |
| 2 | 3 | 1,25 s | 70 | 13 s | 160 |
| 3 | 5 | 1,50 s | 75 | 12 s | 160 |
| 4 | 7 | 1,75 s | 80 | 11 s | 160 |

### Legalny cel i lifecycle W

- Legalny jest wyłącznie żywy, widoczny wróg będący `LINE_UNIT`, `SUPPORT`
  albo `HERO`. Sojusznik, martwy aktor i każdy `BUILDING` są odrzucane bez
  kosztu.
- Przyjęcie rozkazu wymaga wzajemnej widoczności i statycznego LOS. Podejście
  korzysta ze wspólnego navmesha i cast range.
- Po rozpoczęciu fazy `PREPARING` późniejsza utrata widoczności celu nie anuluje
  castu i nie tworzy revealu. Cel musi nadal istnieć i żyć.
- Zerwanie statycznego LOS, ruch Tkacza, nowy rozkaz, śmierć Tkacza albo
  zniknięcie/śmierć celu przed rozstrzygnięciem anuluje W bez many i cooldownu.
- Wyjście celu poza zasięg już po rozpoczęciu `PREPARING` nie anuluje rzutu;
  zasięg jest granicą rozpoczęcia, nie ponownym testem po zamrożeniu castu.
- Mana i cooldown są commitowane dopiero na udanym rozstrzygnięciu.

### Root

- Root ustawia efektywny mnożnik translacji na `0.0`. Nie zatrzymuje obrotu,
  odliczania ani wykonywania autoataku, nie przerywa rozpoczętego castu i nie
  blokuje nowych zdolności możliwych do rzucenia z bieżącej pozycji.
- Rozkaz ruchu może pozostać zapisany; aktor rusza ponownie po wygaśnięciu
  rootu. Root nie czyści celu ataku ani celu nawigacji.
- Rooty nie sumują czasu ani siły. Kolejne legalne nałożenie zachowuje dłuższy
  z pozostałego i nowego czasu.
- Czas rootu płynie wyłącznie z aktywnym zegarem symulacji. Pauza go zatrzymuje,
  a śmierć, usunięcie aktora, eliminacja drużyny, restart i koniec meczu
  czyszczą efekt.

## E — Krok Nawałnicy / `TempestStride`

`ability_id = ability_storm_weaver_e_tempest_stride`

E jest natychmiastowym self-castem. Poprawny rzut daje Tkaczowi krótki haste
ruchu. Nie wchodzi w tryb targetingu i nie kasuje bieżącego rozkazu ruchu ani
autoataku.

| Ranga | Wymagany poziom | Haste ruchu | Czas | Mana | Cooldown |
|---:|---:|---:|---:|---:|---:|
| 1 | 1 | +25% | 3 s | 55 | 15 s |
| 2 | 3 | +30% | 3 s | 60 | 14 s |
| 3 | 5 | +35% | 3 s | 65 | 13 s |
| 4 | 7 | +40% | 3 s | 70 | 12 s |

### Rozliczenie E

- Udany instant cast pobiera manę i uruchamia cooldown od razu.
- E nie przerywa aktywnego ruchu ani bieżącego autoataku: zachowuje cel ruchu,
  cel ataku i postęp cooldownu ataku. Nie jest osobnym rozkazem translacji.
- E nie może służyć do równoległego obchodzenia innej zdolności w fazie
  `PREPARING`/`RESOLVING`; w tym stanie jest odrzucane, a istniejący cast nie
  zostaje anulowany.
- Jeżeli w chwili rozstrzygnięcia istnieje żywy, aktywny `TempestEnvoy` tej
  drużyny i znajduje się maksymalnie 120 od Tkacza, otrzymuje ten sam procent
  haste na własne 3 s.
- Summon znajdujący się dalej niż 120 nie dostaje haste. Późniejsze wejście w
  promień nie dopisuje efektu, a summon utworzony po rozstrzygnięciu E niczego
  nie dziedziczy.
- Brak summona albo summon poza promieniem nie unieważnia self-castu: Tkacz
  nadal otrzymuje haste i ponosi zwykły koszt.
- Haste zmienia wyłącznie translację. Nie daje attack speed, obrotu, obrażeń,
  odporności, invulnerability, cleanse ani przechodzenia przez ściany.
- Czas haste respektuje pauzę i zwykły cleanup aktora.

### Kompozycja ruchu: haste, slow i root

- Haste ma osobną grupę od istniejącego `movement_slow` Strażnika i od rootu.
- Bez rootu efektywna translacja wynosi
  `base_move_speed × haste_multiplier × slow_multiplier`.
  Przykładowo E1 i slow 30% dają `1.25 × 0.70 = 0.875` bazowej prędkości.
- Istniejąca grupa slow zachowuje własną regułę strongest-wins; F jej nie
  zmienia ani nie zastępuje.
- Root ma absolutne pierwszeństwo i podczas działania daje końcowy mnożnik
  translacji `0.0`, niezależnie od haste i slow. Pozostałe statusy nadal
  odliczają czas; po root odzyskuje się wynik ich aktualnej kompozycji.
- Haste tego samego rodzaju nie sumuje procentów. Ponowne legalne nałożenie
  zachowuje silniejszy mnożnik i nie skraca dłuższego pozostałego czasu.

## R — Wysłannik Nawałnicy / `TempestEnvoy`

`ability_id = ability_storm_weaver_r_tempest_envoy`

R jest ground-target summonem. Tkacz wskazuje punkt, przygotowuje cast przez
0,60 s i tworzy tam jednego czasowego `TempestEnvoy`.

| Ranga | Wymagany poziom | HP | Armor | Atak | Attack CD | Lifetime | Mana | Cooldown | Kill gold |
|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 6 | 320 | 0 | 20–24 | 1,50 s | 30 s | 180 | 80 s | 8 |
| 2 | 9 | 440 | 1 | 27–33 | 1,40 s | 32 s | 240 | 70 s | 12 |
| 3 | 12 | 560 | 2 | 34–42 | 1,30 s | 35 s | 300 | 60 s | 16 |

Stałe summona:

- cast range 120, preparation 0,60 s;
- profil podstawowego ataku `NORMAL` / `RANGED`;
- kategoria walki `LINE_UNIT`, prezentacyjna kategoria snapshotu `SUPPORT`;
- attack range 80, detection range 250, vision range 350, move speed 120;
- kill XP 20;
- bez regeneracji HP, bez ulepszeń Atak/Pancerz i bez atakowania `BUILDING`.

### Walidacja punktu, przygotowanie i koszt R

- Punkt musi leżeć na polu bitwy, w cast range 120, być `VISIBLE` dla drużyny
  Tkacza, mieć statyczny LOS Tkacz → punkt i leżeć na pełnym navmeshu bohatera.
- Walidator korzysta z autorytatywnej warstwy nawigacyjnej bohatera. Nie wolno
  akceptować punktu z navmesha jednostek liniowych ani po cichu przenosić
  summona na odległy najbliższy polygon.
- Punkt jest sprawdzany przed mutacją oraz ponownie na granicy rozstrzygnięcia.
  Nielegalny punkt odrzuca/anuluje R bez kosztu i bez zmiany aktywnego summona.
- Ruch Tkacza, nowy rozkaz albo jego śmierć w trakcie przygotowania anuluje R
  bez many i cooldownu.
- Ranga i wszystkie statystyki summona są zamrażane w kontekście przy
  rozpoczęciu castu. Późniejsza zmiana rangi nie zmienia przygotowywanego ani
  już aktywnego summona.
- Mana i cooldown są commitowane dopiero po pomyślnym utworzeniu i
  zarejestrowaniu summona.

### Limit i atomowy recast

- Każda drużyna może mieć najwyżej jednego aktywnego `TempestEnvoy`. Cały mecz
  ma zatem maksymalnie czterech takich aktorów.
- Udany recast atomowo zastępuje poprzedniego summona tej drużyny. Poprzedni
  znika bez nagrody dopiero wtedy, gdy nowy punkt, instancja i rejestracja są
  poprawne; błąd tworzenia zostawia starego i nie pobiera kosztu.
- Ranga/statystyki każdego nowego summona pochodzą wyłącznie z zamrożonego
  castu, nie z poprzedniej instancji.
- Gracz nie może bezpośrednio sterować summonem. Widoczne zaznaczenie jest
  wyłącznie informacyjne i nie zmienia aktywnego bohatera ani nie wystawia
  komend ruchu/ataku summona.

## Zachowanie `TempestEnvoy`

### Podążanie i leash

- Summon używa pełnej warstwy nawigacji bohatera, dzięki czemu może przechodzić
  między alejami. Nie używa lane-only navmesha `Footman`.
- Gdy nie walczy i jest dalej niż około 45 od żywego właściciela, podąża do
  jego bieżącej pozycji; w promieniu około 45 nie wymusza formacyjnego offsetu
  ani mikroruchów.
- Przekroczenie 70 od właściciela bezwarunkowo zrywa walkę, czyści bieżący cel
  i każe wrócić. Leash ma pierwszeństwo przed kontynuowaniem pościgu.
- Summon nie otrzymuje osobnych punktów trasy ani rozkazów gracza. Po braku
  legalnego celu wraca do podążania.

### Deterministyczny wybór celu

Legalny cel musi jednocześnie:

- być żywym wrogiem `LINE_UNIT`, `SUPPORT` albo `HERO`;
- nie być żadnym `BUILDING`;
- znajdować się w detection range 250 summona;
- znajdować się maksymalnie 120 od właściciela;
- spełniać wzajemną widoczność i statyczny LOS wymagane przez walkę;
- nie wymuszać złamania leasha 70 summona od właściciela.

Kolejność wyboru:

1. Zachowaj bieżący cel, jeśli nadal jest legalny.
2. W przeciwnym razie przejmij bieżący legalny cel jednostkowy/bohaterski
   właściciela.
3. W przeciwnym razie wybierz najbliższego legalnego wroga; remis dystansu
   rozstrzyga niższy `runtime_actor_id`.

Budynki są pomijane także wtedy, gdy właściciel ręcznie je atakuje. Atak summona
korzysta wyłącznie ze strumienia combat `MatchRngService`; follow, leash,
targeting, expiry i cleanup nie używają RNG.

## Lifetime, śmierć, cleanup i nagrody

- Lifetime 30/32/35 s płynie wyłącznie w aktywnym czasie symulacji. Pauza
  zatrzymuje lifetime, ruch, cooldown ataku i statusy.
- Wygaśnięcie lifetime, udany recast, śmierć właściciela, eliminacja drużyny,
  restart, wynik i koniec meczu usuwają summona bez złota, XP i statystyki
  last-hit.
- Zwykła śmierć właściciela usuwa summon natychmiast. Respawn nie odtwarza go,
  a cooldown R pozostaje zresetowany zgodnie z istniejącym kontraktem śmierci
  zdolności bohatera.
- Wyłącznie śmierć od rozstrzygniętych obrażeń przypisanych wrogowi przyznaje
  nagrodę: 8/12/16 złota drużynie zabójcy oraz 20 XP według istniejącego
  kontraktu kill-credit + promień uczestnictwa jej żywego bohatera.
- Zabicie summona nigdy nie zwiększa `line_unit_last_hits`, mimo że jego profil
  walki ma kategorię `LINE_UNIT`.
- Lifecycle przekazuje jawne pochodzenie usunięcia. Cleanup nie może
  syntetyzować `target_defeated`, a enemy-damage death nie może zostać pomylone
  z expiry albo recastem.
- Teamowy god mode obejmuje bieżącego i później utworzonego summona, ale nie
  blokuje expiry, recastu ani cleanupu lifecycle.

## FOW, snapshot, minimapa, panel i prezentacja

- Żywy `TempestEnvoy` jest jawnym źródłem wizji swojej drużyny o promieniu 350,
  przycinanym przez ten sam statyczny LOS co pozostałe źródła.
- Dla przeciwnika summon istnieje w świecie, selekcji, snapshotach i minimapie
  wyłącznie przy bieżącej widoczności. Po jej utracie znika natychmiast: bez
  pamięci, ghosta i last-known markera.
- Ataki summona oraz ofensywne Q/W/R wymagają obowiązującej wzajemnej
  widoczności i statycznego LOS. Rozpoczęta zgodnie z kontraktem akcja może
  dokończyć własny lifecycle bez ujawniania ukrytej pozycji.
- Publiczny aktor ma `FrontCategory.SUPPORT`, choć centralny profil obrażeń
  pozostaje `EntityCategory.LINE_UNIT`. To jawne mapowanie zapobiega
  utożsamieniu summona z planową falą.
- `SUPPORT` nie trafia do klastrów fal minimapy. Ma osobny marker summona z
  kolorem i symbolem drużyny, widoczny wyłącznie zgodnie z FOW.
- Informacyjny panel widocznego summona pokazuje HP/max HP, obrażenia i cooldown
  ataku, efektywny armor, właściciela/drużynę oraz pozostały lifetime.
- Status root/haste/slow, tooltipy, selekcja i efekty świata są renderowane
  wyłącznie na podstawie dozwolonego snapshotu/aktora. Nie mogą zdradzić
  ukrytego summona ani ukrytego celu.
- Team-safe prywatny snapshot własnej drużyny przekazuje botowi typy W/E/R oraz
  jawny stan aktywnego summona (brak/ID, życie i pozostały lifetime). Nie
  ujawnia aktywnego summona rywala poza zwykłym widocznym aktorem `SUPPORT`.

## Interakcje przekrojowe

- Runtime i snapshotowe selektory `ChainLightning` uznają `SUPPORT` za legalny
  odpowiednik `LINE_UNIT`: może być pierwszym celem i każdym kolejnym skokiem.
- `PolarityKnot` może rootować wrogi `SUPPORT`.
- `HolyLight` Strażnika może leczyć rannego, żywego i przyjaznego
  `TempestEnvoy`, ponieważ jego kategoria walki to `LINE_UNIT`.
- `SteadfastFormation` Strażnika obejmuje przyjaznego `TempestEnvoy` w promieniu
  i składa armor z authored armor summona bez mutowania profilu.
- `RepulsionSeal` Strażnika może wybrać wrogi `SUPPORT`, zadać mu `DIRECT` i
  nałożyć istniejący slow. Haste E mnoży się z tym slowem, a root ma
  pierwszeństwo `0.0`.
- `TempestStride` obejmuje wyłącznie aktywnego summona własnej drużyny,
  spełniającego promień w chwili rozstrzygnięcia.
- Wieże, bohaterowie i jednostki liniowe mogą normalnie atakować wrogi summon
  zgodnie z jego kategorią `LINE_UNIT`. Sam summon nigdy nie atakuje budynków.

## Deterministyczny build bota Normal

| Poziom | Zakup | Stan po zakupie |
|---:|---|---|
| 1 | darmowe Q1 | Q1/W0/E0/R0 |
| 2 | E1 | Q1/W0/E1/R0 |
| 3 | Q2 | Q2/W0/E1/R0 |
| 4 | W1 | Q2/W1/E1/R0 |
| 5 | Q3 | Q3/W1/E1/R0 |
| 6 | R1 | Q3/W1/E1/R1 |
| 7 | Q4 | Q4/W1/E1/R1 |
| 8 | E2 | Q4/W1/E2/R1 |
| 9 | R2 | Q4/W1/E2/R2 |
| 10 | W2 | Q4/W2/E2/R2 |
| 11 | E3 | Q4/W2/E3/R2 |
| 12 | R3 | Q4/W2/E3/R3 |

Końcowy build to Q4/W2/E3/R3. Bot używa tych samych punktów, progów i API
upgrade'u co człowiek.

## Używanie zdolności przez bota Normal

- Ocena odbywa się co istniejące 0,5 s, wyłącznie na team-safe snapshocie.
- Bot nie rozpoczyna aktywnej zdolności w `Recovery`.
- Kategorie „combatant” w regułach bota obejmują widoczne `LINE_UNIT`,
  `SUPPORT` i `HERO`, nigdy budynki.
- Każda decyzja przechodzi przez ten sam validator i publiczne API komendy co
  gracz. Odrzucona decyzja nie mutuje many, cooldownu ani summona.

Priorytet aktywnych rzutów:

1. **E awaryjne:** HP Tkacza ≤40% i co najmniej jeden widoczny wróg w promieniu
   180.
2. **W:** najpierw widoczny legalny bohater w zasięgu 160. Jeżeli go nie ma,
   wyłącznie legalny combatant z HP ≤60% w promieniu 110. Porządek kandydatów:
   `HERO` przed pozostałymi, potem mniejszy dystans i niższy
   `runtime_actor_id`.
3. **R:** brak aktywnego summona, HP Tkacza ≥50% oraz w promieniu 250 znajduje
   się widoczny bohater albo co najmniej trzech combatantów. Kandydat ma
   priorytet `HERO`, potem dystans i `runtime_actor_id`. Punkt leży 40 od Tkacza
   w kierunku kandydata i musi przejść dokładnie ten sam walidator pola bitwy,
   widoczności, LOS, cast range i pełnego navmesha bohatera. Planner wybiera
   pierwszy legalny punkt w deterministycznej kolejności; bez takiego punktu
   nie rzuca R.
4. **Q:** zachowuje live priorytety `ChainLightning`: śmiertelny bohater →
   śmiertelny combatant → bohater z HP ≤50% → łańcuch co najmniej dwóch celów,
   z dotychczasowymi remisami dystans/ID. `SUPPORT` wchodzi jako combatant bez
   osobnego bonusu priorytetu.
5. **E presyjne:** HP Tkacza ≥65%, aktywny summon, widoczny wrogi bohater w
   odległości 100–220 i brak widocznego wroga bliżej niż 90.

## Fundament liczbowy i decyzje balansowe

### Stan odniesienia Tkacza Burz

- Bazowe atrybuty STR/AGI/INT: `13/16/24`, przyrosty `1.6/1.5/3.0`.
- Profil bazowy: 8–12 obrażeń, attack cooldown 2,13 s, attack range 80,
  armor -1, move speed 110.
- Na poziomach 1/7/12 Tkacz ma odpowiednio 410/635/835 HP oraz
  360/630/855 many. Regeneracja many wynosi odpowiednio 1,20/2,10/2,85 na
  sekundę.
- Bot na L6 może wydać łącznie 380/585 many na Q3 + W1 + E1 + R1.
  Na L12 Q4 + W2 + E3 + R3 kosztuje 525/855 many. Pełna sekwencja mieści się w
  zasobie, ale długie cooldowny W/E/R i regeneracja wykluczają ciągły spam.
- Surowy średni DPS summona przed relacją typów i armorem wynosi około
  14,7/21,4/29,2. Atak `NORMAL` ma istniejące relacje, a summon nie uderza
  budynków.
- Maksymalny teoretyczny udział lifetime w cooldownie R to około
  37,5%/45,7%/58,3%, zanim uwzględni się zabicie summona albo właściciela.

### Werdykt

- Zestaw jest zaakceptowany bez czerwonej flagi balansowej.
- W jest krótkim rootem pozycyjnym, nie stunem: cel nadal atakuje, obraca się i
  rzuca zdolności. Zasięg, przygotowanie oraz LOS pozostawiają okno reakcji.
- E daje wyłącznie trzysekundową mobilność. Slow składa się multiplikatywnie,
  a root całkowicie zatrzymuje translację.
- R tworzy lokalną presję, lecz jeden summon ma czas życia, leash, brak
  regeneracji i ulepszeń, nie atakuje budynków oraz znika ze śmiercią kruchego
  właściciela. Przeciwnik może dostać za niego złoto i XP.
- Q pozostaje niezmienione; F nie zwiększa jego budżetu obrażeń, a jedynie
  dopuszcza nowego legalnego combatanta.
- Ryzyko jest wysokie technicznie: błędne pochodzenie cleanupu mogłoby tworzyć
  darmowe nagrody, niewłaściwa kategoria snapshotu mieszałaby summon z falą, a
  brak jawnego źródła wizji lub leasha dawałby ukrytą przewagę.

### Counterplay i brak strategii dominującej

- Tkacz jest kruchy. Focus właściciela usuwa summon i jego lokalną presję,
  niezależnie od pozostałego lifetime.
- W można ograniczyć spacingiem i ścianą LOS; podczas rootu można nadal
  kontratakować lub rzucić zdolność. Ruch/nowy rozkaz/śmierć Tkacza podczas
  0,35 s przygotowania anulują cast.
- Haste E trwa tylko 3 s, nie daje cleanse ani odporności. Slow zachowuje pełną
  wartość multiplikatywną, a root wygrywa bezwarunkowo.
- Summon można kite'ować poza legalny obszar względem właściciela; leash >70
  zrywa walkę, a cele dalej niż 120 od Tkacza są nielegalne.
- `TempestEnvoy` nie ma regeneracji, nie skaluje się z ulepszeniami armii, nie
  atakuje struktur i daje nagrodę za enemy-damage death. Focus summona ma więc
  czytelną wartość bez zmiany objective pacing.
- Brak mikra uniemożliwia bezkarne obejście leasha i ręczne focusowanie celu
  poza deterministyczną polityką.
- Wzajemna widoczność i LOS sprawiają, że wizja 350 nie pozwala summonowi
  bezkarnie atakować z mgły.

### Dźwignie wyłącznie po F5 i osobnej decyzji

- W zbyt dominujące: najpierw obniżyć root o 0,25 s na rangę albo zwiększyć
  preparation 0,35 → 0,50 s; dopiero potem ruszać zasięg/cooldown.
- W zbyt rzadko wnosi wartość: najpierw skrócić preparation do 0,25 s, bez
  dodawania silence/disarm i bez zwiększania zasięgu.
- E zbyt łatwo kasuje spacing: najpierw skrócić czas 3,0 → 2,5 s; potem obniżyć
  haste o 5 punktów procentowych. Nie dodawać cleanse ani attack speed.
- E niewyczuwalne: najpierw ocenić koszt many/cooldown, a dopiero później
  podnosić haste; nie rozszerzać transferu na później utworzony summon.
- R zbyt mocne w walce: najpierw skrócić lifetime o 5 s albo zwiększyć attack
  cooldown o 0,2 s; następnie obniżyć HP o 10–15%. Nie otwierać ataku budynków.
- R zbyt łatwo ginie bez wpływu: stroić najpierw HP o 10–15%, nie jednocześnie
  damage i lifetime.
- Wizja summona zbyt bezpieczna: vision range 350 → 300, bez wyłączania
  wzajemnej widoczności.
- Bot używa zestawu zbyt zachowawczo/agresywnie: stroić progi HP, liczebności i
  odległości decyzji, nigdy statystyki dostępne wyłącznie CPU.

## Seamy architektoniczne i ryzyka sprzężenia

F jest przekrojowe, ale `match.gd`, `player_hero.gd` i `match_hud.gd` pozostają
wyłącznie miejscami kompozycji/okablowania. Nie mogą przejąć logiki biznesowej
zestawu.

- **Aktor summona:** mały `TempestEnvoy` jest osobnym `CombatUnit`, nie
  wariantem `Footman`. Posiada tylko zdrowie, profil walki, statusy,
  nawigację/follow/leash, autoatak i sygnały lifecycle potrzebne temu summonowi.
- **Lifecycle:** dedykowany serwis posiada mapowanie team → aktywny summon,
  tworzenie, cap, właściciela, rejestrację w `TargetingService`, expiry,
  recast, owner death, eliminację, restart i koniec meczu. Maksymalny rozmiar
  mapowania wynosi cztery.
- **Pochodzenie usunięcia:** typed reason rozróżnia enemy-damage death od
  expiry/recast/owner death/elimination/restart/match end. Reward service
  konsumuje wyłącznie potwierdzoną śmierć bojową i osobny profil nagrody
  summona; nie opiera się na castach `Footman`.
- **Nawigacja:** summon składa `NavigationMovementComponent`, ale używa warstwy
  bohatera i własnej małej polityki follow/leash. Nie kopiuje lane route,
  formacji, stuck-state ani ekonomii `Footman`.
- **Statusy ruchu:** współdzielony stan modyfikatorów dostaje osobne grupy
  `movement_haste` i `movement_root`; istniejące `movement_slow` zachowuje
  strongest-wins. Końcowy kalkulator jest jednym źródłem formuły
  root → 0, inaczej haste × slow.
- **Ability executors:** definicje/rangi są danymi. W nakłada root przez wąski
  kontrakt statusu, E aplikuje haste i pyta lifecycle o bieżącego summona, a R
  deleguje zwalidowane utworzenie do lifecycle. Nie rozgałęziać logiki po
  `ability_id` w `PlayerHero`.
- **Nieprzerywające E:** semantyka instant overlay zachowująca move/autoattack
  jest jawną małą polityką wykonania zdolności, nie wyjątkiem nazwy
  `TempestStride` zaszytym w aktorze.
- **FOW:** `TeamVisibilityService` rejestruje jawne, typowane źródło wizji
  summona 350. Nie wolno polegać na castowaniu do `Footman` przy wyliczaniu
  źródeł.
- **Snapshot:** builder jawnie mapuje aktora na `FrontCategory.SUPPORT`;
  selektory walki współdzielą politykę combatantów, a minimapa nie klastruje
  `SUPPORT` jak fali. Prywatny own-team snapshot niesie aktywny stan summona.
- **UI:** osobny mały presenter/rozszerzenie modelu panelu czyta snapshot
  HP/atak/armor/owner/lifetime. `match_hud.gd` przewodzi focus, nie liczy
  lifetime ani statystyk.
- **Bot:** `BattlefieldBotAbilitySnapshot.Kind` otrzymuje jawne rodzaje W/E/R;
  planner konsumuje slot-driven dane i aktywny stan summona. Runtime i dry-run
  korzystają z tych samych validatorów i klasyfikacji `SUPPORT`.
- **Konfiguracja:** liczby W/E/R i summona żyją w małych definicjach/rangach.
  Nie dodaje się nowych getterów do `MatchConfig`, globalnego singletonu ani
  service locatora.
- **God mode:** lifecycle otrzymuje wstrzyknięty wąski provider stanu drużyny i
  stosuje go przy tworzeniu; przełączenie aktualizuje aktywnego summona tą samą
  ścieżką co inne typy aktorów.

## Kolejność wdrożenia wewnątrz przyrostu

Każdy krok ma pozostawić projekt uruchamialny przez F5. Status F zmienia się na
`UKOŃCZONY` dopiero po domknięciu całości.

1. **F.1 — dane i statusy:** definicje/rangi W/E/R, loadout, kompozycja
   haste/root/slow oraz nieprzerywający instant self-cast E; Q pozostaje live.
2. **F.2 — summon i lifecycle:** aktor, pełna nawigacja bohatera,
   follow/leash/targeting, frozen stats, limit per team, expiry, cleanup,
   pochodzenie śmierci i nagrody.
3. **F.3 — integracje:** FOW, `SUPPORT`, selektory Q/W/Strażnika, snapshot,
   minimapa, panel, statusy, god mode i brak wycieku.
4. **F.4 — bot i domknięcie:** build 1–12, priorytety, wspólne validatory,
   testy punktowe i pełny scenariusz F5.

## Kryteria akceptacji automatycznej

### Dane, matematyka i progresja

- Import/parser akceptuje wszystkie nowe `class_name`, definicje, scenę i
  zasoby.
- Q ma dokładnie live ID, progi, obrażenia, mnożniki, sumy 215/364/540/693,
  liczbę celów, promienie, manę, cooldown 8 s, cast range 500, preparation
  0,2 s i jump delay 0,15 s.
- Q zaczyna na randze 1; W/E/R na 0. Ranga 0 odrzuca aktywację bez kosztu.
- Progi Q/W/E to 1/3/5/7, R to 6/9/12; L2–L12 daje dokładnie 11 punktów.
- Rangi/punkty przeżywają respawn; efekty i summon nie. Śmierć resetuje
  cooldown R zgodnie z istniejącym kontraktem.
- Bot kupuje dokładnie E1, Q2, W1, Q3, R1, Q4, E2, R2, W2, E3, R3 i kończy
  Q4/W2/E3/R3.

### W, E i kompozycja statusów

- W ma dokładnie root 1/1,25/1,5/1,75 s, manę 65/70/75/80, cooldown
  14/13/12/11 s, range 160 i preparation 0,35 s.
- W przyjmuje wyłącznie widocznego żywego wroga
  `LINE_UNIT`/`SUPPORT`/`HERO`; budynek, sojusznik i martwy cel są darmowo
  odrzucane.
- Utrata widoczności po starcie preparation nie anuluje; zerwanie statycznego
  LOS, ruch, nowy rozkaz, śmierć caster/target albo usunięcie celu przed
  resolve anuluje bez many/CD.
- Root zatrzymuje tylko translację, nie atak, obrót ani cast. Kolejne rooty
  zachowują dłuższy czas bez sumowania.
- E ma dokładnie +25/30/35/40%, 3 s, manę 55/60/65/70 i cooldown
  15/14/13/12 s.
- E nie przerywa ruchu ani autoataku. Wzmacnia wyłącznie żywego aktywnego
  summona w promieniu 120 w chwili resolve; późniejszy summon/zejście do
  promienia niczego nie dziedziczy.
- Haste × slow daje dokładny iloczyn, slow zachowuje strongest-wins, a aktywny
  root daje końcowe `0.0`. Pauza zatrzymuje wszystkie czasy.

### R, spawn i lifecycle

- Każda ranga R ma dokładnie HP, armor, attack, attack CD, lifetime, manę,
  cooldown i kill gold z tabeli oraz stałe range 120/preparation 0,60 s.
- Summon ma `NORMAL`/`RANGED`, combat `LINE_UNIT`, snapshot `SUPPORT`, range 80,
  detection 250, vision 350, move 120, kill XP 20, brak regen/upgrades i nigdy
  nie atakuje budynku.
- Punkt poza mapą/range/wizją/LOS/pełnym navmeshem bohatera jest odrzucony za
  darmo. Ruch, nowy rozkaz i śmierć podczas prep anulują bez kosztu.
- Ranga/statystyki są zamrożone przy cast. Poprawny spawn pobiera koszt;
  nieudane resolve nie usuwa poprzedniego summona.
- Istnieje najwyżej jeden summon per team i cztery w meczu. Udany recast usuwa
  poprzedni bez nagrody i zostawia dokładnie nowy.
- Expiry, recast, owner death, eliminacja, restart i koniec meczu sprzątają bez
  nagród. Pauza zatrzymuje lifetime.
- Tylko enemy-damage death daje 8/12/16 gold i 20 XP przez zwykły kontrakt
  uczestnictwa; nigdy nie zwiększa `line_unit_last_hits`.
- God mode obejmuje summon aktualny i przyszły, ale cleanup nadal działa.

### Ruch, walka i determinizm summona

- Summon korzysta z pełnego navmesha bohatera, podąża przy dystansie około 45,
  a leash >70 zrywa walkę i wymusza powrót.
- Legalny cel spełnia detection 250 summona, dystans ≤120 od właściciela,
  widoczność, LOS i kategorię jednostka/bohater; budynek zawsze odpada.
- Kolejność bieżący legalny → cel właściciela → dystans →
  `runtime_actor_id` jest niezależna od kolejności rejestracji.
- Podstawowe ataki losują wyłącznie ze strumienia combat. Targeting, follow,
  leash i lifecycle nie konsumują RNG.
- Brak player micro jest egzekwowany, ale informacyjna selekcja nie znika.

### FOW, snapshot, HUD i interakcje

- Summon dostarcza wizję 350 przez jawny kontrakt `TeamVisibilityService`.
  Przeciwnik nie dostaje ghosta ani pamięci po utracie widoczności.
- Wzajemna widoczność i statyczny LOS obowiązują summon i ofensywne zdolności;
  efekty/statusy nie przeciekają przez FOW.
- Snapshot oznacza summon jako `SUPPORT`, minimapa rysuje osobny marker i nie
  dolicza go do klastra fali.
- Panel pokazuje HP, atak, armor, owner i lifetime, bez aktywnych komend.
- Q/W Tkacza oraz Q/E/R Strażnika traktują `SUPPORT` jako `LINE_UNIT` zgodnie z
  kontraktem: chain/root/heal/aura/AoE+slow działają, budynki pozostają poza
  zakresem.
- Botowy snapshot zawiera rodzaje W/E/R i własny aktywny summon bez ujawniania
  niewidocznych rywali.
- Bot co 0,5 s stosuje dokładny priorytet E emergency → W → R → live Q →
  E pressure, nie używa aktywnych zdolności w Recovery i rozstrzyga wszystkie
  remisy kategorią/dystansem/ID wskazanymi w kontrakcie.

## Ręczna weryfikacja F5

Po zielonych testach punktowych użytkownik uruchamia pełną regresję oraz smoke
F5:

1. **Przygotowanie → start:** wybierz Tkacza Burz i potwierdź Q1/W0/E0/R0,
   brak aktywacji rang 0 oraz niezmienione zachowanie Q.
2. Wbij poziomy 2–12 przez grę lub DEV. Sprawdź progi 1/3/5/7 i 6/9/12,
   ręczne wydawanie 11 punktów i brak możliwości wymaksowania całego zestawu.
3. Rzuć W na jednostkę, bohatera i summon; sprawdź approach, preparation,
   translacyjny root oraz możliwość ataku/obrotu/castu celu. Sprawdź darmowe
   odrzucenie budynku/sojusznika/martwego i anulowanie ruchem, rozkazem,
   śmiercią oraz zerwaniem LOS.
4. Utrać widoczność celu po rozpoczęciu W i potwierdź resolve bez revealu.
   Nałóż drugi root i sprawdź dłuższy pozostały czas bez sumowania.
5. Użyj E podczas ruchu i autoataku. Potwierdź brak przerwania, dokładnie 3 s
   haste, mnożenie ze slow Strażnika i `0.0` pod rootem.
6. Użyj E z summonem wewnątrz i poza 120 oraz przywołaj go dopiero po E.
   Tylko żywy summon obecny w promieniu w chwili resolve ma dostać haste.
7. Rzuć R na legalny punkt i sprawdź odrzucenie poza mapą/range/wizją/LOS oraz
   poza pełnym navmeshem bohatera. Anuluj prep ruchem, nowym rozkazem i
   śmiercią bez kosztu.
8. Sprawdź follow około 45, przejścia między alejami, leash >70, przejęcie celu
   właściciela, fallback dystans/ID, attack range 80 i bezwzględny brak ataku
   budynków.
9. Wymuś recast i potwierdź dokładnie jednego summona. Sprawdź expiry, owner
   death, eliminację, restart, wynik i rewanż bez nagród; enemy kill ma dać
   dokładne gold/XP i zero `line_unit_last_hits`.
10. Włącz god mode przed i po summonie; obrażenia mają być odrzucone, ale
    lifetime/recast/cleanup nadal działają.
11. Sprawdź Q Tkacza oraz Q/E/R Strażnika na `TempestEnvoy`, statusy świata,
    panel HP/atak/armor/owner/lifetime i osobny marker minimapy.
12. Wejdź i wyjdź z FOW obiema drużynami: vision 350 działa, a wrogi summon,
    marker, panel i statusy znikają natychmiast bez ghosta.
13. Uruchom scenariusze 1 człowiek + 3 CPU i `4 CPU`; potwierdź build, pełny
    priorytet bota, brak castów w Recovery i brak wiedzy spoza team-safe
    snapshotu.
14. Dokończ pełną ścieżkę **przygotowanie → start → mecz → wynik → rewanż**;
    nowy mecz nie może zachować summona, lifetime, statusów, many ani cooldownu
    poprzedniej sesji.

## Wersjonowanie

- Wersja F zostanie nadana przy indywidualnej promocji. Pole `config/version`
  ustawia agent dev po wdrożeniu F, poza lane plan-keepera.
