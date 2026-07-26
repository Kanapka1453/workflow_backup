# F2 — Fale: odblokowania/tech + ekonomia jednostek — wersja 0.355

> Kontrakt deweloperski JEDNEGO przyrostu („jak”). Roadmapa: `ROADMAP.md` (przyrost F2).
> Opis wdrożonej mechaniki uzupełni agent dev w `GAME.md` po implementacji.
>
> **Status kontraktu: GOTOWY.** F1 jest ukończone; F2 może zostać zaimplementowane zgodnie z niniejszym zakresem.

## Cel (player-facing)

Gracz zaczyna mecz z działającą, podstawową produkcją, lecz późniejsze złoto staje się
trwałą decyzją: może powiększać produkcję Piechurów albo oszczędzać na dostęp do
Łuczników i Machin. Puste sloty nie są już darmową konfiguracją, lecz świadomą
rezygnacją z inwestycji.

## Zależność / warunek wejścia

- **F1 — roster jednostek + kompozycja per-linia — `UKOŃCZONY`.** F2 zachowuje
  istniejący model trzech linii, siatki 2×3 i składów obowiązujących od następnej fali.

## Zakres IN

- Trwały stan odblokowań typów jednostek per drużyna.
- Dwa niezależne, jednorazowe odblokowania: Łucznik i Machina.
- Płatne, jednorazowe obsadzanie pustego slotu jednostką; zakupiona obsada jest
  bezpłatnie odtwarzana w każdej przyszłej fali.
- Darmowy startowy skład: po dwóch Piechurów na każdej z trzech linii.
- Sprzedaż jednostki ze zwrotem części jej ceny oraz czytelna, atomowa walidacja
  każdego zakupu.
- Informacja o cenie, wymaganym techu, zablokowaniu i braku złota w panelach HUD.
- Minimalne, świadomie ograniczone zachowanie botów: zachowują wyłącznie sześciu
  startowych Piechurów; nie kupują jednostek ani technologii w F2.

## Zakres OUT

- Zmiana siatki 2×3, formacji, liczności albo kadencji fal.
- Okresowy upkeep, koszt naliczany przy każdym spawnie, rezerwacje i automatyczne
  zakupy po późniejszym uzbieraniu złota.
- Bezpośrednia zamiana obsadzonego slotu przez przeciągnięcie nowej jednostki.
- Zależna ścieżka techów, dodatkowe typy, doktryny, archetypy albo kolejne gałęzie
  rozwoju fal.
- Zmiana cen złota z innych systemów, statystyk jednostek, macierzy obrażeń lub
  przebudowa ekonomii całego meczu.
- Decyzje botów o technologii, rozszerzaniu produkcji i składzie ponad startowych
  Piechurów — świadomie odłożone do H.

## Odblokowania i ceny

- Piechur jest dostępny od początku meczu; jego technologia nie wymaga zakupu.
- Łucznik i Machina są widoczne jako zablokowane, dopóki drużyna nie kupi
  odpowiadającego im odblokowania.
- Odblokowania są niezależne: Machina nie wymaga wcześniejszego odblokowania
  Łucznika i odwrotnie.
- Ceny startowe, przeznaczone do późniejszego rebalansu danych:

| Zakup | Cena złota |
|-------|-----------:|
| Piechur — obsadzenie pustego slotu | 100 |
| Łucznik — obsadzenie pustego slotu | 200 |
| Machina — obsadzenie pustego slotu | 400 |
| Odblokowanie Łucznika | 500 |
| Odblokowanie Machiny | 1000 |

- Tech jest trwały w obrębie meczu, nie można go sprzedać ani zwrócić.
- Wartości są wspólnymi danymi dla wszystkich drużyn. F2 nie wprowadza ukrytych
  rabatów, mnożników ani darmowego dostępu dla botów.

## Startowy skład, zakup i sprzedaż

- Mecz rozpoczyna się z sześcioma już zakupionymi Piechurami: po dwa na każdej
  linii, zgodnie z domyślnym składem F1. Startowy skład nie obciąża startowego
  złota drużyny.
- Każde późniejsze obsadzenie pustego slotu wymaga opłacenia ceny bieżącego typu.
  Dotyczy to także Piechura zakupionego po zwolnieniu slotu.
- Zakup jednostki jest możliwy wyłącznie dla odblokowanego typu i wyłącznie do
  pustego slotu. Obsadzony slot trzeba najpierw sprzedać; nie ma automatycznej
  podmiany ani transakcji łączonej.
- Sprzedaż zachowuje istniejące potwierdzenie i zwraca dokładnie 50% ceny danego
  typu. Zasada dotyczy także startowych Piechurów, których nominalna cena wynosi
  100 złota.
- Brak wystarczającego złota przy zakupie techu albo jednostki odrzuca całą
  intencję: złoto, odblokowania i skład pozostają bez zmian. HUD przekazuje
  czytelną przyczynę odrzucenia.
- Kupiona obsada pozostaje własnością drużyny do chwili sprzedaży i jest używana
  przez wszystkie kolejne fale bez ponownej opłaty. Śmierć jednostki na mapie,
  eliminacja konkretnej fali ani respawn jednostek nie zmieniają składu ani nie
  naliczają kosztu.
- Zmiana składu zachowuje zasadę F1: wpływa dopiero na później tworzone fale;
  istniejące jednostki na mapie pozostają bez zmian.

## Informacja i granica prezentacji

- Panel rozwoju udostępnia zakup obu techów oraz pokazuje ich cenę i stan.
- Paleta składu fal pokazuje cenę jednostki; dla zablokowanego typu pokazuje
  wymagane odblokowanie i nie pozwala go kupić.
- Prezentacja emituje wyłącznie intencję zakupu, sprzedaży albo odblokowania.
  Runtime waliduje warunki i wykonuje pojedynczą transakcję; HUD nie mutuje
  bezpośrednio stanu drużyny.
- Stan odblokowań i opłaconego składu jest trwałym stanem drużyny, a nie stanem
  bohatera ani aktualnie żyjącej fali.

## Boty

- Bot zaczyna z takim samym darmowym składem sześciu Piechurów jak gracz.
- W F2 bot nie kupuje dodatkowych Piechurów, nie sprzedaje składu i nie kupuje
  odblokowań Łucznika ani Machiny.
- To ograniczenie oznacza wyłącznie prostszą jakość decyzji bota; nie daje mu
  darmowych technologii, obniżonych cen ani innych ukrytych przewag.
- Pełne decyzje bota o technologii, ekonomii produkcji i adaptacji składu są
  zakresem H, po ukończeniu G.

## Decyzje balansowe

- F2 ma odróżniać bezpieczną rozbudowę bazowej produkcji od kosztownego wejścia
  w wyspecjalizowane jednostki, bez zmiany rytmu samych fal.
- Ceny w tej wersji są świadomie startowym punktem do późniejszego audytu balansu.
  W szczególności odblokowanie Machiny za 1000 złota ma być sprawdzone w F5 pod
  kątem osiągalności przed rozstrzygnięciem typowego meczu.
- Nie wprowadza się dodatkowych źródeł złota ani mechanizmu kompensującego
  koszt technologii.

## Kryterium akceptacji (regresja + F5)

- Świeży mecz startuje z dokładnie sześcioma Piechurami, odblokowanym Piechurem
  i zablokowanymi Łucznikiem oraz Machiną.
- Łucznik i Machina odblokowują się niezależnie wyłącznie po opłaceniu
  odpowiednio 500 i 1000 złota; bez odblokowania nie da się obsadzić nimi slotu.
- Zakup do pustego slotu pobiera odpowiednio 100, 200 albo 400 złota; brak złota
  nie mutuje stanu i komunikuje przyczynę.
- Sprzedaż wymaga potwierdzenia, zwraca 50% ceny typu — także za startowego
  Piechura — i zwalnia slot. Podmiana obsadzonego slotu bez wcześniejszej
  sprzedaży jest odrzucona.
- Odblokowana i opłacona obsada pojawia się w każdej następnej fali bez kolejnego
  kosztu; pusta fala ani śmierć jednostek nie zmieniają prawa do przyszłej produkcji.
- Bot zachowuje sześć startowych Piechurów i nie wykonuje zakupów F2, nie uzyskując
  przy tym żadnej ceny lub technologii niedostępnej dla gracza.
- Skupione testy regresyjne pokrywają startowy skład, odblokowania, ceny,
  odrzucenie bez złota, sprzedaż/zwrot, brak automatycznej podmiany, trwałość
  opłaconego składu między falami oraz ograniczenie bota.
- Po zielonych testach punktowych użytkownik uruchamia pełną regresję i ręczny
  smoke F5: **przygotowanie → start → zakup/sprzedaż i odblokowanie przy
  wystarczającym złocie → kolejne fale → wynik → rewanż**. W manualnym teście
  należy ocenić osiągalność odblokowania Machiny w rytmie typowego meczu.

## Wersjonowanie

- `config/version` = **0.355** — ustawia agent dev po wdrożeniu F2; zmiana nie
  należy do lane plan-keepera.
