# Charger

Distributed USB-C charging system for FPV packs: a headless charger node per
pack and a manager hub, sharing one charge, sense and balance core. No
schematic or layout exists: `hardware/` holds only the pinned `KiCad-Library`
submodule. Product intent, targets, constraints, prior art and the open design
questions are issues [#34](https://github.com/OpenDrone-hw/Charger/issues/34) (bus), [#35](https://github.com/OpenDrone-hw/Charger/issues/35) (power budget) and [#29](https://github.com/OpenDrone-hw/Charger/issues/29) (safety). They are targets, not
specifications; do not restate them here and do not describe either board as
designed, tested or released.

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

## By task

- Start the design: only on request, and after issues [#34](https://github.com/OpenDrone-hw/Charger/issues/34) (bus), [#35](https://github.com/OpenDrone-hw/Charger/issues/35) (power budget) and [#29](https://github.com/OpenDrone-hw/Charger/issues/29) (safety) are answered. Create the KiCad project from hardware-template in `hardware/`.
- Update the shared library: `git submodule update --remote hardware/KiCad-Library`, commit as its own reviewed change; run DRC once a board exists.
- Look at the earlier schematic pass: `git show pre-reset-2026-08-13 --stat`; read it as history, never continue from it.
