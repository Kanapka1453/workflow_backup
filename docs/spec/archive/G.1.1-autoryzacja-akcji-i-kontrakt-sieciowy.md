# G.1.1 — Autoryzacja akcji i kontrakt gotowości sieciowej

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.0 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. Ręczne testy pozostają świadomie odroczone do zbiorczej bramki
> agregatu G.1.

## Cel

Lokalny interfejs gracza może zmieniać stan wyłącznie drużyny przypisanej do
człowieka w bieżącym meczu. Sfałszowana albo nieprawidłowa komenda sklepu nie
może wydać złota rywala, zmienić jego zapasu lub ekwipunku ani uruchomić
przedmiotu w jego imieniu.

G.1.1 wzmacnia obecną granicę aplikacyjną bez zmiany legalnego zachowania
zakupów, sprzedaży, użycia przedmiotów i przenoszenia ekwipunku. Jednocześnie
zapisuje minimalny kontrakt tożsamości przyszłej warstwy sieciowej, ale jej nie
implementuje.

## Stan wejściowy i obecny seam

- `MatchHud` emituje typowane intencje:
  `ItemPurchaseCommand`, `ItemSaleCommand`, `ItemUseCommand` i
  `InventoryMoveCommand`.
- `MatchActionRouter` jest granicą między intencją lokalnego HUD a publicznymi
  serwisami aktywnego `Match`.
- `on_item_purchase_requested`, `on_item_sale_requested` i
  `on_item_use_requested` sprawdzają obecnie tylko ogólną możliwość wysłania
  akcji gracza, po czym przekazują komendę do serwisu.
- `on_inventory_move_requested` ma już lokalny, osobny warunek
  `command.get_team_id() == current_match.get_human_team_id()`.
- Serwisy transakcji i użycia przedmiotów prawidłowo walidują stan domenowy, ale
  są współdzielone również z legalnymi akcjami botów. Nie znają tożsamości
  nadawcy UI i nie są właściwym miejscem dla reguły „lokalny gracz może działać
  tylko jako własna drużyna”.
- Fabryki czterech komend odrzucają pusty `team_id`, zwracając `null`; router
  nadal musi bezpiecznie odrzucać taki kształt wejścia.
- Skrót klawiaturowy przedmiotu tworzony wewnątrz
  `BattlefieldSelectionController` korzysta z wstrzykniętego `_player_team_id`.
  Nie jest wejściem z obcym `team_id` i pozostaje poza zmianą, aby nie dokładać
  logiki do `match.gd`.

## Zależności i warunki wejścia

- G.1.0 jest `UKOŃCZONY`.
- Istniejące kontrakty sklepu I i rozwoju G pozostają bez zmian.
- Nie są zmieniane liczby gameplayu, ekonomia, cooldowny ani zachowanie botów,
  dlatego przyrost nie wymaga decyzji balansowej.
- G.1.2 pozostaje zablokowany do czasu ukończenia G.1.1.

## Zakres IN

- Jeden wspólny, prywatny guard własności `team_id` na granicy
  `MatchActionRouter`, używany przez wszystkie cztery handlery:
  - `on_item_purchase_requested`;
  - `on_item_sale_requested`;
  - `on_item_use_requested`;
  - `on_inventory_move_requested`.
- Guard zachowuje dotychczasowe warunki `can_dispatch_player_action()` i
  dodatkowo wymaga:
  - niepustego `team_id`;
  - aktywnego `Match`;
  - niepustego `current_match.get_human_team_id()`;
  - dokładnej równości identyfikatora komendy i drużyny człowieka.
- Handler zamienia `null` na pusty identyfikator dla wspólnego sprawdzenia i nie
  dereferencjonuje nieprawidłowej komendy.
- Odrzucona komenda kończy obsługę przed wywołaniem
  `ItemTransactionService` albo `ConsumableUseService`.
- Każda rodzina odrzuconej intencji przekazuje do obecnego HUD wynik
  `TEAM_INACTIVE` swojej rodziny, zgodnie z dotychczasowym zachowaniem
  `inventory_move`.
- Legalna komenda własnej drużyny jest delegowana dokładnie do tego samego
  serwisu i zachowuje obecny wynik, mutację oraz feedback.
- Negatywne testy wszystkich czterech intencji dla:
  - obcej, istniejącej i aktywnej drużyny;
  - pustego `team_id` / `null` zwróconego przez fabrykę;
  - nieistniejącego, niepustego `team_id`.
- Pozytywna kontrola wszystkich czterech intencji dla drużyny człowieka.

## Niezmienniki odrzuconej akcji

Po odrzuceniu żadna drużyna — ani człowieka, ani wskazana obca — nie może mieć
zmienionego:

- salda `GoldWallet`;
- prywatnego zapasu sklepu;
- zawartości, kolejności ani liczby ładunków ekwipunku;
- battle cooldownu, item cooldownu ani bramki zaakceptowanej akcji bohatera;
- bieżących zasobów i modyfikatorów statystyk bohatera;
- stanu efektu przedmiotu, celów efektu ani kolejki prezentacji.

Nie może zostać wyemitowany domenowy sygnał sukcesu ani unieważniony snapshot.
Dozwolony jest wyłącznie lokalny feedback odrzucenia `TEAM_INACTIVE`.

## Zakres OUT

- Zmiana legalności, cen, refundów, zapasów, cooldownów, efektów lub kolejności
  walidacji wewnątrz serwisów domenowych.
- Dodawanie reguły lokalnego gracza do `ItemTransactionService` albo
  `ConsumableUseService`; złamałoby to współdzielenie tych serwisów z botami.
- Zmiana zachowania botów lub sposobu, w jaki boty wywołują legalne transakcje.
- Przenoszenie skrótów klawiaturowych przedmiotów przez nową ścieżkę.
- Nowa logika w `match.gd`, `MatchHud` lub panelach HUD.
- RPC, lobby, discovery, replikacja, serializery, transport, gateway, predykcja,
  rollback albo lockstep.
- Implementacja multiplayera, wielu lokalnych graczy lub wyboru hosta.
- Zmiana snapshotów, publicznego API `Match` albo kontraktów komend domenowych.
- Realizacja G.1.2–G.1.7.

## Minimalny seam implementacyjny

Zmiana produkcyjna należy wyłącznie do
`scripts/match/match_action_router.gd`:

1. Zastąpić osobny warunek `inventory_move` jednym prywatnym guardem przyjmującym
   `team_id`.
2. Użyć go przed delegacją w czterech handlerach.
3. Zachować istniejące wywołania serwisów i metody feedbacku dla ścieżki
   legalnej.

Skupione pokrycie należy do nowego testu routera i wpisu manifestu. Jeżeli
implementacja wymaga zmiany `match.gd`, `MatchHud`, paneli, serwisów domenowych
albo typów komend, oznacza to przekroczenie seam i wymaga zatrzymania pracy.

## Future-facing kontrakt sieciowy

Docelowy multiplayer jest **server-authoritative**. Klient wysyła intencję, a
serwer sam rozstrzyga tożsamość nadawcy, legalność i mutację stanu. Pole
`team_id` w payloadzie nigdy nie jest samodzielnym dowodem uprawnienia.

Przyszły command envelope ma przenosić lub wiązać:

- uwierzytelnioną tożsamość `peer_id` pochodzącą z warstwy transportu;
- serwerową relację `peer_id -> team_id`, której klient nie może dowolnie
  nadpisać;
- `match_instance_id`, aby komenda nie trafiła do innej instancji meczu;
- `session_epoch`, aby odrzucać spóźnione komendy z poprzedniej sesji, restartu
  lub rewanżu;
- monotoniczny `sequence` per peer/sesja do wykrywania duplikatów i nielegalnej
  kolejności;
- typowany payload intencji, np. jeden z obecnych kontraktów przedmiotów.

Przyszła bramka serwera najpierw mapuje uwierzytelnionego peera na drużynę,
sprawdza `match_instance_id`, `session_epoch` i `sequence`, a dopiero potem
przekazuje payload do logiki domenowej. Obecny guard lokalny jest małym
odpowiednikiem kontroli własności, nie zalążkiem transportu ani powodem do
tworzenia abstrakcyjnego gatewaya w G.1.1.

G.1.1 nie ustala formatu binarnego, modelu RPC, biblioteki sieciowej,
host-migration, resendów, potwierdzeń ani synchronizacji symulacji. Te decyzje
powstaną dopiero w osobnym przyroście multiplayera.

## Testy punktowe

### Nowy `TestId`

- `match_action_router_authorization` —
  `tests/test_match_action_router_authorization.gd`, dopisany do
  `tests/test_manifest.json`.

Test korzysta z rzeczywistego `GameRoot`, aktywnego `Match` i sygnałów
`MatchHud`, aby przejść przez produkcyjny `MatchActionRouter`, zamiast wołać
serwisy bezpośrednio.

Dla każdej z czterech intencji test wykonuje trzy przypadki negatywne
(obca aktywna drużyna, pusty/null, nieistniejący identyfikator) i jedną kontrolę
pozytywną własnej drużyny. Przed i po odrzuceniu porównuje stan człowieka oraz
obcej drużyny zgodnie z niezmiennikami powyżej.

### Skupiona regresja

Implementer uruchamia dokładnie:

```text
match_action_router_authorization,
base_shop_transactions,
base_shop_consumables,
base_shop_snapshot_ui,
game_root_match_lifecycle
```

- `base_shop_transactions` chroni legalne zakupy, sprzedaż i przenoszenie;
- `base_shop_consumables` chroni legalne użycie, ładunki, cooldowny i efekty;
- `base_shop_snapshot_ui` chroni typowane intencje paneli i kontrakt slotów;
- `game_root_match_lifecycle` chroni utworzenie routera i zmianę instancji meczu.

Po zielonych testach punktowych pełna regresja pozostaje bramką użytkownika.

## Kryteria akceptacji

- Wszystkie cztery handlery używają jednego wspólnego guardu własności
  `team_id`; nie pozostaje osobny wyjątek tylko dla `inventory_move`.
- Komenda obcej aktywnej drużyny nie dociera do serwisu i nie mutuje ani obcej,
  ani ludzkiej drużyny.
- Pusta/null oraz nieistniejąca tożsamość są bezpiecznie odrzucane bez
  dereferencji i bez mutacji.
- Zakup nie zmienia walletu, zapasu, ekwipunku ani action cooldownu.
- Sprzedaż nie zmienia walletu, ekwipunku, statystyk ani action cooldownu.
- Użycie nie zużywa ładunku, nie uruchamia cooldownu, nie stosuje efektu i nie
  kolejkuje prezentacji.
- Przeniesienie nie zmienia kolejności ani zawartości slotów.
- Odrzucona intencja pokazuje właściwy rodzinny wynik `TEAM_INACTIVE`, bez
  domenowego sygnału sukcesu i bez unieważnienia snapshotu.
- Legalne intencje własnej drużyny nadal przechodzą przez dotychczasowe serwisy
  i zachowują obecne wyniki oraz skutki.
- Boty zachowują obecne legalne ścieżki transakcji i użycia przedmiotów.
- Nie zmieniono `match.gd`, `MatchHud`, paneli HUD, serwisów domenowych,
  snapshotów ani kontraktów komend.
- Nowy test i cztery istniejące testy skupione są zielone; pełna regresja nie
  traci żadnego scenariusza.

## Zbiorcza bramka ręczna G.1

G.1.1 nie wprowadza nowego widocznego zachowania, dlatego użytkownik świadomie
odracza ręczny test do końca agregatu G.1. Zbiorczy smoke F5 ma objąć:

**menu główne → przygotowanie → start → legalny zakup → sprzedaż → użycie
przedmiotu → przeniesienie między slotami → mecz → wynik → rewanż → powrót**.

Należy potwierdzić niezmienione legalne zachowanie czterech akcji, brak nowych
błędów runtime i zachowanie świeżej tożsamości drużyny po rewanżu.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

- uruchamia wskazane testy punktowe;
- przekazuje użytkownikowi pełną regresję oraz ręczny F5 jako odroczone bramki
  agregatu G.1;
- aktualizuje `docs/GAME.md` o wdrożoną granicę autoryzacji;
- zmienia status wyłącznie G.1.1 na `UKOŃCZONY`;
- archiwizuje ten kontrakt do `docs/spec/archive/`;
- nie zmienia statusu G.1.2 bez osobnego polecenia.

