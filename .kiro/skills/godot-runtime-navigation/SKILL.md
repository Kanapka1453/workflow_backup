---
name: godot-runtime-navigation
description: Diagnozowanie ręcznie budowanych NavigationMesh i warstw NavigationServer3D w Godot 4.7.1.
---

# Runtime navigation w Godot 4.7.1

## Ręczny `NavigationMesh`

- Trianguluj geometrię dodawaną przez `NavigationMesh.add_polygon()`. Ręczny quad może zwiększać `get_polygon_count()`, lecz nadal dawać `(0, 0, 0)` z `region_get_closest_point()` i pustą ścieżkę z `map_get_path()`.
- Testuj serwer, nie tylko dane zasobu: sprawdź `region_get_closest_point()`, a następnie `map_get_path()` z właściwą maską `navigation_layers`.

## Synchronizacja

- Region i mapa kończą osobne asynchroniczne iteracje. Najpierw czekaj, aż `region_get_iteration_id(region_rid) > 0`; dopiero potem sprawdzaj iterację i ścieżki mapy.
- Po odroczonej przebudowie footprintów (np. Wież) `NavigationRegion3D` może mieć dodatnią iterację, gdy mapa nadal zwraca pustą albo poprzednią trasę. W teście czekaj na `physics_frame`, nie tylko `process_frame`, aż kontrolne `map_get_path()` zwróci ścieżkę przed dalszymi asercjami.
- W deterministycznym teście można po gotowości regionów wyłączyć async mapy przez `map_set_use_async_iterations(map_rid, false)` i wywołać `map_force_update(map_rid)`.
- Dwie gęste, nakładające się warstwy mogą długo blokować iterację mapy mimo gotowych regionów. Mierz liczbę trójkątów i czas synchronizacji; zwiększ rozmiar komórki tylko wtedy, gdy testy nadal potwierdzają szerokości przejść oraz poprawne ścieżki obu warstw.
- Gdy każdy region jest samowystarczalny, ustaw `use_edge_connections = false`; połączenia między nakładającymi się regionami nie są wtedy potrzebne.

## Walidacja otwarcia łamanego korytarza

- Dla przejścia opisanego polilinią z zakrętem nie testuj fizycznego otwarcia jednym raycastem od pierwszego do ostatniego punktu. Taka cięciwa może poprawnie przeciąć ścianę narożnika, mimo że korytarz jest drożny.
- Weryfikuj LOS osobno dla każdej pary sąsiednich waypointów, a rzeczywistą przechodniość nadal potwierdzaj niezależnie przez `NavigationServer3D.map_get_path()` na właściwej warstwie.

## Symetria triangulacji siatkowego navmesha

- Cięcie każdej komórki siatki po tej samej przekątnej może uprzywilejować jedną diagonalę mapy. W praktyce ścieżki na przeciwnej diagonali potrafią odsunąć się od osi aż do ściany korytarza, mimo symetrycznego `is_walkable()` i poprawnego spawnu.
- Dla czterokrotnie symetrycznej areny stosuj naprzemienny split `(x_index + z_index) % 2` albo cztery trójkąty wokół środka komórki. Regresja powinna mierzyć maksymalne odchylenie surowej ścieżki `map_get_path()` od obu osi diagonalnych, nie tylko sprawdzać, czy ścieżka istnieje.

## Stabilne tory na gęsto triangulowanym gridzie

- Checkerboard usuwa globalny bias kierunkowy, ale `NavigationServer3D` może nadal zwrócić niemal jeden punkt na każdy trójkąt. Poprawny spawn i endpoint nie gwarantują wtedy równoległego ruchu: sąsiedni agenci mogą dostać różne, przecinające się sekwencje punktów.
- Dla prostych korytarzy jednostek liniowych włącz `NavigationAgent3D.simplify_path` z `simplify_epsilon` równym w przybliżeniu przekątnej komórki gridu. Nie stosuj tego automatycznie do tras z rzeczywistymi ostrymi zakrętami; osobno potwierdź przejście wokół fizycznych przeszkód.
- Regresja szyku musi pozostawić host `Match` aktywny i mierzyć pozycje po wielu klatkach fizyki. Asercja samego celu przy zatrzymanym procesie wykrywa mapowanie slotu, ale nie weryfikuje śledzenia ścieżki, RVO ani `CharacterBody3D`.

## Footprinty runtime przy ręcznie budowanym navmeshu

- Nie zakładaj, że `NavigationObstacle3D.affect_navigation_mesh` lub `carve_navigation_mesh` przebuduje polygonową siatkę utworzoną przez `NavigationMesh.set_vertices()` / `add_polygon()` i przypisaną bez bake. W Godot 4.7.1 surowy `map_get_path()` nadal prowadził przez taki obstacle; footprint trzeba uwzględnić przy własnym generowaniu polygonów i ponownie przypisać mesh po zmianie occupancy.
- Samo avoidance nie gwarantuje obejścia statycznego koła. Dla idealnie czołowej trasy agent może zatrzymać się dokładnie przy sumie promieni. Regresja musi przy aktywnej fizyce wymagać dojścia za przeszkodę; test z wyłączonym procesem hosta nie weryfikuje RVO ani `move_and_slide()`.
- Po runtime replacement `NavigationRegion3D.navigation_mesh` traktuj przypisanie mesha i synchronizację mapy jako osobne etapy. W teście odczekaj aktualizację regionu/mapy, następnie użyj `map_force_update()` i dopiero pytaj o ścieżkę.

## Sondy ruchu przy przyspieszonym czasie

- Nie diagnozuj drżenia `NavigationAgent3D` wyłącznie przy `Engine.time_scale > 1.0`. Duży krok fizyki może przeskakiwać krótki waypoint i sztucznie odwracać kierunek w kolejnych klatkach. Każdą taką reprodukcję potwierdź przy `1.0×`, zanim przypiszesz problem plannerowi, avoidance albo navmeshowi.
