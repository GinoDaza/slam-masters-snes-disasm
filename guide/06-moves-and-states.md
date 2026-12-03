# 6. Moves and the state machine

## Buttons

Default buttons (from the manual, and checked in play): **Y** attack, **B** jump, **A** pin
(only next to a downed opponent). X, L, R and Select do nothing in a match. Running is forward
twice, then hold. Each pad's buttons can be remapped in Option Mode (`C01B48`, maps at
`$03B2`).

The match code does not read the pad directly. Each frame the wrestler's input is turned into
the command byte `+91`: right 01, left 02, down 04, up 08, attack 10, jump 20.

## The state word

A wrestler's behaviour is driven by its 16-bit **state word** `+03`. Every frame the gate
`C10FA1` picks one of four handler tables:

| | state < `FF`: generic layer | state ≥ `FF`: character layer |
|---|---|---|
| entry (bit 7 of `+D9` set) | `C100C4`, table `C1:00C9` | `C13F50`, table A |
| every frame (`+D9` bit 7 clear) | `C12405`, table `C1:2416` | `C10FED`, table B |

- The **generic layer** (states `00`-`D4`) is shared by all characters: standing, walking,
  running, jumping, landing, reactions, falls, getting up, pins, grapple tie-ups, being thrown.
- The **character layer** (states `0100` and up) holds the character's own moves: strikes,
  air attacks, throws and specials. Each character has a table A (entries) and a table B
  (frames), 63 words each, reached through a per-character route (`C13F66 + 2 x +01`). Biff and
  Gunloc share their tables.

The low byte of the state word is the offset into the table. A handler computes the next state
in `+2C`/`+2D` and commits it with `LDA $2C; JMP C13F4E` (`C13F4E` stores the word to `+03` and
falls into the entry gate). Setting `+D9` bit 7 makes the next frame run the entry handler.

All 1,468 table cells were run once through the original lookup and reach the expected target.
[`tables/state-tables.tsv`](../tables/state-tables.tsv) lists every cell with its entry and
frame handlers and the scripts it starts.

## Common states and scripts

Script entries that mean the same for every wrestler (from play):

| script | action |
|---|---|
| 4 / 5 | stand |
| 13 / 14 / 20 | walk (down / forward / back) |
| 31 | run |
| 32-35, 42-44, 37-40 | jump start, airborne, landing |
| 58 / 59 | grapple tie-up (grabber / grabbed) |
| 61 | grapple, jump + attack (no throw) |
| 62 | rope rebound |
| 63 / 64 | Irish whip |
| 81-86, 98 | knocked down, lying, getting up |
| 93 | pin |
| 218 / 219 | close / far strike (Y) |
| 220 | special attack (generic state `64`) |
| 223 / 224 | running and air attacks |

## Grapples and throws

Pressing forward + Y close to the opponent (within about 22 pixels) starts a tie-up. The
grapple root `C1AE03` puts the grabber in state `42` and the grabbed wrestler in `44`, and
places them one depth unit apart. Inputs are ignored for about 14 frames, then the first input
decides the throw.

The throw state is `46` (front) or `50` (from behind) plus a direction offset from
`C0:B22A[+91 & 0F]`: up +2, down +4, up+side +6, down+side +8. Each character has a block of
throw scripts (Biff 105-111, Gunloc 115-121, Oni 127-133, Tim 138-142, Stingray 147-157, Haggar
161-168, Alexander 171-179, Rasta Mon 185-191). The thrown wrestler runs **the same script
index in its own table**, so its body follows the thrower's animation. The thrower can move the
victim's script pointer into the middle of a script.

Throw damage is computed by `C1B632` into the victim's pending damage `+14F`. The throw code
(`C19735` and the helpers after it) applies it to the life at the right moment of the throw,
then clears `+14F`. A deferred throw keeps it pending until `C1A252` applies it later.

## Super Slams (special command throws)

During a grapple, the command recognizer `C192C0` watches `+91` each frame. It keeps an anchor
(`+188`), an allowance (`+189`), the progress (`+18A`) and a success window (`+18B`).

- **Ordered commands** (all but Oni and Haggar): a list of checkpoints from `C0:BC98 + 4c` (facing
  left) or `C0:BCC0 + 4c` (facing right). Each checkpoint must equal `+91` exactly. A match
  resets the allowance to 10; an input that does not match spends one, so in-between inputs are
  tolerated (U, UF, F passes a list of U, F). The last direction must be read alone for at least
  one frame before the button.
- **Rotation commands** (Oni, Haggar): four cardinal directions in a circle, from `C0:BC88`;
  buttons may be held. A ROM quirk: the reverse circle starting from up is read as U, L, D, U
  (not U, L, D, R).

When the command completes, the window opens for 10 frames. Pressing the button in it makes the
grapple block write state `0166` (Super Slam). The per-character commands are in
[`tables/grapple-commands.tsv`](../tables/grapple-commands.tsv):

| wrestler | command (facing right) | move name (manual) |
|---|---|---|
| Biff | U, UF, F + Y | Head Rocker |
| Gunloc | U, UF, F + Y | Gut Crush |
| Oni | 360 + Y + B | Neck Wrecker |
| Titanic Tim | DB, D, U + Y | Titan Breaker |
| Stingray | F, D, DF + Y | Atomic Diver |
| Haggar | 360 + Y + B | Spinning Pile Driver |
| Alexander | U, F + Y | Tornado Toss |
| Rasta Mon | D, U + Y | Dread Lock Drop |
| Jumbo | U, B, F + Y | Pancake Toss |
| Scorpion | U, D + Y | Slam Spiral |

The move names are matched from the manual by input *(plausible)*. The commands themselves are
read from the ROM and checked on the original routine.

## Special attacks

The special attack of each wrestler is generic state `64` (script 220). The decoder `C19E30`
writes `0164` when Y is pressed and the byte `+12A` is set. The manual's inputs reach it:
rapid attack for Biff, Gunloc, Alexander and Rasta Mon; Y + B for Oni and Haggar; half circle
forward + Y for Tim; quarter circle forward + Y for Stingray. The names (Sonic Fist, Cyclone
Kick, Tsunami ...) come from the manual *(plausible)*.

## Bosses

Jumbo Flapjack and The Scorpion have their own state bodies in bank `C1`
(Scorpion's dispatcher is `C1BC8E`). They are the CPU champions of single play (stages 8 and 9).
They can be played only in Team Battle Royal.
