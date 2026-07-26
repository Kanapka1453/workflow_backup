---
name: godot-first-frame-ui-layout
description: Diagnozowanie i naprawa błędnego rozmiaru początkowo ukrytych kontenerów HUD z zawijanym tekstem w Godot 4.
---

# Pierwszy layout ukrytego komunikatu

Początkowo ukryty `Container` z `Label.autowrap_mode` może przy pierwszym pokazaniu
wyliczyć minimalną wysokość etykiety dla tymczasowej szerokości 1 px. Rodzic nie
skurczy się wtedy do obliczonej wysokości tekstu i może wypełnić niemal cały viewport.

Przed ustawieniem rozmiaru rodzica:
1. zmierz tekst przez `Font.get_multiline_string_size()` dla docelowej szerokości;
2. ustaw `Label.custom_minimum_size` na zmierzony obszar tekstu;
3. ustaw rozmiar kontenera, pokaż go i powtórz ten sam fit przez `call_deferred()`.

Samo ustawienie `custom_minimum_size` rodzica nie naprawia błędnego minimum dziecka.
Testuj osobno pierwszy komunikat po świeżym starcie oraz długi tekst na kilku viewportach.
