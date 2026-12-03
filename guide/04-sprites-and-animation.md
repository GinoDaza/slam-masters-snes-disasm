# 4. Sprites and animation

A wrestler on screen is made of three layers of data:

1. an **animation script** says which frame to show and for how long;
2. a **frame** (metasprite) lists the 8x8 / 16x16 pieces and where they go;
3. a **chunk list** says which tile graphics to copy into VRAM for that frame.

Each character has its own copy of all three, found through three arrays in bank `C0`, indexed
by the character id (0-10, 10 is the referee):

| array | entries | points to |
|---|---|---|
| `C0:D466` | 11 x 16-bit (bank `C4`) | script table |
| `C0:D47C` | 11 x 16-bit (bank `C5`) | graphics table (chunk lists) |
| `C0:D492` | 11 x 24-bit | frame table |

| id | character | frame table | frames |
|---:|---|---|---:|
| 0 | Biff Slamkovich | `D1A348` | 279 |
| 1 | Gunloc | `D1E917` | 279 |
| 2 | The Great Oni | `D22E26` | 280 |
| 3 | Titanic Tim | `D27336` | 278 |
| 4 | El Stingray | `D2C159` | 276 |
| 5 | Mike Haggar | `D3015B` | 291 |
| 6 | Alexander the Grater | `D345C2` | 286 |
| 7 | King Rasta Mon | `D39726` | 282 |
| 8 | Jumbo Flapjack | `D3D6A9` | 270 |
| 9 | The Scorpion | `D43205` | 258 |
| 10 | referee | `D47059` | 49 |

## Frames (metasprites)

A frame table T starts with 16-bit offsets: frame count = `word[T] / 2`, and frame j's record
list is at `T + word[T + 2j]`.

A record list is a count byte, then 4-byte pieces:

| byte | meaning |
|---|---|
| 0 | flags: bit 0 = 16x16 piece, bit 6 = horizontal flip, bit 7 = vertical flip (bit 1: *open*, on 63 of 48,000 pieces) |
| 1 | dy, signed |
| 2 | dx, signed |
| 3 | tile number |

The drawer adds the object's screen position and a tile base, and mirrors the pieces when the
object faces the other way. Several frames can share one record list and still load different
graphics. A frame is identified by (table, j), not by its list.

Frame numbers are **9 bits**: `+4B` plus bit 0 of `+4C`. Haggar uses frames up to 284.

## Tile graphics: chunk lists

During a match every OBJ tile is copied by DMA, uncompressed, straight from ROM. The graphics
table G (bank `C5`) has one word per frame: `G + 2j` points to a list of 5-byte chunks:

| bytes | meaning |
|---|---|
| 0 | size / 16 |
| 1-3 | source address (24-bit) |
| 4 | destination row in the wrestler's OBJ VRAM area; bit 7 = last chunk |

A 16x16 piece with tile t uses tiles t, t+1, t+16 and t+17. The list is read only when the
frame number changes (`C00A2F`).

A frame's chunk list may skip tiles that an earlier frame already loaded. Those tiles then
depend on what was shown before. The graphics themselves are in banks `D4`-`EE`, one run of
banks per character.

## Animation scripts

Each wrestler runs a script of 4-byte steps:

| byte | meaning |
|---|---|
| 0 | duration in frames; 0 = control step |
| 1 | frame number (low 8 bits) |
| 2 | bit 0 = frame bit 8; other bits *open* |
| 3 | collision box set (bit 7 = boxes on, see [Collision](05-collision-and-combat.md)) |

The interpreter is `C2017E` (tick) / `C20168` (start a script) / `C2014F` (switch script but keep
the step position). Each frame it decrements `+27`. At 0 it loads the next step at `+23` + `+26`,
stores `[duration, frame, b2, b3]` to `+27`, `+4B`, `+4C`, `+4D`, and runs the collision box
loader.

Rules checked on the original code (all script entries of all characters were run):

- a control step (duration 0) jumps once: the next step is the one at offset byte 1;
- the step offset is **8 bits**, so a script is at most 64 steps long and then wraps to step 0;
- durations `78`-`FE` are long waits that other code cuts short. Throw scripts use them, and
  the throw code writes `+27` to move on;
- `FF` is not special to the interpreter: it waits 255 frames unless something else writes
  `+27`. In practice it marks the held last pose of a move.

Script tables are word pointers in bank `C4`. A character has 237-255 entries, the referee 53.
The first ~65 entries are the same action for every wrestler (stand, walk, jump, punch ...).
They are followed by blocks of grapple and throw scripts at almost the same indexes for every
character. A thrown wrestler runs the same entry index in its own table as the thrower.

The script also stops while the object is in hit-stop (`+7B`): `C122B4` skips the
interpreter.

## Auxiliary animation (pool objects and screens)

Small objects use a second, simpler interpreter (`C200D4` start, `C200B8` start at a given
step, `C200EB` tick) with 2-byte steps:

- step `[a, b]`: duration `a >> 1`, frame `((a & 1) << 8) | b`;
- a zero first byte is a control step: byte 1 is the new offset;
- 113 scripts from the pointer table `C3:0000` (bank `C3`); frames from the index at `D17000`
  (422 frames).

It serves the title screen, menus and VS screens as well as in-match effects.

## Drawing

`C1F780` draws almost every wrestler piece. The OBJ pass `C1F5A2` sorts the objects by depth
and calls the metasprite drawers (see [Engine](02-engine.md)).

## Palettes

Character colours are at `CBEA20 + 0x180 * c` (c = 0-10): rows of 16 BGR555 colours, colour 0
transparent. `C18B7D` copies the wrestler's row to OBJ palette 4 + slot. In team play the
second member of a team takes another row (the alternate colours).
