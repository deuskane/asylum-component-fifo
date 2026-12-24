# Mutation testing of the FIFO testbenches

The testbenches were checked by mutation: a small change of the RTL (a mutant) must make at least
one scenario fail. Each scenario was run alone.

## Table of Contents

1. [tb_fifo_sync](#tb_fifo_sync)
2. [tb_fifo_async](#tb_fifo_async)

## tb_fifo_sync

28 RTL mutants of `fifo_sync`: flags, pointers, handshakes, RAM addresses, output register and
bypass of `SYNC_READ`, reset. Each one was run in the 4 configurations.

- 27 are killed.
- 1 is equivalent: RAM read enabled by the read handshake instead of `m_axis_tready_i`.

## tb_fifo_async

20 RTL mutants of `fifo_async`:

- Reset: no reset synchronizer on the write side or on the read side, writes accepted during the
  reset, reset of the read pointer.
- Clock domain crossing: each synchronizer bypassed, `gray2bin`, binary pointer sent instead of
  the Gray one, Gray registers loaded from the current pointer instead of the next one.
- Flags and transfers: full and empty flags, transfers that ignore them, fill levels and flags of
  the other side, RAM read address.

Result:

- 18 are killed. The reset mutants are killed by `reset_release`. The write Gray register loaded
  from the current pointer is killed only by `clock_stop`.
- 2 are equivalent in simulation:
  - Synchronizer of the read pointer, on the write side, not reset. The read Gray register is
    cleared by the reset, so the synchronizer settles to 0 within the two edges that release the
    write side.
  - Reset synchronizer of the read side bypassed. `m_axis_tvalid_o` is 0 during the whole reset,
    and a word written after it reaches the read side later than the release of this side.

A simulation cannot show a metastable sample. The Gray code and the synchronizers are checked by
their delay, and by the effect of a wrong pointer on the words and the flags.
