---
name: godot-headless-testing
description: Jak uruchamiać regresję i pojedyncze testy Godota w trybie headless na Windows dla projektu Piechota Frenzy (runner tests/run_all.ps1).
---

# Godot headless testing — Piechota Frenzy

Ten projekt ma własny runner PowerShell: **`tests/run_all.ps1`**. Testy to skrypty
`tests/test_*.gd`, z których każdy `extends SceneTree` i jest uruchamiany przez
Godota headless. Lista testów jest w `tests/test_manifest.json` (obecnie 76).

## Wymagania

- **Ścieżka do pliku wykonywalnego Godota 4.7.1** (parametr `-GodotPath`).
  Runner nie zgadnie jej sam.
- PowerShell (Windows). Uruchamiać z **katalogu głównego projektu**.
- Jeśli PowerShell blokuje skrypt (`running scripts is disabled on this system`),
  uruchom przez `powershell -ExecutionPolicy Bypass -Command "& '.\tests\run_all.ps1' ..."`.

### Jak znaleźć ścieżkę do Godota (Windows)

- Godot to pojedynczy plik `.exe` (np. `Godot_v4.7.1-stable_win64.exe`) tam, gdzie
  go rozpakowałeś (często `Downloads`, `Program Files`, albo własny folder).
- W razie wątpliwości wyszukaj w Eksploratorze `Godot*.exe` i skopiuj pełną ścieżkę.
- Zapisz ją sobie — będzie potrzebna za każdym razem.

## macOS — uruchamianie bez PowerShell (`tests/run_all.sh`)

Na Macu **nie ma PowerShell**, więc jest natywny runner **`tests/run_all.sh`**
(bash + python3) odwzorowujący `run_all.ps1`: ta sama walidacja manifestu, filtr
`-t/--test-id`, logi w `tests/.test-results/`, te same kody wyjścia. Auto-wykrywa
Godota (bundle Steam → `~/Applications` → `PATH`).

```bash
./tests/run_all.sh                       # pełna regresja
./tests/run_all.sh -t lane_composition   # jeden test (szybki sygnał)
./tests/run_all.sh -t army_attack_upgrade,developer_tools
./tests/run_all.sh --validate-only       # tylko walidacja manifestu (bez Godota)
./tests/run_all.sh -c                     # nie przerywaj na pierwszym failu
./tests/run_all.sh -g "/pełna/ścieżka/Godot"   # jawna binarka
```

Pod maską (albo gdy chcesz odpalić bez runnera): Godot 4.7.1 bywa zainstalowany przez Steam.
Binarka wykonywalna siedzi **wewnątrz bundla** `.app/Contents/MacOS/Godot`:

```
/Users/<user>/Library/Application Support/Steam/steamapps/common/Godot Engine/Godot.app/Contents/MacOS/Godot
```

(`--version` → `4.7.1.stable...`). `run_all.ps1` się nie odpali (brak `pwsh`),
ale **odtwarzasz jego wywołanie 1:1** — runner uruchamia każdy test dokładnie tak:

```bash
GODOT="/Users/<user>/Library/Application Support/Steam/steamapps/common/Godot Engine/Godot.app/Contents/MacOS/Godot"
"$GODOT" --headless --path "$(pwd)" --script res://tests/test_<id>.gd
```

- **`exit 0` = PASS**, `≠0` = liczba failów (`quit(_failure_count)`); dokładnie ta
  sama semantyka co runner.
- Ostrzeżenia `ObjectDB instances were leaked` / `resources still in use` /
  `RID allocations ... leaked` na końcu są **normalne** dla testów `SceneTree` —
  nie oznaczają porażki (patrz exit code).
- Nowy `class_name`/zasób → najpierw skan importu (`"$GODOT" --headless --path . --import`),
  tak samo jak na Windows.
- **Brak `timeout`** w domyślnym macOS bash — `run_all.sh` użyje `gtimeout`/`timeout`
  jeśli jest, inaczej ma własny fallback (hang → 124, jak GNU `timeout`).
- Pełną regresję pętlą po manifeście robi za Ciebie `./tests/run_all.sh`
  (albo `-c`, by zobaczyć wszystkie faile naraz).

> To daje agentowi na Macu pełny „szybki sygnał" testów punktowych bez Windows.
> Bramki procesu bez zmian: **pełną regresję i smoke F5 nadal odpala użytkownik**.

## macOS — dashboard HTML (`tests/run_dashboard.sh`)

Port `tests/run_dashboard.ps1` na bash (bez PowerShell): generuje ten sam
samodzielny raport HTML co Windows (`tests/.test-results/dashboard.html`) —
karty podsumowania, filtry, wyszukiwarka, rozwijane logi stdout/stderr per test.
Waliduje manifest delegując do `run_all.sh --validate-only` (jedno źródło
prawdy), potem uruchamia **każdy** wybrany test do końca (nigdy nie przerywa na
pierwszym failu — dashboard ma pokazać cały obraz na raz). Auto-wykrywa Godota
tak jak `run_all.sh`.

```bash
./tests/run_dashboard.sh                          # cała regresja
./tests/run_dashboard.sh -t camera_rig,minimap    # podzbiór
./tests/run_dashboard.sh -o                       # otwórz raport po zakończeniu (macOS `open`)
./tests/run_dashboard.sh -g "/pełna/ścieżka/Godot"
```

Exit code = 0 tylko gdy wszystko zielone (jak `run_all.ps1`/`run_all.ps1`).
Nie ma `--validate-only` na tym skrypcie — do samej walidacji użyj
`./tests/run_all.sh --validate-only`.



## Uruchomienie pełnej regresji (Windows)

Z katalogu projektu:

```powershell
.\tests\run_all.ps1 -GodotPath "D:\sciezka\do\Godot_v4.7.1-stable_win64.exe"
```

- Wynik `PASS: 55/55 tests ...` = wszystko zielone.
- Pierwszy błąd zatrzymuje run (chyba że dodasz `-ContinueOnFailure`).
- Logi każdego testu lądują w `tests\.test-results\` (`<id>.stdout.log`,
  `<id>.stderr.log`, `<id>.godot.log`).

## Uruchomienie pojedynczego testu (szybki sygnał)

`-TestId` przyjmuje **id z manifestu = nazwa pliku bez prefiksu `test_`**.
Przykłady id: `army_attack_upgrade`, `bot_hero_lifecycle`, `hud_layout`,
`hero_recovery`, `match_event_recorder`.

```powershell
.\tests\run_all.ps1 -GodotPath "D:\...\Godot.exe" -TestId bot_hero_lifecycle
```

Kilka na raz:

```powershell
.\tests\run_all.ps1 -GodotPath "D:\...\Godot.exe" -TestId army_attack_upgrade -TestId developer_tools
```

## Przydatne przełączniki

| Przełącznik | Do czego |
|-------------|----------|
| `-TestId <id>` | Uruchom tylko wskazane testy (można powtarzać) |
| `-ContinueOnFailure` | Nie przerywaj na pierwszym błędzie (zobacz wszystkie faile) |
| `-ValidateOnly` | Tylko sprawdź poprawność manifestu, bez uruchamiania (nie wymaga `-GodotPath`) |
| `-TimeoutSeconds <n>` | Limit czasu na test (domyślnie 120) |

Walidacja manifestu (szybkie, bez Godota):

```powershell
.\tests\run_all.ps1 -ValidateOnly
```

## Jak czytać porażkę

1. Runner wypisze `FAIL <id> with exit code ...` i ścieżki do logów.
2. Otwórz `tests\.test-results\<id>.stdout.log` — tam jest komunikat testu.
3. `<id>.godot.log` zawiera log silnika (błędy skryptów, asercje).
4. Napraw przyczynę, uruchom ponownie **ten jeden test** (`-TestId <id>`), a gdy
   zielony — pełną regresję.

> **Exit code 124 = timeout, ale prawie zawsze oznacza błąd ładowania/parsowania**
> (nie „wolny test"). Najpierw czytaj `<id>.stderr.log` — typowo znajdziesz tam
> `Parse Error` / `Compilation failed`, przez które scena się nie ładuje i test
> wisi do limitu czasu.

> **`SCRIPT ERROR: ... Nonexistent function 'X (via call)'` ≠ porażka testu.**
> Test kończy się przez `quit(_failure_count)`, a runner patrzy na **exit code**.
> Wywołanie `Object.call("brakująca_metoda")` loguje błąd silnika i **przerywa
> resztę bieżącej funkcji**, ale **nie** zwiększa `_failure_count` — więc zalogowany
> `SCRIPT ERROR` może współistnieć z `PASS`. Diagnozując, ufaj linii `PASS`/exit code
> i komunikatom własnych asercji testu (`_check`), a nie każdej linii błędu silnika.
> (Uwaga: to potrafi maskować przestarzałą linię testu, np. wołanie metody
> przeniesionej w refaktorze do serwisu — realny fail pokaże dopiero exit code.)

## Nowy `class_name` — najpierw skan importu

Runner uruchamia `godot --headless --script ...`, który **nie przeskanowuje**
projektu i czyta globalne klasy z cache (`.godot/global_script_class_cache.cfg`).
Świeżo dodany plik z nowym `class_name` **nie jest jeszcze zarejestrowany** — testy
padną z `Could not find type "NazwaKlasy"` i najczęściej timeoutem (124).

Po dodaniu **każdego** pliku z nowym `class_name` (dotyczy niemal wszystkich zadań
R9…R17: panele, komponenty, sub-configi) uruchom raz skan importu, aby zaktualizować
cache klas globalnych:

```powershell
& "D:\...\Godot.exe" --headless --path . --import
```

To normalny, regenerowalny cache (`.godot/`) — odpowiednik jednorazowego otwarcia
edytora. Dopiero potem odpalaj `run_all.ps1`.

## Systemowe kopie `.gd` psują cache klas nawet poza manifestem testów

Godot skanuje wszystkie skrypty projektu niezależnie od manifestu testów i reguł
`.gitignore`. Kopia typu `service 2.gd` z tym samym `class_name` powoduje
`Class "..." hides a global script class`; filtrowanie jej w runnerze nie pomaga.
Wtórne sidecary mogą mieć wieloczłonowe nazwy, np. `service 2.gd 4.uid`, dlatego
wzorzec sprawdzający tylko numer przed ostatnim rozszerzeniem jest niepełny.

Do diagnostyki szukaj spacji i numeru `2+` przed **dowolnym** członem rozszerzenia:

```bash
python3 - <<'PY'
from pathlib import Path
import re

pattern = re.compile(r" ([2-9][0-9]*)(?=\.)")
for path in sorted(Path(".").rglob("*")):
    if (
        path.is_file()
        and ".git" not in path.parts
        and ".godot" not in path.parts
        and pattern.search(path.name)
    ):
        print(path)
PY
```

Nie usuwaj plików wyłącznie na podstawie nazwy: najpierw potwierdź istnienie
kanonicznego odpowiednika, brak referencji i brak unikalnych zmian, a następnie
przenieś kopie do odwracalnej kwarantanny poza projektem. Sam `.gitignore` nie
rozwiązuje problemu, bo Godot nadal widzi pliki na dysku.

## Węzeł dodany w tym samym kroku skryptu potrzebuje DWÓCH `await process_frame`, żeby zobaczyć jego pierwszy `_process()`

Gdy test w trakcie `_run()` robi `parent.add_child(new_node)` a potem chce
zaobserwować efekt `new_node`'s `_process(delta)` (np. ruch/animację), **jeden**
`await process_frame` **nie wystarczy** — sygnał `process_frame` z bieżącego
kroku skryptu rozstrzyga się na granicy frame'a, ale węzeł dodany w trakcie tego
samego kroku dostaje swoje pierwsze wywołanie `_process()` dopiero w
**następnym** cyklu silnika. Efekt: odczyt stanu po jednym `await process_frame`
widzi wartości **z konstruktora/`configure()`**, nie po żadnym ticku `_process`.
**Napraw przez `await process_frame` dwa razy pod rząd** przed odczytem stanu
zależnego od `_process`. Zdiagnozowane dodając tymczasowy `print()` na wejściu
`_process()` i porównując moment jego wypisania z momentem asercji w logu —
print z `_process` pojawił się **po** logu asercji, mimo że w kodzie asercja
była napisana `await`-em później.

## Testy „forbidden API" skanują surowy tekst źródła — nie tylko kod

Niektóre testy prezentacji (np. `test_storm_weaver_presentation.gd`) sprawdzają
architektoniczną separację przez naiwny skan tekstu pliku
(`source.contains("CombatResolver")` itd.), żeby upewnić się, że warstwa
prezentacji nie odwołuje się do autorytatywnego API walki. To **łapie też
komentarze/doc-comments**, nie tylko żywy kod — dopisanie np. `## ... już
rozliczył trafienie w CombatResolver` w komentarzu w pliku prezentacji
wywali taki test, mimo że kod jest architektonicznie poprawny. Pisząc
komentarze w plikach `scripts/effects/`, unikaj literalnych nazw klas z
warstwy `scripts/match/` (opisuj mechanizm słowami, nie nazwą klasy).

## `Array.filter()` zwraca nietypowaną tablicę — psuje `:=` na wyniku

`var x := some_typed_array.filter(...)[0]` rzuca `Parse Error: Cannot infer the
type of "x" variable`, bo `Array.filter()` (i `.map()`) zawsze zwraca goły
`Array`, nawet gdy wejście jest `Array[T]`. To rekurencyjnie wraca w testach,
które filtrują `get_team_bases()`/`config.base_config.teams`/podobne typowane
listy. **Napraw przez wypisanie typu jawnie** po lewej stronie, nie `:=`:

```gdscript
var team_base: TeamBase = match_instance.get_team_bases().filter(
    func(base: TeamBase) -> bool: return base.get_team().team_id == team_id
)[0]
```

## Cache źródeł wizji odświeża się najwyżej raz na klatkę fizyki

`TeamVisibilityService` kluczuje listę źródeł przez `Engine.get_physics_frames()`.
Jeśli fixture utworzy falę albo zarejestruje jednostkę po pierwszym odczycie wizji
w tej samej klatce, samo `_invalidate_battlefield_snapshots()` nie przebuduje tego
cache. Przed snapshotem, target acquisition albo castem zrób `await physics_frame`.
Dla generycznego `CombatUnit` bez definicji użyj dodatkowo
`register_vision_range_override()` i prawdziwego, skonfigurowanego `team_id` —
inaczej test double nie jest źródłem wizji i wzajemna widoczność poprawnie odrzuci
ofensywną akcję.

## Brakujący `await` przed korutyną z `await process_frame` cichnie i miesza stan między krokami testu

Funkcja pomocnicza w teście, która sama zawiera `await process_frame` (żeby
poczekać na `call_deferred`, np. `CombatResolver._resolve_pending_attacks`),
staje się korutyną. Wywołanie jej **bez** `await` z `_run()` nie jest błędem
parsera — GDScript uruchamia ją i **natychmiast wraca** do wywołującego, zamiast
czekać na jej zakończenie. `_run()` przechodzi do następnego kroku testu, który
mutuje ten sam współdzielony `Match`/`CombatResolver` (np. zabija inną wieżę,
zeruje kolejkę obrażeń) **podczas** gdy zawieszona korutyna wciąż czeka na swój
`process_frame`. Efekt: pozornie losowe cross-talk między niezależnymi krokami
testu — złe `runtime_actor_id` w zdarzeniach `damage_resolved`, health, który się
nie zmienia, albo zmienia się o wartość z zupełnie innego kroku.

- **Diagnoza:** jeśli krok testu z `await` w środku failuje w sposób, który nie
  ma sensu przy jego własnej logice (np. atakujący zgłoszony jako
  `SOURCE_UNAVAILABLE` mimo że żyje), sprawdź najpierw, czy **wszystkie**
  wywołania tej funkcji z `_run()`/z innej funkcji mają `await`. Podłączenie
  tymczasowego `combat_resolver.damage_resolved.connect(...)` z wypisaniem
  `source`/`target` runtime_actor_id szybko pokazuje, że wynik należy do innego
  kroku testu, nie do aktualnie badanego wywołania.
- **Reguła:** każde wywołanie funkcji, która zawiera `await` w ciele, musi być
  poprzedzone `await` w wywołującym — również gdy wywołujący sam nie zwraca
  wartości. GDScript nie ostrzega o tym statycznie.

## Wejście sterowane myszą w `_process` dryfuje stan w headless

Kod, który w `_process`/`_physics_process` czyta pozycję myszy albo krawędź ekranu
(np. edge-scroll kamery), **odpala się też w headless**: mysz raportuje `(0,0)`
(róg ekranu → ciągły scroll), a w pełni załadowanym drzewie (główna scena)
`get_window().has_focus()` zwraca **`true`**. Efekt: stan (np. pozycja kamery)
**dryfuje co klatkę**, przez co testy asertujące pozycję po kilku klatkach padają
z pozornie „nieoczywistym" przesunięciem (u nas ~diagonalnie w stronę `(0,0)`).

- **Guard, który działa deterministycznie:** `if DisplayServer.get_name() == "headless": return`.
  Nie polegaj na `get_window()`/`has_focus()` do wykrycia headless — bare child
  dodany w `_initialize` daje `get_window() == null`, ale uruchomiona główna scena
  daje okno z fokusem `true`.
- **Diagnoza:** gdy test pozycyjny pada, a wartość „prawie się zgadza" i różnica
  rośnie z liczbą przeczekanych klatek — podejrzewaj input-driven `_process`, nie
  clamp/formułę.

## Dashboard HTML regresji (`tests/run_dashboard.ps1`)

Obok `run_all.ps1` jest `tests/run_dashboard.ps1`: uruchamia **całą** regresję
(zawsze do końca, jak `-ContinueOnFailure`) i generuje samodzielny raport HTML
`tests/.test-results/dashboard.html` (karty podsumowania, filtry, wyszukiwarka,
rozwijane logi per test). Czyta ten sam `test_manifest.json`, a walidację manifestu
**deleguje** do `run_all.ps1 -ValidateOnly` (jedno źródło prawdy). Pass/fail = exit
code procesu, dokładnie jak w `run_all.ps1`.

```powershell
powershell -ExecutionPolicy Bypass -File .\tests\run_dashboard.ps1 -OpenReport
```

`-GodotPath` domyślnie wskazuje lokalny build; podzbiór: `-TestId a,b` **przez
`-Command`/`&`, nie `-File`** (patrz quirk niżej). Kończy z kodem ≠0, gdy coś padło.

### Pułapki PowerShell przy generowaniu raportu (deterministyczne)

Trzy nieoczywiste, powtarzalne quirki napotkane przy pisaniu skryptu raportu —
łatwo w nie wpaść ponownie przy każdym skrypcie PS produkującym JSON/HTML:

1. **Tablicowy `-TestId` nie rozbija się przez `-File`.** `-File ... -TestId a,b`
   przekazuje `"a,b"` jako jeden string. Dla tablic wołaj przez
   `-Command "& '.\...' -TestId a,b"`. (Dotyczy też `run_all.ps1`.)

2. **Kolizja nazwy z parametrem typowanym `[string[]]` psuje przypisania.** Nazwy
   zmiennych w PowerShell są **case-insensitive**, więc lokalna `$testId` to ta sama
   zmienna co parametr `[string[]]$TestId`. Ograniczenie typu **utrzymuje się** na
   zmiennej — przypisanie skalara (`$testId = [string]$x`) jest koercowane z powrotem
   do jednoelementowej `String[]`, co wychodzi jako `System.String[]` w nazwach
   plików/logach. **Nie używaj** dla lokalnych nazw kolidujących (case-insensitive)
   z parametrami; nadaj im własne (`$currentId`).

3. **`Get-Content -Raw` dekoruje string i rozdmuchuje `ConvertTo-Json`.** Zwrócony
   string ma doczepione NoteProperty `PSPath`/`PSParentPath`/`PSChildName`/`PSDrive`/
   `PSProvider`. `ConvertTo-Json` serializuje je **rekurencyjnie** (drive → provider →
   assembly → …), przez co raport z kilku małych logów puchnie do **megabajtów**.
   Czytaj przez `[System.IO.File]::ReadAllText($path)` — zwraca czysty `string`.

4. **`[pscustomobject]@{ klucz = <tablica PSCustomObjectów> }` rzuca
   `ArgumentException`** ("Niezgodne typy argumentów") w Windows PowerShell. Do
   serializacji JSON użyj zwykłego hashtable `@{ ... }` (ConvertTo-Json trawi go bez
   problemu) i `$list.ToArray()` zamiast `@($list)` na `List[object]`.

## Zmiana skali geometrii areny — przeszukaj też testy pod „magiczne" współrzędne

Przy przeskalowaniu areny (pozycje baz w `teams/*.tres`, węzły w
`lane_topology.tres`, `arena_size` w `arena_config.tres`) większość konsumentów
**derywuje** z danych i auto-adaptuje (clamp kamery = `arena_size * 0.5`,
minimapa, siatka ziemi w `arena.gd`, spawny, rozstawienie wież po parametrze `t`),
więc regresja przechodzi bez zmian w kodzie. **Ale testy potrafią hardkodować
współrzędne pokrywające się z produkcyjną geometrią** i pękają:

- oczywiste: `test_lane_topology.gd` asertuje `±212`, `distance ≈ 424` — ładuje
  realny `lane_topology.tres`;
- **nieoczywiste:** `test_front_analysis.gd` **konstruuje własnych** aktorów
  (`Vector3(x, 0, -212)`), więc wygląda na niezależny — ale przepuszcza ich przez
  `FrontAnalysisService`, który **rzutuje na realną topologię**. Po przesunięciu
  linii północnej z `z=-212` na `z=-297` punkt kontaktu (midpoint na ścieżce linii)
  przeskoczył na `z=-297` i asercja padła, mimo że fixture „wyglądał" na własny.

**Reguła:** przed rescale przeszukaj `tests/` grepem po starej magnitudzie
(`\b212\b`, `\b480\b`), a nie tylko `resources/`/`scripts/`. Fixture testowy, który
karmi realny serwis czytający produkcyjne dane (topologia, `arena_config`), jest
z nią sprzężony nawet gdy sam buduje swoje wejście. Aktualizuj literały na nową
skalę zachowując intencję asercji (np. jednostki „na linii" przesuń na nową linię).

## Rola w workflow

- **Regresja** (pełna) to bramka automatyczna dla `develop` — po każdym zadaniu.
  Nie testujesz jej ręcznie; odpala ją runner (lub agent `refactor-executor`).
- **Smoke F5** (ręczny, w edytorze Godot) sprawdza pełną ścieżkę
  przygotowanie → start → mecz → wynik → rewanż — to Twoja bramka do `main`.

## Uwagi dla początkującego

- Testy **nie** wymagają otwierania edytora Godot — działają headless (bez okna).
- Nowy test dodaje się w dwóch miejscach: plik `tests/test_<nazwa>.gd`
  (`extends SceneTree`) **oraz** wpis w `tests/test_manifest.json` (id = nazwa bez
  `test_`). Runner waliduje spójność manifestu i plików.
- Manifest wymusza konwencję: id musi pasować do nazwy skryptu, skrypt musi
  `extends SceneTree`.

## `RefCounted.get_instance_id()` może zwrócić ujemny `int`

Identyfikator instancji obiektu dziedziczącego po `RefCounted` może być w GDScript
reprezentowany jako liczba ujemna. Nie oznacza to zwolnionej ani nieprawidłowej
instancji — `0` jest wartością braku ID. Fixture’y lifecycle powinny więc
sprawdzać `runtime_instance_id != 0`, nigdy `runtime_instance_id > 0`.
Oryginalny identyfikator można zachować i po zwolnieniu właściciela potwierdzić
`instance_from_id(runtime_instance_id) == null` bez eksponowania referencji do
obiektu runtime.
