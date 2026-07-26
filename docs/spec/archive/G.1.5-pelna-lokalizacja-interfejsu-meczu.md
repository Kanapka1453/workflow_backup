# G.1.5 — Pełna lokalizacja interfejsu meczu

> Kontrakt deweloperski JEDNEGO podprzyrostu („jak”). Roadmapa:
> `docs/ROADMAP.md` (checkpoint G.1). Opis wdrożonego stanu:
> `docs/GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** G.1.4 jest `UKOŃCZONY`, więc warunek wejścia
> jest spełniony. G.1.6 pozostaje `ZABLOKOWANY` do osobnej promocji.

## Cel

Cały interfejs aktywnego meczu jest dostępny po polsku i angielsku. Zmiana
locale podczas trwającego meczu natychmiast odświeża tekst już widoczny,
dynamiczny, oczekujący w kolejce oraz tekst prezentowany w świecie, bez
restartu, ponownego otwierania panelu i bez zmiany stanu symulacji.

G.1.5 domyka granicę rozpoczętą w G.1.3 i G.1.4: runtime przekazuje do UI
stabilne kody, identyfikatory, enumy i liczby, a gotowe zdania powstają dopiero
w presenterach. Żaden wynik komendy, snapshot ani sygnał runtime nie przenosi
tekstu zależnego od języka.

## Zależności, warunki wejścia i niezmienniki

- G.1.4 jest `UKOŃCZONY`. Istniejący wybór `pl` / `en`,
  `LocalUserSettings`, `TranslationServer`, `UiText`, natywne katalogi PO,
  `ApplicationShellTextPresenter` oraz seam `ShopTextPresenter` są
  fundamentem i nie są zastępowane.
- Przyrost nie zmienia gameplayu, liczb, ekonomii, tempa, zdolności, botów ani
  uczciwości, dlatego nie wymaga werdyktu `balance_analyst`.
- Jedynymi obsługiwanymi locale pozostają `pl` i `en`, z domyślnym `pl`.
- Locale może istnieć wyłącznie w `LocalUserSettings`, `TranslationServer`
  i lokalnej warstwie prezentacji. Nie jest polem, parametrem, zależnością,
  cache key ani wartością serializowaną w `Match`, aktorach, snapshotach,
  wynikach i strumieniu komend, nagraniach, seedzie, RNG ani przyszłym
  kontrakcie sieciowym.
- `team_id`, `hero_id`, `ability_id`, `item_id`, `unit_type_id`, identyfikatory
  budowli, wież i efektów, lane ID, sloty Q/W/E/R, kody wyników oraz przyczyny
  walidacji pozostają stabilnymi danymi niezależnymi od języka.
- Zmiana locale nie przebudowuje snapshotu ani modelu meczu i nie mutuje
  selekcji, aktywnego celu, kolejności komunikatów, czasu ich ekspozycji,
  cooldownów, efektów, pauzy, fokusu, portfela, ekwipunku, rozwoju, fal,
  perspektywy obserwatora, planów botów ani wyniku meczu.
- Istniejące pola autorskie `display_name` i `description` mogą pozostać
  wyłącznie jako kompatybilność danych lub diagnostyka. Po G.1.5 żaden
  player-facing sink HUD-u ani tekstu świata nie renderuje ich bezpośrednio.
- Nie dodajemy logiki do hotspotów `match.gd` ani `match_hud.gd`.
  `MatchHud` może wyłącznie przekazać maszynowy payload i delegować prezentację
  lub odświeżenie do małych presenterów/paneli.

## Zakres IN

### Pełny inwentarz tekstu aktywnego meczu

Lokalizacji podlega każdy player-facing tekst dostępny od utworzenia
`match_hud.tscn` do końca meczu, także tekst początkowo ukryty, tooltipy,
dialogi potwierdzające i wartości pojawiające się dopiero w szczególnym stanie.
Zakres obejmuje co najmniej:

- górny pasek, stan wszystkich drużyn i baz, zegar, zasoby, rozwój oraz statusy
  eliminacji;
- panel wskazanej encji, panel kontekstu, tożsamość, statystyki walki,
  pancerz, modyfikatory, lane i przyczyny niedostępności;
- pasek Q/W/E/R: nazwy, opisy, legalne cele, koszty, cooldowny, poziomy,
  upgrade'y, dostępność i wszystkie wyniki użycia;
- aktywne efekty: nazwy, opisy, źródła, grupy, stosy, czas, tarcze, spowolnienia,
  unieruchomienia i premie;
- istniejący seam sklepu i ekwipunku z G.1.3, komunikaty kupna/sprzedaży,
  ograniczenia slotów oraz dialogi sprzedaży;
- rozwój drużyny, produkcję fal, skład armii, paletę jednostek, okna super
  jednostek i wszystkie wyniki zakupów;
- minimapę, jej tooltipy i legendę, status obserwatora, fog of war,
  perspektywę drużyny i tryb omniscient;
- menu sesji, komunikaty meczu, ostrzeżenia, podpowiedzi sterowania,
  feedback komend i przedmiotów oraz informacje o celowaniu;
- menu deweloperskie i diagnostykę: tłumaczone są etykiety, przyciski,
  objaśnienia i znane przyczyny; techniczne wartości takie jak seed, ID,
  enum, kod lub liczba pozostają danymi maszynowymi;
- tekst świata, w tym nazwy bohaterów i encji, stan śmierci, regenerację,
  tarcze i inne tekstowe efekty nad aktorami lub budowlami;
- player-facing nazwy i opisy drużyn, bohaterów, zdolności, jednostek,
  baz, inhibitorów, sklepów, wież i ich poziomów oraz efektów.

Wartości wyłącznie symboliczne lub liczbowe, na przykład Q/W/E/R, licznik
cooldownu albo kwota, nie wymagają dwóch różnych tłumaczeń, ale ich otaczający
tekst i tooltip zawsze pochodzą z katalogu. Początkowe wartości zapisane
w `.tscn` muszą być puste, nielingwistyczne albo zastąpione przed pierwszą
widoczną klatką; użytkownik nie może zobaczyć polskiego placeholdera w `en`
ani semantycznego klucza katalogu.

### Stabilne identyfikatory zamiast autorskich zdań

Warstwa prezentacji mapuje stabilne ID na klucze PO. Obejmuje to pełny katalog
aktualnego buildu i każdy typ widoczny w HUD-zie lub świecie:

- `team_id` i `hero_id`;
- `ability_id`, `item_id`, slot i poziom;
- `unit_type_id` oraz osobne identyfikatory rodzaju encji wspierającej;
- identyfikator bazy, inhibitora, sklepu, wieży i poziomu wieży;
- `effect_id`, identyfikator grupy efektu i stabilny identyfikator źródła;
- lane ID, rodzaj celu, rodzaj perspektywy i przyczyna niedostępności.

Jeżeli obecny snapshot lub view model nie niesie identyfikatora potrzebnego
do prezentacji, otrzymuje wyłącznie brakujące ID/enum/liczbę albo mały,
typowany deskryptor tożsamości. Nie otrzymuje gotowej nazwy, opisu,
`UiText`, locale ani funkcji tłumaczącej. HUD nie sięga do aktora po
`get_display_name()` i nie odczytuje `display_name` / `description` z zasobu,
aby ominąć ten kontrakt.

Znane ID mają jawne pokrycie w presenterze i obu katalogach. Nieznane ID albo
kod nie powodują pustego pola ani polskiego fallbacku: UI pokazuje surowy,
diagnostyczny klucz z odpowiednią przestrzenią nazw. Taki fallback jest
dozwolony wyłącznie dla rzeczywiście nieznanego wejścia i ma osobny test;
żaden znany stan produkcyjny nie może wyświetlić surowego klucza.

### Granica wyników i feedbacku komend

`HeroCommandResult` i `AbilityCommandResult` stają się kontraktami
maszynowymi:

- przechowują kod wyniku oraz, gdy jest potrzebna dokładniejsza informacja,
  stabilny kod przyczyny i typowany kontekst;
- nie przechowują `_message`, nie przyjmują gotowego zdania w `accepted()`
  ani `rejected()` i nie udostępniają `get_message()`;
- wszystkie call-site'y w bohaterze, walidatorach, botach, serwisie komend
  i testach migrują na kod oraz kontekst; bot nadal podejmuje decyzję po kodzie;
- szczegółowe odrzucenia, na przykład pełne zdrowie celu, niedozwolony typ
  budowli, brak many albo nielegalny zasięg, zachowują rozróżnienie przez
  stabilny `reason_code`, a nie przez wariant polskiego zdania.

Player-facing zdarzenie ma jeden maszynowy kontrakt `MatchFeedbackPayload`
(nazwa może zostać dopasowana do istniejącego nazewnictwa, ale semantyka jest
obowiązkowa):

- `feedback_code: StringName`;
- semantyczny `tone` / severity niezależny od locale;
- mały, typowany kontekst odpowiedni dla zdarzenia, z polami takimi jak
  `team_id`, `hero_id`, `ability_id`, slot, deskryptor celu, `reason_code`
  i wartości liczbowe.

Kontekst nie jest swobodnym workiem gotowych `String` ani słownikiem
pozwalającym przemycić zdanie. Dopuszczalne są małe klasy kontekstu lub
typowane deskryptory z nazwanymi polami. Wszystkie ich wartości językowe są
stabilnymi ID/kodami; presenter dopiero przy renderowaniu zamienia je na
nazwane placeholdery.

Granica sygnałów i call-site'ów jest następująca:

1. `BattlefieldCommandService` emituje
   `command_feedback_requested(payload)`, a nie `(text, tone)`.
2. `BattlefieldSelectionController` przechowuje bieżący payload i jego termin
   ważności, a nie gotowy tekst.
3. `MatchHudViewModel` udostępnia payload, aktywność i dane czasowe, ale nie
   `command_feedback_text`.
4. `MatchHud` deleguje payload do dedykowanego presentera tekstu meczu.
5. Dopiero presenter wywołuje `UiText.text()`, `UiText.format()` lub
   `UiText.plural()` i zwraca tekst kontrolce.

Ta sama zasada obejmuje `AbilityAvailability`, przyczyny invulnerability,
status omniscient, feedback ulepszeń, fal, itemów i akcji deweloperskich.
Metody runtime typu `get_omniscience_indicator_text()` lub player-facing
`get_invulnerability_reason()` są zastępowane kodem/enumem i kontekstem.
`UiText` nie trafia do `scripts/match/`, `scripts/actors/`, snapshotów ani
wyników.

### Rerenderowalne komunikaty przejściowe

Wiadomości o awansie, śmierci i odrodzeniu bohatera, ataku na bazę, zniszczeniu
lub odrodzeniu inhibitora, eliminacji drużyny, wyniku komendy, zakupie,
sprzedaży i każdej innej przejściowej informacji są przechowywane jako
`feedback_code + typed context + tone`, nie jako gotowe zdanie.

`HudMessageQueue`:

- przyjmuje maszynowy payload;
- przechowuje osobno payload aktualnie wyświetlany oraz payloady oczekujące;
- renderuje tekst dopiero w chwili pokazania;
- na zmianę locale ponownie renderuje aktualny payload, a oczekujące pozostawia
  w kolejce jako dane i pokaże już w nowym języku;
- nie resetuje bieżącego czasu ekspozycji, przerwy, kolejności FIFO, tonu,
  widoczności ani pauzy.

Feedback komendy widoczny przy celowaniu działa analogicznie: zmiana locale
przed upływem jego terminu ponownie renderuje ten sam payload i nie przedłuża
czasu ważności. W kolejce i kontrolerze nie może pozostać cache finalnego
tekstu, który przeżywa zmianę języka.

### Presentery i odświeżenie aktywnego meczu

Powstaje mały `MatchHudTextPresenter` albo zestaw wąskich presenterów
o równoważnej odpowiedzialności. Mogą współdzielić mapowanie ID już istniejące
w `ApplicationShellTextPresenter` i `ShopTextPresenter`; nie wolno tworzyć
rozbieżnych słowników dla tej samej drużyny, postaci, zdolności lub itemu.
Jeżeli współdzielenie wymaga ekstrakcji, powstaje mały presenter katalogu
tożsamości, nie nowa fasada w `Match` lub `MatchConfig`.

Istniejąca ścieżka zmiany locale w `GameRoot` wywołuje również cienkie
`MatchHud.refresh_localized_text()`. Metoda nie składa zdań i nie odpytuje
symulacji o lokalizowany tekst. Deleguje do paneli, presenterów, kolejki,
tooltipów i warstwy tekstu świata.

Każdy panel przechowuje ostatni maszynowy model potrzebny do ponownej
prezentacji. Bezpośrednia reakcja na zmianę locale:

- używa tego samego aktualnego snapshotu/view modelu, bez wywołania budowy
  nowego snapshotu;
- odświeża tekst statyczny i dynamiczny już widocznych kontrolek;
- zapewnia nowy język przy późniejszym otwarciu panelu ukrytego;
- zachowuje wybór, scroll, fokus, otwarte okno, aktywny tooltip i wszystkie
  wartości oraz timery gameplay.

Tekst świata jest renderowany przez mały komponent/presenter warstwy
prezentacji, który jest właścicielem `Label3D` lub kontrolki efektu. Aktor
udostępnia wyłącznie stabilną tożsamość i stan; jego API nie przyjmuje, nie
zwraca i nie przechowuje gotowego zdania. Komponent może być dzieckiem sceny
aktora, ale pozostaje wydzieloną prezentacją i tylko on zna `UiText`.
Zmiana języka odświeża istniejących żywych i martwych aktorów oraz budowle bez
ich ponownego tworzenia.

### Katalog PO i zasady formatowania

Nowe klucze są semantyczne, na przykład w przestrzeniach
`match.hud.*`, `match.feedback.*`, `content.unit.*`,
`content.structure.*` i `content.effect.*`. `msgid`:

- nie jest zdaniem źródłowym i nie zawiera tekstu PL/EN;
- ma identyczny zbiór w `pl.po` i `en.po`;
- ma niepuste tłumaczenie w obu katalogach;
- używa wyłącznie nazwanych placeholderów, nigdy argumentów pozycyjnych;
- zachowuje identyczne nazwy i typy placeholderów w obu językach;
- używa `UiText.plural()` i poprawnych form PO wszędzie, gdzie liczba zmienia
  formę rzeczownika.

Presenter odpowiada za przygotowanie lokalizowanych wartości zagnieżdżonych,
na przykład nazwy drużyny lub zdolności, zanim wstawi je do nadrzędnego
zdania. Runtime nigdy nie formatuje części player-facing komunikatu.

### Automatyczna bramka audytu tekstu

Nowy przekrojowy test G.1.5 zawiera dwa uzupełniające audyty.

Audyt źródeł jest sink-aware. Przegląda `scripts/`, `scenes/` i `resources/`
pod kątem tekstu, który może trafić do HUD-u albo `Label3D`, w szczególności:

- właściwości `text`, `tooltip_text`, `dialog_text` i tytuły kontrolek;
- przypisania do player-facing labeli i tooltipów;
- enqueue/show/feedback call-site'y;
- metody nazw, opisów i przyczyn faktycznie konsumowane przez UI.

Bramka odrzuca bezpośredni polski lub angielski tekst językowy w takim sinku,
gotowe zdanie w warstwie runtime oraz surowy znany klucz semantyczny użyty
zamiast `UiText`. Nie jest bezmyślnym skanem znaków diakrytycznych: komentarze,
doc comments, komunikaty `push_error`/`print`, treść asercji testowej i
techniczne walidatory bez player-facing call-site'u nie są błędami. Każdy
wyjątek ma być wąski, jawny i uzasadniony; nie wolno dodać ogólnego allowlistu
pliku lub katalogu.

Audyt runtime tworzy rzeczywisty HUD oraz reprezentatywne encje świata w `pl`
i `en`, przechodzi po player-facing kontrolkach i sprawdza także stany
dynamiczne. Dla wszystkich znanych danych produkcyjnych odrzuca:

- polski tekst w locale `en`;
- surowy zarejestrowany `msgid` albo wyglądający jak brakujące tłumaczenie
  klucz semantyczny;
- tekst z autorskiego `display_name` / `description`, który ominął presenter.

Opaque machine ID widoczny jako wartość diagnostyczna nie jest brakującym
tłumaczeniem. Osobny przypadek z syntetycznym nieznanym ID potwierdza
zamierzony surowy fallback diagnostyczny.

Integralność PO jest bramką automatyczną: dokładna równość zbiorów `msgid`,
brak pustych wpisów, poprawne liczby form mnogich, zgodność nazw i typów
placeholderów oraz zakaz pozycyjnych placeholderów i zdań źródłowych jako
kluczy.

## Zakres OUT

- nowe języki poza `pl` i `en`, wybór regionalny i automatyczna detekcja języka;
- autorski katalog ikon z G.1.6 oraz ikonowe sloty i tooltipy z G.1.7;
- encyklopedia, tutorial, napisy dialogowe, dubbing i lokalizacja assetów
  dźwiękowych lub graficznych;
- zmiana działania komend, walidacji, zdolności, efektów, botów, ekonomii,
  fal, fog of war lub spectator mode;
- tłumaczenie logów technicznych, komentarzy, nazw plików, identyfikatorów,
  kodów GDScript i treści komunikatów test runnera;
- migracja albo usunięcie wszystkich kompatybilnościowych pól
  `display_name` / `description`, o ile żaden player-facing sink już ich nie
  czyta;
- locale w runtime, snapshotach, nagraniach, komendach albo kontrakcie
  sieciowym;
- ogólny refaktor `match.gd`, `match_hud.gd` lub paneli niezwiązany bezpośrednio
  z granicą lokalizacji.

## Pliki, seamy i ryzyko sprzężenia

Przyrost jest świadomie przekrojowy, bo usuwa tekst z wielu istniejących
paneli. Nie usprawiedliwia to centralizacji w hotspotach.

- `MatchHud` pozostaje routerem: odbiera intencję odświeżenia, przekazuje
  maszynowe dane i deleguje.
- `MatchHudViewModel` oraz snapshoty pozostają data-only; dostają wyłącznie
  brakujące stabilne ID/enumy.
- Małe presentery są jedynymi miejscami mapowania kodów i ID na klucze PO.
- Panele lokalizują wyłącznie własne kontrolki i przechowują ostatnie dane
  maszynowe potrzebne do rerenderu.
- `HudMessageQueue` odpowiada za cykl życia payloadów, nie za reguły gameplay.
- Komponent tekstu świata jest prezentacją i nie przenosi locale do aktorów.
- Nowa informacja dla HUD-u płynie przez istniejący snapshot/sygnał lub mały
  deskryptor, nigdy przez nową metodę-fasadę w `match.gd`.

Największe ryzyka sprzężenia to: ponowne użycie autorskich `display_name`,
zachowanie gotowego tekstu w kolejce, brak tożsamości jednostki w snapshocie,
duplikacja mapowań między shell/shop/match oraz składanie wiadomości w
`match_hud.gd`. Implementacja ma usuwać te ryzyka punktowo; nie tworzy
uniwersalnego systemu tekstowego „na zapas”.

## Testy punktowe

Agent dev uruchamia dokładnie poniższy zestaw istniejących i nowego testu,
aktualizując stare asercje o polskie zdania na kontrakt kodu/payloadu:

1. `match_hud_localization` — nowy test przekrojowy: audyt źródeł i runtime,
   pełne przełączenie `pl → en → pl` w tym samym meczu, wszystkie główne
   rodziny paneli, świat, znany katalog ID i fallback nieznanego ID.
2. `localization_foundation` — równość katalogów, niepuste wpisy, semantyczne
   `msgid`, pluralizacja i zgodność nazwanych placeholderów.
3. `application_shell_localization` — istniejąca ścieżka wyboru locale
   odświeża aktywny `MatchHud` bez zmiany stanu aplikacji i meczu.
4. `command_feedback` — `HeroCommandResult` / `AbilityCommandResult` są
   code-only, sygnał niesie typowany payload, a aktywny feedback rerenderuje
   się bez przedłużenia terminu.
5. `match_messages` — aktualny i oczekujące payloady zmieniają język bez
   resetu czasu, tonu i FIFO.
6. `hud_target_panel` — tożsamość encji, kontekst i przyczyny pochodzą ze
   stabilnych ID/kodów w obu locale.
7. `combat_stats_presentation` — wszystkie etykiety, lane, typy ataku,
   pancerza i modyfikatory są lokalizowane.
8. `hud_ability_bar` — Q/W/E/R, opisy, legalne cele, dostępność, cooldowny
   i upgrade'y w obu locale.
9. `hud_active_effects` — nazwy, opisy, źródła i dynamiczne wartości efektów
   w obu locale.
10. `wave_production_hud` — produkcja, skład, jednostki i feedback zakupów
    w obu locale.
11. `base_shop_snapshot_ui` — seam sklepu/ekwipunku pozostaje data-only i
    poprawnie reaguje na locale w aktywnym meczu.
12. `fog_ui` — lokalizowane etykiety perspektywy, fog i omniscient bez zdania
    zwracanego przez runtime.
13. `spectator_mode` — tryb `4 CPU` i zmiana obserwowanej drużyny nie
    przywracają starego języka.
14. `developer_tools` — player-facing etykiety, wyniki i diagnostyka są
    lokalizowane, a techniczne ID pozostają surowymi danymi.
15. `hud_layout` — tekst PL i EN mieści się w HUD-zie od 720p do 4K bez
    obcięcia krytycznych etykiet, nachodzenia i zmiany kotwic.

Polecenie punktowe:

```powershell
powershell -Command "& '.\tests\run_all.ps1' -GodotPath 'S:\SteamLibrary\steamapps\common\Godot Engine\godot.windows.opt.tools.64.exe' -TestId match_hud_localization,localization_foundation,application_shell_localization,command_feedback,match_messages,hud_target_panel,combat_stats_presentation,hud_ability_bar,hud_active_effects,wave_production_hud,base_shop_snapshot_ui,fog_ui,spectator_mode,developer_tools,hud_layout"
```

Pełna regresja headless i smoke F5 pozostają krokiem użytkownika po zielonych
testach punktowych.

## Kryteria akceptacji

1. Każdy player-facing tekst aktywnego meczu wymieniony w zakresie IN ma
   tłumaczenie PL i EN oraz przechodzi przez `UiText` w warstwie prezentacji.
2. Zbiory `msgid` obu katalogów są identyczne, wpisy niepuste, placeholdery
   nazwane i zgodne typami, a pluralizacja korzysta z poprawnych form PO.
3. `msgid` są semantycznymi kluczami, nie polskimi ani angielskimi zdaniami.
4. `HeroCommandResult` i `AbilityCommandResult` nie przechowują wiadomości,
   nie przyjmują zdania w factory i nie mają `get_message()`.
5. `BattlefieldCommandService`, selection controller i view model przenoszą
   stabilny kod, tone i typowany kontekst, nigdy gotowy tekst.
6. `HudMessageQueue` przechowuje payload aktualny i oczekujące; zmiana locale
   rerenderuje wiadomość widoczną i nie zmienia FIFO, tonu ani timerów.
7. Widoczny feedback komendy zmienia język z tego samego payloadu i zachowuje
   pierwotny termin ważności.
8. Zmiana locale w trwającym meczu natychmiast odświeża statyczne i dynamiczne
   kontrolki z ostatniego modelu bez ponownej budowy snapshotu i bez mutacji
   stanu.
9. Ukryty panel otwarty po zmianie locale od razu używa nowego języka; aktywny
   panel zachowuje fokus, wybór, scroll i otwarte okno.
10. Istniejący tekst świata zmienia język bez odtworzenia aktora lub budowli;
    aktorzy nie znają locale ani `UiText`.
11. Żaden player-facing sink nie renderuje bezpośrednio autorskiego
    `display_name` / `description` ani gotowego zdania zwróconego przez runtime.
12. Snapshoty, view modele i deskryptory prezentacji zawierają wyłącznie
    stabilne ID/enumy/liczby; locale i lokalizowany tekst nie przekraczają
    granicy prezentacji.
13. Każde znane ID/kod aktualnego buildu ma mapowanie i oba tłumaczenia.
    Syntetyczne nieznane ID pokazuje jawny surowy klucz diagnostyczny.
14. Audyt źródeł nie zgłasza player-facing polskich/angielskich literałów,
    surowych znanych kluczy ani zdań w runtime, a nie daje false positive dla
    komentarzy, logów i technicznych komunikatów.
15. Audyt runtime nie znajduje polskiego tekstu w `en`, brakujących tłumaczeń
    ani obejścia presentera w reprezentatywnych statycznych i dynamicznych
    stanach.
16. `match.gd` i `match_hud.gd` nie otrzymują nowej logiki tłumaczeń ani
    słowników mapujących; istniejące presentery shell/shop pozostają spójne
    z presenterami meczu.
17. Wszystkie 15 wskazanych TestId przechodzą; testy nie są wyłączone ani
    osłabione.
18. Ręczny smoke F5 potwierdza pełną ścieżkę PL/EN i brak regresji stanu
    meczu, układu oraz interakcji.

## Ręczny smoke F5

Po zielonych testach punktowych użytkownik uruchamia `main.tscn`:

1. W `pl` rozpoczyna mecz 1 człowiek + 3 CPU. Otwiera kolejno stan drużyn,
   panel bohatera, jednostki, bazy, wieży, inhibitora i sklepu; sprawdza
   statystyki, rozwój, produkcję, skład, minimapę, tooltipy Q/W/E/R,
   ekwipunek, aktywne efekty, pauzę, dev menu i diagnostykę.
2. Wywołuje co najmniej jeden zaakceptowany i jeden odrzucony rozkaz,
   feedback itemu oraz kilka wiadomości kolejki. Pozostawia jedną wiadomość
   widoczną i co najmniej jedną oczekującą.
3. Przy widocznym panelu, tooltipie, efekcie świata i komunikacie przełącza
   locale na `en`. Wszystkie teksty zmieniają się od razu; komunikat zachowuje
   pozostały czas, kolejka kolejność, a panel fokus i wybór.
4. Potwierdza, że nie zmieniły się: selekcja i cel, HP/mana, gold, ekwipunek,
   poziomy rozwoju, fala, cooldowny, efekty, seed, pauza, perspektywa i plany
   botów. Otwiera panel wcześniej ukryty i widzi od razu EN.
5. Kończy mecz, uruchamia rewanż, po czym wraca do przygotowania. Następnie
   uruchamia wariant `4 CPU`, sprawdza spectator/fog/omniscient i zmianę
   obserwowanej drużyny.
6. W aktywnym `4 CPU` przełącza `en → pl` i ponownie sprawdza HUD, minimapę,
   komunikat, tekst świata oraz panele diagnostyczne.
7. Powtarza kontrolę układu co najmniej w 1280×720, 1600×900 i 3840×2160:
   brak nachodzenia, krytycznego obcięcia i nieklikalnych kontrolek.

## Zamknięcie podprzyrostu

Po implementacji agent dev:

1. uruchamia wyłącznie wskazane testy punktowe i raportuje wynik;
2. destyluje wdrożony kontrakt lokalizacji meczu do `docs/GAME.md`;
3. zmienia wyłącznie status G.1.5 w `docs/ROADMAP.md` na `UKOŃCZONY`;
4. archiwizuje ten plik do `docs/spec/archive/`;
5. pozostawia G.1.6 `ZABLOKOWANY` do osobnej, wyraźnej promocji;
6. przypomina użytkownikowi o pełnej regresji i ręcznym smoke F5.

Po akceptacji tego kontraktu G.1.5 jest gotowy dla `increment_implementer`.
