# 3. Objects

The game has three kinds of objects, each in its own WRAM area and each with its own scheduler.

| kind | WRAM | count x size | run by |
|---|---|---|---|
| wrestlers and referee | `$0800`, `$0A00`, `$0C00`, `$0E00` | 4 x `0x200` | `C12299` (object loop), state machine `C10FA1` |
| items (throwable ringside objects) | `$1000`-`$11FF` | 4 x `0x80` | `C2032D` |
| pool objects (effects, crowd, markers, HUD sprites) | `$1200`-`$19FF` | 32 x `0x40` | `C2037E` |

Code runs each object with the direct-page register D set to the object's base. A field is
then a direct-page operand: `LDA $79` reads the life of the current object.

In a singles match the slots are player 1 (`$0800`), player 2 (`$0A00`) and the referee
(`$0C00`). In a team match the four slots hold the four wrestlers.

## Wrestler fields

The main fields (all verified unless marked). Positions are 24-bit fixed point: a fraction
byte, then a 16-bit integer.

| field | meaning |
|---|---|
| `+00` | active flag (`80`) |
| `+01` | character index (0 Biff, 1 Gunloc, 2 Oni, 3 Titanic Tim, 4 Stingray, 5 Haggar, 6 Alexander, 7 Rasta Mon, 8 Jumbo, 9 Scorpion, 10 referee) |
| `+03`-`+04` | state word (see [Moves and states](06-moves-and-states.md)) |
| `+07`, `+09` | screen x, screen y |
| `+0B` | facing (bit 6) |
| `+12`-`+14` | x in the world |
| `+16`-`+18` | height above the floor |
| `+1A`-`+1C` | depth (the y of the ring floor) |
| `+1D`, `+1F`, `+21` | x, height and depth velocities (signed 8.8) |
| `+23`-`+25` | animation script pointer; `+26` step offset, `+27` step timer |
| `+2C`-`+2D` | next state word (handlers compute it here, then commit it) |
| `+4B`, `+4C`, `+4D` | frame number (low byte), frame high bit and flags, collision box set |
| `+4E` | graphics table (chunk lists) |
| `+51`-`+53` | palette root |
| `+55` | script table (bank `C4`) |
| `+5A`-`+5C` | motion parameter block (bank `C3`) |
| `+5D`-`+5F` | character block (ring geometry, attack records ...) |
| `+66`, `+68` | collision box geometry and attribute tables |
| `+6F` | inside / outside the ring classification |
| `+77` | human-controlled flag |
| `+79` | life, 0-255 (starts at 255) |
| `+7A` | damage level (column of the base damage table) |
| `+7B` | hit-stop counter (freezes the script) |
| `+91` | command input byte (right 01, left 02, down 04, up 08, attack 10, jump 20) |
| `+A7` | current target (another object's base) |
| `+B6` | copy of the state word used as the attack id |
| `+14F` | pending throw damage |
| `+188`-`+18B` | special-command recognizer state |
| `+199`-`+1C8` | six collision box slots, 8 bytes each |
| `+1DA`, `+1DB` | HUD: score redraw flag, shown life bar |
| `+1DE` | player number (1-4) |
| `+1E4`-`+1E7` | score (BCD) |
| `+1ED` | wins (BCD) |

The full list of named fields, for all four slots, is in [`tables/ram.tsv`](../tables/ram.tsv)
and in the symbol files.

## Match setup `C189BC`

Once a match, `C189BC` sets up the wrestler slots. Two slots are set up in singles and four in
team play (`$1BA0` bit 6). For each one it does:

- `C18A4A` clears the slot (all but `+01`) and sets life `+79` = `FF`.
- `C18A5D` installs the character: about fifteen pointer fields come from tables in bank
  `C0` indexed by the character (`C0:D466` scripts, `C0:D47C` graphics, `C0:D492` frames,
  `C0:D508` / `C0:D51C` boxes, `C0:D4B3` palettes, `C0:D42A` motion, `C0:D448` character
  block ...), and 8 bytes from `C0:BA9A + 8c` give the body profile used by the pair geometry.
  The referee (id 10) goes through the same routine.
- `C18B2C` sets the start position from `C0:B9FE`, starts script 5 and loads the palette
  (`C18B7D`).

## Pool objects

`C2037E` visits the 32 slots of `$1200`-`$19FF`. For each active one (byte `+00` nonzero), byte
`+01` is a byte offset into the handler table `C2:039B` (80 entries). A new object is taken by
the allocator `C20128` (first free slot, carry set when the pool is full) and freed by `C200A3`.

Handlers usually step a small state machine on `+03` (`0`: set up, then even states). They run
an auxiliary animation script (`C200B8` / `C200D4` start it, `C200EB` ticks it). At the end
they call the shared cull-and-queue tail `C20000`, which puts the object on a draw list sorted
by depth.

Pool objects seen in play include the wrestler shadows (`C20F38`), the ring lamps and crowd
flashes (`C20FC2`, `C21065`, `C21643`), crowd poses (`C21331`), the off-screen arrow that
points at a wrestler outside the view (`C217C4`), team markers (`C20A42`, `C209D3`), hit
sparks and debris, the continue-countdown digits (`C21277`) and the HDMA effect `C2145A`.
The names come from what each one follows and draws. They have not been matched one by one
against the screen *(plausible)*.

## Items

Items are the throwable ringside objects. `C2032D` runs the four slots at `$1000`. `C2043B` is
their body:

- they fall and bounce with their own physics (`C205EB`, landing height `0x38`),
- they can be held (they then follow the holder's hands through offset tables in bank `C3`, and
  export an attack box to the holder),
- they wear out: `C20847` lowers the durability `+79`. At 0 the item breaks into debris
  (`C20877`: up to five types, records at `C0:C8C1` / `C0:C8D5`).

At the start of a singles match `C18BBF` sets up the objects `$1000` and `$1080` in half the
matches (at random), with their kind, position and properties from the tables
`C0:BAEA`-`C0:BBAF`. That these are the ringside items is *plausible*.

## The referee

In singles the referee is object `$0C00`. Its tick `C10194` runs every frame:

- it tracks the two wrestlers' midpoint,
- it watches grapples (`C101F0`): when someone is pinned it runs in and counts (state `0A`),
- it watches holds for a give-up (state `10`),
- it watches for wrestlers outside the ring and counts them out (state `12`),
- at time over it calls the judge `C10626` (see [Match rules](12-match-rules-and-flow.md)).

Its own state table is `C1:02F9` (`+03`, 20 entries), with a step layer `C1:0702` (`+D7`)
for its walking and animation.
