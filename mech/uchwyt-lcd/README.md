# Uchwyt LCD 5"

Przekładka z druku 3D między wyświetlaczem 5" a płytką ControlPanelV3S, od strony procesora.
Wyświetlacz trzyma się na dwustronnej taśmie piankowej 2 mm, uchwyt przykręca się do płytki czterema
wkrętami M3 x 8 od strony złączy (M3 x 10 oprze się o dno otworu).

| Plik | Zawartość |
|---|---|
| `uchwyt-lcd.foremka` | źródło parametryczne (ForemkaCAD); wymiary na początku pliku |
| `uchwyt-lcd.fmk` | projekt ForemkaCAD z samym uchwytem |
| `uchwyt-lcd.step`, `.stl`, `.3mf` | eksport; STL leży stroną wyświetlacza na stole, druk bez podpór |
| `zlozenie-lcd.foremka` | złożenie: płytka z KiCada, uchwyt, wyświetlacz i taśma jako osobne komponenty |
| `podglad-zlozenia.png` | widoki złożenia |

![Złożenie](podglad-zlozenia.png)

## Tkanina przewodząca na wyświetlaczu

Tasiemka wyświetlacza jest oklejona tkaniną przewodzącą: ok. 89 mm szerokości, wystaje ok. 26,5 mm poza dolną
krawędź. Po podwinięciu leży pod wyświetlaczem na X 11-100 mm i Z do ok. 25 mm, czyli naprzeciw AXP209 (U7)
i pinów J4/J5. Płyta uchwytu zakrywa całą tkaninę; ma tylko szczelinę 26 x 15 mm na tasiemkę do J9.

- Tasiemkę przełóż przez szczelinę i wepnij do J9 **przed** przykręceniem uchwytu.
- Wąski pasek tkaniny przy samej tasiemce sięga ok. 10 mm dalej niż reszta, czyli aż do szczeliny. Oklej go
  taśmą kaptonową, bo obok są obudowa J9 (GND) i piny V3S.
- Pianki nie naklejaj na tkaninę.

## Do sprawdzenia przed drukiem

Obrys (120,7 x 75,8 mm) i grubość (4,5 mm) to wartości typowe, a wymiary tkaniny i położenie tasiemki odczytano
ze zdjęcia (ok. 2 mm błędu). Zmierz je i w razie potrzeby popraw `lcd_w`, `lcd_h`, `tas_x`, `tas_z0`, `tas_z1`.
Zmierz też grubość podwiniętej tkaniny: musi się zmieścić w 2 mm pianki.

## Odtworzenie złożenia

Gotowy `zlozenie-lcd.fmk` nie jest w repozytorium, bo zawiera modele 3D z biblioteki SamacSys.

1. Eksport płytki, z katalogu `pcb/`:
   `kicad-cli pcb export step --subst-models --user-origin 81x129.5mm -o plytka2.step ControlPanel.kicad_pcb`
2. ForemkaCAD: uruchom `uchwyt-lcd.foremka`, potem wstaw `plytka2.step` (góra +Z, obrót 180°, jako jeden komponent).
3. Uruchom `zlozenie-lcd.foremka`.

U1, U6, J3, F1, L7, GD1 i GD2 nie mają modelu 3D w KiCadzie; w złożeniu są uproszczonymi bryłami.
U3 ma w pliku płytki starą nazwę modelu (`..._Pitch1.27mm.step`); przed eksportem zmień ją na
`HTSOP-8-1EP_3.9x4.9mm_P1.27mm.step`, inaczej jego też zabraknie.
