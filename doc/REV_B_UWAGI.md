# ControlPanelV3S — uwagi do rewizji B

Zbierane podczas uruchamiania rev. A (opis pomiarów: `ControlPanelV3S-BSP/docs/URUCHOMIENIE_PLYT.md`, §4.A, §4.B, §5).
Stan: 2026-12-20, po uruchomieniu TerminalCan nr 1. TerminalVoIP jeszcze nieuruchomiony.

| # | Zmiana | Dlaczego | Stan |
|---|---|---|---|
| 1 | **Zamienić etykiety MISO/MOSI przy U1** (MCP2518FD) w arkuszu `can_bus`: SDI (pin 11) na sieć PC3 SPI0_MOSI, SDO (pin 12) na PC0 SPI0_MISO | w rev. A SDI jest na linii MISO, a SDO na MOSI — dwa wyjścia na jednej linii, sprzętowe SPI0 nie działa | **potwierdzone**: po przecięciu ścieżek i połączeniu na krzyż CAN działa na SPI0 (pętla zwrotna 500 kbit/s) |
| 2a | **Rezystor 10 MΩ między X32KIN a X32KOUT** (równolegle do Y3, jak R3 w LicheePi Zero) | bez niego inwerter oscylatora 32 kHz V3S nie ma polaryzacji: TerminalCan nr 1 — X32KIN 0 V, X32KOUT 3,3 V, RTC stoi | hipoteza, do potwierdzenia dolutowaniem na płycie nr 1 |
| 2 | **C48, C49: 22 pF** zamiast 6,2 pF | kwarc Y3 (WTL1X80739BEL) ma C<sub>L</sub> 12,5 pF; przy 6,2 pF obciążenie wychodzi ok. 5 pF; w Trip Intercom z 22 pF ten sam układ działa | do potwierdzenia razem z 2a |
| 3 | **Y3 na wierzchniej stronie płytki**, z dostępem do pinów 95/96 V3S (pola testowe albo odsłonięte ścieżki) | kwarc na spodzie trudno przelutować i zmierzyć; datasheet dopuszcza tylko 2 lutowania ręczne (350 °C, 3 s) | propozycja |
| 4 | **Adres NS2009: A0 do +3V3 → 0x49** | bootloader systemowy STM32L432 nasłuchuje na I2C1 pod 0x48 — ten sam adres co NS2009 (A0 = GND) na wspólnej magistrali TWI1 (VoIP) | propozycja (wynika z AN2606), w DTS zmiana `reg` |
| 5 | **Linie V3S do NRST i BOOT0 STM32** (dwa wolne GPIO, BOOT0 z obecnym pull-downem 10 kΩ) | dziś NRST jest tylko na TC2030, a BOOT0 na stałe w dół — V3S nie wymusi bootloadera ani resetu STM32 poza cyklem zasilania LDO4 | propozycja |
| 6 | **Nazwa płytki i rewizja na sitodruku** | rozróżnienie serii (już w `DESIGN_REVIEW.md`, Silkscreen) | propozycja |

## Instrukcja montażu i uruchamiania

- **Lutować wyłącznie bez zasilania i z odłączonym konwerterem USB-UART** (linią RX potrafi zasilić V3S).
  Na TerminalCan nr 1 lutowano przy kwarcu pod napięciem; oscylator 32 kHz nie działa, ale najpewniej z powodu
  braku rezystora 10 MΩ (2a), nie uszkodzenia. Do czasu poprawki RTC chodzi na wewnętrznym RC (`rtc_losc=rc`).
- Karta startowa tylko w **J2** (SDC0, gniazdo z klapką); J1 (push-push, SDC1) to karta danych.
