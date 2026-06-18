# Full-Custom 8×8 6T SRAM Macro in SkyWater Sky130

A from-scratch, full-custom physical design of an **8×8-bit (64-bit) static RAM macro** in the
open-source **SkyWater Sky130** 130 nm process — built bottom-up from a hand-designed six-transistor
bit cell, through a complete verified peripheral cell library, to a DRC-clean macro that performs a
**bit-exact addressed write and read**.

- **Process:** SkyWater Sky130A (130 nm), open-source PDK (volare)
- **Tools:** Magic 8.3 (layout, DRC, extraction), ngspice (simulation)
- **Methodology:** Human-directed design with AI-assisted implementation
- **Author:** Lauai Alerfi · June 2026

## What was built

Everything is laid out at the device level, **sign-off DRC-clean** under the full Sky130 rule deck,
and **functionally verified in ngspice**:

- **6T bit cell** — cross-coupled storage, DRC-clean, LVS device-isomorphic, write/read verified
- **8×8 array** — 64 cells tiled by abutment, word/bit lines connected, GDS-clean
- **Peripheral cell library** — inverter, NAND3, AND3, 3-to-8 row decoder, precharge/equalize,
  write driver, and a cross-coupled sense amplifier
- **Macro integration** — decoder physically routed to the array's eight word lines through a
  pitch-translation channel
- **Data path** — a 12-device periphery column (precharge + write driver + sense amp on a shared
  bit-line pair), tiled eight-wide and assembled into the full macro

## Headline results

| Result | Value |
|---|---|
| Full-deck DRC on every cell and the macro | **0 violations** |
| Bit-cell static noise margin (hold / read) | **716 mV / 311 mV** |
| Full-macro addressed write/read | **word `10110010` read back bit-exact** |
| Total active design time (blank canvas → macro) | ~14–15 hours |

## Selected engineering findings

- **DRC-clean does not imply connected** — the decoder-to-array routing passed the full rule deck
  yet was electrically open; only whole-macro extraction + a shared-net check caught it.
- **Write-ability is a contention problem** — a write driver that reaches ground unloaded can still
  lose to a selected cell's pull-up; widening the driver NFET from 0.66 µm to 1.0 µm fixed every column.
- **Shared-diffusion abutment** pitches were calibrated empirically (NMOS 46 λ, PMOS 44 λ) to close
  cascading spacing violations.

Full methodology, every block's layout + simulation, and the complete findings are in
[`Engineering_Report.pdf`](Engineering_Report.pdf).

## Figures

| | |
|---|---|
| ![6T bit cell layout](images/01_bitcell_layout.png) | ![Bit-cell read/write sim](images/02_bitcell_sim.png) |
| 6T bit-cell layout (DRC-clean) | Bit-cell write-1 / write-0 / read |
| ![8×8 array layout](images/03_array_layout.png) | ![Macro layout](images/04_macro_layout.png) |
| 8×8 array (64 cells, abutment) | Integrated macro (decoder + array) |
| ![SNM butterfly](images/07_snm_butterfly.png) | ![Full macro read/write](images/09_macro_read_write.png) |
| Static-noise-margin butterfly curves | Full-macro addressed write then read |

Additional figures: [sense amplifier](images/05_senseamp_sim.png),
[row decoder](images/06_decoder.png), [periphery column](images/08_periphery_column_sim.png).

## A note on methodology

This project was **conceived and directed by the author** — all architecture, transistor sizing,
design rules, routing strategy, and pass/fail criteria were specified up front. An AI engineering
agent (Claude Code) executed the mechanical implementation under that direction: emitting Magic Tcl
scripts and ngspice testbenches, running DRC/extraction, and proposing coordinate fixes for review.
It's an honest example of human-led, AI-accelerated full-custom VLSI design.
