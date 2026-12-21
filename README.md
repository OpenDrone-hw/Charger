# Charger

A distributed USB-C charging system for FPV battery packs. Two boards sharing
one charge, sense and balance core: a headless **charger node** that lives with
the pack, and a **manager** hub with a display and an encoder that drives
several nodes. If you want to design it, say so on
[Discord](https://discord.gg/v3sWmTcx3R).

[![Status](https://img.shields.io/endpoint?url=https://opendrone.be/api/status/Charger.json)](https://github.com/OpenDrone-hw/.github/blob/main/CONTRIBUTING.md#the-life-of-a-project)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/v3sWmTcx3R)

## Why

Field charging is one parallel board, one power supply and a lot of trust. The
distributed shape puts the charge controller with the pack instead: each node
does its own constant-current, constant-voltage and balancing, and the manager
becomes a user interface and a power budget rather than the thing doing the
charging. A failure is then one pack rather than the whole board.

USB-C PD is the input because it is the supply people already carry.

## Specifications

Targets, not measurements. The site imports this table once a board exists.

| | |
|---|---|
| Charger node | Headless, 2S to 6S, one per pack |
| Manager | 2S to 8S, display and encoder, drives several nodes |
| Input | USB-C PD |
| Charge controller | TI BQ25758 buck-boost, or a justified alternative |
| Balancing | Per cell |
| Chemistries | LiPo, LiHV, Li-ion, LiFe |

## Constraints

- Two boards, one shared charge, sense and balance core.
- USB-C PD input on both boards; the manager may add other inputs.
- Assembly house chosen per release. LCSC basic parts preferred. Fab-ready manufacturing files are kept in a private Incutec production repository and are not published.
- Project-local KiCad libraries only, on the org template.
- Safety first: pack fault, thermal event and mid-charge disconnect are
  designed before the UI is.

## Prior art

An earlier, non-functional schematic pass (BQ25758, TLA2528, TCA9554A bleed
FETs, ESP-NOW): tag `pre-reset-2026-08-13`, reference only.

Open questions: [GitHub issues](https://github.com/OpenDrone-hw/Charger/issues).

## Contributing

KiCad files cannot be merged, so say what you intend to change before you do,
on [Discord](https://discord.gg/v3sWmTcx3R). How everything works:
[CONTRIBUTING.md](CONTRIBUTING.md). What pairs with what:
[opendrone.be](https://opendrone.be).

## License

Hardware licensed under [CERN-OHL-S-2.0](https://ohwr.org/cern_ohl_s_v2.txt),
see [LICENSE](LICENSE).
