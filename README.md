# ControlPanelV3S — Hardware

KiCad project for the CAN-bus control panel board built around the Allwinner V3S (LicheePi Zero),
part of the CANbusSensors family of MPCC/MPSWP sensor-node projects. Two assembly variants
on one PCB: a handheld CAN-bus terminal and a VoIP endpoint. The next hardware iteration (Allwinner
T113-S3/4) will be a separate repo.

📖 **Documentation (Polish):** https://bartkepl.github.io/ControlPanelV3S-HW/

## Status: rev. A boards in bring-up (December 2026)

- Schematic and PCB layout done (4-layer, 120 × 75 mm); rev. A fabricated and hand-assembled.
- **TerminalCan #1** boots the mainline-based system image: LCD and touch, CAN (loopback 500 kbit/s on hardware
  SPI0), GNSS NMEA, LRADC keys, AXP209 all work. **TerminalVoIP** is assembled and waiting for bring-up.
- Rev. A errata collected in [doc/REV_B_UWAGI.md](doc/REV_B_UWAGI.md):
  - MISO/MOSI swapped at the MCP2518FD (confirmed; fixed on the board by cutting and crossing the traces);
  - 32 kHz RTC crystal does not oscillate: most likely the missing 10 MΩ feedback resistor (to be confirmed);
    load caps C48/C49 changed to 22 pF.
- Bring-up procedure and measurements live in the BSP repo (`docs/URUCHOMIENIE_PLYT.md`).

Production outputs: [schematic PDF](prod/sch/ControlPanel.pdf) · [PCB PDF](prod/pcb/ControlPanel.pdf) · [interactive BOM](prod/ibom/ControlPanel_ibom.html) · [gerbers](prod/ControlPanelV3S.zip)

## Renders

3D renders straight out of KiCad (`pcb/gen_media.kicad_jobset`), not photos.

| Top | Bottom | Angle |
|---|---|---|
| ![Top](media/ControlPanel_front.png) | ![Bottom](media/ControlPanel_back.png) | ![Angle](media/ControlPanel_angle.png) |

## Layout

- **`pcb/`** - KiCad project: CPU, power, CAN transceiver front-end, display/touch, GPS, Ethernet,
  audio.
- **`doc/`** - hardware design decisions and reference material. Start with
  [doc/README.md](doc/README.md), which says which document is the source of truth for what.
- **`media/`** - 3D renders of the board, generated from the KiCad project.
- **`prod/`** - fabrication outputs (gerber + drill zip, BOM, interactive BOM, schematic/PCB PDFs).


## Software

| Repository | Contents | Visibility |
|---|---|---|
| **ControlPanelV3S-HW** | this repo: KiCad hardware | public |
| ControlPanelV3S-BSP | system image: Buildroot 2026.02 LTS, mainline U-Boot 2026.10 (+ V3S LCD patch), Linux 6.12 LTS, device trees for both variants, A/B update image | private |
| ControlPanelV3S-TerminalCan | kiosk app (C + LVGL 9): CAN-bus device monitor, offline vector map and navigation | private |
| ControlPanelV3S-TerminalVoIP | SIP terminal app (planned) and STM32L432 companion firmware with an I2C bootloader | private |

## License

MIT for original work - see [LICENSE](LICENSE). All footprints live under `pcb/local_lib/` and
were either authored locally or sourced from SamacSys (`BAT_MS621FE-FL11E.kicad_mod`); 
FunKey S is referenced in `doc/` as a comparison point for the Allwinner V3S reference design 
(e.g. power-tree, boot ROM behavior).