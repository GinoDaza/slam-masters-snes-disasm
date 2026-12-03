# What is not known yet

The work continues outside this repository. New findings land here as later commits, and this
list shrinks with them. If you know the answer to one of these, an issue is welcome.

## Not verified in the ROM (1.5%)

Every byte is mapped, but 46,758 bytes are only *plausible*:

- 36,183 bytes of unused `FF` fill at the ends of banks (no code reads them);
- unused graphics: 22 OBJ tiles of Rasta Mon (`EBF7C0`) and smaller runs for Jumbo and Oni,
  9 palettes after the character colours (`CBFAA0`);
- small tables no code path reaches: state property bytes for state words past every table,
  a few AI state-table cells, tails of the character blocks, short tables in bank `C0` with no
  operand pointing at them;
- two ASCII markers of the multitap library code (`C010C6`, `C01169`), which the code jumps over.

## Code

- 479 of the 703 routines have no one-line job in [`tables/routines.tsv`](tables/routines.tsv)
  yet. Their behaviour is checked; it has not been written up.
- 55 of the 11,356 branch outcomes in checked code are never seen (the branch is only taken
  one way).
- The SPC700 driver's own routines are mapped, but several of them (reset, main loop, port
  polling, block receiver) are described only from the code.

## Meanings

- WRAM: 266 of the 2,204 ranges have a meaning. Variables read by many routines whose role is
  unclear: `$1A63`, `$1A68`, `$1A69`, `$1B80`, `$1C92`.
- Script byte 2 (bits 1-7) and frame flag bit 1 of a metasprite piece.
- What the bits of the state property bytes (`C0:BF27`) mean beyond the contact gate.
- The names of most pool objects (shadow, lamp, flash ...) and AI opcodes come from what they
  do, not from the screen.
- Which game situation picks each portrait and colour variant.

## Gameplay

- Which wrestler each ending shows, and the full ending sequence.
- Guard: the code exists, but no play session reaches it.
- Whether a full hit counter means a stun.
- Move names are matched from the manual by input; Titanic Tim's and the bosses' are partly
  unconfirmed.
- Who fills the rank counters `$1AB0` / `$1AB2`.
- Team rank cells 4 / 6 / 8 (`C06ECD`, `C06EF1`, `C06F3F`) are never reached.
