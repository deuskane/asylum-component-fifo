<!-- README model: https://github.com/deuskane/asylum-project/blob/main/doc/readme-model.md -->
[![Version](https://img.shields.io/github/v/tag/deuskane/asylum-component-fifo?filter=asylum-component-fifo-*&label=version&color=blue)](https://github.com/deuskane/asylum-component-fifo/tags)
[![License](https://img.shields.io/github/license/deuskane/asylum-component-fifo)](LICENSE)

[![CI](https://github.com/deuskane/asylum-component-fifo/actions/workflows/ci.yml/badge.svg)](https://github.com/deuskane/asylum-component-fifo/actions/workflows/ci.yml)
[![lint](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdeuskane%2Fasylum-component-fifo%2Fbadges%2Flint.json)](https://github.com/deuskane/asylum-component-fifo/actions/workflows/ci.yml)
[![sim](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdeuskane%2Fasylum-component-fifo%2Fbadges%2Fsim.json)](https://github.com/deuskane/asylum-component-fifo/actions/workflows/ci.yml)
[![syn](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Fdeuskane%2Fasylum-component-fifo%2Fbadges%2Fsyn.json)](https://github.com/deuskane/asylum-component-fifo/actions/workflows/ci.yml)

# FIFO

**Small, readable FIFOs in VHDL: one with a single clock, one with a clock per side, both with AXI-Stream handshakes, flags and fill levels.**

Part of the [Asylum project](https://github.com/deuskane/asylum-project), a collection of small IP cores, written to be read and learned from.

## Table of Contents

1. [Overview](#overview)
2. [Features](#features)
3. [Block Diagram](#block-diagram)
4. [Getting Started](#getting-started)
5. [Hardware Interfaces](#hardware-interfaces)
6. [Configuration](#configuration)
7. [Resources](#resources)
8. [Theory of Operation](#theory-of-operation)
9. [Registers](#registers)
10. [Programmer's Guide](#programmers-guide)
11. [Design Verification](#design-verification)
12. [Dependencies and Related IPs](#dependencies-and-related-ips)
13. [License](#license)

## Overview

A FIFO stores words between a producer and a consumer that do not work at the same pace. The consumer reads the words in the order in which they were written. This IP has two units, each usable alone:

- `fifo_sync`: the producer and the consumer share one clock.
- `fifo_async`: each side has its own clock, and the two clocks may be unrelated.

Both have the same handshakes, flags and fill levels.

## Features

- Word width and depth set by generics; the depth is a power of 2, from 1
- AXI-Stream handshake on both sides: `tvalid`, `tready`, `tdata`
- The oldest word is on the output before it is read (first-word fall-through)
- Up to one write and one read per clock cycle
- Full and empty flags on both sides, number of free words and of stored words
- `fifo_sync`: asynchronous or synchronous RAM read, with the same timing on the ports
- `fifo_async`: Gray pointers and synchronizers inside; a clock may stop after a transfer

## Block Diagram

`fifo_sync`, one clock:

![Block diagram of fifo_sync](doc/fifo-Overview.png)

`fifo_async`, one clock per side:

![Block diagram of fifo_async](doc/fifo-Async.png)

## Getting Started

Add `asylum:component:fifo` to the `depend` list of your core (FuseSoC setup: [using an Asylum IP](https://github.com/deuskane/asylum-project/blob/main/doc/using-an-ip.md)), then instantiate `fifo_sync`:

```vhdl
library asylum;
use     asylum.fifo_pkg.all;

  ins_fifo : fifo_sync
    generic map
    ( WIDTH                 => 16
     ,DEPTH                 => 32
    )
    port map
    ( clk_i                 => clk
     ,arst_b_i              => arst_b
     ,s_axis_tvalid_i       => producer_valid
     ,s_axis_tready_o       => producer_ready
     ,s_axis_tdata_i        => producer_data    -- 16 bits (WIDTH)
     ,s_axis_nb_elt_empty_o => nb_free          -- 6 bits (0 to 32)
     ,s_axis_full_o         => open
     ,s_axis_empty_o        => open
     ,m_axis_tvalid_o       => consumer_valid
     ,m_axis_tready_i       => consumer_ready
     ,m_axis_tdata_o        => consumer_data    -- 16 bits (WIDTH)
     ,m_axis_nb_elt_full_o  => nb_stored        -- 6 bits (0 to 32)
     ,m_axis_full_o         => open
     ,m_axis_empty_o        => open
    );
```

For two clocks, instantiate `fifo_async`: replace `clk_i` by `s_clk_i` (producer) and `m_clk_i` (consumer).

## Hardware Interfaces

Top-level entity: **`fifo_sync`** ([hdl/fifo_sync.vhd](hdl/fifo_sync.vhd)).

| Group | Name | Direction | Type | Description |
|-------|------|-----------|------|-------------|
| Clock, reset | `clk_i` | in | std_logic | Clock of both sides |
| | `arst_b_i` | in | std_logic | Asynchronous reset, active low: empties the FIFO |
| Write side | `s_axis_tvalid_i` | in | std_logic | The producer offers a word |
| | `s_axis_tready_o` | out | std_logic | The FIFO is not full: the word is written if `s_axis_tvalid_i = 1` |
| | `s_axis_tdata_i` | in | std_logic_vector(WIDTH-1 downto 0) | Word to write |
| | `s_axis_nb_elt_empty_o` | out | std_logic_vector(clog2(DEPTH) downto 0) | Number of free words |
| | `s_axis_full_o` | out | std_logic | FIFO full |
| | `s_axis_empty_o` | out | std_logic | FIFO empty |
| Read side | `m_axis_tvalid_o` | out | std_logic | The FIFO is not empty: `m_axis_tdata_o` is the oldest word |
| | `m_axis_tready_i` | in | std_logic | The consumer takes the word if `m_axis_tvalid_o = 1` |
| | `m_axis_tdata_o` | out | std_logic_vector(WIDTH-1 downto 0) | Oldest word, undefined while `m_axis_tvalid_o = 0` |
| | `m_axis_nb_elt_full_o` | out | std_logic_vector(clog2(DEPTH) downto 0) | Number of stored words |
| | `m_axis_full_o` | out | std_logic | FIFO full, same signal as `s_axis_full_o` |
| | `m_axis_empty_o` | out | std_logic | FIFO empty, same signal as `s_axis_empty_o` |

### fifo_async: one clock per side

[hdl/fifo_async.vhd](hdl/fifo_async.vhd) has the ports of `fifo_sync`, with two clocks. Each side sees its own transfers at once, and those of the other side 1 to 2 cycles of its own clock later. The tables give the differences.

| Generic | Type | Default | Description |
|---------|------|---------|-------------|
| `WIDTH`, `DEPTH` | natural | `8`, `4` | Same as `fifo_sync`. There is no `SYNC_READ` |

| Name | Direction | Description |
|------|-----------|-------------|
| `s_clk_i` | in | Clock of the write side, `s_axis_*` |
| `m_clk_i` | in | Clock of the read side, `m_axis_*` |
| `arst_b_i` | in | Asynchronous reset of both sides, active low. It may be released at any time |
| `s_axis_tready_o` | out | The write side is not full and not in reset |
| `s_axis_full_o`, `s_axis_empty_o`, `s_axis_nb_elt_empty_o` | out | State seen by the write side: there may be more free words than shown, never fewer |
| `m_axis_full_o`, `m_axis_empty_o`, `m_axis_nb_elt_full_o` | out | State seen by the read side: there may be more stored words than shown, never fewer |

## Configuration

| Name | Type | Default | Description |
|------|------|---------|-------------|
| `WIDTH` | natural | `8` | Word width in bits |
| `DEPTH` | natural | `4` | Number of words: a power of 2, 1 included. Another value is an error, in simulation and in synthesis |
| `SYNC_READ` | boolean | `false` | `fifo_sync` only. `false`: asynchronous RAM read. `true`: synchronous RAM read, for block RAMs |

> [!TIP]
> For one word per cycle, `fifo_sync` needs 2 words: with `DEPTH = 1`, it transfers one word every 2 cycles. `fifo_async` needs 8 words for one word per cycle of the slower clock: with 4 words and two clocks of the same period, the delay of the synchronizers can reduce the rate to 2/3.

## Resources

**SkyWater sky130, version 1.3.1**

| Rule | Description | Objective | Area (µm²) | kGE | Fmax (MHz) |
|---|---|---|---|---|---|
| `syn_default` | `fifo_sync` | speed<br>area | 1645<br>1530 | 0.44<br>0.41 | 602.8<br>491.0 |
| `syn_depth1_read_async` | `fifo_sync`, `DEPTH = 1` | speed<br>area | 333<br>322 | 0.09<br>0.09 | 878.3<br>743.3 |
| `syn_depth1_read_sync` | `fifo_sync`, `DEPTH = 1`, `SYNC_READ = true` | speed<br>area | 1055<br>1023 | 0.28<br>0.27 | 865.0<br>752.7 |
| `syn_depth8_read_async` | `fifo_sync`, `DEPTH = 8` | speed<br>area | 3162<br>2763 | 0.84<br>0.74 | 507.1<br>396.8 |
| `syn_depth8_read_sync` | `fifo_sync`, `DEPTH = 8`, `SYNC_READ = true` | speed<br>area | 4050<br>3565 | 1.08<br>0.95 | 498.0<br>380.2 |
| `syn_async_default` | `fifo_async` | speed<br>area | -<br>2341 | -<br>0.62 | -<br>- |
| `syn_async_depth16` | `fifo_async`, `DEPTH = 16` | speed<br>area | -<br>6718 | -<br>1.79 | -<br>- |

**Lattice ECP5, version 1.3.1**

| Rule | Description | Objective | LUT4 | FF | CCU2C | LUTRAM | MUX | BRAM | DSP | Fmax (MHz) |
|---|---|---|---|---|---|---|---|---|---|---|
| `syn_default` | `fifo_sync` | speed<br>area | 56<br>27 | 6<br>6 | 0<br>0 | 2<br>2 | 32<br>2 | 0<br>0 | 0<br>0 | 294.1<br>251.1 |
| `syn_depth1_read_async` | `fifo_sync`, `DEPTH = 1` | speed<br>area | 8<br>8 | 10<br>10 | 0<br>0 | 0<br>0 | 0<br>0 | 0<br>0 | 0<br>0 | 440.3<br>356.8 |
| `syn_depth1_read_sync` | `fifo_sync`, `DEPTH = 1`, `SYNC_READ = true` | speed<br>area | 28<br>26 | 27<br>27 | 0<br>0 | 0<br>0 | 1<br>0 | 0<br>0 | 0<br>0 | 370.2<br>285.1 |
| `syn_depth8_read_async` | `fifo_sync`, `DEPTH = 8` | speed<br>area | 36<br>34 | 8<br>8 | 0<br>0 | 2<br>2 | 2<br>1 | 0<br>0 | 0<br>0 | 260.4<br>195.2 |
| `syn_depth8_read_sync` | `fifo_sync`, `DEPTH = 8`, `SYNC_READ = true` | speed<br>area | 71<br>56 | 25<br>25 | 0<br>0 | 2<br>2 | 17<br>2 | 0<br>0 | 0<br>0 | 213.4<br>161.9 |
| `syn_async_default` | `fifo_async` | speed<br>area | -<br>57 | -<br>34 | -<br>0 | -<br>2 | -<br>0 | -<br>0 | -<br>0 | -<br>- |
| `syn_async_depth16` | `fifo_async`, `DEPTH = 16` | speed<br>area | -<br>86 | -<br>50 | -<br>12 | -<br>2 | -<br>1 | -<br>0 | -<br>0 | -<br>- |

[How the figures are measured](https://github.com/deuskane/asylum-project/blob/main/doc/resources.md). `fifo_async` has no `clk_i` port, so the flow gives no Fmax for it. `SYNC_READ = true` adds `2 x WIDTH + 1` flip-flops: the read register of the RAM, the output register and its valid bit.

## Theory of Operation

| File | Unit | Role |
|------|------|------|
| [hdl/fifo_sync.vhd](hdl/fifo_sync.vhd) | `fifo_sync` | FIFO with one clock: pointers, flags, output register, storage in `ram_1r1w` |
| [hdl/fifo_async.vhd](hdl/fifo_async.vhd) | `fifo_async` | FIFO with two clocks: Gray pointers, synchronizers, flags of each side, storage in `ram_1r1w_2c` |
| [hdl/fifo_pkg.vhd](hdl/fifo_pkg.vhd) | `fifo_pkg` | Component declarations |

### Handshakes

![Write and read handshakes](doc/fifo-handshake.svg)

The read side shows the oldest word until the consumer takes it. In `fifo_sync`, a word written in an empty FIFO is on the read side in the next cycle.

`s_axis_tready_o` depends only on the full flag. A full FIFO refuses a write, even when a word is read in the same cycle.

### Pointers and flags

The write pointer and the read pointer have one bit more than a RAM address, the lap bit. It changes each time the pointer wraps.

- **Empty**: same address, same lap bit.
- **Full**: same address, different lap bits.

The flags and the fill levels are computed from the two pointers. They change on the clock edge of the transfer. With `DEPTH = 1` there is no address, only the lap bits.

### Synchronous read

With `SYNC_READ = true`, `fifo_sync` reads the RAM one cycle ahead, at the address of the next word. Two cases cannot use the RAM, because the next word is still being written:

- a write in an empty FIFO;
- a write and a read in the same cycle, with one word stored.

The written word then also goes to the output register (`tdata_r` in the block diagram), which drives `m_axis_tdata_o` until the word is read.

### Reset

The reset empties the FIFO at once, without a clock edge. It does not clear the RAM.

In `fifo_sync`, `s_axis_tready_o` is 1 during the reset, but a word offered is lost. In `fifo_async`, it is 0.

`fifo_async` synchronizes the release of the reset on each side: a side leaves the reset on the second edge of its clock. A side whose clock is stopped stays in reset until its clock runs, which is safe.

### Clock domain crossing

Each side of `fifo_async` has its own pointer. It sends this pointer to the other side in Gray code, through one 2 flip-flop synchronizer per bit.

- **Gray code**: two consecutive values differ by one bit. The other side samples the old value or the new one, never a mix.
- **Delay**: a transfer is seen by the other side after more than 1 and at most 2 periods of its clock. A side may wait longer than needed, but no word is lost or read twice.
- **Stopped clock**: the Gray pointer is a register, updated on the edge of the transfer. The other side sees the transfer even if this clock stops right after it, like the clock of a JTAG probe.
- **Storage**: the read side reads the RAM one cycle ahead. While the FIFO is empty, it may read the word that is being written. The result is discarded, but the RAM must keep the written word in this case.

> [!IMPORTANT]
> Constrain the paths between the two clocks with a maximum delay: one period of the faster clock from the Gray registers to the synchronizers, one period of `m_clk_i` from the RAM to its read register. With a longer delay on a Gray bit, the other side can sample a mix of two values and show a wrong fill level.

## Registers

This IP has no software-visible registers.

## Programmer's Guide

This IP is not visible to software.

## Design Verification

[sim/fifo_sync/tb_fifo_sync.vhd](sim/fifo_sync/tb_fifo_sync.vhd) tests `fifo_sync` with the AXI-Stream BFM. It also drives the ports cycle by cycle, and compares the flags, the fill levels and the oldest word with a model. It runs with a depth of 8 and of 1, each with both values of `SYNC_READ` (`sim_fifo_depth8_read_sync_<name>`, `sim_fifo_depth1_read_async_<name>`...).

Scenarios of `tb_fifo_sync`:

| Scenario | Checks |
|----------|--------|
| `reset_values` | Flags and fill levels after reset, unchanged while nothing is written |
| `write_read` | Up to 5 words written, then read in order |
| `fill_drain` | Flags and fill levels of a full FIFO, words read in order, empty again |
| `alternate` | One write then one read, `2 x DEPTH` times |
| `half_full` | One write then one read, from a half-full FIFO. Not run with a depth of 1 |
| `overflow` | Writes refused while full, stored words unchanged |
| `underflow` | Reads refused while empty, the next word is written and read |
| `push_pop` | A write and a read in the same cycle, at every fill level |
| `random` | Random writes and reads: balanced, toward full, toward empty, busy |
| `async_reset` | A full FIFO is empty without a clock edge; no old word is read after the reset |

[sim/fifo_async/tb_fifo_async.vhd](sim/fifo_async/tb_fifo_async.vhd) tests `fifo_async` with the AXI-Stream BFM on each side. It can stop each clock, and it measures the delay of the synchronizers. It runs in five configurations (`sim_fifo_async_<config>_<name>`):

| Configuration | `DEPTH` | Write clock | Read clock |
|---------------|---------|-------------|------------|
| `depth8` | 8 | 10 ns | 13 ns |
| `depth4_write_fast` | 4 | 7 ns | 23 ns |
| `depth16_read_fast` | 16 | 23 ns | 7 ns |
| `depth8_same_clock` | 8 | 10 ns | 10 ns |
| `depth1` | 1 | 10 ns | 13 ns |

Scenarios of `tb_fifo_async`:

| Scenario | Checks |
|----------|--------|
| `reset_values` | Flags and fill levels of both sides after reset, nothing to read |
| `write_read` | Up to 5 words written, then read in order |
| `fill_drain` | Flags and fill levels of both sides after each word written, then after each word read |
| `overflow` | Writes refused while full; a read frees a place on the write side after 1 to 2 periods |
| `underflow` | Nothing to read while empty; a written word reaches the read side after 1 to 2 periods |
| `stream` | Writer and reader active together, writer faster then reader faster: every word in order |
| `async_reset` | Reset of a FIFO that holds words: both sides empty, new words read back |
| `clock_stop` | A transfer is seen by the other side when its clock stops right after it |
| `reset_release` | No transfer during the reset, delay of `s_axis_tready_o` after its release |
| `reset_traffic` | Reset in the middle of the traffic, aligned with neither clock |

Not simulated: a `WIDTH` other than 8, and metastability, which a simulation cannot show. Both testbenches were checked with RTL mutants: see [sim/README.md](sim/README.md). How to run the targets or a list of scenarios, and the CI: [verification flow](https://github.com/deuskane/asylum-project/blob/main/doc/verification.md).

## Dependencies and Related IPs

| Core | Repository | Purpose |
|------|------------|---------|
| `asylum:component:ram` (>= 1.3.0) | [asylum-component-ram](https://github.com/deuskane/asylum-component-ram) | `ram_1r1w` and `ram_1r1w_2c`, the storage |
| `asylum:target:techmap` | [asylum-target-techmap](https://github.com/deuskane/asylum-target-techmap) | `sync2dffrn`, the synchronizers of `fifo_async` |
| `asylum:target:generic` (>= 1.1.6) | [asylum-target-techmap](https://github.com/deuskane/asylum-target-techmap) | Generic `sync2dffrn`, for the lint and syn targets |
| `asylum:utils:pkg` (>= 1.12.0) | [asylum-utils-pkg](https://github.com/deuskane/asylum-utils-pkg) | `math_pkg`, `gray_pkg`; `string_pkg` for the testbenches |
| `asylum:utils:ghdl_synth`, `asylum:utils:yosys_synth` | [asylum-utils-generators](https://github.com/deuskane/asylum-utils-generators) | Scripts of the lint and syn targets |
| `bitvis:verification:uvvm` | [UVVM](https://github.com/UVVM/UVVM) | Verification library, AXI-Stream BFM |

`fifo_sync` is used by the FIFO registers of [asylum-utils-generators](https://github.com/deuskane/asylum-utils-generators), and through them by the [UART](https://github.com/deuskane/asylum-communication-uart), [SPI](https://github.com/deuskane/asylum-communication-spi), [I2C](https://github.com/deuskane/asylum-communication-i2c) and [mailbox](https://github.com/deuskane/asylum-system-mailbox). `fifo_async` is used by the [JTAG](https://github.com/deuskane/asylum-debug-jtag) IP. All the IPs: [asylum-project](https://github.com/deuskane/asylum-project).

## License

Apache License 2.0, see [LICENSE](LICENSE).
