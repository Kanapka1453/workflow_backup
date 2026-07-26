# F3 — Stabilizacja istniejących mechanik — wersja 0.356

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md` (przyrost F3).
> Opis wdrożonych mechanik: `GAME.md` (utrzymuje agent dev po wdrożeniu).
>
> **Status kontraktu: GOTOWY.** F2 jest ukończony, decyzje F3 są zamknięte i przyrost
> może przejść do implementacji.

## Cel (player-facing)

Ustabilizować bieżący build przed przebudową statystyk, rozszerzeniem obsługi botów
oraz G. Restart meczu ma zawsze odtwarzać zgodny stan symulacji i DEV TOOLS,
komunikaty mają pozostawać czytelne, eliminacja drużyny ma sprzątać jej obronę,
a `HolyLight` nie może leczyć rzucającego ani budynków. Przygotowanie meczu ma być
od razu gotowe do startu, a dolny HUD nie powinien powtarzać salda widocznego już
w górnym pasku.

## Zależności / warunki wejścia

- **F2 — odblokowania/tech + ekonomia jednostek — `UKOŃCZONY`.**
- Zakres F3 ogranicza się do sześciu opisanych korekt istniejącego zachowania
  i prezentacji. Nie obejmuje przebudowy innych systemów.

## Zakres IN

- Synchronizacja rzeczywistego tempa gry i zaznaczenia prędkości w DEV TOOLS przy
  każdej nowej instancji meczu.
- Dynamiczny rozmiar tymczasowego komunikatu HUD o niezniszczalnym celu.
- Zniszczenie wszystkich nadal żyjących wież drużyny w chwili eliminacji jej bazy.
- Zawężenie legalnych celów `HolyLight` do innych żywych, przyjaznych jednostek
  niebędących budynkami.
- Domyślnie wybrana czerwona drużyna i Strażnik przy każdym wejściu do ekranu
  przygotowania meczu.
- Usunięcie z dolnego HUD powtórzonej informacji o złocie przy zachowaniu salda
  w górnym pasku.
- Skupione testy zachowania i prezentacji dla wszystkich sześciu korekt.

## Zakres OUT

- Nowe mechaniki, zmiany ekonomii, statystyk, kosztów lub siły leczenia.
- Przebudowa zasad niezniszczalności, bramkowania T1 → T2 → baza albo nagród za
  normalnie niszczone wieże.
- Ogólny redesign systemu komunikatów, przygotowania meczu, paneli HUD lub
  DEV TOOLS oraz usuwanie innych informacji z dolnego HUD.
- Nowe zachowania i decyzje botów.
- Docelowy model statystyk, audyt balansu oraz jakakolwiek część G.

## Decyzje zachowania

### Reset prędkości nowego meczu

- Każda nowa instancja meczu rozpoczyna działanie w tempie `1.0×` i pokazuje
  `1.0×` jako aktywną wartość w DEV TOOLS.
- Reguła obowiązuje niezależnie od ścieżki utworzenia meczu: pierwszy start,
  „Zagraj ponownie” oraz powrót przez „Zmień wybór”.
- Wartość zaznaczona w poprzednim meczu nie jest stanem trwałym i nie może zostać
  wyłącznie wizualnie zachowana po restarcie.
- W trakcie jednej instancji meczu istniejące przełączanie prędkości zachowuje
  dotychczasowe działanie.

### Dynamiczny komunikat niezniszczalnego celu

- Korekta dotyczy tymczasowego komunikatu HUD wyświetlanego po próbie wskazania
  chronionej wieży, bazy albo innego niezniszczalnego celu.
- Kontener przyjmuje naturalną szerokość krótkiego tekstu, ale nie przekracza
  bezpiecznej szerokości wynikającej z aktualnego viewportu.
- Po osiągnięciu maksimum tekst zawija się, a wysokość kontenera rośnie do pełnej
  treści. Litery nie są ucinane, tekst nie nachodzi na inne elementy komunikatu,
  a cały kontener pozostaje w granicach ekranu.
- Zachowanie pozostaje czytelne w obsługiwanym zakresie 720p–4K i nie wymaga
  osobnego rozmiaru dla konkretnego literalnego komunikatu.

### Sprzątanie wież po eliminacji bazy

- W chwili eliminacji bazy wszystkie nadal żyjące wieże tej drużyny — na każdej
  linii i obu poziomach — przechodzą do zwykłego stanu zniszczenia.
- Sprzątanie nie przyznaje złota, XP, kill-creditu ani innej nagrody żadnej
  drużynie. Nie udaje normalnego last-hitu.
- Stan świata, snapshot pola walki i minimapa odzwierciedlają zniszczenie wież.
- Reguła nie zmienia wcześniejszego bramkowania ani zasad normalnego niszczenia
  wież przed eliminacją bazy.

### Legalne cele `HolyLight`

- Legalnym celem jest wyłącznie żywa, przyjazna jednostka, która nie jest
  rzucającym i nie jest budynkiem.
- Rzucający, budynki, martwe jednostki oraz cele wrogie są odrzucane przed
  rozliczeniem użycia zdolności.
- Odrzucona próba nie zużywa many i nie uruchamia cooldownu. Gracz otrzymuje
  krótki komunikat wyjaśniający nieprawidłowy cel.
- Leczenie poprawnego celu, jego wartości i pozostałe istniejące warunki użycia
  `HolyLight` nie zmieniają się.

### Domyślny wybór w przygotowaniu meczu

- Każde wejście do ekranu przygotowania zaznacza czerwoną drużynę i Strażnika.
  Dotyczy pierwszego uruchomienia oraz powrotu przez „Zmień wybór”.
- Oba domyślne wybory są od razu prawidłowe, więc gracz może rozpocząć mecz bez
  dodatkowego klikania albo zmienić dowolny z nich przed startem.
- „Zagraj ponownie” nadal omija ekran przygotowania i powtarza konfigurację
  zakończonego meczu.

### Jedno miejsce prezentacji złota

- Górny pasek pozostaje jedynym stałym miejscem prezentowania aktualnego salda
  gracza. Powtórzona liczba złota pod portretem bohatera znika.
- Usunięcie dotyczy wyłącznie prezentacji. Portfel, snapshot, ceny oraz komunikaty
  o braku złota pozostają bez zmian.
- Dolny panel nie pozostawia pustego placeholdera i poprawnie układa pozostałe
  elementy w zakresie 720p–4K.
- Pozostała zawartość dolnego HUD, w tym kontekst zaznaczonej encji i komunikat
  sterowania, pozostaje bez zmian.

## Seam architektoniczny

F3 obejmuje sześć lokalnych korekt i nie uzasadnia rozlewania logiki po hotspotach:

- Reset prędkości należy do lifecycle nowej instancji meczu; prezentacja ma
  inicjalizować zaznaczenie z bieżącego stanu zamiast zachowywać stan kontrolki
  poprzedniego meczu.
- Pomiar, limit szerokości i zawijanie pozostają odpowiedzialnością komponentu
  prezentującego komunikat. Logika symulacji nie zna rozmiarów HUD.
- Eliminacja drużyny zleca sprzątanie wież przez istniejący autorytatywny lifecycle
  budynków, z jawnym pominięciem ścieżki nagród. `match.gd` pozostaje cienkim
  koordynatorem.
- Polityka celu `HolyLight` jest walidowana przed mutacją zasobów i cooldownu,
  w jednej autorytatywnej ścieżce zdolności. HUD i aktor nie duplikują reguły.
- Domyślna konfiguracja pozostaje odpowiedzialnością ekranu przygotowania i nie
  staje się stanem trwałym symulacji meczu.
- Dolny HUD usuwa własny duplikat bez kasowania złota z modelu widoku ani
  dokładania bezpośrednich odczytów portfela do prezentacji.
- `match_hud.gd`, `match.gd`, `player_hero.gd` i pozostałe hotspoty nie otrzymują
  nowej logiki biznesowej, jeśli istnieje odpowiedzialny komponent lub serwis.

## Kryterium akceptacji (testy punktowe + regresja + F5)

- Po ustawieniu innej prędkości i utworzeniu nowego meczu symulacja działa w
  `1.0×`, a DEV TOOLS wskazuje `1.0×`. Pokryte są ścieżki „Zagraj ponownie” oraz
  „Zmień wybór”.
- Pełny istniejący komunikat o niezniszczalnym celu mieści się na ekranie; dla
  długiej treści działa limit szerokości, zawijanie i wzrost wysokości co najmniej
  w najmniejszej wspieranej rozdzielczości.
- Eliminacja bazy niszczy wszystkie warianty pozostałych wież tej drużyny,
  aktualizuje snapshot/minimapę i nie zmienia portfela, XP ani kill-creditu.
- `HolyLight` nadal leczy poprawną przyjazną jednostkę, ale odrzuca rzucającego
  oraz budynek bez zużycia many i bez uruchomienia cooldownu; gracz widzi feedback.
- Pierwsze wejście do przygotowania oraz powrót przez „Zmień wybór” zaznaczają
  czerwoną drużynę i Strażnika, pozwalają od razu rozpocząć mecz i nadal pozwalają
  zmienić oba wybory. „Zagraj ponownie” zachowuje konfigurację poprzedniego meczu.
- Złoto aktualizuje się w górnym pasku, nie występuje pod portretem bohatera,
  a dolny HUD zachowuje poprawny układ w 720p, 900p i 4K.
- Skupione testy zmienionych scenariuszy są zielone. Następnie użytkownik uruchamia
  pełną regresję i ręczny smoke F5.
- Ścieżka F5: **przygotowanie i kontrola domyślnych wyborów → zmiana wyboru → start
  → kontrola złota wyłącznie w górnym pasku → zmiana prędkości → wynik/rewanż
  i kontrola zachowanej konfiguracji oraz `1.0×` → „Zmień wybór” i kontrola
  czerwonej drużyny oraz Strażnika → start → próba wskazania chronionej T2
  i kontrola pełnego komunikatu → eliminacja bazy i kontrola jej wież → poprawny
  oraz odrzucony cel `HolyLight` → wynik → rewanż**.

## Wersjonowanie

- `config/version` = **0.356** — ustawia agent dev po wdrożeniu F3 i przejściu
  wymaganych bramek zamknięcia.
