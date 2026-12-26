# Uchwyt LCD 5"

Przekładka z druku 3D między wyświetlaczem 5" a płytką ControlPanelV3S, od strony procesora.
Wyświetlacz trzyma się na dwustronnej taśmie piankowej 1 mm, uchwyt przykręca się do płytki czterema
wkrętami M3 x 8 od strony złączy (M3 x 10 oprze się o dno otworu).

| Plik | Zawartość |
|---|---|
| `uchwyt-lcd.foremka` | źródło parametryczne (ForemkaCAD); wymiary na początku pliku |
| `uchwyt-lcd.fmk` | projekt ForemkaCAD z samym uchwytem |
| `uchwyt-lcd.step`, `.stl`, `.3mf` | eksport; STL leży stroną wyświetlacza na stole, druk bez podpór |
| `zlozenie-lcd.foremka` | złożenie: płytka z KiCada, uchwyt, wyświetlacz i taśma jako osobne komponenty |
| `podglad-zlozenia.png` | widoki złożenia |

![Złożenie](podglad-zlozenia.png)

## Do sprawdzenia przed drukiem

Rysunku wyświetlacza nie ma, więc obrys (120,7 x 75,8 mm), grubość z dotykiem (4,5 mm) i położenie taśmy
(środek 35 mm od lewej krawędzi płytki, patrząc na ekran) to wartości typowe. Zmierz je i popraw `lcd_w`,
`lcd_h` i `tas_x`.

## Odtworzenie złożenia

Gotowy `zlozenie-lcd.fmk` nie jest w repozytorium, bo zawiera modele 3D z biblioteki SamacSys.

1. Eksport płytki, z katalogu `pcb/`:
   `kicad-cli pcb export step --subst-models --user-origin 81x129.5mm -o plytka2.step ControlPanel.kicad_pcb`
2. ForemkaCAD: uruchom `uchwyt-lcd.foremka`, potem wstaw `plytka2.step` (góra +Z, obrót 180°, jako jeden komponent).
3. Uruchom `zlozenie-lcd.foremka`.

U1, U6, J3, F1, L7, GD1 i GD2 nie mają modelu 3D w KiCadzie; w złożeniu są uproszczonymi bryłami.
U3 ma w pliku płytki starą nazwę modelu (`..._Pitch1.27mm.step`); przed eksportem zmień ją na
`HTSOP-8-1EP_3.9x4.9mm_P1.27mm.step`, inaczej jego też zabraknie.
