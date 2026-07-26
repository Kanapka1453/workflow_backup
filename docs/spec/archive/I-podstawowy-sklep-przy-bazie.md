# I — Podstawowy sklep przy Bazie — wersja 0.409

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md`
> (przyrost I). Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po
> wdrożeniu).
>
> **Status kontraktu: GOTOWY.** Decyzje produktu, balansu i zakresu są
> zamknięte, a kontrakt jest kompletny. I nie ma zależności od innego przyrostu;
> użytkownik świadomie zatwierdził jego realizację przed G i H.

## Cel (player-facing)

Każda drużyna otrzymuje przy własnej Bazie jeden bezpieczny, prywatny sklep.
Żywy bohater może w nim wydać złoto ze wspólnego portfela drużyny na prosty
zestaw przedmiotów stałych i jednorazowych. Sześć równorzędnych slotów daje
czytelną decyzję między trwałym wzmocnieniem bohatera a miejscem na narzędzia
bojowe, bez osobnych plecaków, dostaw ani zarządzania łupem w świecie.

Przyrost tworzy fundament danych, transakcji, ekwipunku, cooldownów, stocku,
widoczności oraz uczciwego API botów. Nie próbuje jeszcze budować pełnej ekonomii
kontrującej przeciwnika ani katalogu rare/epic — te warstwy mają później
rozszerzyć jeden, stabilny kontrakt zamiast tworzyć równoległy system.

Nazwy, oprawa i identyfikatory są autorskie. Inspiracje gatunkowe służą wyłącznie
analizie abstrakcyjnego wzorca „sklep przy bazie + ograniczony ekwipunek”.

## Zależności / warunki wejścia

- **Brak zależności roadmapowych.** I działa i jest w pełni testowalne bez H
  oraz bez dowolnego systemu objective/capture.
- I korzysta z wdrożonych kontraktów widoczności, statystyk bohatera, wspólnego
  portfela, atomowych transakcji, snapshotów, botów i pełnej ścieżki sesji, ale
  nie wymaga ukończenia innego planowanego przyrostu.
- Opcjonalny consumer objective/capture integruje się wyłącznie przez wąski
  wspólny stan/bramkę akcji. I nie importuje typów H i nie zna jego maszyny
  stanów; testy I używają stubu bramki, gdy sprawdzają kompatybilność capture.
- Cztery symetryczne pady sklepu są już zarezerwowane po jednym za każdą Bazą.
  I zajmuje te pady bez przebudowy topologii, navmesha ani Bazy.
- Istniejący `HeroStatsCalculator` pozostaje jednym źródłem bazowych statystyk
  bohatera. Przedmioty dostarczają jawny modyfikator wejściowy; nie duplikują
  kalkulatora.
- Istniejący `GoldWallet` pozostaje jedynym portfelem drużyny dla produkcji,
  rozwoju i sklepu.
- Istniejący team-safe snapshot i wspólne walidatory widoczności, statycznego
  LOS, targetingu oraz obrażeń pozostają granicą bezpieczeństwa informacji.
- Zatwierdzone liczby tego kontraktu są baseline I. Ich późniejsza rekalibracja
  jest osobną decyzją produktowo-balansową, a nie warunkiem wejścia roadmapy.

## Zakres IN

- Jeden nieatakowalny sklep na zarezerwowanym padzie każdej drużyny.
- Zakup i sprzedaż wyłącznie przez żywego bohatera w zasięgu własnego aktywnego
  sklepu.
- Jeden wspólny portfel drużyny używany także przez rozwój armii i produkcję.
- Dokładnie sześć w pełni uniwersalnych, stabilnie indeksowanych slotów
  ekwipunku.
- Siedem autorskich przedmiotów stałych (`PERSISTENT`) i sześć autorskich
  consumables (`CONSUMABLE`) z wartościami zapisanymi w tym kontrakcie.
- Prywatny stock consumables per drużyna/sklep, czas odblokowania i
  deterministyczne uzupełnianie.
- Unikalność przedmiotu stałego per `item_id`; dozwolone duplikaty consumables.
- Trwałość ekwipunku, charges, stocku i cooldownów przez śmierć oraz odrodzenie
  bohatera w ramach tego samego meczu.
- Atomowe kupno, sprzedaż i użycie przedmiotu z jawnymi enumami wyniku.
- Natychmiastowe przeliczanie statystyk żywego bohatera oraz re-aplikacja
  przedmiotów na nową instancję po respawnie.
- Wspólny cooldown bojowych consumables i dodatkowy cooldown Proszku Ujawnienia.
- Integracja Niewrażliwości, niewidzialności i reveal ze wspólną polityką
  obrażeń, akcji, widoczności, targetingu, selekcji, minimapy i snapshotów.
- Dedykowany panel sklepu, aktywne sześć slotów istniejącego kontekstu ekwipunku,
  tooltipy, stan stocku/cooldownu i wejście klawiatury/myszy.
- Minimalne, deterministyczne i uczciwe zakupy oraz użycie przedmiotów przez
  boty Normal.
- Skupione testy transakcji, statystyk, efektów, widoczności, persistence,
  snapshotów, UI i botów.

## Zakres OUT

- Remote-buy, dostawy, kurier, schowek, stash, drop przedmiotu na ziemię,
  podnoszenie łupu, przekazywanie, handel, kradzież i zakupy w cudzym sklepie.
- Osobne sloty „stałe” i „consumable”, plecak rezerwowy, limit kategorii,
  limit liczby consumables albo dodatkowy limit poza sześcioma slotami.
- Stackowanie kilku sztuk consumable w jednym slocie. Wyjątkiem nie jest stock:
  jedna kupiona sztuka nadal zajmuje jeden slot; tylko Proszek ma dwie charges
  wewnątrz tej jednej sztuki.
- Ręczne przekładanie, sortowanie, zamiana miejscami oraz bezpośrednia podmiana
  zajętego slotu w I. Zakup trafia do najniższego wolnego indeksu.
- Recipe, składanie, rozkładanie, poziomy przedmiotów, losowe affixy,
  ulepszanie, naprawa i personalizowane ceny.
- Przedmioty rare/epic i strzeżone sklepy/lokacje świata — przyrost L.
- Adaptacyjne counter-buildy, dynamiczne rezerwowanie budżetu pod przeciwnika,
  sprzedaż przez boty i pełna strategia itemizacji — przyrost M.
- Teleport, blink, resurrect, aury przedmiotów, lifesteal, evasion, on-hit,
  proc, cooldown reduction, summon, hard crowd control, duże obszarowe
  HP+mana oraz potężne trwałe przedmioty wzmacniające wiele osi naraz.
- Zmiana wartości istniejącej ekonomii, statystyk bohaterów, zdolności, rozwoju
  armii albo czasu fali.
- Nowy globalny getter w `MatchConfig`, nowa logika biznesowa w `match.gd`,
  rozbudowa `match_hud.gd` o katalog/transakcje albo implementowanie całego
  systemu bezpośrednio w `PlayerHero`.

## Własność stanu i podstawowe niezmienniki

- Sklep i ekwipunek są stanem drużyny, nie efemerycznej instancji bohatera.
  `TeamRuntimeState` komponuje małe stany ekwipunku, stocku i cooldownów.
- Bohater jest jedynym wykonawcą interakcji, ale nie jest właścicielem slotów.
  Śmierć i respawn nie tworzą nowego ekwipunku.
- Sloty mają stabilne indeksy `0..5`. Każdy slot jest pusty albo zawiera jedno
  `InventoryItemState` z `item_id` i bieżącą liczbą `charges`.
- Przedmiot `PERSISTENT` ma zawsze jedną logiczną charge i pozostaje w slocie,
  dopóki nie zostanie sprzedany.
- Każda kupiona sztuka `CONSUMABLE` tworzy osobny wpis i zajmuje osobny slot.
  Duplikaty tego samego `item_id` są legalne.
- `PERSISTENT` jest unique per `item_id` w całym sześcioslotowym ekwipunku.
  Drugi zakup jest odrzucany przed pobraniem złota i stocku.
- Posiadanie sześciu różnych przedmiotów stałych, sześciu consumables albo
  dowolnej mieszanki jest legalne.
- Nie istnieje ekwipunek per aktor ani osobny portfel sklepu.
- Wszystkie odległości danych są w jednostkach projektowych i przechodzą przez
  istniejącą konwersję skali; współczynnik świata nie może być hardkodowany.
- Wszystkie czasy używają aktywnego, niepauzowanego czasu meczu. Pauza zatrzymuje
  stock, cooldowny i czasy efektów.

## Kontrakt danych

### Małe zasoby

I wprowadza osobne, walidowane zasoby zamiast nowych getterów w `MatchConfig`:

- `BaseShopConfig` — wspólny zasięg interakcji i referencja do katalogu;
- `ItemCatalog` — dokładnie zatwierdzony katalog I, indeksowany po `item_id`;
- `ItemDefinition` — wspólne metadane: `item_id`, nazwa, rodzaj, cena, cena
  sprzedaży, czas dostępności, stock, replenish, charges i cooldown;
- małe, typowane definicje modyfikatora stałego albo efektu consumable, bez
  dowolnego skryptowania i bez spekulacyjnego systemu recipe.

Zasięg sklepu jest jednym autorytatywnym parametrem
`shop_interaction_range = 35` jednostek projektowych, wspólnym dla czterech
sklepów i obu typów uczestników. Scena sklepu może używać odpowiadającego mu
`Area3D`, ale transakcja ponownie liczy odległość autorytatywnie w runtime
z bieżących pozycji; overlap prezentacyjny nie jest samodzielnym uprawnieniem.
Wartość obejmuje bezpośredni pad sklepu, ale nie tworzy zdalnej strefy
obejmującej alejki, i jest zapisana wyłącznie w `BaseShopConfig`.

Walidacja konfiguracji przed startem meczu wymaga:

- unikalnych, niepustych `item_id`;
- dokładnie sześciu slotów runtime;
- nieujemnych cen oraz dokładnych zwrotów z tabel;
- poprawnych rodzajów, charges, czasów dostępności, stocku i replenish;
- braku stocku/replenish dla `PERSISTENT`;
- stocku dodatniego i replenish dodatniego dla wszystkich `CONSUMABLE`;
- dokładnie dwóch charges tylko dla `revelation_powder`;
- wspólnego `battle_consumable_cooldown = 30.0 s`;
- wszystkich promieni/czasów/wartości efektu skończonych i dodatnich.

Nieprawidłowy katalog blokuje utworzenie meczu czytelnym błędem konfiguracji;
runtime nie naprawia danych przez ciche wartości domyślne.

### Przedmioty stałe

Wszystkie są dostępne od `0:00`, mają nieograniczony stock sklepu i są unique
per `item_id`.

| Nazwa | `item_id` | Efekt | Kupno | Sprzedaż |
|---|---|---:|---:|---:|
| Sygnet Trzech Dróg | `trifold_signet` | `+2 STR`, `+2 AGI`, `+2 INT` | 500 | 250 |
| Kamień Żywotności | `heartstone_charm` | `+125 max HP` | 600 | 300 |
| Trzewiki Gościńca | `roadstep_boots` | `+8% base movement speed` | 450 | 225 |
| Obręcz Strażnicza | `guard_loop` | `+2 armor` | 450 | 225 |
| Rękawice Szermierza | `quickgrip_gloves` | `+0.12` additive attack speed | 500 | 250 |
| Pryzmat Skupienia | `mind_prism` | `+100 max mana`, `+0.4 mana/s` | 500 | 250 |
| Kolec Wojenny | `war_spike` | `+6` basic attack damage only | 550 | 275 |

### Consumables

Każda kupiona sztuka zajmuje osobny slot. Każde skuteczne użycie rozpoczyna
wspólny `battle_consumable_cooldown = 30.0 s`. Sprzedaż nie przywraca stocku.

| Nazwa | `item_id` | Efekt | Kupno / sprzedaż | Stock | Dostępność |
|---|---|---|---:|---:|---:|
| Karmazynowa Fiolka | `crimson_vial` | natychmiast `+250 HP` | 250 / 125 | max 2, replenish 90 s | 0:00 |
| Lazurowa Fiolka | `azure_vial` | natychmiast `+150 mana` | 250 / 125 | max 2, replenish 90 s | 0:00 |
| Napar Bezkresu | `aegis_draught` | 3 s invulnerability, movement-only | 450 / 225 | max 1, replenish 180 s | 8:00 |
| Flakon Zasłony | `veil_flask` | invisibility do 12 s | 300 / 150 | max 1, replenish 120 s | 8:00 |
| Zwój Polowego Opatrunku | `field_mending_scroll` | `120 HP` dla bohatera i maks. 7 sojuszniczych `LINE_UNIT` w promieniu 90 | 450 / 225 | max 1, replenish 180 s | 8:00 |
| Proszek Ujawnienia | `revelation_powder` | 2 charges; reveal niewidzialnych wrogich `HERO` w promieniu 120 przez 10 s | 160 / 80 przy 2 charges / 40 przy 1 | max 1, replenish 60 s | 0:00 |

`revelation_powder` ma dodatkowo cooldown `15.0 s` per drużyna i `item_id`
między charges. Walidacja zawsze sprawdza zarówno ten cooldown, jak i wspólny
cooldown 30 s. To, że wspólny cooldown jest obecnie dłuższy, nie pozwala pominąć
osobnego kontraktu Proszku.

## Sklep i stock

### Aktor sklepu

- Każda drużyna ma jeden `BaseShop` na swoim zarezerwowanym padzie za Bazą.
- `BaseShop` jest interaktywnym obiektem świata, ale nie jest combatantem:
  nie ma HP, pancerza, nagrody ani kategorii `BUILDING`; nie jest legalnym celem
  podstawowego ataku, zdolności, objective/capture ani consumable.
- Sklep nie zapewnia wizji, nie blokuje navmesha i nie zmienia recovery Bazy.
- Sklep jest aktywny od startu meczu, dopóki własna Baza i drużyna są aktywne.
  Eliminacja Bazy natychmiast dezaktywuje sklep i wszystkie nowe transakcje.
- Sklep nie może zostać zniszczony, przejęty ani reaktywowany niezależnie od
  Bazy.
- Interakcja wymaga bieżącej, autorytatywnej odległości żywego bohatera od
  własnego sklepu `<= shop_interaction_range`.

### Prywatny stock

- Każdy z czterech sklepów ma osobny `TeamShopStockState`. Zakup Czerwonej
  drużyny nie zmienia stocku żadnej innej drużyny.
- `PERSISTENT` nie zużywają stocku.
- Consumables dostępne od `0:00` startują z pełnym stockiem w nowym meczu.
- Consumables dostępne od `8:00` startują jako `LOCKED` ze stockiem 0 i
  dokładnie na progu `8:00` otrzymują pełny stock.
- Replenish jest kolejką jednego wspólnego timera per `item_id`:
  - pierwszy zakup z pełnego stocku rozpoczyna licznik;
  - dalszy zakup przy już działającym liczniku zwiększa brak, ale nie resetuje
    ani nie duplikuje timera;
  - każde pełne `replenish` dodaje dokładnie jedną sztukę;
  - jeśli nadal brakuje sztuk, następny termin jest poprzednim terminem plus
    pełny interwał;
  - po osiągnięciu maksimum timer znika;
  - duży krok czasu może deterministycznie rozliczyć kilka pełnych interwałów,
    nigdy więcej niż do maksimum.
- Sprzedaż i zużycie sztuki już znajdującej się w ekwipunku nie zmieniają stocku
  ani bieżącego timera.
- Śmierć/respawn bohatera nie zatrzymują i nie resetują replenish.
- Pauza, koniec meczu i brak aktywnej symulacji nie przesuwają timerów.
- Restart, powrót do lobby/menu i rewanż niszczą cały stan poprzedniego meczu.
  Nowy mecz ma pusty ekwipunek, pełny stock startowy, ponownie zablokowane
  pozycje 8:00, zerowe cooldowny i brak aktywnych efektów.

## Kontrakt interakcji i transakcji

### Wspólna zasada atomowości

Każda operacja wykonuje pełną walidację na aktualnym stanie, buduje plan mutacji,
a dopiero potem commit. Nie wolno pozostawić stanu pośredniego „zabrano złoto,
ale nie dodano przedmiotu”, „zdjęto bonus, ale nie wypłacono zwrotu” albo
„zużyto charge bez efektu”.

Serwis nie ufa stanowi przycisków, overlapowi `Area3D`, indeksowi z klienta ani
snapshotowi sprzed kilku klatek. Każda intencja zawiera co najmniej `team_id`,
`shop_id` lub slot, a runtime ponownie rozstrzyga właściciela, aktualnego
bohatera, pozycję, czas, stock, portfel, cooldown i zawartość slotu.

W danej drużynie może trwać najwyżej jeden commit sklepu/itemu. Reentrantna
intencja zwraca `TRANSACTION_IN_PROGRESS` i niczego nie mutuje.

### Rozpoczęcie interakcji sklepu

`ShopInteractionResult.Type` ma co najmniej:

```text
OPENED
MATCH_INACTIVE
TEAM_INACTIVE
WRONG_SHOP
SHOP_INACTIVE
HERO_UNAVAILABLE
OUT_OF_RANGE
ACTION_RESTRICTED
```

Walidacja przebiega w podanej kolejności. `ACTION_RESTRICTED` obejmuje między
innymi aktywny movement-only Naparu. Pomyślne `OPENED` Flakonem Zasłony jest
interakcją sklepu i zrywa invisibility. Samo zaznaczenie modelu z odległości,
które pokazuje katalog read-only, nie otwiera interaktywnej sesji i nie zrywa
efektu.

Panel nie przechowuje uprawnienia. Każdy późniejszy zakup i sprzedaż ponownie
sprawdza pełne warunki; odejście, śmierć albo dezaktywacja sklepu natychmiast
blokują przyciski i runtime.

### Zakup

`ItemPurchaseResult.Type` ma co najmniej:

```text
PURCHASED
MATCH_INACTIVE
TEAM_INACTIVE
UNKNOWN_ITEM
WRONG_SHOP
SHOP_INACTIVE
HERO_UNAVAILABLE
OUT_OF_RANGE
ACTION_RESTRICTED
NOT_YET_AVAILABLE
OUT_OF_STOCK
UNIQUE_ALREADY_OWNED
INVENTORY_FULL
NOT_ENOUGH_GOLD
TRANSACTION_IN_PROGRESS
```

Walidacja biegnie dokładnie w tej kolejności. Dzięki temu żaden stan stocku ani
portfela rywala nie jest odczytywany przed potwierdzeniem własności sklepu.

Po sukcesie, w jednym commicie:

1. portfel drużyny traci dokładną cenę;
2. stock consumable spada o jedną sztukę i ewentualnie startuje replenish;
3. wpis trafia do najniższego wolnego slotu;
4. Proszek otrzymuje 2 charges, inne consumables 1;
5. modyfikatory `PERSISTENT` są przeliczane i aplikowane;
6. powstaje jeden wynik/sygnał `PURCHASED` do odświeżenia snapshotu i feedbacku.

Zakup nie zamyka panelu. Nie ma automatycznej dostawy ani kolejki oczekującej.

### Sprzedaż

`ItemSaleResult.Type` ma co najmniej:

```text
SOLD
MATCH_INACTIVE
TEAM_INACTIVE
WRONG_SHOP
SHOP_INACTIVE
HERO_UNAVAILABLE
OUT_OF_RANGE
ACTION_RESTRICTED
INVALID_SLOT
EMPTY_SLOT
INVALID_ITEM_STATE
TRANSACTION_IN_PROGRESS
```

Walidacja biegnie w tej kolejności. Po sukcesie serwis atomowo:

1. wylicza zwrot z definicji i bieżących charges;
2. usuwa cały wpis ze wskazanego slotu;
3. dla `PERSISTENT` przelicza statystyki i clampuje zasoby;
4. dodaje zwrot do tego samego `GoldWallet`;
5. emituje jeden wynik/sygnał `SOLD`.

Sprzedaż Proszku zwraca 80 przy 2 charges albo 40 przy 1 charge. Inne
consumables nie mają stanu częściowego: nieużyta sztuka zwraca dokładnie 50%
ceny, a po użyciu nie istnieje w slocie. Sprzedaż nigdy nie uzupełnia stocku
i nigdy nie zeruje wspólnego ani itemowego cooldownu.

### Użycie consumable

`ItemUseResult.Type` ma co najmniej:

```text
USED
MATCH_INACTIVE
TEAM_INACTIVE
HERO_UNAVAILABLE
INVALID_SLOT
EMPTY_SLOT
NOT_CONSUMABLE
ACTION_RESTRICTED
BATTLE_COOLDOWN_ACTIVE
ITEM_COOLDOWN_ACTIVE
RESOURCE_FULL
NO_WOUNDED_TARGET
EFFECT_ALREADY_ACTIVE
INVALID_ITEM_STATE
TRANSACTION_IN_PROGRESS
```

Walidacja biegnie w tej kolejności. Sprawdzenie `RESOURCE_FULL` dotyczy
odpowiedniej Fiolki. `NO_WOUNDED_TARGET` dotyczy Zwoju. Proszek celowo nie ma
wyniku „brak niewidzialnego wroga”, bo taki wynik wyciekałby ukrytą informację.

Po sukcesie, w jednym commicie:

1. zatwierdzany jest plan efektu na bieżącym, autorytatywnym stanie;
2. jeśli aktywny jest Flakon Zasłony, użycie kolejnego itemu zrywa go;
3. charge spada o jeden, a pusty wpis jest usuwany;
4. startuje wspólny cooldown 30 s;
5. dla Proszku startuje/odświeża się także cooldown `revelation_powder` 15 s;
6. efekt jest aplikowany raz;
7. emitowany jest jeden bezpieczny wynik `USED`.

Odrzucone użycie nie zużywa charge, nie startuje cooldownu, nie zrywa Flakonu
i nie przerywa bieżącej akcji. Cooldown Proszku jest per drużyna i `item_id`,
nie per slot, więc posiadanie dwóch Proszków nie omija odstępu między charges.

## Przedmioty stałe i przeliczanie statystyk

`HeroItemModifierCalculator` agreguje bieżące sześć slotów do jednego typowanego
snapshotu modyfikatorów. Istniejący kalkulator bohatera konsumuje snapshot jako
wejście obok definicji, poziomu, trwałych/tymczasowych atrybutów i zasad
atrybutowych.

- `trifold_signet` dodaje po 2 do STR/AGI/INT przed istniejącym przeliczeniem
  atrybutów; wszystkie skutki wynikają z jednego kalkulatora.
- `heartstone_charm` dodaje 125 do wyliczonego maksymalnego HP bohatera.
- `roadstep_boots` dodaje `0.08 × base_movement_speed`. Bonus jest częścią
  stałej warstwy szybkości przed czasowymi speed/slow/root; nie mnoży ponownie
  `TempestStride` ani slow.
- `guard_loop` dodaje 2 do końcowego pancerza bohatera przed standardową formułą
  mitigation.
- `quickgrip_gloves` dodaje `0.12` do tej samej addytywnej warstwy attack speed,
  do której trafia bonus z AGI; nie dodaje osobnego mnożenia cooldownu ataku.
- `mind_prism` dodaje 100 do maksymalnej many i `0.4 mana/s` do regeneracji
  żywego bohatera w aktywnym czasie meczu. Regeneracja działa także poza Bazą
  i składa się addytywnie z legalnym recovery, z clampem do maksimum.
- `war_spike` dodaje 6 do minimum i maksimum surowego podstawowego ataku
  bohatera przed relacją typu ataku i pancerzem. Nie wzmacnia obrażeń `DIRECT`,
  zdolności, efektów, Wysłannika ani jednostek liniowych.

Zakup/equip przedmiotu zwiększającego max HP lub max mana zachowuje dokładną
wartość absolutną current HP/mana — nie leczy i nie uzupełnia zasobu. Sprzedaż/
unequip zachowuje current, o ile mieści się w nowym maksimum, a nadwyżkę clampuje
do nowego maksimum. Reguła obejmuje zarówno bezpośrednie `+max`, jak i pośrednie
zmiany wynikające z `trifold_signet`.

Przeliczenie żywego bohatera jest częścią transakcji. Przy respawnie
`HeroLifecycleCoordinator` pobiera agregat z `TeamRuntimeState` i aplikuje go
nowej instancji przed publikacją pierwszego snapshotu; nie może istnieć klatka
z bazowymi statystykami bez posiadanych przedmiotów.

## Consumables — kontrakty efektów

### Wspólny cooldown

- Wszystkie sześć consumables należy do jednej grupy
  `battle_consumable_cooldown`.
- Skuteczne użycie dowolnej sztuki ustawia wspólny termin na `now + 30.0 s`.
- Termin jest stanem drużyny, trwa przez śmierć/respawn, sprzedaż i zakup
  kolejnej sztuki oraz upływa w aktywnym czasie meczu także wtedy, gdy bohater
  jest martwy.
- Restart/rewanż tworzy nowy termin 0.
- UI pokazuje wspólny cooldown na wszystkich zajętych slotach consumables oraz
  osobny, dłuższy z pozostałych termin Proszku.

### Karmazynowa Fiolka

- Użycie wymaga żywego bohatera z current HP mniejszym niż max HP.
- Natychmiast dodaje do 250 HP i clampuje do maksimum.
- Pełne HP zwraca `RESOURCE_FULL` bez zużycia.
- Leczenie przechodzi przez jedno autorytatywne API leczenia; nie jest obrażeniem
  ujemnym i nie wpływa na budynki ani jednostki.

### Lazurowa Fiolka

- Użycie wymaga żywego bohatera z current mana mniejszą niż max mana.
- Natychmiast dodaje do 150 many i clampuje do maksimum.
- Pełna mana zwraca `RESOURCE_FULL` bez zużycia.

### Napar Bezkresu

- Skuteczna aktywacja natychmiast przerywa własny podstawowy atak, aktywny cast
  oraz rozpoczętą interakcję objective/capture, jeśli taki consumer istnieje.
- Przerwanie nie refunduje już zapłaconej many, charge ani cooldownu i nie
  resetuje cooldownu ataku/zdolności w celu uzyskania darmowej kolejnej akcji.
- Przez dokładnie 3 s bohater jest niewrażliwy na wszystkie obrażenia, w tym
  `DIRECT`, i nie może zostać nowo wybrany przez auto-targeting.
- Przez efekt dozwolony jest wyłącznie ruch. Odrzucane są: podstawowy atak,
  cast/ability, kolejne itemy, interakcja sklepu i rozpoczęcie
  objective/capture. Opcjonalny consumer odczytuje z bramki brak uprawnienia
  do naliczania postępu. Kamera, UI i rozkaz ruchu pozostają dostępne.
- Aktywne root i slow nie są czyszczone. Root nadal daje efektywny ruch 0,
  a slow nadal modyfikuje dozwolony ruch.
- Efekt nie czyści wrogiego aggro ani istniejącego target lock. Już rozpoczęty
  wrogi pocisk/cast może się rozliczyć, lecz obrażenia są odrzucone.
- Zegary bieżących cooldownów i aggro płyną normalnie. Po końcu efektu nie ma
  darmowego resetu celu, ataku ani zdolności.
- Próba użycia podczas już aktywnego Naparu zwraca
  `EFFECT_ALREADY_ACTIVE`; wspólny cooldown normalnie czyni ten stan
  nieosiągalnym w baseline, ale walidacja pozostaje jawna.

### Flakon Zasłony

- Skuteczne użycie nakłada invisibility na maksymalnie 12 s.
- Efekt kończy się wcześniej w chwili zaakceptowanego rozpoczęcia podstawowego
  ataku, ability/castu, użycia kolejnego itemu, interaktywnego otwarcia sklepu,
  rozpoczęcia interakcji objective/capture przez opcjonalnego consumera albo
  otrzymania rozliczonego obrażenia.
- Niewidzialny bohater nigdy nie nalicza progressu objective/capture.
  Zaakceptowana próba rozpoczęcia najpierw zrywa Zasłonę przez wspólną bramkę;
  dopiero widoczny stan po tej zmianie może stać się legalnym uczestnikiem.
- Odrzucona akcja nie zrywa efektu. Zaznaczenie sklepu z odległości read-only
  nie jest interakcją.
- Dla wrogiej drużyny niewidzialny bohater znika z modelu świata, minimapy,
  selekcji, panelu encji, snapshotu i list auto-targetingu. Własna drużyna nadal
  widzi bohatera oraz stan efektu.
- Utrata istniejącego wyboru/targetu po rozpoczęciu invisibility nie anuluje
  pocisku ani castu zatwierdzonego wcześniej. Taki efekt może się rozliczyć;
  po trafieniu i otrzymaniu damage Zasłona znika.
- Zasłona nie daje odporności, nie czyści debuffów/aggro/cooldownów i nie
  teleportuje. Nie tworzy last-known ghosta w standardowym snapshotcie.
- Reveal Proszku nie usuwa samego timera Zasłony. Dla ujawniającej drużyny
  czasowo nadpisuje filtr invisibility, dopóki zachowane są zwykła team vision
  i statyczny LOS. Inne drużyny nadal stosują własny stan wiedzy.

### Zwój Polowego Opatrunku

- Punkt odniesienia i środek promienia to bieżąca pozycja używającego bohatera.
- Efekt rozpatruje bohatera oraz żywe, ranne, sojusznicze encje kategorii
  `LINE_UNIT` w promieniu projektowym 90, włącznie z granicą.
- Bohater może otrzymać do 120 HP. Następnie wybieranych jest najwyżej siedem
  jednostek liniowych.
- Kandydaci `LINE_UNIT` są sortowani rosnąco po kwadracie odległości od
  bohatera, a remis kończy stabilny `runtime_actor_id`.
- Każdy wybrany odbiorca otrzymuje do 120 HP z clampem do własnego maksimum.
- Budynki, Bazy, Wieże, Inhibitory, sklepy, inni bohaterowie, Wysłannik i
  jednostki wroga są nielegalne.
- Najwyżej osiem encji otrzymuje aplikację po 120, więc maksymalny raw heal
  jednego użycia wynosi 960.
- Jeśli ani bohater, ani żadna legalna jednostka nie jest ranna, użycie zwraca
  `NO_WOUNDED_TARGET`. Pełny bohater nie blokuje legalnego leczenia rannych
  jednostek liniowych.
- Lista odbiorców jest zamrażana w commicie użycia; efekt instant nie dobiera
  nowych celów po zmianie stanu.

### Proszek Ujawnienia

- Jedna kupiona sztuka ma 2 charges w jednym slocie. Pierwsze użycie pozostawia
  1 charge; drugie usuwa wpis.
- Każde legalne użycie zużywa charge i uruchamia oba cooldowny niezależnie od
  liczby znalezionych celów. Feedback nie ujawnia, czy ktokolwiek został objęty.
- W chwili użycia serwis wybiera wszystkie żywe, aktywne, wrogie encje kategorii
  `HERO`, które:
  - mają aktywne invisibility;
  - znajdują się w promieniu 120 od używającego bohatera;
  - leżą w zwykłym geometrycznym team vision używającej drużyny po pominięciu
    samego filtra invisibility;
  - mają nieprzerwany statyczny LOS do używającego bohatera.
- Proszek nie działa przez ściany i nie ujawnia celu tylko dlatego, że mieści się
  w promieniu liczbowym.
- Każdy legalny cel otrzymuje team-scoped reveal do `now + 10.0 s`. Ponowna
  aplikacja tej samej drużyny odświeża termin do późniejszego z istniejącego
  i nowego.
- Reveal podąża za wskazanym bohaterem, ale w każdej klatce nadal wymaga zwykłej
  team vision oraz statycznego LOS. Wejście za ścianę chowa cel; powrót do
  legalnej wizji przed końcem terminu ujawnia go ponownie.
- Reveal nie ujawnia inventory, stocku, cooldownów ani ekonomii celu; zmienia
  wyłącznie legalność prezentacji/targetingu niewidzialnego bohatera dla jednej
  drużyny.
- Cele innych kategorii i bohaterowie bez invisibility są ignorowani.

## Fog, targeting, snapshot i bezpieczeństwo informacji

- Widoczność Zasłony i reveal Proszku są rozstrzygane w jednej istniejącej
  polityce widoczności/targetingu, przed budową snapshotu. HUD, świat, minimapa,
  selection i bot nie mogą stosować własnych wyjątków.
- `TargetingService` nie zwraca niewidzialnego bohatera jako nowego celu
  drużynie, która nie ma legalnego reveal. Ręczna próba wskazania ukrytego
  runtime ID jest odrzucana bez kosztu.
- Rozpoczęty wcześniej pocisk/cast zachowuje dotychczasowy kontrakt
  rozstrzygnięcia po utracie wizji. Nie daje to nowego target lock po zakończeniu.
- Prywatny snapshot drużyny zawiera pełne sześć slotów, charges, własny stock,
  availability, ceny, zwroty, cooldowny, stan zasięgu i rezultaty dostępności
  transakcji.
- Snapshot rywala nie zawiera jego inventory, charges, stocku, cooldownów,
  planu zakupów ani salda. Widoczne konsekwencje statystyk i aktywnych efektów
  korzystają wyłącznie z istniejącego entity/effect snapshotu.
- Jawna omniscience obserwatora `4 CPU` może pokazać read-only stan ekwipunków
  w dedykowanym widoku diagnostycznym, ale dane te nigdy nie trafiają do
  team-safe snapshotu żadnego bota.
- Stock pozostaje prywatny nawet wtedy, gdy model wrogiego sklepu jest widoczny.
  Nie ma globalnego komunikatu „kto wykupił przedmiot”.
- Wynik Proszku, liczba ujawnionych celów, przycisk, dźwięk i komunikat są
  identyczne dla zera i wielu trafień. Brak bocznego kanału wiedzy.
- World model sklepu stosuje normalną mgłę statycznej areny i nie zapewnia wizji.
  Interaktywność zawsze wymaga własności, aktywnego sklepu i żywego bohatera.

## UI i input

### Panel sklepu

- Zaznaczenie własnego sklepu pokazuje dedykowany `HudShopPanel`. Nie wolno
  dopisywać całego katalogu i transakcji do `match_hud.gd`.
- Panel czyta wyłącznie `OwnShopSnapshot`/view model i emituje typowane intencje
  zakupu/sprzedaży. Nie pobiera `TeamRuntimeState`, `GoldWallet` ani aktora
  bohatera bezpośrednio.
- Katalog pokazuje nazwę, opis, cenę, zwrot, rodzaj, czas dostępności, bieżący
  stock/max, następny replenish i powód blokady.
- Poza zasięgiem własny katalog może pozostać read-only. Przyciski mutujące są
  wyłączone z czytelnym „Podejdź żywym bohaterem do własnego sklepu”.
- `4 CPU`, martwy bohater, wyeliminowana drużyna, obcy sklep i movement-only
  zawsze dają tryb read-only lub brak interakcji.
- Każdy zajęty slot podczas legalnej interakcji pokazuje jawny przycisk
  „Sprzedaj za X”. Jedno świadome naciśnięcie jest wystarczające; nie ma
  modalnego potwierdzenia ani sprzedaży przez kliknięcie samej ikony.
- Nieudany wynik runtime odświeża snapshot i pokazuje krótki, bezpieczny powód;
  UI nie zakłada sukcesu na podstawie wcześniejszego stanu przycisku.

### Ekwipunek

- Istniejący szkielet sześciu slotów w kontekście bohatera staje się aktywnym,
  dedykowanym `HudInventoryPanel` albo małym komponentem delegowanym przez panel
  kontekstu; logika slotów nie zostaje dopisana do hosta.
- Własny bohater pokazuje sześć slotów, ikony, charges, tooltip, wspólny
  cooldown, item cooldown i dokładny zwrot w sklepie.
- Pusty slot nie emituje transakcji. `PERSISTENT` nie ma akcji „użyj”.
- Lewy klik na `CONSUMABLE` używa przedmiotu; przycisk i overlay cooldownu
  odzwierciedlają wynik autorytatywnego snapshotu.
- Klawisze `1`–`6` mapują się stabilnie na sloty `0`–`5` i emitują ten sam
  `ItemUseCommand` co kliknięcie. `BattlefieldInputRouter` tłumaczy raw input
  na intencję; nie zna stanu ekwipunku.
- Skróty są ignorowane przy aktywnym menu/modalnym UI i nie przejmują zwykłego
  wpisywania tekstu. Nie kolidują z Q/W/E/R ani F3.
- Widok obcego bohatera nie pokazuje prywatnej zawartości ani aktywnych
  przycisków. Utrata widoczności natychmiast czyści jego kontekst.
- Focus klawiatury 720p–4K pozostaje spójny z dolnym dockiem; panel zgłasza
  zmianę listy aktywnych przycisków zamiast tworzyć ścieżki do hosta.

## Bot Normal — minimalny uczciwy kontrakt I

### Wspólne reguły

- Bot korzysta z dokładnie tego samego katalogu, cen, portfela, stocku,
  availability, sześciu slotów, zasięgu, cooldownów, result enums i API co
  człowiek.
- Bot może kupić/sprzedać wyłącznie wtedy, gdy jego aktualny żywy bohater jest
  w zasięgu własnego aktywnego sklepu. Nie ma remote-buy, teleportu do sklepu
  ani dostawy.
- Planner czyta wyłącznie własny team-safe snapshot i zwraca intencję. Nie
  mutuje portfela, stocku, slotów, HP/many ani efektów.
- W jednym cyklu decyzyjnym bot emituje najwyżej jedną intencję sklepu albo
  użycia itemu. Remisy kończy stała kolejność planu, potem indeks slotu.
- Istniejące awaryjne Construction oraz atomowe pakiety tech + pierwsza
  jednostka zachowują wyższy priorytet ekonomiczny. Gdy bot legalnie stoi przy
  sklepie i następny element planu jest już dostępny oraz możliwy z bieżącego
  salda, zakup itemu wyprzedza zwykły, niechroniony zakup składu/ulepszenia.
  Bot I nie rezerwuje zdalnie złota na przyszły item.
- Bot I nie sprzedaje przedmiotów i nie przebudowuje ekwipunku. Adaptacyjna
  ekonomia oraz counter-buildy należą do M.

### Deterministyczne buildy

Stała lista docelowa istniejących bohaterów ma sześć pozycji i jest
data-driven, ale bez adaptacyjnego wyboru:

```text
Strażnik:
revelation_powder
roadstep_boots
trifold_signet
guard_loop
field_mending_scroll
aegis_draught

Tkacz Burz:
revelation_powder
roadstep_boots
trifold_signet
mind_prism
field_mending_scroll
aegis_draught
```

- Niedostępna pozycja 8:00 jest pomijana do odblokowania bez zmiany kolejności
  wcześniejszych pozycji.
- Zużyty `field_mending_scroll`, `aegis_draught` albo
  `revelation_powder` ponownie staje się brakującą pozycją tego samego planu.
- Bot kupuje tylko wtedy, gdy pozycja jest legalna, stock dodatni, slot wolny
  i złoto wystarcza. Odrzucenie nie zmienia indeksu planu.
- I nie wymaga od bota kupowania ani używania obu Fiolek lub Flakonu Zasłony.
  API pozostaje identycznie dostępne; strategia tych pozycji może wejść w M.

### Użycie

Przy wielu legalnych intencjach wspólny cooldown rozstrzyga stała kolejność:

```text
aegis_draught → field_mending_scroll → revelation_powder
```

- **Napar:** bot może użyć go wyłącznie w istniejącym stanie odwrotu/Recovery
  uruchomionym przy niskim HP. Nie używa go do ofensywnego wejścia,
  objective/capture, ataku pod Wieżę ani darmowego resetu aggro.
- **Zwój:** bot używa go wyłącznie, gdy co najmniej trzy legalne, ranne cele
  efektu — licząc bohatera i sojusznicze `LINE_UNIT` — mają łącznie co najmniej
  360 brakującego HP. Liczenie i wybór odbiorców korzystają z tego samego
  deterministycznego helpera co wykonanie.
- **Proszek:** bot może rozważyć użycie wyłącznie po team-safe zdarzeniu:
  widzianej aktywacji Zasłony albo świeżym last-known evencie z legalnie
  widzianego zniknięcia wroga. Event przechowuje wyłącznie ostatnią legalną
  pozycję i wygasa po 10 s.
- Bot nie dostaje bieżącej pozycji ukrytego celu. Używa Proszku tylko wtedy,
  gdy sam znajduje się w promieniu 120 od zapisanej pozycji i ma do niej
  statyczny LOS; nie pathuje do niewidzialnego runtime ID.
- Sukces Proszku nie zwraca botowi liczby trafień. Dalsze decyzje widzą cel
  dopiero wtedy, gdy wspólna polityka team vision/LOS/reveal umieści go w
  kolejnym team-safe snapshocie.

## Seam architektoniczny

I jest przekrojowe, ale logika ma pozostać w małych granicach:

- `BaseShopConfig`, `ItemCatalog` i `ItemDefinition` są osobnymi zasobami,
  wstrzykiwanymi przez kompozycję bez kolejnych getterów per item w
  `MatchConfig`.
- `TeamInventoryState`, `TeamShopStockState` i `TeamConsumableCooldownState`
  są komponowane przez `TeamRuntimeState`; klasa drużyny nie implementuje
  formuł itemów.
- `BaseShopService` posiada lifecycle sklepów, prywatny stock i replenish.
- `ItemTransactionService` jest jedyną granicą zakupu/sprzedaży i wspólnego
  portfela; nie duplikuje `GoldWallet`.
- `ConsumableUseService` waliduje i zatwierdza charges, cooldowny oraz typowane
  efekty. Korzysta z istniejących serwisów leczenia, obrażeń, targetingu, LOS
  i wizji.
- `HeroItemModifierCalculator` agreguje przedmioty stałe do jednego wejścia
  istniejącego kalkulatora statystyk.
- Mały `HeroItemEffectComponent` albo równoważny wąski stan na bohaterze posiada
  wyłącznie aktywny Napar/Zasłonę i capability flags. Nie przejmuje ekwipunku,
  stocku ani transakcji.
- Jedna wąska bramka akcji (`HeroActionGate` albo istniejący odpowiednik)
  odpowiada na pytania „czy wolno attack/cast/item/shop/capture”. Movement-only
  nie może być kopiowany jako osobne `if` w każdym hotspocie.
- I nie ma compile-time zależności od H ani innego objective. Opcjonalny consumer
  capture zależy wyłącznie od bramki akcji, a skupione testy I podstawiają jej
  stub zamiast uruchamiać H.
- Widoczność i reveal rozszerzają wspólną politykę fog/targeting. HUD i bot nie
  filtrują invisibility samodzielnie.
- Snapshot rozszerza prywatny rekord własnej drużyny o sloty/shop/cooldowny.
  Nie powstaje nowa metoda w `match.gd` wołana z HUD.
- `HudShopPanel` i mały panel slotów czytają view model i emitują intencje.
  `match_hud.gd` pozostaje koordynatorem sygnałów, nie właścicielem sklepu.
- `BotShopPlanner` zwraca intencje do wspólnego arbitra ekonomii. Nie poznaje
  runtime serwisu sklepu ani cudzych stanów.
- `match.gd` pozostaje miejscem kompozycji/DI i sygnałów. Nowa logika biznesowa
  nie trafia do jego fasady.
- `player_hero.gd` nie przechowuje inventory/stocku i nie dostaje katalogu
  przedmiotów. Efekty wchodzą przez mały komponent oraz istniejące wąskie API.

Jeżeli implementacja wymaga rozlania tych reguł po `match.gd`, `match_hud.gd`,
`MatchConfig`, `PlayerHero` i kilku plannerach jednocześnie, należy najpierw
wydzielić powyższy seam, a nie dopisywać równoległe warunki do hotspotów.

## Decyzje balansowe

- Zatwierdzony kontekst dochodu to około **100–180 gold/min**, start **200**,
  koszt pełnej armii i rozwoju **6600** oraz fala co **30 s**.
- Sześć przedmiotów stałych bez `mind_prism` kosztuje łącznie **3050**:
  `trifold_signet`, `heartstone_charm`, `roadstep_boots`, `guard_loop`,
  `quickgrip_gloves`, `war_spike`.
- Dla baseline poziomu 12 ten zestaw daje około **+24–25% DPS** i
  **+26–33% physical EHP** zależnie od bohatera. Jest istotnym kosztem
  alternatywnym wobec armii, a nie automatycznym zakupem bez decyzji.
- Ceny sprzedaży przedmiotów stałych i jednochargetowych consumables wynoszą
  dokładnie 50% ceny zakupu. Proszek zwraca 40 za pozostałą charge.
- Prywatny stock jest symetryczny, a wspólny czas meczu odblokowuje pozycje
  jednocześnie wszystkim aktywnym drużynom.
- Nie ma globalnego wykupywania, ukrytych cen botów ani darmowych charges.
- Najsilniejsze stałe efekty, wieloosiowe przedmioty i narzędzia wymienione
  w granicy OUT pozostają dla strzeżonych lokacji L.
- Późniejszy audyt może skorygować liczby po obserwacji realnych zakupów, ale
  taka korekta jest osobnym zatwierdzonym zadaniem. I nie czeka na nią.

## Kryteria akceptacji

### Sklep, inventory i transakcje

- Każda aktywna drużyna ma dokładnie jeden własny sklep na zarezerwowanym padzie;
  sklep nie blokuje nawigacji, nie zapewnia wizji i nie jest combat targetem.
- Żywy bohater może kupić/sprzedać tylko we własnym aktywnym sklepie i w
  autorytatywnym zasięgu. Martwy, obcy, poza zasięgiem, `4 CPU` oraz Napar
  otrzymują jawne odrzucenie bez mutacji.
- Każda drużyna ma dokładnie sześć uniwersalnych slotów. Legalne jest 6 różnych
  `PERSISTENT`, 6 `CONSUMABLE` albo mieszanka.
- Drugi ten sam `PERSISTENT` jest odrzucany. Duplikaty consumables zajmują
  osobne sloty.
- Zakup z pełnym inventory, bez złota, przed czasem, bez stocku albo ze złą
  własnością nie zmienia portfela, stocku ani slotów.
- Sprzedaż zwraca dokładne wartości z tabel, usuwa wpis, nie odnawia stocku
  i nie resetuje cooldownów.
- Proszek ma 2/1 charges, zwrot 80/40 i znika po drugiej charge.
- Wyniki walidacji są zgodne z ustaloną kolejnością enumów; reentrantna intencja
  nie tworzy podwójnego commitu.

### Stock, czas i persistence

- Consumables 0:00 startują pełne. Napar, Flakon i Zwój są zablokowane do
  dokładnie 8:00, po czym każdy prywatny sklep dostaje pełny stock.
- Zakup uruchamia sekwencyjny replenish; max 2 Fiolek uzupełnia po jednej co
  90 s, nie dwie równolegle.
- Stock czterech drużyn jest niezależny, sprzedaż go nie zwiększa, a pauza
  zatrzymuje timer.
- Inventory, charges, stock, replenish i cooldowny przetrwają śmierć/respawn
  bohatera. Nowy aktor od pierwszego snapshotu ma posiadane modyfikatory.
- Restart/rewanż daje pusty inventory, świeży stock, blokady 8:00, brak efektów
  i zerowe cooldowny.
- Eliminacja Bazy dezaktywuje sklep i wszystkie transakcje drużyny.

### Statystyki

- Każdy z siedmiu `PERSISTENT` daje dokładnie efekt z tabeli, tylko bohaterowi
  właściciela.
- Equip zwiększający max HP/mana zachowuje absolutne current; sale clampuje
  current do nowego max bez leczenia/refillu.
- Trzewiki modyfikują bazowy ruch przed czasowymi efektami, Rękawice dodają
  0.12 do istniejącej warstwy attack speed, a Kolec zwiększa tylko podstawowy
  atak i nigdy `DIRECT`.
- Pryzmat regeneruje 0.4 mana/s aktywnego czasu i clampuje do max.
- Pełny zestaw bez Pryzmatu kosztuje 3050 i nie da się nabyć za mniej przez
  duplikowanie sprzedaży, respawn lub restart timerów.

### Consumables i bezpieczeństwo

- Fiolki leczą/uzupełniają dokładnie 250 HP / 150 many z clampem; pełny zasób
  odrzuca użycie.
- Skuteczne użycie dowolnego consumable startuje wspólny cooldown 30 s.
  Proszek dodatkowo prowadzi termin 15 s per `item_id` mimo duplikatów.
- Napar przez 3 s odrzuca wszystkie obrażenia, dopuszcza tylko ruch, przerywa
  attack/cast oraz opcjonalne capture bez refundu i nie czyści
  root/slow/aggro/cooldownów.
- Zasłona trwa maks. 12 s, znika po każdej zatwierdzonej akcji z kontraktu albo
  damage i usuwa bohatera z wszystkich wrogich kanałów prezentacji/targetingu.
- Pocisk/cast zatwierdzony przed Zasłoną może się rozliczyć, a trafienie zrywa
  efekt.
- Zwój wybiera bohatera i maks. siedem najbliższych rannych allied `LINE_UNIT`
  według dystansu + `runtime_actor_id`; nigdy nie przekracza raw heal 960 i
  nie leczy budynków.
- Proszek zużywa charge również przy zerze celów i nie daje feedbacku o wyniku.
  Ujawnia wyłącznie niewidzialnych wrogich `HERO` w 120, z team vision i
  statycznym LOS, na 10 s i nie działa przez ściany.
- Reveal jest team-scoped, nie wycieka inventory/ekonomii i nie daje botowi
  niewidzialnej pozycji poza legalnym snapshotem.

### UI, snapshot i boty

- HUD pokazuje kompletny katalog, stock, availability, przyczyny blokad, sześć
  slotów, charges, refundy i cooldowny w 720p–4K bez ucinania.
- Kliknięcie oraz klawisze 1–6 trafiają do tego samego API. `4 CPU`, obcy
  podgląd i modalne UI pozostają read-only.
- UI czyta snapshot/view model i emituje intencje; nie mutuje runtime.
- Boty realizują zatwierdzone stałe buildy, kupują tylko osobiście w sklepie,
  nie sprzedają i nie omijają wspólnego arbitra portfela.
- Bot używa Zwoju dopiero przy co najmniej 3 legalnych celach i 360 missing HP,
  Naparu tylko podczas low-HP retreat oraz Proszku wyłącznie na podstawie
  widzianego/fresh last-known eventu.
- Żaden bot nie dostaje cudzej pozycji, stocku, inventory, charges, cooldownów
  ani liczby trafień Proszku.

## Skupione scenariusze regresyjne

Implementer dodaje/aktualizuje punktowe testy co najmniej dla następujących
grup; nazwy `TestId` mogą dopasować się do manifestu, ale pokrycie nie może
zostać zastąpione jednym dużym smoke:

1. **Katalog i konfiguracja**
   - unikalność 13 `item_id`, dokładne ceny/zwroty/efekty;
   - odrzucenie błędnych charges, stocku, replenish i cooldownów.
2. **Zakup/sprzedaż**
   - kolejność result enums i brak mutacji dla każdego odrzucenia;
   - wspólny portfel z produkcją/rozwojem;
   - unique persistent, duplicate consumable, full inventory;
   - refundy stałe i Proszek 80/40; sprzedaż bez stocku.
3. **Stock i czas**
   - pełny start, próg 8:00, prywatność czterech sklepów;
   - sekwencyjny replenish max 2;
   - pauza, duży delta, śmierć, respawn, restart i rewanż.
4. **Statystyki**
   - każdy modyfikator osobno i zestaw;
   - current HP/mana przy equip/sale;
   - War Spike basic-only, Trzewiki z temp speed/slow/root, Rękawice z AGI,
     Pryzmat z recovery.
5. **Consumables**
   - Fiolki full/partial;
   - wspólny cooldown i item cooldown Proszku przy duplikatach;
   - Napar: interrupt, movement-only, all-damage immunity, brak resetu;
   - stub bramki objective/capture potwierdza brak progressu podczas Naparu
     i Zasłony bez uruchamiania ani importowania H;
   - Zwój: 0/1/7/8+ kandydatów, granica 90, tie-break i raw cap;
   - charges i cleanup po użyciu.
6. **Zasłona/reveal/fog**
   - wszystkie kanały wrogiej widoczności oraz własny widok;
   - każda reguła przerwania Zasłony i brak przerwania po odrzuconej akcji;
   - wcześniej zatwierdzony projectile/cast;
   - Proszek: zero celów bez wycieku, radius, LOS, ściana, team scope,
     utrata/powrót vision przed expiry.
7. **Snapshot/UI/input**
   - własny pełny stan i brak prywatnych danych rywala;
   - read-only `4 CPU`, wyjście z zasięgu, śmierć i dezaktywacja sklepu;
   - klik i 1–6 emitują identyczne typowane komendy;
   - layout/focus przy 1280×720 i 3840×2160.
8. **Bot**
   - stałe buildy obu bohaterów i wspólny arbiter wydatków;
   - brak remote-buy/sale;
   - progi Zwoju/Naparu;
   - tylko legalny event Proszku, brak omniscience i brak feedbacku o trafieniu.

Po zielonych testach punktowych użytkownik uruchamia pełną regresję headless.

## Ręczny smoke F5

Uruchomić `main.tscn` i przejść:

**przygotowanie → start → własny sklep → zakup przedmiotu stałego i consumable
→ próba zakupu poza zasięgiem → walka i użycie slotu kliknięciem/klawiszem
→ śmierć oraz respawn z zachowanym inventory → próg 8:00 i stock → wynik
→ rewanż z pustym inventory i świeżym stockiem**.

W trakcie sprawdzić co najmniej:

- czy zakup/sprzedaż aktualizują dokładnie jeden portfel i natychmiastowe
  statystyki bez refill;
- czy stock/countdown oraz wspólny cooldown są czytelne;
- czy Napar jest rzeczywiście movement-only, a Zasłona znika z wrogiego widoku
  i łamie się zgodnie z kontraktem;
- czy Zwój i Proszek respektują promień/LOS;
- czy sklep i sześć slotów pozostają czytelne przy 720p i 4K;
- czy pełna ścieżka **przygotowanie → start → mecz → wynik → rewanż** nie ma
  regresji.

## Wersjonowanie

- Wersja I zostanie nadana przy jego indywidualnej promocji.
- Pole `config/version` ustawia agent dev po wdrożeniu I, poza lane
  plan-keepera.
