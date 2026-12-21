# Dokumentacja Hardware ControlPanelV3S — co gdzie jest

Indeks katalogu `doc/`. Oprogramowanie jest w osobnych repozytoriach: `ControlPanelV3S-BSP` (system,
procedura uruchomienia płyt), `ControlPanelV3S-TerminalCan` i `ControlPanelV3S-TerminalVoIP` (aplikacje).

## Stan i źródło prawdy

- **Źródłem prawdy o połączeniach jest schemat KiCad** (`pcb/`). Dokumenty poniżej powstawały w większości
  przed schematem. Znane rozbieżności są opisane na początku każdego z nich.
- Płyty rev. A są w uruchamianiu (od 2026-12-20). Wyniki pomiarów i procedura uruchomienia są w repo BSP
  (`docs/URUCHOMIENIE_PLYT.md`). Błędy rev. A i zmiany na rev. B: [REV_B_UWAGI.md](REV_B_UWAGI.md).

## Trwałe decyzje projektowe

Te dokumenty rosną i się nie starzeją — nowa praca dopisuje kolejne sekcje, a nie zastępuje starych.

| Dokument | Zakres |
|---|---|
| [TERMINAL_RECZNY_DECYZJE_PROJEKTOWE.md](TERMINAL_RECZNY_DECYZJE_PROJEKTOWE.md) | terminal ręczny V3S: hardware i firmware, decyzje i ich uzasadnienie (z fazy przed schematem). **Jedyna kopia**: repo TerminalCan ma tylko odsyłacz pod tą samą nazwą. |
| [DESIGN_REVIEW.md](DESIGN_REVIEW.md) | przegląd projektowy płyty z 2026-08-01 (zapis stanu przed zamówieniem) |
| [REV_B_UWAGI.md](REV_B_UWAGI.md) | błędy rev. A znalezione przy uruchamianiu i zmiany do rewizji B |

## Rozpiski sprzętowe

Materiał referencyjny, zmieniany tylko przy zmianie sprzętu.

- [V3S_PINOUT_ROZPISKA.md](V3S_PINOUT_ROZPISKA.md) — 128 pinów LQFP128 i gałęzie zasilania
- [AXP209_PINOUT_ROZPISKA.md](AXP209_PINOUT_ROZPISKA.md) — PMIC: piny, drzewo zasilania, połączenia
- [STM32_AUDIO_BUTTONS_ROZPISKA.md](STM32_AUDIO_BUTTONS_ROZPISKA.md) — STM32L432KCU6, kontroler audio i przycisków headsetu

## Referencje

- [V3S_CDR_STD_V1_0_20150514.pdf](V3S_CDR_STD_V1_0_20150514.pdf) — datasheet Allwinner V3S
- [lichee_zero.pdf](lichee_zero.pdf) — dokumentacja LicheePi Zero

FunKey S jest przywoływany w kilku dokumentach (m.in. `V3S_PINOUT_ROZPISKA.md`,
`AXP209_PINOUT_ROZPISKA.md`) jako punkt odniesienia — ten sam SoC/PMIC co w tym projekcie — na
podstawie publicznie dostępnej dokumentacji projektu FunKey, bez kopiowania jego plików źródłowych
ani bibliotek do tego repo.

