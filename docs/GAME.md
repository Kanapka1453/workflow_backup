# Piechota Frenzy — żywy opis gry

> **Rola pliku:** krótki, czytelny opis tego, **czym jest gra** i **co już działa**
> w bieżącym buildzie. Nie planuje przyszłości (to `ROADMAP.md`) i nie jest
> kontraktem deweloperskim (to `docs/spec/<przyrost>.md`). Po wdrożeniu każdego
> przyrostu tutaj dopisujemy zwięzły opis nowej, działającej mechaniki.

## O grze

Szybka gra strategiczno-akcyjna inspirowana mapami typu *Footmen Frenzy* z
Warcraft III. Na symetrycznej arenie rywalizują **cztery drużyny**; gracz steruje
**jednym bohaterem** i zarządza **automatycznie generowaną, autonomiczną armią**.
Wersja rozwijana jest single-player: domyślnie **1 gracz + 3 CPU**, z możliwością
uruchomienia obserwacyjnego meczu **4 CPU**. Wygrywa **ostatnia aktywna baza**.

## Wdrożone mechaniki

### Arena i drużyny
- Symetryczna arena greybox 3D **739×739** jednostek zachowuje cztery Bazy w
  narożnikach `(±327, ±327)` i trzy role tras każdej drużyny. Cztery boczne aleje
  mają dokładny, prosty przebieg sprzed A, a cztery proste szprychy `diagonal`
  prowadzą przez otwarty plac centralny o promieniu **55**.
- Główne aleje mają szerokość **30**, a bohaterowie mogą rotować przez dokładnie
  **8** przejść `diagonal ↔ side_left/side_right` o szerokości **15**. Oba końce
  każdego przejścia leżą między T2 i T1; przy zachowaniu pierwotnych tras rotacja
  trwa około **13–15 s**. Fizyczne ściany i grzbiety oddzielają korytarze,
  blokują ruch oraz czytelnie odróżniają teren niedostępny.
- Bohaterowie korzystają z pełnego navmesha z przejściami. Jednostki liniowe mają
  osobną warstwę nawigacji bez przejść, dlatego od spawnu pozostają na przypisanej
  trasie i nie skracają marszu między alejami.
- Dane areny rezerwują bez aktywnych modeli i interakcji centralny footprint
  Ołtarza oraz **4** zamknięte strzeżone lokacje. Na czterech symetrycznych
  padach **28 jednostek za Bazami** stoją nieatakowalne sklepy drużynowe, które
  nie blokują navmesha i nie zapewniają wizji.
- Dwanaście fundamentów inhibitorów leży na projekcji **40** od Bazy z bocznym
  odsunięciem **10**, na tym samym shoulderze co T3; bezpośredni dystans od Bazy
  wynosi około **41,2**, a od T3 około **35**. Aktywny model i footprint
  Inhibitora zajmują fundament bez blokowania środka alei, a po zniszczeniu
  fundament pozostaje niekolidujący. Spawny fal pozostają przy Bazach, dzięki
  czemu świeża formacja zachowuje naturalną możliwość obrony.
- Jednostki i budynki są nieco większe (skala ~1.4× względem poprzedniej,
  mniejsza niż skala mapy ×2) dla czytelności „WC3-like"; footprint bazy
  (budynek, strefa odnowy, kotwica) skaluje się spójnie.
- Cztery równorzędne sloty startowe (kolor, symbol, baza, narożnik).

### Mecz i wynik
- Mecz kończy się, gdy zostaje najwyżej jedna aktywna baza: ta drużyna wygrywa;
  jednoczesna eliminacja wszystkich = remis.
- Pełna pętla: przygotowanie → mecz → wynik → rewanż/restart.

### Fale i jednostki
- Cyklicznie spawnowane jednostki liniowe maszerują wzdłuż linii i walczą
  autonomicznie. Podczas niezakłóconego marszu strategicznego pełny szyk
  zachowuje dwa rzędy po trzy kolumny oraz wspólne tempo; po wejściu w walkę
  każda jednostka ponownie korzysta z własnej prędkości i autonomicznego celu.
  Dostępne są **3 typy**, wszystkie w kategorii `LINE_UNIT`:
  **Piechur** (`NORMAL` / `MELEE`) jest neutralnym frontlinerem, **Łucznik**
  (`NORMAL` / `RANGED`) pozostaje kruchym oddziałem dystansowym bez osobnego
  mnożnika przeciw klasie pancerza, a **Machina** (`SIEGE` / `RANGED`) zadaje
  budynkom 2×, lecz oddziałom i bohaterom 0,75× obrażeń podstawowego ataku.
  Jeden aktor liniowy jest parametryzowany danymi (`UnitDefinition`), więc typy
  różnią się statystykami, profilem walki i sceną prezentacji, a nie osobną
  implementacją.
- **Docelowe profile L0:** Piechur ma 360 HP, 2 pancerza, 12–14 obrażeń co
  1,35 s; Łucznik 260 HP, 0 pancerza, 16–18 co 1,50 s; Machina 320 HP,
  1 pancerza, 42–54 co 3,50 s. Machina osiąga około 2,5–3× DPS zwykłego slotu
  przeciw budynkom, lecz potrzebuje osłony w walce z oddziałami.
- **Kompozycja i ekonomia per-linia:** każda drużyna ma dla każdej z 3 linii
  siatkę **2 rzędy × 3 sloty** (przód/tył, sufit 6). Świeży mecz zapewnia
  bezpłatnie **2 Piechurów w rzędzie przód na każdej linii** — dokładnie sześciu;
  reszta slotów jest pusta. Piechur jest odblokowany od startu, a niezależne,
  jednorazowe techy Łucznika i Machiny kosztują odpowiednio **500** i **1000
  złota**. Obsada pustego slotu kosztuje **100/150/250 złota** dla
  Piechura/Łucznika/Machiny i pozostaje w każdej przyszłej fali bez kolejnych
  opłat. Zmiana składu dotyczy dopiero później tworzonych fal. Pierwsza fala
  pojawia się po 5 s, a kolejne co **30 s**, co ogranicza kumulację jednostek
  podczas długich meczów. Wszystkie prezentacje linii — kreator składu,
  komunikaty Inhibitora i prywatny timer `SuperMinion` — nazywają środkową
  trasę zawsze **MID**, a trasy krawędziowe globalnie według położenia:
  **NORTH/EAST/SOUTH/WEST**.
- **Sprzedaż i transakcje:** sprzedaż zwalnia slot i zwraca dokładnie **50% ceny
  typu** (50/75/125 złota), także za startowego Piechura. Obsadzony slot trzeba
  najpierw sprzedać — bezpośrednia podmiana jest odrzucana. Każda transakcja jest
  atomowo walidowana; brak złota, blokada techu lub nieprawidłowy cel nie mutują
  portfela, odblokowań ani składu.
- **HUD produkcji fal:** panel „SKŁAD FAL” pokazuje ceny, blokady techów i brak
  złota; zakup odbywa się przez przeciągnięcie typu na pusty slot. Panel „ROZWÓJ
  BAZY” udostępnia oba techy, a potwierdzenie sprzedaży podaje dokładny zwrot.
  Prezentacja czyta prywatny snapshot własnej drużyny i emituje intencje;
  autorytatywny serwis wykonuje mutacje.
- **Boty Normal w F4:** korzystają z tego samego portfela i transakcji co gracz.
  Deterministycznie rozwijają każdą linię do składu 3 Piechurów / 2 Łuczników /
  1 Machina, atomowo kupują tech wraz z pierwszą jednostką, rozwijają Atak,
  Pancerz i Budownictwo oraz nie sprzedają obsadzonych slotów.
- **`SuperMinion`:** czasowo wzmocniona linia otrzymuje automatycznie dokładnie
  jednego dodatkowego `SuperMinion` na każdą planową falę, poza płatną siatką
  2×3 i na osobnej kotwicy front-center. Bonus działa także przy całkowicie
  pustym składzie i nie dubluje się przy wielu źródłach. Jednostka ma **600 HP**,
  **4 pancerza**, `SIEGE`/`MELEE`, **18–22** obrażeń co **1,60 s**, szybkość
  **100**, wizję **500**, korzysta z ulepszeń Atak/Pancerz i daje **15 złota /
  20 XP** według zwykłych reguł jednostek liniowych. Ma osobną, większą
  sylwetkę ciężkiego piechura z naramiennikami i grzebieniem oraz spójnie większy
  footprint nawigacji/kolizji; statystyki bojowe pozostają bez zmian.

### Sklep przy Bazie i przedmioty
- Każda drużyna ma jeden prywatny, aktywny sklep przy własnej Bazie. Żywy
  bohater kupuje i sprzedaje w zasięgu **220** jednostek projektowych, używając
  wspólnego portfela drużyny. Wejście w zasięg aktywnego własnego sklepu
  pokazuje nad bohaterem złotą, skierowaną w dół strzałkę, która łagodnie unosi
  się i opada; wskaźnik znika po wyjściu z zasięgu, śmierci albo dezaktywacji
  sklepu i nie jest częścią portretu 3D. Zasięg obejmuje punkt leżący 1/4 drogi
  od Bazy do sklepu. Sześć stabilnych, uniwersalnych slotów, stock, replenish
  i cooldowny są stanem drużyny: przetrwają śmierć oraz respawn, natomiast nowy
  mecz tworzy świeży stan. PPM podnosi kafelek, ukrywa zwykły kursor i niesie
  kafelek za wskaźnikiem; PPM na innym slocie upuszcza go do pustego miejsca albo
  zamienia z zajętym — identycznie dla przedmiotów stałych i consumables.
  Zniszczenie Bazy natychmiast wyłącza jej sklep.
- Cztery pozycje sklepów są publicznymi landmarkami minimapy od początku meczu,
  bez ujawniania prywatnego stocku ani ekwipunku. Model świata wrogiego sklepu
  nadal respektuje bieżącą mgłę wojny, natomiast obserwacyjna lub deweloperska
  omniscience odsłania wszystkie cztery modele. Sklepy nie wyświetlają nad sobą
  tekstowych nazw w świecie.
- Katalog zawiera siedem unikalnych przedmiotów stałych: `trifold_signet`
  (+2 do każdego atrybutu), `heartstone_charm` (+125 max HP),
  `roadstep_boots` (+8% bazowego ruchu), `guard_loop` (+2 pancerza),
  `quickgrip_gloves` (+0,12 attack speed), `mind_prism` (+100 many i +0,4
  many/s) oraz `war_spike` (+6 obrażeń podstawowego ataku). Equip i sprzedaż
  zachowują absolutne bieżące HP/mana, z clampem po obniżeniu maksimum.
- Sześć consumables obejmuje Fiolki HP/many, 3-sekundowy movement-only
  `aegis_draught`, maksymalnie 12-sekundową niewidzialność `veil_flask`, leczenie
  bohatera i do siedmiu jednostek przez `field_mending_scroll` oraz
  dwucharge'owy `revelation_powder`. Skuteczne użycie uruchamia wspólny cooldown
  **30 s**; Proszek ma dodatkowy termin **15 s**, ujawnia wyłącznie legalnie
  widzianych niewidzialnych wrogich bohaterów w promieniu/LOS i nie zdradza
  liczby trafień.
- HUD czyta prywatny snapshot własnej drużyny, pokazuje pełny katalog, stock,
  sześć slotów, charges, refundy i cooldowny; każdy wpis sklepu ma tooltip
  z nazwą, opisem, cenami i dostępnością, a klik oraz klawisze **1–6** emitują
  te same typowane intencje. Każde skuteczne użycie consumable tworzy czytelny,
  prealokowany efekt w świecie bez budowania siatek w klatce użycia: fiolki mają
  pierścień, pionowy rozbłysk i unoszące się drobiny (mana — niebieskie), Napar i
  Zasłona sygnalizują źródło, Zwój pulsuje na obszarze i odbiorcach, a Proszek
  pozostawia przez **10 s** nieruchomy znacznik rzeczywistego promienia **120**.
  Boty Normal korzystają z tych samych transakcji, dojścia do sklepu i stałych
  buildów; dobrowolnie idą do sklepu wyłącznie podczas `Recovery`, ale legalny
  zakup w zasięgu pozostaje dostępny poza nim. Ruch do sklepu nie przerywa faz
  `PREPARING`/`RESOLVING`, a Proszek rozważają tylko po świeżej, legalnie
  widzianej aktywacji Zasłony zapisanej jako pozycja last-known.
- `MatchActionRouter` autoryzuje zakup, sprzedaż, użycie i przeniesienie
  przedmiotu względem bieżącej drużyny człowieka. Pusta, nieistniejąca lub obca
  tożsamość kończy się rodzinnym `TEAM_INACTIVE` przed serwisem, bez zmiany
  złota, stocku, ekwipunku, cooldownów, efektów lub snapshotu; legalne ścieżki
  człowieka i botów pozostają bez zmian.
- Natywne katalogi gettext `pl`/`en` używają stabilnych kluczy semantycznych.
  Snapshot sklepu i sześciu slotów przenosi wyłącznie `item_id`, kody wyników
  i liczby; `HudShopPanel` oraz `HudInventoryPanel` dobierają nazwę, opis,
  przyczynę blokady, ceny, stock, charges i cooldown dopiero przy prezentacji
  według bieżącego locale. Ten sam snapshot można ponownie wyrenderować w obu
  językach bez mutacji symulacji, a nieznany ID lub kod pozostaje surowym
  kluczem diagnostycznym.
- Lokalna powłoka aplikacji działa w języku polskim i angielskim. Wspólny
  przełącznik w Opcjach menu głównego i sesyjnego menu `Esc` stosuje zmianę
  natychmiast oraz zapisuje ją w `user://settings.cfg`; świeża instalacja,
  starszy plik i błędna wartość bezpiecznie wybierają `pl`. Bez przeładowania
  sceny odświeżają się menu, opcje, przygotowanie meczu, karty drużyn i
  bohaterów, pełny podgląd Q/W/E/R, potwierdzenia oraz wynik. Tekst dynamiczny
  jest wyprowadzany przy renderowaniu ze stabilnych `team_id`, `hero_id`,
  `ability_id`, `value_id` i kodów walidacji, dlatego przełączenie języka nie
  zmienia draftu, aktywnego meczu, pauzy, seedu ani danych snapshotu.
- Cały interfejs aktywnego meczu oraz tekst świata działa w `pl` i `en`.
  Panele encji, statystyki, Q/W/E/R, efekty, produkcja, rozwój, skład fal,
  minimapa, spectator/fog, DEV TOOLS, diagnostyka, tooltipy i komunikaty
  przejściowe składają tekst wyłącznie w warstwie prezentacji ze stabilnych ID,
  kodów i liczb. `HeroCommandResult` oraz `AbilityCommandResult` są code-only,
  a typowany `MatchFeedbackPayload` pozostaje w kolejce jako dane maszynowe.
  Zmiana locale w trwającym meczu odświeża istniejący HUD, komunikat bieżący
  i oczekujące, feedback komendy oraz `Label3D` bez przebudowy snapshotu,
  odtworzenia aktora, resetu timera, kolejności FIFO, fokusu lub stanu symulacji.
  Znane ID mają kompletne wpisy w obu katalogach, a rzeczywiście nieznane ID
  pokazuje jawny surowy klucz diagnostyczny.

### Wieże liniowe
- **36 statycznych Wież obronnych** — T1, T2 i T3 na każdej z 3 linii każdej
  z 4 drużyn. Uporządkowane definicje tierów są źródłem statystyk, wizji, nagród
  i rozmieszczenia; aktor nie wyprowadza tieru z nazwy ani pozycji.
- T1/T2 zachowują dotychczasowe pozycje wynikające z topologii. T3 stoi na
  projekcji **75 jednostek od Bazy**. Wszystkie Wieże są odsunięte o **10** od
  osi trasy, a T3 i przyszły inhibitor używają tego samego tangensa i shouldera,
  pozostawiając środek alei wolny dla pełnej formacji 2×3.
- T1/T2/T3 korzystają z jednej sceny i identycznego footprintu. Player-facing
  nazwa oraz prosty marker wysokości rozróżniają tiery bez zmiany kolizji;
  minimapa oznacza je odpowiednio jednym, dwoma albo trzema segmentami.
- Auto-atak wrogich jednostek w zasięgu wykrywania ma widoczny pomarańczowo-
  niebieski tracer. Priorytet MOBA-like sprawia, że wróg atakujący przyjaznego
  bohatera w zasięgu Wieży wyprzedza pasywną jednostkę liniową jako cel.
- **Bramkowanie:** T1 jest podatna od początku, T2 chroni żywa T1, a T3 chroni
  dowolna żywa wcześniejsza Wieża tej samej linii. Inhibitor chroni dowolna
  żywa T1/T2/T3 tej linii. Baza przyjmuje obrażenia po pełnym oczyszczeniu
  **dowolnej jednej linii**, czyli zniszczeniu jej T1, T2, T3 i Inhibitora;
  pozostałe dwie linie nie muszą być oczyszczone.
- **Feedback niezniszczalności:** próba zaatakowania (PPM), podstawowego ataku
  albo zdolności na chronionej T2/T3/Inhibitorze/Bazie jest odrzucana z
  komunikatem o przyczynie bez mutacji HP, many i cooldownu. Panel encji
  pokazuje stan „NIEZNISZCZALNA" również dla dev-tools god mode.
- **Profile tierów:** T1 ma **1500 HP**, **6 pancerza** i atak **24–30**; T2
  **1800 HP**, **8 pancerza** i **28–34**; T3 **2200 HP**, **10 pancerza** oraz
  **32–38**. Każdy tier atakuje co **1,10 s**, ma `attack_range` i
  `detection_range` **260**, `vision_range` **780**, nagrodę **100 złota** oraz
  **0 XP**. Budownictwo nie wzmacnia Wież.
- Normalne zniszczenie czyta nagrodę z definicji konkretnego tieru. Cleanup po
  eliminacji Bazy usuwa wszystkie dziewięć pozostałych Wież drużyny bez nagród,
  a DEV revive odtwarza HP, kolizję, przeszkody nawigacyjne, wizję i pełny
  łańcuch ochrony T1 → T2 → T3.

### Inhibitory
- Każda z 12 linii ma pasywny `Inhibitor`: **2200 HP**, **8 pancerza**, wizję
  **250**, footprint **3,5**, nagrodę **100 złota / 0 XP** i brak wpływu
  Budownictwa. Normalne zniszczenie usuwa targeting, wizję, kolizję i przeszkodę
  nawigacyjną, po czym struktura odradza się z pełnym HP dokładnie po **90 s**
  aktywnego czasu meczu i ponownie zamyka tylko własną linię.
- Zniszczenie raz wybiera pierwszego żywego beneficjenta z jawnej, rotacyjnej
  tabeli 12 źródeł i blokuje drużynę oraz linię do respawnu. Eliminacja
  beneficjenta zatrzymuje przyszłe `SuperMinion`, bez transferu na kolejnego
  kandydata; eliminacja właściciela usuwa jego Inhibitory i wszystkie ich
  bonusy bez nagród.
- Publiczny snapshot strategiczny pokazuje aktywność, countdown i beneficjenta
  każdej struktury niezależnie od mgły, ale bieżący aktor i HP nadal respektują
  widoczność oraz pamięć budynku. Minimapowe ikony mają countdown, panel
  kontekstowy łączy last-known HP z publicznym lifecycle, a nad znanym
  fundamentem zniszczonego Inhibitora pozostaje publiczny pasek odrodzenia bez
  HP, atakującego i informacji o otoczeniu. Własny beneficjent widzi w prawym
  górnym rogu maksymalnie trzy znikające paski `SuperMinion` — po jednym na
  linię, z czasem równym maksimum aktywnych źródeł; rywale nie dostają tej
  prywatnej prezentacji.

### Mgła wojny
- Cała statyczna arena jest znana od początku, ale dynamiczna maska drużynowa
  rozróżnia wyłącznie `VISIBLE` i przyciemnione `FOGGED`; nie ma `UNEXPLORED`
  ani trwałego odkrywania terenu. Świat i minimapa korzystają z tej samej maski.
- Wizję zapewniają żywi bohaterowie, jednostki liniowe, T1/T2/T3, żywe
  Inhibitory, aktywne Bazy oraz czasowy Wysłannik Nawałnicy.
  Piechur, Łucznik, Machina, Strażnik i Tkacz Burz mają `vision_range` **500**,
  Wysłannik **350**, Baza i Inhibitor **250**, a każdy tier Wieży **780**. Zasięg
  jest niezależny od ataku/aggro i przycinany przez wspólne statyczne occludery
  korytarzy oraz otwarte przejścia.
- Wrogie jednostki i bohaterowie znikają ze świata, minimapy, selekcji i snapshotu
  natychmiast po utracie wizji, bez ghostów. T1/T2/T3 pozostawiają prywatną dla
  każdej drużyny, przygaszoną pamięć ostatniego modelu, tieru, HP/max HP i stanu.
  Zapamiętane Wieże i Inhibitory są wyłącznie informacyjnie zaznaczalne. Bazy
  zachowują zawsze publiczne HP/max HP, ale model, ikona i interakcja wymagają
  bieżącej wizji. Pozycje sklepów pozostają publiczne na minimapie, ale ich
  modele świata wymagają bieżącej wizji albo omniscience.
- PPM w `FOGGED` lub zapamiętaną Wieżę/Inhibitor wydaje ruch do terenu. Ukryty albo
  pamiętany cel zdolności jest odrzucany bez kosztu. Ofensywna akcja wymaga
  wzajemnej wizji przy rozpoczęciu; rozpoczęty atak lub cast może rozliczyć się
  po późniejszej utracie wizji, bez reveal i bez efektów zdradzających ukrytą
  pozycję.
- Człowiek i każdy bot otrzymują osobny team-safe snapshot, w tym prywatną pamięć
  T1/T2/T3/Inhibitor i bez ekonomii, rozwoju lub produkcji rywali. Pełna
  omniscience jest
  jawna wyłącznie dla obserwatora `4 CPU`, przełącznika DEV oraz obserwacji po
  eliminacji człowieka; ma stały wskaźnik i nigdy nie zmienia wiedzy botów.

### Walka
- Każda encja ma jeden liczbowy pancerz oraz kategorię `LINE_UNIT`, `HERO` albo
  `BUILDING`; podstawowe ataki mają profil `NORMAL`, `HEROIC` albo `SIEGE`.
  Redukcja pancerza wynosi `0,06 × armor / (1 + 0,06 × |armor|)`, a końcowe
  obrażenia podstawowego ataku to `max(1, round(raw × relacja × (1 − redukcja)))`.
  Ujemny pancerz zwiększa obrażenia tą samą krzywą.
- Relacje podstawowych ataków: zwykły oddział `NORMAL` zadaje 1/0,75/1× przeciw
  `LINE_UNIT`/`HERO`/`BUILDING`; budynek `NORMAL` — 1/1,5/1×; bohater `HEROIC` —
  1,25/1/0,5×; oddział `SIEGE` — 0,75/0,75/2×. Niewymienione połączenia są
  neutralne (1×). Wieże są szczególnie groźne dla bohaterów, bohaterowie lepiej
  walczą z oddziałami niż z budynkami, a Machina specjalizuje się w oblężeniu.
- Obrażenia zdolności (`ChainLightning`) omijają pancerz i relacje podstawowych
  ataków; leczenie `HolyLight` również nie jest modyfikowane przez pancerz.
  HUD pokazuje kontekstowe role Machiny oraz ofensywną i defensywną charakterystykę
  bohatera, bez dawnej tabeli typów ataku i pancerza.
- Automatyczne aggro z „leashem" (obszarem trzymania) i okresową reasekcją celu.
- Po obraniu mobilnego `CombatUnit` kategorii `UNIT` Piechur, Łucznik, Machina,
  `SuperMinion`, bohater oraz Wysłannik Nawałnicy rezerwują stabilne punkty
  podejścia zamiast wspólnego środka celu. `BUILDING` nie tworzy puli slotów:
  wielu atakujących korzysta wobec Wież i Inhibitorów z dotychczasowego dojścia
  oraz zasięgu liczonego do powierzchni footprintu budynku.
  Fizyczna pojemność pierścienia wynika z promieni uczestników, zasięgu i luzu
  **2**; ranged zachowuje dystans `attack_range − 15`, a nadmiar stabilnie czeka
  poza zasięgiem i awansuje FIFO po zwolnieniu miejsca. Oczekujący Piechur
  okresowo wybiera inny legalny cel w obszarze aggro, jeśli taki istnieje,
  zamiast krążyć wokół pełnego pierścienia. Slot podąża za ruchomym celem na
  dokładnej warstwie navmesha, a sticky łuk dojścia omija footprint celu bez
  zmiany RVO, cooldownu, aggro ani LOS. Endpoint slotu kieruje dojściem, lecz
  nie jest dodatkową bramką ataku: właściciel slotu bojowego, który faktycznie
  znajduje się w bieżącym zasięgu celu, zatrzymuje ruch i atakuje bez oscylowania
  wokół przesuwanego punktu. Bazy nie korzystają z mobilnych slotów: marsz
  zachowuje dotychczasowe kolumny formacji aż do
  ograniczonej strefy stagingu, a osobny koordynator dopiero tam rozdziela cały
  fizycznie dostępny obwód na punkty ataku i stabilne miejsca oczekiwania.
  Pojemność wynika z promieni, zasięgu i luzu, oczekujący nie atakują przez
  tłum, a zniszczenie Bazy zwalnia pulę zbiorczo. Ręczny ruch bohatera i
  podejścia zdolności zachowują dotychczasowe destination.
- Zniszczenie albo DEV-odrodzenie Wieży/Inhibitora nie buduje obu pełnych
  siatek nawigacji w klatce zdarzenia. Zmiany footprintów są scalane według
  rewizji, meshe powstają na workerze, a najnowszy wynik jest atomowo
  podmieniany na głównym wątku; `NavigationServer` synchronizuje podmienione
  meshe w swojej kolejnej iteracji.
- Statyczne occludery korytarzy są wspólnym, autorytatywnym `line-of-sight` dla
  automatycznego i ręcznego targetingu, utrzymania celu, wież, podstawowych
  ataków i zdolności celowanych. Odrzucone `HolyLight` nie zużywa many ani
  cooldownu; `ChainLightning` sprawdza osobno odcinek do pierwszego celu i każdy
  kolejny skok. Drużynowa widoczność i statyczny LOS są łącznymi, niezależnymi
  warunkami rozpoczęcia ofensywnej akcji.

### Bohater
- Ruch (rozkaz przemieszczenia), autoatak, śmierć i bezpłatne odrodzenie. Czas
  odrodzenia jest zamrażany w chwili śmierci i rośnie z niepauzowanym czasem
  symulacji według `min(40 s, 10 s + pełne minuty meczu)`: wynosi 10/20/30/40 s
  na progach 0/10/20/30 minut.
- Złoto, doświadczenie i poziomy (max **12**), mana oraz Święte Światło jako zasób.
- Regeneracja w strefie własnej bazy (blokowana przez pobliskiego wroga).

### Zdolności
- Generyczny runtime obsługuje stabilne sloty **Q/W/E/R**, w tym nienauczoną
  rangę 0, entity/self-cast, zdolność pasywną i widoczny ground-target.
  Player-only HUD pokazuje w tooltipie każdego fragmentu kafelka zwięzły opis
  działania i jeden wiersz na parametr. Wymagany poziom, mana, cooldown oraz
  wszystkie wartości z autorytatywnego preview są zapisane jako sekwencje rang
  (`100/200/▶300◀/400`), z dodatkowym wyróżnieniem wartości aktualnej;
  nienauczona zdolność pozostaje oznaczona jako `NIENAUCZONA`. Q/W/E/R z
  klawiatury i kliknięcia trafiają do wspólnego API, ale panel przeciwnika nie
  ujawnia jego buildu, rang ani cooldownów.
- Stała, zarezerwowana stopka panelu wybranej, żywej jednostki pokazuje
  stabilne kwadratowe kafelki
  aktywnych efektów: `SteadfastFormation`, `OathShield`, `RepulsionSeal`,
  `PolarityKnot` i `TempestStride`, wraz z polaryzacją i czasem. Ikona pochodzi
  z definicji źródłowej zdolności, a jej brak ma jednoznaczny symbol zastępczy;
  kafelek modyfikatora statystyki nie powtarza liczbowego bonusu z karty
  jednostki. Kafelek jest aktywnym celem hover: własny dymek pojawia się od razu
  i literalnie wykorzystuje nazwę oraz opis zdolności; efekt czasowy aktualizuje
  countdown na kafelku, a efekt stały nie pokazuje fałszywego timera. Stopka nie
  zakrywa statystyk ani Q/W/E/R przy 720p–4K. Widoczny
  przeciwnik ujawnia tylko rzeczywisty skutek; utrata wizji lub `LAST_KNOWN`
  natychmiast czyści pasek. Dev-only `god mode` nie jest buffem.
- **HolyLight:** leczy ranny, żywy i przyjazny `LINE_UNIT` za
  **200/250/300/350** przy koszcie **65/70/75/80 many**; cooldown 5 s, zasięg 80.
  Bohaterowie, budynki, rzucający, pełne HP, martwe cele i wrogowie są odrzucani
  bez kosztu i cooldownu. Zdolność nie ma ścieżki ofensywnej.
- **OathShield:** W Strażnika natychmiast nakłada na niego tarczę
  **100/150/200/250** na 5 s za **55/60/65/70 many**, z cooldownem
  **14/13/12/11 s**. Bariera po mitigation pochłania także obrażenia `DIRECT`;
  nadwyżka tego samego trafienia przechodzi w HP.
- **SteadfastFormation:** pasywne E Strażnika daje pobliskim przyjaznym
  `LINE_UNIT` (w tym `SuperMinion`) **+1/+2/+3/+4 pancerza** w promieniu 90.
  Równorzędne źródła nie sumują się — wygrywa najwyższe — a bonus składa się z
  rozwojem Pancerza i modyfikatorami z innych grup bez mutowania bazowego profilu
  i bez wzmacniania ataku. Karta jednostki pokazuje bazę osobno oraz łączną sumę
  ulepszeń i aktywnych modyfikatorów.
- **RepulsionSeal:** R Strażnika przyjmuje widoczny, legalny punkt także poza
  zasięgiem 110 i najpierw prowadzi bohatera do zasięgu; punkt poza areną,
  ukryty albo bez LOS pozostaje odrzucony. Przygotowanie i telegraf 0,55 s
  zaczynają się dopiero po dojściu, zamrażając wskazane epicentrum. Przy
  rozstrzygnięciu zdolność wybiera ponownie maksymalnie sześć najbliższych
  wrogich `LINE_UNIT`/`HERO` w promieniu 70, zadaje `DIRECT`
  **120/180/240** i spowalnia ruch o **30/35/40%** na 3 s. Koszt wynosi
  **110/140/170 many**, cooldown **60/55/50 s**, a ruch, nowy rozkaz lub śmierć
  przed rozstrzygnięciem anuluje cast bez kosztu. Pierścień trafienia bezpiecznie
  rozszerza się i wygasza alfę materiału przez dotychczasowe 0,45 s.
- **ChainLightning:** zadaje `DIRECT` pierwszemu celowi **100/140/180/210**,
  trafia maksymalnie **3/4/5/6** wrogich `LINE_UNIT` lub `HERO`, kosztuje
  **60/70/80/90 many** i ma cooldown 8 s. Budynki są nielegalne i są pomijane
  przez kolejne skoki; pełny łańcuch zadaje surowo 215/364/540/693.
- **PolarityKnot:** W Tkacza po przygotowaniu 0,35 s unieruchamia widocznego
  wrogiego combatanta na **1/1,25/1,5/1,75 s** w zasięgu 160. Root blokuje tylko
  translację — cel nadal walczy i rzuca zdolności. Koszt wynosi **65/70/75/80
  many**, cooldown **14/13/12/11 s**; budynki są nielegalne.
- **TempestStride:** natychmiastowe E przyspiesza ruch Tkacza o
  **25/30/35/40%** na 3 s za **55/60/65/70 many**, z cooldownem
  **15/14/13/12 s**. Nie przerywa ruchu ani autoataku i przekazuje ten sam efekt
  aktywnemu Wysłannikowi w promieniu 120. Przyspieszenie mnoży się ze slowem,
  a root ma pierwszeństwo i daje efektywny ruch 0.
- **TempestEnvoy:** R po przygotowaniu 0,60 s przywołuje w widocznym, legalnym
  punkcie pełnego navmesha bohatera jednego czasowego Wysłannika Nawałnicy.
  Rangi 1–3 dają mu **320/440/560 HP**, **0/1/2 pancerza**, obrażenia
  **20–24/27–33/34–42** co **1,5/1,4/1,3 s** i czas życia **30/32/35 s**.
  Koszt to **180/240/300 many**, cooldown **80/70/60 s**. Wysłannik podąża za
  właścicielem, autonomicznie walczy i jest widoczny w snapshotach jako
  `SUPPORT`; ponowny legalny cast atomowo zastępuje poprzedniego, a śmierć
  właściciela, eliminacja drużyny, restart, koniec meczu i timeout usuwają go
  bez nagrody.
- Bohater dostaje dokładnie jeden punkt zdolności na każdym poziomie 2–12.
  Q/W/E mają progi rang **1/3/5/7**, a R **6/9/12**. Bot Normal Strażnika kupuje
  deterministycznie Q4/W3/E2/R3 i ocenia aktywne rzuty co 0,5 s w kolejności:
  awaryjne W → kwalifikujące R → presyjne W → Q, wyłącznie na team-safe
  snapshocie i bez aktywnych castów podczas Odnowy. R może objąć samotnego,
  aktualnie widocznego wrogiego bohatera przy **≤50% HP**.

### Ekonomia
- Start **200 złota** + **1 g/s** pasywnie. Last-hit Piechura/Łucznika/Machiny
  daje odpowiednio **5/7/10 złota**, Wieży **100**, a Bazy **300**. Bohater nie
  przyznaje złota ani XP; budynki również nie przyznają XP.
- **Doświadczenie (kill-credit + promień):** bohater dostaje **20 XP**, gdy wroga
  **jednostka** (nie budynek) ginie z ręki dowolnej jednostki **jego drużyny**
  (w tym samego bohatera) **i** bohater w tym momencie stoi w promieniu
  uczestnictwa **R** od miejsca śmierci. R jest niezależnym parametrem danych,
  mniejszym niż i nieoparty na promieniu aggro. Zabity obrażeniami wroga
  Wysłannik daje **8/12/16 złota** według rangi i podlega tej samej nagrodzie
  uczestnictwa **20 XP**; timeout i jawne sprzątanie nie dają nagród. Dobicie
  wrogiej bazy nie daje XP.

### Rozwój drużyny i bohatera
- Drużynowe gałęzie **Atak**, **Pancerz** i **Budownictwo** mają po 5 poziomów
  za 150/300/600/900/1200 złota. Skumulowane bonusy L1–L5 wynoszą:
  Atak +10/20/30/40/55% bazowych obrażeń, Pancerz +2/4/6/8/11, a
  Budownictwo +5/10/15/20/30% bazowego HP i +1/2/3/4/5 pancerza Bazy.
  L4→L5 jest capstone'em P1: +15 pp Ataku, +3 Pancerza oraz +10 pp HP/+1
  pancerza Bazy. Budownictwo wzmacnia wyłącznie Bazę, zachowując przy zakupie
  absolutną liczbę brakujących HP; Baza przechodzi z 5000 HP/5 pancerza na L0
  do 6500 HP/10 pancerza na L5.
- Atak i Pancerz dziedziczą wyłącznie jednostki z authored opt-in
  `receives_army_upgrades`: Piechur, Łucznik, Machina i `SuperMinion`.
  Kategoria `LINE_UNIT` sama nie wystarcza, dlatego bohaterowie, budynki,
  summony i `TempestEnvoy` pozostają bez tych bonusów. Bot Normal po pełnym
  składzie wyrównuje najniższą gałąź z remisem Atak → Pancerz → Budownictwo,
  osiągając L4/L4/L4 przed zwykłym Atakiem L5; awaryjne Budownictwo może dojść
  do L5 wcześniej.
- Atrybuty bohatera **STR/AGI/INT** korzystają ze wspólnego kalkulatora;
  1 punkt AGI daje 1% szybkości ataku, a efektywny cooldown bohaterów na
  poziomach 1–12 pozostaje w przedziale około 1,60–1,84 s. Bohater zdobywa
  11 punktów zdolności na poziomach 2–12 i ręcznie rozdziela je między Q/W/E/R.

### Bohaterowie
- **Strażnik** — melee/frontline z bazowym atakiem 11–17 co 2,20 s; na poziomach
  1/7/12 ma odpowiednio 500/900/1225 HP oraz 27–33/43–49/56–62 obrażeń.
  Jego pełny zestaw to lecznicze **Święte Światło** (`HolyLight`), tarcza
  **Tarcza Przysięgi** (`OathShield`), aura **Szyk Niezłomnych**
  (`SteadfastFormation`) i obszarowa **Pieczęć Odparcia** (`RepulsionSeal`).
- **Tkacz Burz** — ranged/controller z bazowym atakiem 8–12 co 2,13 s; na
  poziomach 1/7/12 ma 410/635/835 HP oraz 32–36/50–54/65–69 obrażeń. Jego Q to
  **Piorun Łańcuchowy** (`ChainLightning`), W to **Węzeł Polaryzacji**
  (`PolarityKnot`), E to **Krok Nawałnicy** (`TempestStride`), a R przywołuje
  czasowego **Wysłannika Nawałnicy** (`TempestEnvoy`).
- Duplikaty bohaterów między drużynami są dozwolone.

### Stabilizacja buildu (F3)
- Każdy nowy mecz — pierwszy start, rewanż i powrót przez „Zmień wybór” —
  zaczyna w tempie **1.0×**, a DEV TOOLS zawsze zaznacza tę faktyczną wartość.
- Komunikaty o stanie meczu dobierają naturalną szerokość krótkiego tekstu;
  długi tekst ma limit bezpieczny dla aktualnego viewportu, zawija się i zwiększa
  wysokość bez ucinania treści (720p–4K).
- Eliminacja bazy beznagrodowo niszczy wszystkie pozostałe wieże jej drużyny;
  świat, snapshot oraz minimapa od razu pokazują ich stan zniszczenia.
- **Święte Światło** leczy wyłącznie inny żywy, ranny i przyjazny `LINE_UNIT`.
  Rzucający, bohaterowie, budynki, pełne HP, wrogowie oraz martwe cele są
  odrzucane bez many i cooldownu.
- Ekran przygotowania zawsze ma od razu wybrane: **Czerwona drużyna** i
  **Strażnik**. Stałe saldo złota pozostaje wyłącznie w górnym pasku HUD.

### Ekran główny i menu aplikacji
- Każde świeże uruchomienie aplikacji zaczyna się na pełnoekranowym menu
  głównym, bez aktywnej instancji meczu. Cztery akcje: **Single Player**,
  nieaktywny **Multiplayer** (oznaczenie „Wkrótce”, nie tworzy lobby ani kodu
  sieciowego), **Opcje** i **Wyjdź**.
- **Single Player** otwiera przygotowanie meczu. Powrót do menu (Wstecz albo
  `Esc` na ekranie przygotowania) zachowuje bieżący układ uczestników i wybór
  bohatera przez całe uruchomienie aplikacji; kolejne wejście w **Single
  Player** pokazuje ostatnią konfigurację. Zamknięcie aplikacji zeruje tę
  pamięć — następny start wraca do domyślnych wartości.
- **Opcje** z menu głównego korzystają z tego samego, jednego źródła ustawień
  co menu meczu (kamera, rozdzielczość); zmiana rozdzielczości stosuje się od
  razu, tryb kamery ustawia domyślny dla następnego meczu, obie wartości trwają
  między uruchomieniami.
- **Wyjdź** i `Esc` w menu głównym otwierają modalne potwierdzenie zamknięcia
  aplikacji; dopiero potwierdzenie zamyka okno, anulowanie wraca do menu.
- Menu meczu ma osobną akcję **Powrót do menu**, odrębną od **Powrót do
  lobby**. Obie akcje otwierają modalne potwierdzenie utraty aktywnego
  przebiegu; samo otwarcie nie zmienia stanu pauzy (działająca symulacja gra
  dalej w tle, spauzowana zostaje spauzowana). Potwierdzenie **Powrót do
  menu** niszczy aktywną sesję (mecz, boty, aktorów, zegary), normalizuje
  globalną pauzę i wraca do menu głównego; potwierdzenie **Powrót do lobby**
  niszczy sesję i wraca do przygotowania meczu z zachowanym układem
  uczestników i bohaterów. Anulowanie każdego z dwóch potwierdzeń przywraca
  menu meczu bez zmiany wcześniejszego stanu.
- Ekran wyniku ma wyłącznie dwie akcje: **Zagraj ponownie** (rewanż z tym samym
  układem uczestników i nowym seedem) i **Powrót do menu** (bez potwierdzenia,
  bo sesja jest już zakończona) — pozycja **Zmień wybór** została z niego
  usunięta; zmiana konfiguracji wymaga powrotu do menu i ponownego wejścia w
  **Single Player**.

### Przygotowanie meczu
- Cztery stałe sloty można niezależnie ustawić jako `HUMAN` albo `CPU`; legalne
  konfiguracje zawierają zero lub jednego człowieka. Wybranie nowego `HUMAN`
  automatycznie przełącza poprzedniego na `CPU`, a wyłączenie ostatniego człowieka
  uruchamia obserwacyjny wariant `4 CPU`. Świeży start domyślnie ustawia Czerwoną
  jako `HUMAN`, pozostałe jako `CPU` oraz wybiera Strażnika.
- „Zagraj ponownie” i „Zmień wybór” zachowują pełny układ participantów; kolejny
  pełny przebieg dostaje nowy seed meczu. W `4 CPU` swobodna kamera, minimapa,
  selekcja encji, diagnostyka i dev tools pozostają dostępne, natomiast zwykłe
  akcje HUD i komendy bohatera są read-only. Użytkownik ma jawny pełny snapshot
  obserwatora, lecz każdy z czterech botów nadal otrzymuje własny team-safe snapshot.

### Interfejs (HUD)
- Panele encji, pasek zdolności Q/W/E/R, minimapa, komunikaty meczu, ekwipunek/
  rozwój, menu meczu, dostępność (symbole drużyn) i skalowanie 720p–4K. W panelu
  bohatera zasoby tworzą jeden poziomy wiersz, a karty ataku i pancerza leżą obok
  siebie, dzięki czemu portret i cała zawartość mieszczą się w tej samej ramie.
- `Esc` otwiera i zamyka menu meczu bez automatycznej zmiany pauzy. Główna
  lista zawiera kolejno **Wróć do gry**, **Pauza/Wznów**, **Restart**, **Opcje**,
  **Powrót do lobby** i **Powrót do menu**. Zamknięcie menu podczas pauzy
  pozostawia grę zatrzymaną; kamera i rozdzielczość są dostępne w podmenu
  **Opcje**. Restart i **Powrót do menu** wymagają osobnego potwierdzenia (bez
  zmiany stanu pauzy przy samym otwarciu modala); **Powrót do menu** po
  potwierdzeniu niszczy aktywną sesję i wraca do ekranu głównego, natomiast
  **Powrót do lobby** zachowuje układ uczestników/bohaterów i tworzy nowy seed.
- Tryb kamery, jawny przełącznik **Wymuś pełny ekran** i rozdzielczość z listy
  `1280×720`, `1600×900`, `1920×1080`, `2560×1440`, `3840×2160` stosują się
  natychmiast i są zapisywane lokalnie między meczami oraz uruchomieniami
  aplikacji. Fullscreen używa bieżącej rozdzielczości monitora, dlatego lista
  rozdzielczości pozostaje wtedy nieaktywna; zapamiętany rozmiar wraca po
  przełączeniu do okna. Obserwator `4 CPU` ma te same prawa do pauzy i restartu
  oraz niewielki stały wskaźnik aktywnej omniscience.
- W meczu z `HUMAN` lewy górny portret pokazuje HP, manę, poziom, czas odrodzenia
  i niewydane punkty zdolności. Kliknięcie centruje kamerę na żywym bohaterze albo
  miejscu jego śmierci. W `4 CPU` portret i górne saldo złota są ukryte.
- Minimapa nie pokazuje dekoracyjnych strzałek tras. Ostatnio wskazana encja ma
  trwały biały obrys, zachowany po kliknięciu pustego świata i usuwany po zniknięciu
  encji. „STAN BAZ” pokazuje zabójstwa i śmierci bohaterów oraz ich last-hity na
  jednostkach liniowych; omniscientny obserwator widzi pełny rozwój drużyn tylko
  do odczytu.
- Pierwszy komunikat po uruchomieniu korzysta z tego samego ograniczonego,
  zależnego od treści layoutu co wszystkie późniejsze komunikaty.
- Overlaye nad jednostkami (paski HP/many, etykiety drużyny/nazwy/odnowy,
  countdown Inhibitora oraz teksty zdolności, statusów i obrażeń) mają wspólny
  minimalny rozmiar i obrys oraz **stały rozmiar ekranowy** niezależnie od zoomu
  i trybu kamery — kompensacja skali w świecie względem odległości kamery
  (perspektywa) lub rozmiaru (ortho), z górnym limitem (clamp), by overlay nie
  rósł ponad jednostkę. Pasek odrodzenia Inhibitora ma powiększoną belkę i
  etykietę, a nazwy oraz status odnowy bohaterów mają większą skalę autorską.
  Złoty tekst nagrody zachowuje dotychczasową, osobną prezentację.
  Ułożone jeden nad drugim paski HP/many bohatera skalują się **jako
  jeden sztywny zestaw** (wspólny pivot), więc ich wzajemny odstęp jest stały na
  ekranie i paski nie nachodzą na siebie przy oddalaniu. Diegetyczne markery
  naziemne (ringi zasięgu/zaznaczenia, marker ruchu) pozostają skalowane ze
  światem, bo kodują realny dystans.
- Budynki (bazy) pokazują pasek HP w świecie **tylko gdy są aktualnie zaznaczone**
  (fokus zaznaczenia). Nad Bazą nie ma stałej nazwy drużyny ani tekstowego HP;
  czasowy komunikat aktywnej strefy odnowy pozostaje informacją użytkową. Pasek
  jest **proporcjonalnie większy** od paska jednostki (skala względem promienia
  bazy vs jednostki), więc pasuje do skali budynku, i zachowuje kompensację
  rozmiaru ekranowego. Pasek chowa się przy odznaczeniu i po zniszczeniu bazy.

### Kamera
- Widok „jak WC3": kamera **perspektywiczna**, bez obrotu. Zoom to **odległość
  kamery od punktu na ziemi**, a kąt jest z nią **sprzężony**: przy **przybliżeniu**
  kamera schodzi **nisko i blisko, pod płytkim kątem z widocznym horyzontem**
  (~20° od poziomu, klimatyczny wgląd w głąb mapy), a przy **oddalaniu unosi się
  w stromy widok taktyczny z góry** (~75°, kamera wysoko). Przejście kąta jest **nieliniowe
  (ease-out)** — przy oddalaniu widok szybko przechodzi w top-down, a płytki kąt
  z horyzontem pojawia się dopiero przy pełnym przybliżeniu. Przesuwanie:
  **wyłącznie strzałki**,
  **edge-scroll** (kursor przy krawędzi ekranu, aktywny tylko gdy okno ma fokus)
  oraz pan **środkowym przyciskiem** myszy; zoom kółkiem w granicach zależnych od
  areny. **Spacja** centruje kamerę na bohaterze gracza (jednorazowy skok, bez
  trwałego podążania). Ruch kamery jest clampowany do obrysu areny plus
  konfigurowalny margines, więc cel nie wyjeżdża poza mapę.
- Narzędzie strojenia (dev): w menu **DEV TOOLS** przycisk „Kamera" przełącza
  projekcję między **izometryczną** (perspektywiczna, sprzężony kąt) a **oryginalną
  ortograficzną** (płaski widok WC3 pod stałym kątem ~50°, zoom przez rozmiar),
  zachowując bieżący fokus i zoom danego trybu. Panel diagnostyczny **F3** pokazuje
  na żywo dane kamery (tryb, kąt, wysokość, dystans/rozmiar, FOV, punkt fokusu)
  jako punkt odniesienia przy strojeniu.

### Boty
- Każdy slot `CPU`, także Czerwony w `4 CPU`, korzysta z jednego uczciwego profilu
  **Normal**: tych samych cen, statystyk i API co człowiek oraz wyłącznie własnego
  team-safe snapshotu bieżącej wizji, pamięci struktur i publicznego lifecycle
  Inhibitorów.
- Bot Strażnika rozwija pełny zestaw Q4/W3/E2/R3, a Tkacz kupuje dokładnie
  **E,Q,W,Q,R,Q,E,R,W,E,R** (Q4/W2/E3/R3). Tkacz ocenia aktywne rzuty w
  kolejności: awaryjne E → W → R → Q → presyjne E; kandydatów punktu R
  weryfikuje tym samym walidatorem widoczności, zasięgu, LOS i navmesha co gracz.
  Presyjne E wymaga co najmniej **50% HP** bohatera, aktywnego Wysłannika,
  wrogiego bohatera w oknie **100–220** i braku wroga bliżej niż **90**.
  Bot prowadzi bohatera przez Recovery, obronę Bazy, bezpieczeństwo Wieży i
  eskortę stałej kolejności linii. Za otwartą uznaje linię dopiero po rozpoznaniu
  zniszczenia T1, T2 i T3 oraz publicznym
  zniszczeniu Inhibitora; zapamiętuje pierwszą
  otwartą linię `diagonal → side_left → side_right`, eskortuje na niej własną
  falę, a bez fali czeka przy własnej T3 zamiast samotnie atakować Bazę.
- Recovery zaczyna się przy **25% HP** i kończy po odzyskaniu **40% HP**, bez
  oczekiwania na pełne zdrowie. W zwykłej eskorcie bohater może pozostać pod
  wybraną wrogą Wieżą przy co najmniej **40% HP** i dwóch żywych własnych
  `LINE_UNIT` pod zasięgiem dokładnie tej Wieży; w przeciwnym razie wybiera
  `TOWER_SAFETY`. Podąża za falą w odległości równej połowie własnego zasięgu
  podstawowego ataku. Recovery i obrona Bazy przerywają natarcie bez utraty
  zapamiętanej linii; `OPEN_BASE_ASSAULT` ma pierwszeństwo przed lokalnym
  bezpieczeństwem Wieży. Bohaterowie CPU spawnują się, giną, odradzają i
  przestają działać po eliminacji drużyny.

### Dev tools (testowanie mechanik)
- Menu **DEV TOOLS** wykonuje wszystkie akcje deweloperskie przez dedykowany,
  dev-only serwis (`DevCommandService`) — HUD emituje intencje, serwis je
  wykonuje; fasada `Match` trzyma tylko cienkie delegaty.
- **Gizmo zasięgów:** przełącznik on/off pokazuje w świecie, w prawdziwej skali,
  promień **aggro** oraz promień **uczestnictwa XP** każdej żywej jednostki;
  zakres „wszystkie jednostki" albo jedna wybrana drużyna; wyłącznie
  prezentacyjne — nic nie mutuje.
- **Ustaw poziom bohatera (per drużyna):** ustawia bohatera na dowolny poziom
  w zakresie **1..max**, gdzie max jest czytany z konfiguracji balansu
  (`maximum_hero_level`) — zmiana tej wartości rozszerza narzędzie automatycznie.
  Zmiana poziomu przelicza i stosuje statystyki bohatera od razu.
- **Zabij zaznaczone entity:** usuwa zaznaczoną **jednostkę liniową, bohatera,
  Wieżę, Inhibitor lub Bazę** (klik w świat → fokus zaznaczenia → akcja w menu).
  Bohater ginie i wchodzi w normalny cykl odrodzenia; Baza jest trwale
  zniszczona (jak „zniszcz bazę"), Wieża pozostaje zniszczona i odblokowuje
  dalszą część własnej linii, a DEV-destrukcja odblokowanego Inhibitora wybiera
  normalnego beneficjenta `SuperMinion` oraz uruchamia jego 90-sekundowy respawn,
  ale nie przyznaje nagrody za brak atakującego.
- **God mode (per drużyna):** przełącznik czyni **całą frakcję** wybranej drużyny
  (bohatera, wszystkie żywe jednostki liniowe, Wieże, Inhibitory i Bazę)
  niezniszczalną — odrzuca każde obrażenia, dopóki nie zostanie wyłączony.
  Obejmuje też jednostki utworzone później (nowa fala, odrodzony bohater),
  dopóki przełącznik jest włączony.
- **Mgła wojny:** przełącznik DEV pokazuje jej aktualny stan (`WŁ`/`WYŁ`) i po
  wyłączeniu odsłania pełny świat, minimapę oraz strategiczne dane wyłącznie
  lokalnemu obserwatorowi; nie zmienia snapshotów botów. Po eliminacji człowieka
  pełne DEV TOOLS, F3 i tempo gry pozostają aktywne.
- **Flaga dev:** narzędzia domyślnie widoczne (mechanizm ukrywania istnieje na
  przyszłość, bez włączonej polityki wyłączania na wydanie).
- **Wskrześ struktury linii (per drużyna):** przywraca wszystkie zniszczone
  T1/T2/T3 i Inhibitory wybranej drużyny do pełnego zdrowia oraz odtwarza ich
  pełne bramkowanie.

## Status rozwoju

**G — Więcej poziomów obecnych ulepszeń** jest `UKOŃCZONY` na wersji
**0.410**. Atak, Pancerz i Budownictwo obsługują L1–L5, wspólną tabelę cen,
capstone P1, jawny opt-in odbiorców, skumulowany preview HUD i uczciwą ścieżkę
botów. Testy punktowe oraz pełna regresja headless `93/93` są zielone;
etap implementacyjny i automatyczna walidacja są zamknięte. Użytkownik świadomie
odroczył ręczny smoke F5 do późniejszej promocji na `main`; diagnostyka `4 CPU`
pozostaje obserwacją, a nie bramką tego etapu. Kontrakt:
`docs/spec/archive/G-wiecej-poziomow-obecnych-ulepszen.md`.

**G.1 — Checkpoint jakości po G** jest `W TRAKCIE`. Podprzyrost
**G.1.0 — Stabilność buildu i czysta diagnostyka testów** jest `UKOŃCZONY`:
sześć testów zwalnia już własne fixture'y bez rzeczywistych wycieków
teardown/RID, a trzy jawnie sklasyfikowane logi zawierają wyłącznie niezmieniony
cache skryptów Godota 4.7.1, bez żywych `Node`-ów, RID-ów i instancji
domenowych. Wspólny przebieg punktowy `12/12` jest zielony. Użytkownik świadomie
odroczył ręczny smoke F5 do zbiorczej bramki agregatu G.1; nie został on
wykonany w tym podprzyroście. Kontrakt:
`docs/spec/archive/G.1.0-stabilnosc-buildu-i-czysta-diagnostyka.md`.

Podprzyrost **G.1.1 — Autoryzacja akcji i kontrakt gotowości sieciowej** jest
`UKOŃCZONY`. Cztery rodziny intencji przedmiotowych lokalnego HUD przechodzą
przez jeden guard własności drużyny; obce, puste i nieistniejące identyfikatory
są odrzucane przed serwisami bez mutacji lub invalidacji snapshotu. Legalne
zakupy, sprzedaż, użycie i przeniesienie zachowują dotychczasowe skutki.
Skupiony przebieg `5/5` jest zielony; pełna regresja i ręczny F5 pozostają
odroczonymi bramkami agregatu G.1. Kontrakt:
`docs/spec/archive/G.1.1-autoryzacja-akcji-i-kontrakt-sieciowy.md`.

Podprzyrost **G.1.2 — Bardziej ofensywna polityka botów Normal** jest
`UKOŃCZONY`. Profil Normal używa progów Recovery **0,25/0,40**, warunkowego
tower dive **0,40 + 2 LINE_UNIT**, dystansu eskorty `attack_range × 0,5`
i objazdu do sklepu tylko podczas Recovery. Strażnik stosuje kolejność
awaryjne W → R → presyjne W → Q, a Tkacz granicę presyjnego E **0,50**.
Skupiony przebieg `6/6` jest zielony. Diagnostyczne A/B pozostaje bramką
ręczną, ponieważ istniejący tracker nie zapisuje wymaganych metryk zachowania,
a przyrost nie dodaje trwałej telemetrii. Pełna regresja i ręczny F5 pozostają
po stronie użytkownika. Kontrakt:
`docs/spec/archive/G.1.2-ofensywna-polityka-botow-normal.md`.

Podprzyrost **G.1.3 — Fundament lokalizacji i granica prezentacji** jest
`UKOŃCZONY`. Godot ładuje natywne katalogi PO `pl`/`en`, a bezstanowe `UiText`
i presenter sklepu tłumaczą stabilne klucze semantyczne z nazwanymi
placeholderami i pluralami. Snapshoty sklepu/ekwipunku zachowują wyłącznie
dane maszynowe, zaś oba panele wyprowadzają tekst lokalnie z `item_id` i kodów.
Skupiony przebieg `6/6` jest zielony; pełna regresja i ręczny F5 pozostają po
stronie użytkownika. Kontrakt:
`docs/spec/archive/G.1.3-fundament-lokalizacji-i-granica-prezentacji.md`.

Podprzyrost **G.1.4 — Przełącznik PL/EN i lokalizacja powłoki aplikacji** jest
`UKOŃCZONY`. Locale jest trwałą, lokalną preferencją `LocalUserSettings`;
obie drogi do Opcji trafiają do jednego handlera `GameRoot`, a istniejące
widżety powłoki odświeżają tekst w miejscu bez mutacji stanu aplikacji lub
meczu. Presenter mapuje stabilne ID i kody na wspólne klucze PO, a brak
mapowania pozostaje surowym kluczem diagnostycznym. Skupiony przebieg `10/10`
jest zielony; pełna regresja i ręczny F5 pozostają po stronie użytkownika.
Kontrakt:
`docs/spec/archive/G.1.4-przelacznik-pl-en-i-lokalizacja-powloki-aplikacji.md`.

Podprzyrost **G.1.5 — Pełna lokalizacja interfejsu meczu** jest `UKOŃCZONY`.
HUD i tekst świata renderują PL/EN z maszynowych ID, kodów, enumów i typowanych
payloadów; zmiana locale w aktywnym meczu odświeża widoczny i oczekujący tekst
w miejscu bez mutacji snapshotu, fokusu, timerów ani stanu symulacji.
Przekrojowy audyt źródeł/runtime oraz wymagany przebieg punktowy `15/15` są
zielone; pełna regresja i ręczny F5 pozostają po stronie użytkownika. Kontrakt:
`docs/spec/archive/G.1.5-pelna-lokalizacja-interfejsu-meczu.md`.

Podprzyrost **G.1.6 — Autorski katalog ikon zdolności i przedmiotów** jest
`UKOŃCZONY`. Osiem aktywnych zdolności i trzynaście przedmiotów ma finalne,
nieprzezroczyste ikony PNG 512×512 pod deterministycznymi ścieżkami opartymi
na stabilnym ID. Data-only `UiIconCatalog` mapuje wyłącznie `ability_id` oraz
`item_id` na `Texture2D`, bez zależności od locale, HUD-u i symulacji; nieznane
ID zwraca `null` diagnostycznie. Widoczne podłączenie katalogu do slotów należy
do G.1.7. Import oraz skupiony przebieg `3/3` są zielone; pełna regresja i
ręczny F5 pozostają po stronie użytkownika. Kontrakt:
`docs/spec/archive/G.1.6-autorski-katalog-ikon-zdolnosci-i-przedmiotow.md`.
