# Charger

Distributed USB-C charging system for FPV packs: a headless charger node per
pack and a manager hub, sharing one charge, sense and balance core. No
schematic or layout yet. Open questions: issues
[#34](https://github.com/OpenDrone-hw/Charger/issues/34) (bus),
[#35](https://github.com/OpenDrone-hw/Charger/issues/35) (power budget),
[#29](https://github.com/OpenDrone-hw/Charger/issues/29) (safety).

## Repo

| | |
|---|---|
| KiCad project | None. Each board starts from [hardware-template](https://github.com/OpenDrone-hw/hardware-template) and lands in `hardware/`. |
| Earlier pass | Tag `pre-reset-2026-08-13`: reviewed as not functional, reference for the thinking only. |

## Environment

There is no schematic or board to check yet. Once a project exists, the ERC,
DRC and netlist commands in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#environment)
apply to the `.kicad_sch` and `.kicad_pcb` in `hardware/`.

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.
