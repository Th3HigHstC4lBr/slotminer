# SlotMiner™

**SHA-256 ASIC mining cards that live inside your PC.**

SlotMiner is a family of BM1370-based mining cards in two form factors —
M.2 2280 and full-size PCIe — designed to mine Bitcoin, Bitcoin Cash, and
other SHA-256d coins from inside a normal desktop computer. No external
box, no extra power brick farm, no shelf of miners: the card goes in a
slot you already have.

> **Status: concept / design stage.** No hardware has been built yet.
> All hashrate and power figures are engineering estimates from published
> BM1370 operating points, not measured results. Nothing is for sale.

## The lineup

### M.2 2280 cards

| Model | Chips | Hashrate (est.) | Power | Power input |
|---|---|---|---|---|
| A (Slim) | 1× BM1370 | ~0.55 TH/s | ~7.5 W | M.2 slot only |
| A2 | 2× BM1370 | ~2.4 TH/s | ~37 W | 6-pin PCIe |
| A3 | 3× BM1370 | ~3.6 TH/s | ~55 W | 6-pin PCIe |
| A4-X | 4× BM1370 (angled tiles) | ~4.8 TH/s | ~74 W | 8-pin PCIe |
| A6-V | 6× BM1370 (vertical tiles) | ~7.2 TH/s | ~110 W | Twin 6-pin PCIe |

### PCIe cards (no bigger than a modern GPU)

| Model | Chips | Hashrate (est.) | Power | Power input | Size |
|---|---|---|---|---|---|
| P3-X | 3× BM1370 (overclocked) | ~4.2 TH/s | ~71 W | PCIe slot only | 170 × 100 × 40 mm |
| P5-E | 5× BM1370 (undervolted) | ~5.1 TH/s | ~68 W | PCIe slot only | 190 × 105 × 40 mm |
| P12 | 12× BM1370 | ~14.4 TH/s | ~225 W | Single 8-pin | ~230 mm |
| P18 | 18× BM1370 | ~20.9 TH/s | ~320 W | Dual 8-pin | GPU-size |
| P25 Max | 25× BM1370 | ~25.8 TH/s (~30.5 OC) | ~355 W (~460 OC) | Dual 8-pin + optional 3rd for OC | GPU-size |

## Design principles

- **PCIe-first connection.** Each card exposes a PCIe endpoint (virtual
  NIC + management channel). A free host app scans the bus, finds the
  cards, and bridges each one to your network — as its own LAN host by
  default, or NAT'd under the PC. Live stats, per-chip temperatures,
  logs, fan curves, and pool configuration live in the app.
  Windows first, Linux later. Wi-Fi is a fallback, not the main path.
- **Fan separate from radiator.** The fan is its own replaceable module —
  standard sizes, anti-vibration mounts, a plenum gap off the fin stack.
  A dead fan is a cheap swap, not a new cooler, and quieter/better fans
  drop in.
- **Honest power budgets.** Slot-only cards stay inside the 75 W PCIe
  slot limit. M.2 slot-only stays inside the 3.3 V rail budget — that's
  why the Slim A is undervolted, and why everything bigger takes a
  standard PCIe power plug.
- **Mine while the PC is on.** Cards mine while the PC is on and awake
  and resume on wake. No standby-power tricks.

## Open source + how it sustains itself

Hybrid model:

- **Open:** M.2 hardware designs and firmware, under an open hardware
  license (variant being finalized).
- **Free:** the host app — free to download, no paywall.
- **Sold:** assembled boards, kits, and the custom coolers, plus
  warranty/support. Hardware margin funds development.
- **Name:** SlotMiner™ is the project trademark. The open license covers
  the designs, not the name — build the boards freely, but only official
  hardware is sold as SlotMiner.

## Roadmap

1. **A2 prototype** — prove multi-chip VRM, thermals, and the PCIe
   endpoint + app path on the simplest dense card.
2. **A3** — same platform, one more chip.
3. **A6-V** — vertical-tile flagship M.2 card.
4. PCIe family (P3-X/P5-E first), app polish, Linux support.

## Where help is wanted

1. BM1370 sourcing in small quantities — best current routes?
2. VRM design for multi-chip chains at ~15 A/chip — pitfalls?
3. PCIe endpoint choice (FPGA vs bridge silicon) for the virtual-NIC
   approach.
4. Thermal reality check on the A6-V vertical-tile comb cooler.
5. Windows driver signing experience for virtual adapters.

## Repository layout

- `hardware/` — schematics, PCB files, BOMs (as designs land)
- `firmware/` — card firmware
- `app/` — free host app
- `docs/` — design notes, power budgets, models

## License

Hardware license variant is being finalized (CERN-OHL family).
The SlotMiner name and logo are trademarks of the project and are not
granted by the hardware license.
