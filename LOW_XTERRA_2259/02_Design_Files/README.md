# 02_Design_Files - xTerra DAQ PCB (KiCad 9)

Source: `main` branch of the DAQ_PCB project (commit `f8c9761`). Open `DAQ_PCB.kicad_pro` in KiCad to load everything.

## Project and PCB files

| File | Description |
|---|---|
| `DAQ_PCB.kicad_pro` | KiCad project file |
| `DAQ_PCB.kicad_pcb` | PCB layout |
| `DAQ_PCB.kicad_dru` | Custom design rules |
| `fp-lib-table` | Project footprint library table |

## Schematic files

| File | Description |
|---|---|
| `DAQ_PCB.kicad_sch` | Top-level (root) schematic |
| `can.kicad_sch` | CAN FD sheet |
| `current_voltage_sensing.kicad_sch` | Current and voltage sensing sheet |
| `ethernet.kicad_sch` | Ethernet sheet |
| `mcu.kicad_sch` | Microcontroller sheet |
| `thermal.kicad_sch` | Thermal (NTC) sensing sheet |
| `usb_link.kicad_sch` | USB link sheet |
| `voltage_regulation.kicad_sch` | Power / voltage regulation sheet |

## Symbol libraries (`.kicad_sym`)

- `2026-11-30_14-35-12.kicad_sym`
- `2026-11-30_17-27-30.kicad_sym`
- `ECS-240-20-30B-TR.kicad_sym`
- `ESD2CANFD24-Q1.kicad_sym`
- `MPMT1002AT1.kicad_sym`
- `MPMT25017501AT1.kicad_sym`
- `OPA2328DGKR.kicad_sym`
- `T4141012051-000.kicad_sym`
- `UCC12050.kicad_sym`
- `USB3320-EZK-TR.kicad_sym`
- `USB4105-GF-A.kicad_sym`

## Footprint libraries (`.pretty` folders, `.kicad_mod` files)

| Library folder | Footprints |
|---|---|
| `AD7380.pretty` | `CP-16-45_ADI`, `CP-16-45_ADI-L`, `CP-16-45_ADI-M` |
| `AMASS_XT90PW-F.pretty` | `AMASS_XT90PW-F` |
| `BVB-Z-R0002_ISA.pretty` | `BVB-Z-R0002_ISA` |
| `BVB-Z-R0005_ISA.pretty` | `BVB-Z-R0005_ISA` |
| `ESC-240-20-30B-TR.pretty` | `CRYSTAL4_ECS-240-20-30B-TR_ECS` |
| `ESD2CANFD24-Q1.pretty` | `SOT_24DBZR_TEX`, `SOT_24DBZR_TEX-L`, `SOT_24DBZR_TEX-M` |
| `MPMT1002AT1.pretty` | `MPM_VIS`, `MPM_VIS-L`, `MPM_VIS-M` |
| `OPA2328DGKR.pretty` | `DGK0008A-IPC_A`, `DGK0008A-IPC_B`, `DGK0008A-IPC_C`, `DGK0008A-MFG` |
| `T4141012051-000.pretty` | `CONN5_T4141012051` |
| `T4141012051-000_1.pretty` | `CONN5_T4141012051` |
| `TCAN1044V.pretty` | `SOT-23-THIN-8_DDF_TEX`, `SOT-23-THIN-8_DDF_TEX-L`, `SOT-23-THIN-8_DDF_TEX-M` |
| `UCC12050.pretty` | `DVE0016A` |
| `USB3320-EZK-TR.pretty` | `QFN32_5X5MC_MCH`, `QFN32_5X5MC_MCH-L`, `QFN32_5X5MC_MCH-M` |
| `USB4105-GF-A.pretty` | `GCT_USB4105-GF-A` |

The `-L` / `-M` suffixes are the least / most density variants of the same footprint.

## 3D models (`3dmodels/`, STEP)

- `Abracon_ASE_3.2x2.5mm.step`
- `AD7380BCPZ_CP-16-45.step`
- `AMASS_XT90PW-M.step`
- `Amphenol_RJMG1BD3B8K1ANR.step`
- `Fuse_2512_6332Metric.step`
- `Isabellenhuette_BVR4026_4P.step`
- `LAN8742A_VQFN-24_4x4mm_EP2.5.step`
- `STM32H723ZGI_UFBGA-144_7x7mm.step`
- `TE_T4141012051-000.step`
- `USB3320C-EZK-TR_QFN-32_5x5mm.step`

## Reports

| File | Description |
|---|---|
| `Reports/ERC.rpt` | Schematic ERC report (0 errors, 159 warnings) |
| `Reports/DRC.rpt` | PCB DRC report (0 errors, 49 warnings, 0 unconnected pads) |
| `ERC_DRC_NOTES.md` | Explanation of the warnings, waivers and recommended actions |
