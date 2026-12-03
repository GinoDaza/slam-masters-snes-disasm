# Tables

Tab-separated files, one header row. Addresses are hexadecimal: SNES addresses (`C1F780`) for the
ROM, `7Exxxx` / `7Fxxxx` for WRAM. Ranges are inclusive. A `level` is `verified`, `plausible` or
`open` (see [VERIFICATION.md](../VERIFICATION.md)).

## rom-map.tsv

The whole ROM, cut into ranges that do not overlap.

| column | meaning |
|---|---|
| `start`, `end` | SNES address range |
| `kind` | `code` or `data` |
| `level` | level of the range |
| `name` | code: the routine the bytes belong to (the nearest routine entry at or before them); data: the name of the table or block. `fill_ff_*` is unused `FF` fill |

Names ending in an address (`c0_boot_C00000`) are pieces of code that are not routine entries
of their own: a shared tail, a loop body, or an arm of a branch.

## routines.tsv

One row per routine entry.

| column | meaning |
|---|---|
| `entry` | entry address |
| `name` | label (also in the symbol files) |
| `extent_level` | level of the routine's extent (which bytes belong to it) |
| `entry_m`, `entry_x` | width of A and of the index registers at entry, 8 or 16; `8:n,16:m` when both were seen (with counts) |
| `callees` | routines it calls |
| `job` | what it does, in one line (empty when not yet written) |
| `job_level` | level of the job text |

## ram.tsv

Every WRAM byte the recorded play sessions touch, in rows.

| column | meaning |
|---|---|
| `start`, `end` | WRAM range |
| `kind` | `var` (reached by direct addressing), `buf` (only through an index or a pointer), `stack` |
| `name` | label; `obj0_*`-`obj3_*` are fields of the four wrestler slots, `pool<k>_*` of the pool objects |
| `width` | access width in bytes |
| `access_level` | level of the range and width (checked against a full memory trace) |
| `readers`, `writers` | how many routines read / write it |
| `labels_inside` | other named addresses inside the row |
| `meaning` | what it holds, where known |
| `meaning_level` | level of the meaning |

## state-tables.tsv

Every cell of the state machine (see [Moves](../guide/06-moves-and-states.md)).

| column | meaning |
|---|---|
| `layer` | `generic` (state words below `FF`) or `character` (state words `01xx`) |
| `character` | character name (character layer) |
| `state` | low byte of the state word: the offset into the table |
| `entry_target`, `frame_target` | handler run on entry (generic entry table / table A) and every frame (generic frame table / table B) |
| `static_entry_scripts` | scripts the entry handler can start, read from the code |
| `forced_entry_scripts` | scripts seen when the cell was forced |
| `natural_entries`, `natural_frames` | how often the cell ran in the recorded play sessions |

## grapple-commands.tsv

The Super Slam commands as the recognizer reads them.

| column | meaning |
|---|---|
| `character_index`, `name` | the wrestler |
| `facing_flag` | `0x00` facing left, `0x40` facing right |
| `mode` | `ordered` (a list of checkpoints) or `rotation` (a circle) |
| `descriptor_file` | file offset of the checkpoint list |
| `checkpoints` | the directions to enter, in order |

## move-dispatch.tsv

The per-character state dispatch: the preamble that routes a state word to the character's
tables (`entry_pc`, `state_read_pc`, `jump_pc`), the table address, and the states sampled.

## screens.tsv

How each screen is built.

| column | meaning |
|---|---|
| `screen` | name |
| `mode` | BG mode |
| `layers` | per enabled layer: bit depth, tile size, map address, character address, map size |
| `events` | the loads since power-on that build it, in order: `V`n VRAM list n, `Q`n VRAM list n queued for the IRQ, `W`n WRAM list n, `P`n palette list n, `Z`address a BG map clear |

## frame-data/

One file per character, one row per move state.

| column | meaning |
|---|---|
| `state`, `script` | state word and animation script |
| `input` | an input that reaches it |
| `name` | move name, where known *(plausible)* |
| `kind` | `strike`, `other` (throws, grapples, moves not timed by their script), `idle stub` |
| `ends` | how the state ends: `hold` (its last script step), `landing`, `loop`, `wait`, `idle`, `other code` (another routine ends it) |
| `total` | length in frames |
| `box_frames` | frames that have an attack box |
| `startup` | first frame with an attack box |
| `hit_from` | first frame that can hit (startup + 1) |
| `active` | number of frames with an attack box |
| `recovery` | frames after the last attack box |
| `damage_class` | row of the base damage table |
| `damage16` | damage range at level 16 (the human level) |
| `level_frames`, `level_total`, `level_damage` | levels of the frame counts, of the total and of the damage |
