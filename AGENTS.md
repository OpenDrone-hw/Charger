# Charger

Distributed USB-C charging system for FPV packs: a headless charger node per
pack and a manager hub, sharing one charge, sense and balance core. Open
questions: [GitHub issues](https://github.com/OpenDrone-hw/Charger/issues).
Safety requirements: [#29](https://github.com/OpenDrone-hw/Charger/issues/29).

## Repo

| | |
|---|---|
| KiCad project | Each board starts from [hardware-template](https://github.com/OpenDrone-hw/hardware-template) and lands in `hardware/`. |
| Earlier pass | Tag `pre-reset-2026-08-13`: reviewed as not functional, reference for the thinking only. |

## Environment

The ERC, DRC and netlist commands in
[hardware-template](https://github.com/OpenDrone-hw/hardware-template/blob/main/AGENTS.md#environment)
apply to the `.kicad_sch` and `.kicad_pcb` in `hardware/`.

## Rules

The [OpenDrone board rules](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#board-rules) apply. Only what differs for this board is listed here.
