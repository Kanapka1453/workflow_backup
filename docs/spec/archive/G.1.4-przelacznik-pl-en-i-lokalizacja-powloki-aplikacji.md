# G.1.4 — Przełącznik PL/EN i lokalizacja powłoki aplikacji

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.3 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. G.1.5 pozostaje `ZABLOKOWANY` do ukończenia G.1.4.

## Cel

Użytkownik może w dowolnym momencie przełączyć język lokalnej powłoki aplikacji
między polskim i angielskim. Zmiana jest natychmiast widoczna, nie wymaga
restartu ani odtworzenia ekranu i jest zapamiętywana między uruchomieniami.

G.1.4 obejmuje menu główne, opcje, aplikacyjne menu sesji `Esc`, przygotowanie
meczu wraz z katalogiem i podglądem bohaterów, potwierdzenia, wynik oraz
komunikaty powłoki. Język pozostaje wyłącznie lokalną preferencją prezentacji:
nie uczestniczy w konfiguracji ani symulacji meczu.

## Zależności i niezmienniki

- G.1.3 jest `UKOŃCZONY`; natywne katalogi PO `pl`/`en`, `UiText` i granica
  danych sklepu są istniejącym fundamentem i nie są zastępowane.
- Przyrost nie zmienia gameplayu, liczb, ekonomii, tempa, zdolności, botów ani
  uczciwości, dlatego nie wymaga werdyktu `balance_analyst`.
- Dokładnie dwa obsługiwane locale to stabilne kody `pl` i `en`. Domyślne
  locale to `pl`, aby świeża instalacja i starszy plik ustawień zachowały język
  obecnego buildu.
- Locale może istnieć wyłącznie w `LocalUserSettings`, `TranslationServer`
  i lokalnej warstwie prezentacji. Nie może stać się polem, parametrem, cache
  key ani wartością serializowaną w `Match`, `MatchSetup`, konfiguracji
  uczestników, `TeamRuntimeState`, snapshotach, komendach, wynikach komend,
  nagraniach, seedzie, strumieniach `MatchRngService` ani przyszłym kontrakcie
  sieciowym.
- `team_id`, `hero_id`, `ability_id`, `value_id`, sloty Q/W/E/R oraz kody
  walidacji pozostają stabilnymi identyfikatorami niezależnymi od języka.
  Przełączenie locale nie zastępuje ich tekstem i nie zmienia ich wartości.
- Zmiana locale nie unieważnia ani nie przebudowuje snapshotu, nie tworzy nowego
  meczu i nie mutuje draftu przygotowania, uczestników, wybranego bohatera,
  pauzy, seedów, zegarów, portfela, rozwoju, ekwipunku, cooldownów ani planów
  botów.

## Zakres IN

### Preferencja locale w `LocalUserSettings`

`scripts/application/local_user_settings.gd` rozszerza obecny
`user://settings.cfg` o jeden kontrakt prezentacyjny:

- `DEFAULT_LOCALE: StringName = &"pl"`;
- `SUPPORTED_LOCALES: Array[StringName] = [&"pl", &"en"]`;
- klucz `locale` w osobnej sekcji `localization`;
- `get_locale()`, `set_locale(locale)` i `is_supported_locale(locale)`.

`load_settings()` przed odczytem przywraca `pl`, a następnie przyjmuje wyłącznie
dokładne `pl` albo `en`. Brak pliku, starszy plik bez klucza, pusty wpis,
nieprawidłowy typ oraz wartość spoza listy dają bezpieczny fallback `pl`.
`set_locale()` odrzuca wartość nieobsługiwaną bez zmiany bieżącej preferencji.
Poprawna zmiana zapisuje locale razem z istniejącymi ustawieniami kamery,
rozdzielczości i fullscreen do tego samego pliku, bez osobnego magazynu.

`GameRoot` pozostaje jedynym właścicielem `LocalUserSettings`:

1. podczas startu ładuje ustawienia i ustawia zapisane locale przez
   `TranslationServer.set_locale()` przed pierwszym odświeżeniem powłoki;
2. przy intencji z dowolnego menu waliduje i zapisuje locale;
3. po udanym zapisie ustawia `TranslationServer`, po czym odświeża tekst
   istniejących widżetów bez zmiany stanu maszyny aplikacji.

### Jeden przełącznik, dwie istniejące drogi do opcji

Istniejący ekran `OptionsScreen` z menu głównego oraz podmenu opcji w
`HudPauseMenu` otrzymują ten sam wybór języka. Kontrolka:

- pokazuje dwie lokalizowane etykiety języków, ale w metadata przechowuje
  wyłącznie `StringName` `pl` / `en`;
- zaznacza bieżącą wartość z `LocalUserSettings`;
- emituje typowaną intencję `locale_requested(locale: StringName)`;
- stosuje zmianę natychmiast po wyborze, niezależnie od przycisku stosującego
  rozdzielczość;
- po odświeżeniu zachowuje wybrane locale, otwarte podmenu i legalny fokus.

Obie drogi trafiają do tego samego handlera `GameRoot` i tego samego pliku
ustawień. `MatchHud` może jedynie przekazać sygnał z `HudPauseMenu` oraz
delegować odświeżenie aplikacyjnej części menu; nie przechowuje locale i nie
otrzymuje logiki tłumaczenia.

### Natychmiastowe odświeżanie powłoki

Każdy właściciel tekstu powłoki ma jawne, idempotentne
`refresh_localized_text()`, które czyta bieżące locale wyłącznie pośrednio przez
`UiText`/`TranslationServer`. Dotyczy to:

- `MainMenuScreen` i jego modala wyjścia;
- `OptionsScreen`;
- `MatchSetupScreen`, istniejących kart `TeamSelectionCard` i
  `HeroSelectionCard` oraz `HeroPreviewPanel`;
- `ConfirmationModal`;
- `MatchResultOverlay`;
- aplikacyjnego `HudPauseMenu`: głównej listy, opcji oraz trzech potwierdzeń.

Odświeżenie obejmuje teksty, tooltipy, wpisy `OptionButton`, aktualny status,
otwarte pytanie potwierdzające i wszystkie teksty dynamiczne. Nie wolno
rozwiązać go przez przeładowanie sceny, ponowne `configure()` draftu,
rekonstrukcję `GameRoot`/`Match` albo restart aplikacji.

Widżet zachowuje przy odświeżeniu stan niezależny od języka: visibility,
otwarty ekran/podmenu/modal, fokus, zaznaczenie kontrolki, wybraną drużynę
i bohatera, podglądany wpis, stan pauzy oraz dane wyniku. Jeśli wynik jest
widoczny, `MatchResultOverlay` przechowuje wyłącznie ostatnie maszynowe dane
potrzebne do ponownego formatowania i renderuje je w nowym locale.

### Semantyczne klucze PO i presenter powłoki

`res://localization/ui.pl.po` i `res://localization/ui.en.po` otrzymują wspólny,
kompletny zestaw kluczy powłoki. Obowiązują zasady G.1.3:

- `msgid` to angielskie klucze semantyczne, np. `main_menu.single_player`,
  `options.language`, `setup.hero.selected` i `result.victory`, nigdy polski
  tekst ani całe zdanie widoczne;
- tekst istnieje wyłącznie w `msgstr`, a oba katalogi mają te same klucze;
- tekst dynamiczny używa named placeholders, np. `%(team)s`, `%(time)s`,
  `%(level)d` i `%(count)d`; plurale używają natywnego kontraktu `UiText`;
- brak mapowania lub tłumaczenia pokazuje surowy klucz diagnostyczny z ID lub
  kodem, nie polski fallback.

Mały, bezstanowy `ApplicationShellTextPresenter` w `scripts/ui/` jest jedynym
właścicielem mapowania danych domenowych używanych przez powłokę:

- `team_id` → `team.<id>.name`;
- `hero_id` → `hero.<id>.name`;
- `ability_id` → klucze nazwy, opisu, target mode, legalnych celów,
  przygotowania i anulowania;
- `ability_id` + `value_id` → etykieta wartości podglądu;
- enum głównego atrybutu, profilu ataku, kategorii encji i jednostki wartości
  podglądu → klucz prezentacyjny;
- `MatchSetupValidationResult.Code`, `HeroCatalogValidationResult.Code` i
  `TeamCatalogValidationResult.Code` → komunikat powłoki.

Presenter generuje klucze z istniejących stabilnych ID albo mapuje enum/kod;
nie czyta `Match`, nie przechowuje locale i nie mutuje definicji. Statyczne
etykiety widżetów mogą wołać `UiText` bezpośrednio.

### Pełna powłoka poza właściwym HUD-em meczu

Lokalizowane są wszystkie player-facing teksty i tooltipy w następujących
obszarach:

- menu główne: Single Player, nieaktywny Multiplayer/Wkrótce, Opcje, Wyjdź
  i potwierdzenie wyjścia;
- obie prezentacje opcji: język, kamera, fullscreen, rozdzielczość, stan
  zastosowania i nawigacja;
- całe aplikacyjne menu sesji `Esc`: główna lista, stan pauzy, opcje,
  restart, powrót do lobby/menu i ich potwierdzenia;
- ekran przygotowania: nagłówki, instrukcje, status, błędy i kontrolki;
- cztery karty drużyn z nazwami wyprowadzonymi z `team_id`;
- karty i pełny podgląd obu obecnych bohaterów z nazwami wyprowadzonymi
  z `hero_id`, w tym statystyki oraz Q/W/E/R wyprowadzone z `ability_id`,
  `value_id` i danych liczbowych;
- modal `ConfirmationModal`;
- ekran wyniku: remis/zwycięstwo/porażka/wynik obserwatora, nazwa zwycięskiej
  drużyny z `team_id`, czas, eliminacje, diagnostyczne podsumowanie pomiaru
  F4, przyciski i tooltipy;
- błędy aplikacyjnej kompozycji i walidacji pokazywane przez `GameRoot` oraz
  `MatchSetupScreen`.

W powłoce objętej G.1.4 nie może pozostać player-facing polski literał używany
jako działający fallback ani bezpośrednie renderowanie `display_name`,
`description` lub `get_message()`. Istniejące pola i metody mogą pozostać dla
zgodności runtime/testów, lecz powłoka dobiera tekst z ID/kodu dopiero podczas
renderowania. Walidatory nadal zwracają te same stabilne kody i nie poznają
locale.

## Zakres OUT

- Pełny HUD właściwego meczu: górny pasek, status Baz, panele encji, zdolności,
  aktywne efekty, rozwój, produkcja fal, minimapa, dev tools, diagnostyka,
  spectator overlay i teksty świata — G.1.5.
- Gameplayowe komunikaty meczu, command feedback oraz migracja
  `HeroCommandResult.get_message()` / `AbilityCommandResult.get_message()` i
  ich call-site'ów — G.1.5.
- Pozostałe player-facing literały runtime oraz globalna migracja tekstów
  definicji bohaterów, zdolności, drużyn, jednostek i budynków. G.1.4 jedynie
  ignoruje authored tekst tych definicji w powłoce i mapuje ich stabilne ID;
  pełni konsumenci runtime należą do G.1.5.
- Zmiana istniejącego seam sklepu/ekwipunku z G.1.3. Może on naturalnie
  reagować na nowe locale, ale G.1.4 nie rozszerza jego zakresu.
- Locale zależne od systemu operacyjnego, więcej języków, wybór regionu,
  lokalizowane formaty dat/liczb, zmiana fontów lub layoutów na języki spoza
  alfabetu łacińskiego.
- Autoload, własny parser PO, zewnętrzna biblioteka i18n albo nowy magazyn
  ustawień.
- RPC, lobby sieciowe, replikacja, transport, predykcja, rollback albo lockstep.
- Zmiana nazw i wartości stabilnych ID, kodów walidacji, enumów lub semantyki
  istniejących wyników.
- Nowa logika w `match.gd`; logika locale lub rozgrywki w `match_hud.gd`.
- Realizacja G.1.5, G.1.6 albo G.1.7.

## Pliki i kontrakty architektoniczne

Implementacja jest przekrojowa na poziomie widżetów, lecz ma trzy wąskie seamy:

| Obszar | Pliki/kontrakt |
|---|---|
| Preferencja i koordynacja | `scripts/application/local_user_settings.gd`, `scripts/main.gd`: zapis/odczyt, `TranslationServer`, rozesłanie odświeżenia; zero dostępu z `Match` |
| Wspólna prezentacja | istniejący `scripts/ui/ui_text.gd`, nowy `scripts/ui/application_shell_text_presenter.gd`, `localization/ui.pl.po`, `localization/ui.en.po`: klucze, formatowanie i mapowanie ID/kodów |
| Menu główne i opcje | `scripts/ui/main_menu/main_menu_screen.gd`, `scripts/ui/main_menu/options_screen.gd` oraz odpowiadające sceny: intencja locale i lokalne odświeżenie |
| Przygotowanie/katalog | `scripts/ui/pre_match/match_setup_screen.gd`, `team_selection_card.gd`, `hero_selection_card.gd`, `hero_preview_panel.gd` oraz odpowiadające sceny: prezentacja z ID/kodów bez zmiany draftu |
| Modale i wynik | `scripts/ui/confirmation_modal.gd`, `scripts/ui/match_result_overlay.gd`, `scenes/ui/confirmation_modal.tscn`, `scenes/main.tscn`: ponowne formatowanie z maszynowych danych |
| Menu sesji | `scripts/ui/hud_pause_menu.gd`, jego część w `scenes/ui/match_hud.tscn`; `scripts/ui/match_hud.gd` wyłącznie jako cienki most sygnału i delegacji |
| Pokrycie | nowy `tests/test_application_shell_localization.gd`, aktualizacje istniejących testów powłoki i wpis w `tests/test_manifest.json` |

Ryzykiem sprzężenia jest pokusa umieszczenia globalnego tłumacza w `MatchHud`,
przepisania definicji danych lub rozsyłania locale przez runtime. Zamiast tego
`GameRoot` koordynuje lokalną preferencję, presenter mapuje stabilne dane, a
każdy widżet odświeża wyłącznie własne teksty. Potrzeba edycji `Match`,
`TeamRuntimeState`, snapshotu, command stream, RNG lub zasobu gameplayowego
oznacza przekroczenie zakresu i zatrzymanie pracy.

## Testy punktowe

Nowy `TestId` `application_shell_localization`, dopisany do
`tests/test_manifest.json`, sprawdza co najmniej:

- brak pliku i starszy plik bez locale dają `pl`;
- zapis `en` przeżywa ponowne utworzenie `LocalUserSettings` i `GameRoot`;
- pusta, błędnego typu i nieobsługiwana wartość dają fallback `pl`, a
  `set_locale()` odrzuca ją bez mutacji poprawnej preferencji;
- wybór PL/EN istnieje w opcjach menu głównego i menu sesji oraz używa metadata
  `pl`/`en`;
- zmiana `pl → en → pl` na już otwartym ekranie natychmiast zmienia jego
  widoczne teksty, tooltipy i dynamiczne etykiety bez wymiany instancji;
- po zmianie locale kolejne wejście do przygotowania i wyniku renderuje cały
  zakres w nowym języku;
- otwarte przygotowanie zachowuje wybrane/podglądane `team_id` i `hero_id`,
  stan Start oraz fokus;
- zmiana z opcji menu sesji podczas pauzy zachowuje tę samą instancję `Match`,
  stan `GameRoot`, pauzę, zatwierdzony setup, master seed i maszynowe dane
  snapshotu;
- wynik, karty drużyn i katalog bohaterów wyprowadzają tekst z ID; nieznane ID
  lub kod pokazują surowy klucz diagnostyczny;
- test zawsze przywraca zastane locale i usuwa izolowany plik ustawień także na
  ścieżce błędu.

Aktualizowane pokrycie:

- `localization_foundation` — wspólne PO/`UiText` oraz brak locale w danych;
- `main_menu_navigation` — przełącznik w głównych Opcjach, trwałość i pętla
  menu → przygotowanie → wynik → menu;
- `pause_menu` — przełącznik w sesyjnych Opcjach, stan podmenu/pauzy i wspólny
  zapis ustawień;
- `hud_accessibility` — nowa kontrolka w legalnym łańcuchu fokusu menu sesji;
- `match_setup_screen`, `match_setup_layout`, `hero_catalog_preview` — pełny
  katalog PL/EN bez zmiany ID, wyboru i layoutu;
- `match_setup_validation` — kody walidacji pozostają stabilne i niezależne od
  prezentowanego tekstu;
- `game_root_match_lifecycle` — wynik i przejścia stanu bez zmian.

Implementer uruchamia dokładnie:

```text
application_shell_localization,
localization_foundation,
main_menu_navigation,
pause_menu,
hud_accessibility,
match_setup_screen,
match_setup_layout,
match_setup_validation,
hero_catalog_preview,
game_root_match_lifecycle
```

Po zielonych testach punktowych pełna regresja headless i smoke F5 wykonuje
użytkownik.

## Kryteria akceptacji

- Świeży lub starszy build startuje po polsku; poprawne `pl`/`en` trwają w
  `user://settings.cfg`, a błędna wartość bezpiecznie wraca do `pl`.
- Główne i sesyjne Opcje pokazują ten sam wybór PL/EN, zapisują go w jednym
  `LocalUserSettings` i natychmiast stosują przez `TranslationServer`.
- `pl → en → pl` działa na już otwartym ekranie bez restartu, przeładowania
  sceny, utraty fokusu albo zmiany stanu kontrolki.
- Menu główne, obie prezentacje opcji, całe menu sesji z potwierdzeniami,
  przygotowanie/katalog/podgląd bohaterów, modal, wynik i komunikaty powłoki są
  kompletne po polsku i angielsku, łącznie z tooltipami i tekstami dynamicznymi.
- Powłoka używa kluczy semantycznych PO i named placeholders; katalogi PL/EN
  mają zgodny zestaw kluczy i niepuste tłumaczenia.
- Drużyny, bohaterowie, zdolności, wartości podglądu i błędy są prezentowane
  z `team_id`, `hero_id`, `ability_id`, `value_id` i kodów walidacji. Nieznana
  wartość daje surowy klucz diagnostyczny.
- Zmiana locale nie zmienia `GameRoot.State`, instancji meczu, pauzy, setupu,
  seedów, RNG, nie resetuje zegara symulacji oraz nie mutuje snapshotów, komend,
  ekonomii, cooldownów ani zachowania botów.
- Locale nie pojawia się w `Match`, `TeamRuntimeState`, snapshotach, command
  stream, RNG/seed ani kontrakcie sieciowym.
- `match.gd` pozostaje bez zmian; `match_hud.gd` zawiera co najwyżej cienki
  most sygnału/delegacji do `HudPauseMenu`.
- Właściwy HUD meczu, gameplayowe komunikaty i pozostałe literały runtime
  pozostają jawnie do G.1.5.
- Dziesięć wskazanych testów punktowych jest zielonych bez osłabienia
  istniejącego pokrycia.

## Ręczny smoke F5

Użytkownik uruchamia `main.tscn` ze świeżym lub starszym plikiem ustawień
i potwierdza start po polsku. Następnie przechodzi:

**menu główne → Opcje → PL → EN → PL na tym samym otwartym ekranie → EN →
menu główne → przygotowanie → wybór/podgląd obu bohaterów → start → `Esc` →
Pauza → Opcje → PL → anulowanie i potwierdzenie modala → mecz → wynik →
Zagraj ponownie → wynik → Powrót do menu**.

Należy potwierdzić natychmiastową zmianę wszystkich tekstów powłoki i tooltipów,
brak surowych kluczy dla znanych danych, zachowanie wyborów i stanu pauzy,
brak restartu/zmiany przebiegu meczu oraz brak błędów runtime. Po pozostawieniu
`en` użytkownik uruchamia aplikację ponownie i potwierdza angielski start;
następnie może przywrócić `pl`.

Pełny HUD meczu i gameplayowe komunikaty mogą nadal zawierać polskie literały —
ich kompletna migracja jest kryterium G.1.5, nie błędem G.1.4.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

- uruchamia wskazane testy punktowe;
- przekazuje użytkownikowi pełną regresję headless i ręczny F5;
- aktualizuje `docs/GAME.md`;
- zmienia status wyłącznie G.1.4 na `UKOŃCZONY`;
- archiwizuje ten spec do `docs/spec/archive/`;
- pozostawia G.1.5 jako `ZABLOKOWANY`.
