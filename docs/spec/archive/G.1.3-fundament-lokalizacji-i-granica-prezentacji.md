# G.1.3 — Fundament lokalizacji i granica prezentacji

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.2 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. G.1.4 pozostaje zablokowany do ukończenia G.1.3.

## Cel

Gra otrzymuje natywny fundament lokalizacji Godota dla polskiego i angielskiego
oraz twardą granicę: runtime przenosi dane i kody, a UI dobiera tekst w bieżącym
locale dopiero podczas prezentacji.

G.1.3 dowodzi tej granicy na seamie sklepu i ekwipunku. Ten sam snapshot zasila
polski albo angielski `HudShopPanel` i `HudInventoryPanel` bez przebudowy stanu
meczu, zmiany komendy lub wyniku symulacji.

## Zależności i niezmienniki

- G.1.2 jest `UKOŃCZONY`; kontrakty sklepu I, rozwoju G i autoryzacji G.1.1
  pozostają bez zmian. Przyrost nie zmienia gameplayu, ekonomii, tempa, botów
  ani uczciwości, dlatego nie wymaga werdyktu `balance_analyst`.
- `HeroCommandResult.Code` i `AbilityCommandResult.Code` pozostają
  machine-readable kontraktem współdzielonym przez gracza, boty i przyszłego
  hosta; locale nie wpływa na ich wartość.
- Locale nie może wejść jako pole, parametr, cache key ani wartość
  serializowana do `MatchSetup`, konfiguracji uczestników, `TeamRuntimeState`,
  snapshotów, komend, wyników, seedów, strumieni `MatchRngService` ani
  przyszłego kontraktu sieciowego.
- Zmiana locale może zmienić wyłącznie prezentację tego samego stanu. Nie
  unieważnia snapshotu i nie mutuje portfela, stocku, ekwipunku, cooldownu,
  planu bota ani symulacji.

## Zakres IN

### Gettext PO i `UiText`

- Katalogi `res://localization/ui.en.po` i `res://localization/ui.pl.po` są
  zarejestrowane w `internationalization/locale/translations` w `project.godot`.
- Mają właściwe nagłówki i plural rules, wspólne `msgid`, niepuste `msgstr`
  oraz komplet wymaganych form pluralnych.
- `msgid` są stabilnymi, angielsko nazwanymi kluczami semantycznymi, np.
  `item.trifold_signet.name` i `shop.purchase.price`, nigdy zdaniami ani tekstem
  widocznym. Kod używa kluczy; tekst `pl`/`en` istnieje tylko w `msgstr`.
- Brak tłumaczenia pokazuje dokładny surowy klucz diagnostyczny.
- Bezstanowy `UiText` w `scripts/ui/`, bez autoloadu i cache'u tłumaczeń,
  udostępnia:
  - `UiText.text(msgid)` — prosty tekst;
  - `UiText.format(msgid, values)` — tłumaczenie i named placeholders;
  - `UiText.plural(singular_msgid, plural_msgid, count, values)` — natywny
    wybór liczby mnogiej i named placeholders, w tym `count`.
- Dynamiczne `msgstr` używają `%(price)d`, `%(count)d`, `%(seconds)d` czy
  `%(item)s`, nigdy pozycyjnych `%s` / `%d`; `values` dostarcza te same nazwy.
- Helper zawsze czyta bieżące locale z `TranslationServer`; nie przyjmuje ani
  nie przechowuje locale.
- Rzeczywisty seam paneli używa wszystkich trzech operacji: etykiety prostej,
  tekstu z nazwanymi wartościami i co najmniej jednego pluralu.

### Snapshot sklepu przenosi wyłącznie dane

`OwnShopSnapshot`, `OwnShopItemSnapshot`, `InventorySlotSnapshot` i
`OwnShopSnapshotBuilder` przestają przenosić gotowy tekst. Usuwane są pola,
argumenty fabryk i publiczne gettery odpowiadające za:

- `display_name` i `description`;
- `interaction_block_reason`;
- `purchase_block_reason`;
- `use_block_reason`;
- `sale_block_reason`.

Snapshoty zachowują dotychczasowe dane maszynowe: `team_id`, `shop_id`,
`item_id`, stabilny `slot_index`, enum rodzaju, result codes, ceny, stock,
charges, limity, flagi dostępności, cooldowny, countdowny, liczby planu
`field_mending` i zdarzenie `veil`. Builder nadal oblicza identyczne kody i
liczby, ale usuwa polskie funkcje `*_result_reason()` i nie podejmuje decyzji
językowej.

### Dedykowany presenter sklepu

Mały helper/presenter w `scripts/ui/` jest jedynym właścicielem mapowania:

- każdego z 13 `item_id` na klucze semantyczne nazwy/opisu, np.
  `item.trifold_signet.name` i `item.trifold_signet.description`:
  `trifold_signet`, `heartstone_charm`, `roadstep_boots`, `guard_loop`,
  `quickgrip_gloves`, `mind_prism`, `war_spike`, `crimson_vial`,
  `azure_vial`, `aegis_draught`, `veil_flask`, `field_mending_scroll`,
  `revelation_powder`;
- `ShopInteractionResult.Type`, `ItemPurchaseResult.Type`,
  `ItemSaleResult.Type` i `ItemUseResult.Type` na komunikaty UI.

Nieznany `item_id` lub kod daje surowy klucz z ID/kodem, np.
`item.unknown_id.name` albo `shop.result.unknown.999`, nie tekst zastępczy.

`HudShopPanel` i `HudInventoryPanel` są prawdziwymi konsumentami:

- pobierają nazwę/opis z `item_id`, a przyczynę blokady z result code;
- składają ceny, charges, stock, cooldowny i liczniki przez named placeholders;
- renderują ten sam snapshot po polsku lub angielsku tylko według bieżącego
  locale;
- nadal emitują te same typowane intencje z identycznymi ID i indeksami.

Stałe polskie teksty poza seamem danych sklepu mogą pozostać do G.1.4/G.1.5.
Nie może pozostać polski fallback nazwy, opisu lub block reason w builderze ani
trzech objętych snapshotach.

- Testy potwierdzają, że te same wywołania w `pl` i `en` zwracają identyczne
  `HeroCommandResult.Code` i `AbilityCommandResult.Code`.
- G.1.3 nie zmienia enumów `Code`, kolejności ani znaczenia. Gotowe
  `get_message()` i około stu call-site'ów nie są teraz migrowane; pełne
  mapowanie command feedback z `Code` na tekst UI należy jawnie do G.1.5.

## Zakres OUT

- Przełącznik języka, zapis locale i `LocalUserSettings` — G.1.4.
- Pełna lokalizacja powłoki/menu — G.1.4; pełna lokalizacja HUD, preview,
  overlayów i command feedback — G.1.5.
- Migracja fabryk lub messages `HeroCommandResult`/`AbilityCommandResult`.
- Przenoszenie wszystkich tekstów definicji przedmiotów, bohaterów, zdolności,
  drużyn, jednostek i budynków do lokalizacji.
- Autoload, własny parser PO lub zewnętrzna biblioteka i18n.
- Locale w runtime meczu, setupie, snapshotach, komendach, seedach lub sieci.
- RPC, lobby, replikacja, transport, predykcja, rollback albo lockstep.
- Zmiana cen, stocku, charges, cooldownów, dostępności, refundów, sześciu
  slotów, zachowania botów, ekonomii, zdolności lub wyników komend.
- Nowa logika w `match.gd` albo `match_hud.gd`.
- Realizacja G.1.6 i G.1.7.

## Minimalne seamy i ryzyko sprzężenia

- `UiText` i presenter sklepu należą do `scripts/ui/`, są małe, bezstanowe i
  nie zależą od `Match`.
- Builder pozostaje właścicielem kodów i liczb; panele tłumaczą dopiero podczas
  renderowania.
- Panele nie pobierają `ItemDefinition` z `MatchConfig`, nie dodają gettera do
  `Match` i używają istniejącego przepływu snapshotu.
- Potrzeba locale w snapshot builderze, `TeamRuntimeState`, komendzie, RNG,
  `match.gd` lub `match_hud.gd` oznacza przekroczenie zakresu i zatrzymanie
  pracy.

## Testy punktowe

Nowy `TestId` `localization_foundation`, dopisany do
`tests/test_manifest.json`:

- potwierdza wspólne semantyczne `msgid` bez zdań, niepuste `msgstr` i plurale;
- sprawdza `text`, named placeholder i plural w `pl`/`en` oraz wymaga, aby
  brakujący wpis zwrócił dokładny surowy klucz diagnostyczny w obu locale;
- renderuje ten sam snapshot w obu locale i potwierdza zmianę tylko tekstu;
- porównuje `item_id`, enumy, result codes, ceny, stock, charges, cooldowny i
  inne liczby po zmianie locale;
- porównuje reprezentatywne `HeroCommandResult.Code` i
  `AbilityCommandResult.Code`;
- zawsze przywraca locale zastane przed testem, także na ścieżce błędu.

Aktualizowane pokrycie:

- `base_shop_snapshot_ui` — 13 elementów/6 slotów, oba panele korzystają z
  presentera, intencje zachowują ID; trzy snapshoty nie mają API
  `display_name`, `description` ani żadnego `block_reason`;
- `battlefield_snapshot` — locale nie trafia do snapshotu ani danych;
- `command_feedback`, `player_hero_commands` — wyniki i kody bez zmian;
- `hero_catalog_preview` — fundament nie zmienia preview ani authored danych.

Implementer uruchamia dokładnie:

```text
localization_foundation,
base_shop_snapshot_ui,
battlefield_snapshot,
command_feedback,
player_hero_commands,
hero_catalog_preview
```

Po zielonych testach punktowych pełna regresja headless i smoke F5 wykonuje
użytkownik.

## Kryteria akceptacji

- PO `pl`/`en` są zarejestrowane i kompletne; kod używa wyłącznie stabilnych
  kluczy semantycznych, a oba języki i named placeholders istnieją w `msgstr`.
- `UiText.text/format/plural` używa `TranslationServer`, zwraca brakujący klucz
  i nie ma stanu ani autoloadu.
- Ten sam snapshot zasila polski i angielski tekst obu paneli bez przebudowy
  snapshotu lub mutacji runtime.
- Wszystkie 13 itemów i używane result codes mają mapowania oraz surowy klucz
  diagnostyczny dla wartości nieznanej.
- Snapshoty i builder nie zawierają gotowych nazw, opisów, block reasons ani
  odpowiadających getterów.
- ID, enumy, result codes i wszystkie liczby są identyczne po zmianie locale.
- Kody komend są identyczne w `pl`/`en`; messages i call-site'y nie są
  migrowane.
- Locale nie pojawia się w setupie, runtime drużyny, snapshotach, komendach,
  seedach ani sieci.
- Sklep, ekwipunek i boty zachowują skutki; `match.gd` i `match_hud.gd` nie
  otrzymują nowej logiki.
- Sześć wskazanych testów jest zielonych, bez utraty istniejącego pokrycia.

## Ręczny smoke F5

Użytkownik uruchamia `main.tscn` i przechodzi:

**menu główne → przygotowanie → start → sklep i tooltipy → zakup → użycie lub
sprzedaż → mecz → wynik → rewanż → powrót**.

Należy potwierdzić brak pustych/surowych tekstów w seamie sklepu, prawidłowe
nazwy, opisy i przyczyny blokady dla locale aktywnego przy starcie, niezmienione
ceny i akcje oraz brak błędów runtime. Ręczny switch PL/EN dostarczy G.1.4;
oba locale w G.1.3 pokrywa test automatyczny.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

- uruchamia wskazane testy punktowe;
- przekazuje użytkownikowi pełną regresję headless i ręczny F5;
- aktualizuje `docs/GAME.md`;
- zmienia status wyłącznie G.1.3 na `UKOŃCZONY`;
- archiwizuje ten spec do `docs/spec/archive/`;
- pozostawia G.1.4 jako `ZABLOKOWANY`.
