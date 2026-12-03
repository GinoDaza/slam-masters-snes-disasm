# 5. Collision boxes, hits and damage

## Collision boxes

Each wrestler has six box slots at `+199 + 8k` (k = 0-5). The animation script fills them: after
every script step the box loader `C201C4` reads byte 3 of the step (`+4D`).

- Bit 7 clear: the six boxes are switched off (their widths cleared).
- Bit 7 set: box set `n = b3 & 7F`. The record is at `G + 18 n`, where G is the character's
  geometry table (word at `C0:D508 + 2c`, bank `C2`). A record has 6 words (one geometry
  offset per box, from G) and 6 bytes (one attribute id per box).
- Box k = geometry `[dx s16, dz s16, d u8]` + attributes `[w, h, p]` from the attribute table
  (word at `C0:D51C + 2c`) + 3 x id.

So a box is an offset (`dx` forward, `dz` up, `d` into the depth) and a size (`w` wide, `h` high,
`p` deep). Slot 0 is the attack box; slots 3, 4 and 5 are the body boxes that can be hit.
Each wrestler uses 66-108 box sets, 15-32 of them with an attack box. The referee has none.

## The contact test

`C1AC2B` tests the attacker's slot 0 against the defender's slots 3, 4 and 5, in that order. The
first overlap wins.

- Left edge = x + dx when the object faces right (`+0B` = 0), else x − dx − w.
- Bottom = height + dz. Near depth = depth − d.
- Per axis, with diff = attacker low − defender low: on x, a hit when 0 ≤ diff < defender w,
  or 0 < −diff < attacker w. **Height and depth use the other extents**: 0 ≤ diff < attacker h
  (or p), or 0 < −diff < defender h (or p). All comparisons are strict.
- Contact = all three axes overlap.

The test runs after the frame's movement. A box loaded in frame f is first tested in frame
f + 1. A hit clears the defender's box widths at once, so each state hits only once (the
defender's `+B8` keeps the attacker's attack id).

Each frame the contact roots `C1A90C` (singles) or `C1A9C7` (team) choose the order of the
pairs. In singles, if exactly one wrestler is attacking, that one is tested first; otherwise
bit 0 of the frame counter decides. A pending grapple takes priority over strikes.

A second attack box at `+13C` is used by held items and some special attacks. It is tested
against the same three body boxes.

## What a hit does

The three body boxes select a **reaction category** 1, 2 or 3 (`$1A99`), and the same number as
the guard category (`$1A9A`). They do not change the damage. A hit from behind is category 4.
The reaction state comes from a table of 4-byte cells at `C0:C1CD + 4 x (3 x category + hit
type)`: the defender's next state, a script to run, and a byte not read here. Category 1 gives
states `5A`/`5C`/`5E`, category 2 gives `60`/`62`/`64`, category 3 gives `6C`/`6E`/`6E` (by hit
type). The names high / mid / low for the categories are a guess *(plausible)*.

Then the shared reaction code `C1AFAA`:

- reads the **attack record** of the move: the character block's pointer at `+F0` (tables in
  bank `C2`, 66 records of 4 bytes per character), entry = low byte of the attacker's state
  word. Record = `[damage class, variance, b2, b3]`;
- awards points (`C1B00C`): a human attacker gains the BCD value `C0:C06D[class]`;
- sets hit-stop: the attacker's `+7B` = 12 frames (0 for states `54`-`6E`);
- updates a per-category hit counter (`C1B7AF`): each hit adds 4 / 8 / 12 to the defender's
  counter for that category. At a limit taken from the attacker's character block it sets a
  status byte. That a full counter means a stun is a guess *(plausible)*;
- calls the damage routine `C1B464` (below).

## Damage `C1B464`

`n/32` below means "add (n x damage) >> 5".

1. Nothing happens if the game state `$56` ≥ `1C` (the match is over).
2. **Base damage** = `C5:0140 + 32 x class + (attacker +7A & 1F)`: 24 classes x 32 levels.
   `+7A` is the attacker's damage level: 16 for humans, the CPU's level grows with the rank
   (see [Match rules](12-match-rules-and-flow.md)).
3. Modifiers from `+FA` / `+FB` (tables `C0:C0EB`, `C0:C0F1`), and x 1.5 when `+C4` / `+C5` is set.
4. Guard: if the defender's guard category `+131` equals the hit's category, a factor from the
   defender's block (no play session reaches this step; it was forced).
5. **Variance**: add a signed byte from `C0:C107`. The row comes from the attack record's
   variance byte: the high nibble while the **attacker's** life is ≥ 50, the low nibble below.
   The column is random (`C007EB & 1F`).
6. Defence: a cut is computed from `C5:0000 + 32 x defender character + level`, but the result
   is **not stored**. It only matters when the cut is larger than the damage, and the largest
   byte in the shipped table is 18. So defence has no effect in the released game.
7. Low life: when the defender's life is ≤ 60 the damage is cut by `C0:C1C7` (life 51-60: 4/32 ...
   life 1-10: 24/32), except for state `0166`.
8. Zero becomes 1. The damage is added to the attacker's total `+163`. The defender's life
   `+79` drops by it (floor 0).

Throws use `C1B632`, the same routine with three changes: the variance floor is 1, there is no
defence step, and the damage goes to the defender's **pending damage** `+14F` instead of to its
life. The throw code applies it later (see [Moves](06-moves-and-states.md#throws)).

The random-number routine `C007EB` (state word at `$03C3`): `$03C4` = high byte of 3s, then
`$03C3` = that + the low byte of s.

## Frame data

[`tables/frame-data/`](../tables/frame-data/) has one file per character. For each move state it
gives the script, the input that reaches it, the total length, startup, active and recovery
frames, the damage class and the damage at level 16. 241 strikes are verified frame-exact against
play. Definitions:

- frame 1 is the first frame of the new state;
- startup = first frame with an attack box. The move can hit one frame later, because the
  contact test uses the previous frame's box;
- active = number of frames with an attack box; recovery = frames after the last one;
- each hit adds 12 frames of hit-stop.

Not script-timed: air attacks (they end on landing), throws, grapples, and specials whose timers
are written by other code.
