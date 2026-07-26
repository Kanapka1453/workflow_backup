# Roadmapa wdrożenia

> **Rola pliku:** wysokopoziomowy drogowskaz kolejności prac — „co i kiedy robimy?”.
> Nie zawiera szczegółów implementacyjnych (plików, wartości, testów).
> - Szczegółowy kontrakt deweloperski przyrostu: `docs/spec/<przyrost>.md`
>   (tam też lądują decyzje projektowe danej mechaniki).
> - Żywy opis gry (wstęp + wdrożone mechaniki): `GAME.md`.
> - Kontrakty zakończonych przyrostów: `docs/spec/archive/`.
> - Historia zmian = log commitów git.

## Jak zlecać pracę

Polecenie: **„Zaimplementuj przyrost X zgodnie z `ROADMAP.md` i `docs/spec/X.md`.”**
Przyrost jest **gotowy do startu**, gdy poprzednik jest ukończony, a jego dev-spec
(`docs/spec/X.md`) istnieje. **Ukończenie** wymaga walidacji F5, zielonej regresji,
zdestylowania efektu do `GAME.md` i braku zmiany zakresu sąsiednich przyrostów.
Statusy: `ZABLOKOWANY` → `GOTOWY` → `W TRAKCIE` → `UKOŃCZONY`.

## Stan bieżący

**A — docelowa topologia mapy: korytarze 2.5D i przejścia między alejami** jest
`UKOŃCZONY` jako wersja **0.400**. Kontrakt:
`docs/spec/archive/A-docelowa-topologia-mapy.md`.

**A.1 — korekta topologii: zachowanie pierwotnego przebiegu linii** jest `UKOŃCZONY`
jako wersja **0.401**; zależność A jest spełniona. Kontrakt:
`docs/spec/archive/A.1-korekta-topologii-pierwotny-przebieg-linii.md`.

**B — pełna mgła wojny** jest `UKOŃCZONY` jako wersja **0.402**; zależność A.1 jest
spełniona. Kontrakt: `docs/spec/archive/B-pelna-mgla-wojny.md`.

**C — trzecia wieża T3** jest `UKOŃCZONY` jako wersja **0.403**; zależność B
jest spełniona. Kontrakt: `docs/spec/archive/C-trzecia-wieza-t3.md`.

**D — Inhibitor i `SuperMinion`** jest `UKOŃCZONY` jako wersja **0.404**;
zależność C jest spełniona. Kontrakt:
`docs/spec/archive/D-inhibitor-i-superminion.md`.

**E — Komplet Q/W/E/R Strażnika** jest `UKOŃCZONY` jako wersja **0.405**;
samodzielny przyrost bez zależności od D. Kontrakt:
`docs/spec/archive/E-komplet-qwer-straznika.md`.

**F — Komplet Q/W/E/R Tkacza Burz** jest `UKOŃCZONY` jako wersja **0.406**;
samodzielny przyrost bez zależności od E. Kontrakt:
`docs/spec/archive/F-komplet-qwer-tkacza-burz.md`.

**F.2 — Czytelność zdolności i aktywnych efektów** jest `UKOŃCZONY` jako wersja
**0.407**; zależność F jest spełniona, a przyrost pozostaje niezależny od F.1.
Kontrakt:
`docs/spec/archive/F.2-czytelnosc-zdolnosci-i-aktywnych-efektow.md`.

**F.1 — Okrążanie mobilnego celu przez jednostki** jest `UKOŃCZONY` jako wersja
**0.408**; zależność F jest spełniona. Kontrakt:
`docs/spec/archive/F.1-okrazanie-mobilnego-celu-przez-jednostki.md`.

**I — Podstawowy sklep przy Bazie** jest `UKOŃCZONY` jako wersja **0.409**;
samodzielny przyrost świadomie zrealizowany przed G i H. Kontrakt:
`docs/spec/archive/I-podstawowy-sklep-przy-bazie.md`.

**G — Więcej poziomów obecnych ulepszeń** jest `UKOŃCZONY` jako wersja
**0.410**; zależności F.1 i F.2 są spełnione. Kontrakt:
`docs/spec/archive/G-wiecej-poziomow-obecnych-ulepszen.md`. Etap implementacyjny
i automatyczna walidacja są zamknięte; użytkownik świadomie odroczył ręczny
smoke F5 do późniejszej bramki promocji na `main`.

**G.1 — Checkpoint jakości po G: stabilność, ofensywna AI, lokalizacja i
ikonowy interfejs** jest `W TRAKCIE`; zależność G jest spełniona.
Podprzyrosty G.1.0–G.1.6 są `UKOŃCZONE`;
ręczny smoke F5 obejmujący G.1.0 i G.1.1 został potwierdzony jako poprawny.
Ostatnio zamknięty kontrakt:
`docs/spec/archive/G.1.6-autorski-katalog-ikon-zdolnosci-i-przedmiotow.md`.

A rozpoczyna nową iterację oznaczaną kolejnymi literami. Historyczne oznaczenia
ukończonych przyrostów pozostają bez zmian wyłącznie jako zapis archiwalny. Wersję
każdego następnego przyrostu nadaje się dopiero przy jego indywidualnej promocji;
odległe punkty nie rezerwują zakresów numerów. Pole `config/version` w
`project.godot` ustawia agent dev, poza lane plan-keepera.

## Granice i założenia 1.0

Przekrojowe niezmienniki, które ograniczają każdy przyrost (decyzje konkretnych
mechanik zapisujemy w ich dev-specach):

- **Sterowanie:** jeśli w meczu uczestniczy człowiek, aktywnie steruje jednym
  bohaterem; w wariancie `4 CPU` użytkownik wyłącznie obserwuje. Jednostki liniowe
  są pasywnie generowane i autonomiczne — bez selekcji i globalnych rozkazów armii.
- **Format:** PC, single-player, cztery sloty drużyn; domyślnie 1 człowiek + 3 CPU,
  z obserwacyjnym wariantem `4 CPU`. Jedna symetryczna arena 3D, trzy linie z
  każdej bazy; wygrywa ostatnia aktywna baza.
- **Uczciwość botów:** jeden profil Normal; te same ceny, statystyki i API co
  gracz; różnica tylko w opóźnieniu i jakości decyzji — nigdy ukryte mnożniki.
- **Model wartości:** jedna płatna gra bez płatnych przewag ani sklepu
  kosmetycznego.
- **Własność intelektualna:** autorskie nazwy i assety; inspiracje rynkowe służą
  wyłącznie analizie abstrakcyjnych zasad.
- **Poza 1.0:** sieciowy multiplayer do czterech ludzi, kampania, city-builder,
  metaprogresja, jungla.

## Bieżąca i przyszła praca

**Cel nadrzędny:** rozwijać arenę w stronę czytelnego modelu MOBA, zachowując
sterowanie jednym bohaterem i autonomiczne armie. Pełny zakres kolejnego tematu
powstaje dopiero po wywiadzie w jego specyfikacji. Wcześniej spisany kontrakt nie
znosi statusu `ZABLOKOWANY`: start wymaga zamknięcia wszystkich jawnych warunków
wejścia.

### Ostatnio ukończony przyrost

- **G — Więcej poziomów obecnych ulepszeń.** Wersja **0.410**, status
  `UKOŃCZONY`; zależności F.1 oraz F.2 są spełnione. Dev-spec:
  `docs/spec/archive/G-wiecej-poziomow-obecnych-ulepszen.md`. Atak, Pancerz i
  Budownictwo rozszerzono do L5 ze wspólną tabelą cen, capstone'em P1,
  autorytatywnym kalkulatorem oraz zgodnym HUD-em i zachowaniem botów. Pełna
  regresja headless `93/93` jest zielona; ręczny F5 świadomie odroczono.

### Bieżący checkpoint jakości

- **G.1 — Stabilność, ofensywna AI, lokalizacja i ikonowy interfejs.** Status
  `W TRAKCIE`; zależność G jest spełniona. Jest to jeden agregat realizowany
  sekwencyjnie przed H. Ręczny smoke F5 po G.1.0–G.1.1 został potwierdzony
  jako poprawny:
  - **G.1.0 — Stabilność buildu i czysta diagnostyka testów.** Status
    `UKOŃCZONY`; zależność G jest spełniona, a testy punktowe `12/12` są
    zielone. Kontrakt:
    `docs/spec/archive/G.1.0-stabilnosc-buildu-i-czysta-diagnostyka.md`.
  - **G.1.1 — Autoryzacja akcji i kontrakt gotowości sieciowej.** Status
    `UKOŃCZONY`; zależność G.1.0 jest spełniona. Dev-spec:
    `docs/spec/archive/G.1.1-autoryzacja-akcji-i-kontrakt-sieciowy.md`.
  - **G.1.2 — Bardziej ofensywna polityka botów Normal.** Status
    `UKOŃCZONY`; zależność G.1.1 jest spełniona. Dev-spec:
    `docs/spec/archive/G.1.2-ofensywna-polityka-botow-normal.md`.
    Testy punktowe `6/6` są zielone; pełna regresja, diagnostyczne A/B bez
    deklarowania niezmierzonych pasm oraz ręczny F5 pozostają bramkami
    użytkownika.
  - **G.1.3 — Fundament lokalizacji i granica prezentacji.** Status
    `UKOŃCZONY`; zależność G.1.2 jest spełniona. Dev-spec:
    `docs/spec/archive/G.1.3-fundament-lokalizacji-i-granica-prezentacji.md`.
    Natywne katalogi PL/EN, granica danych snapshotu i prezentacja seamów
    sklepu/ekwipunku mają zielony przebieg punktowy `6/6`; pełna regresja
    i ręczny F5 pozostają bramkami użytkownika.
  - **G.1.4 — Przełącznik PL/EN i lokalizacja powłoki aplikacji.** Status
    `UKOŃCZONY`; zależność G.1.3 jest spełniona. Dev-spec:
    `docs/spec/archive/G.1.4-przelacznik-pl-en-i-lokalizacja-powloki-aplikacji.md`.
    Trwała preferencja PL/EN i lokalizacja powłoki mają zielony przebieg
    punktowy `10/10`; pełna regresja i ręczny F5 pozostają bramkami użytkownika.
  - **G.1.5 — Pełna lokalizacja interfejsu meczu.** Status `UKOŃCZONY`;
    kontrakt:
    `docs/spec/archive/G.1.5-pelna-lokalizacja-interfejsu-meczu.md`.
    Pełny HUD i tekst świata renderują PL/EN z maszynowych ID, kodów i
    typowanych payloadów; przełączenie locale zachowuje stan meczu, fokus,
    kolejkę i timery. Wymagany przebieg punktowy `15/15` jest zielony; pełna
    regresja i ręczny F5 pozostają bramkami użytkownika.
  - **G.1.6 — Autorski katalog ikon zdolności i przedmiotów.** Status
    `UKOŃCZONY`; zależność G.1.5 jest spełniona. Kontrakt:
    `docs/spec/archive/G.1.6-autorski-katalog-ikon-zdolnosci-i-przedmiotow.md`.
    Katalog 8 ikon zdolności i 13 ikon przedmiotów oraz data-only manifest mają
    zielony import i skupiony przebieg `3/3`; pełna regresja i ręczny F5
    pozostają bramkami użytkownika.
  - **G.1.7 — Ikonowe sloty i tooltipy.** Status `W TRAKCIE`; zależność G.1.6
    jest spełniona. Dev-spec:
    `docs/spec/G.1.7-ikonowe-sloty-i-tooltipy.md`. Zamknięcie tego podprzyrostu
    zamyka agregat G.1.

### Ustalona dalsza kolejność

- **H — Ołtarz Pieczęci Wojny: centralny cel i Runiczne Natarcie.** Status
  `ZABLOKOWANY`; zależność: ukończone G.1 oraz warunki wejścia zapisane
  w kontrakcie.
  Dev-spec: `docs/spec/H-oltarz-pieczeci-wojny.md`. Przed promocją kontrakt musi
  zostać zsynchronizowany z wynikami A–G.1.
- **J — Nowy autorski bohater: roboczy archetyp Lisza.** Status `ZABLOKOWANY`.
  Otrzyma komplet Q/W/E/R.
- **K — Nowy autorski bohater: roboczy archetyp Dread/Pit Lorda.** Status
  `ZABLOKOWANY`. Otrzyma komplet Q/W/E/R.
- **L — Przedmioty rare/epic w strzeżonych lokacjach.** Status `ZABLOKOWANY`;
  zależność: K. Rozszerzą fundament sklepu o cele rozmieszczone w świecie.
- **M — Pełna głębia botów.** Status `ZABLOKOWANY`; zależności: H oraz I–L.
  Obejmuje zaawansowaną AI walki, strategii i koordynacji na ustabilizowanym
  zestawie mechanik.
- **N — Encyklopedia.** Status `ZABLOKOWANY`; zależność: M. Powstanie po
  ustabilizowaniu mechanik i zawartości.
- **O — Tutorial.** Status `ZABLOKOWANY`; zależność: N. Domknie onboarding po
  ustabilizowaniu całej ścieżki aplikacji.

> Zmiany topologii, wież, fal i centrum mogą zmienić rytm meczu; ich promocja
> wymaga ponownej oceny tempa i balansu. Granice i założenia 1.0 powyżej pozostają
> źródłem prawdy do czasu osobnej decyzji o zakresie wydania.

## Parking lot (pozostałe tytuły bez ustalonej pozycji)

**Zawartość:** zamrożenie katalogu, sześć slotów ekwipunku, dalsze przedmioty
pasywne i aktywne, medyk i API wsparcia, kontroler, trzeci bohater Pogromca oraz
wybór bohatera lub `RANDOM` per uczestnik.

**Domknięcie ścieżki meczu:** ochrona przed rushem, eskalacja przeciw impasowi,
wyniki i raport, pozostałe ustawienia, finalna oprawa oraz pełna regresja ścieżki.

**Wydajność, balans, wydanie:** profil i metryki, benchmark 250 aktorów, korki i
odzyskiwanie ruchu, serie bot-vs-bot, malejąca nagroda za bohatera, balans pętli,
optymalizacja, release candidate, dystrybucja i strona sklepu.

**Świat gry:** pełna jungla ponad ustaloną topologię korytarzy i przejść oraz
rozbudowa gridu kompozycji do 6×3 = 18 slotów per linia (rozszerzenie F1).

## Poza 1.0 — eksperymenty (tytuły)

Znak Dowódcy, Raport polowy, Przekaźnik centrum, Fale kulminacyjne, Pieczęcie
Bazy, Weterani fal, Kontrakt Dominacji, Wędrowny Sygnał, Echo Pobojowiska,
Kontrakty Polowe, Blizny Frontu, Latarnie Dogrywki.
