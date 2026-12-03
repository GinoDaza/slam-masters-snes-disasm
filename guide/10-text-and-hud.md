# 10. Text, dialogue and the HUD

Text is drawn on BG3 with 8x8 tiles. Character codes are tile numbers: ASCII for letters and
digits, other codes for picture tiles.

## The string queue

Text reaches VRAM through a queue in WRAM `$0500`-`$05FF` (fill count `$D8`). An entry is

```
[VMAIN u8, VRAM word address u16, n u8, n data bytes]
```

and the video IRQ copies each entry by DMA, then clears `$D8`. Every entry seen uses VMAIN `80`,
so the data is (tile, attribute) pairs written forward from the address.

## Fixed strings

| routine | table | count | format |
|---|---|---:|---|
| `C0081F` | `C0:809B` | 80 | one-row strings |
| `C0086A` | `C0:85CF` | 104 | two-row strings (8x16 font) |
| `C04005` | `C0:A238` | 10 | wrestler name tags, 8 letters |

A string is a list of runs `[n, attribute, VRAM address u16, n chars]` ended by a 0 byte. In
the two-row font, the top tile of character c is `C0:8038[c − 0x20]` and the bottom tile is the
top tile + 1, one map row lower.

They hold the menu titles, wrestler names, 1P / 2P / COM tags, "CWA CRASH CARNIVAL", "GIVE UP",
"YOU WIN / LOSE", "PAUSE!", "CHAMPION", "CONGRATULATIONS", the bonus screen and a PAL region
warning (two-row strings 53-54).

The name tags read BIFF, GUNLOC, ONI, TITAN, STINGR, HAGGAR, GRATER, RASTA, JUMBO, SCORP.

## Dialogue `C02D11`

The VS-screen quotes, endings and other long texts are a small script language. `C02D11` takes
a string index. `C0:D534` points to a table of 187 word pointers at `C2:2C00`. The streams fill
`C2:2D76`-`C2:4D8A`.

- `20`-`FE`: a character (tile = code − `0x20` + `$1C9A`, attribute `$8F`), written to the map
  buffer `7E2000` at the cursor `$8B`;
- `FF`: end (the buffer is queued for upload);
- below `0x20`: a command (even byte offsets into the table at `C0:2D4F`):

| command | operands | effect |
|---|---|---|
| `00` | count | clear count positions on two rows *(plausible, not used)* |
| `02` | delay | wait before each following character (typewriter speed) |
| `04` | frames | flush and wait |
| `06` / `12` | | new line (two-row / one-row) |
| `08` | | clear the buffer |
| `0A` | row, count | VRAM destination and transfer length |
| `0C` | cursor u16 | set the cursor |
| `0E` | byte count, cursors[] | pick a position from an inline table by `$1C99` |
| `10` | palette | set the attribute palette |

## The HUD

The match HUD is kept in a WRAM buffer at `$1C9E`: rows 4-7 of the BG3 map at `$1C9E`-`$1D9D`,
and rows 25-26 at `$1D9E`-`$1E1D`. The IRQ copies it to VRAM when `$F0` is set.

The HUD task `C05C40` runs once a frame. For each player it picks a job by `+1F0` (score + life,
life only, label ...) and draws into that player's part of the buffer (offset `$1C72[i]`):

- **Life bar** `C0607D`: the target length is `C0:9693[life]` (singles, 0-80 units, about
  80 x life / 255) or `C0:9793[life]` (team, 0-120). The shown value `+1DB` falls by one unit a
  frame and rises at once.
- **Portrait** `C06185`: a 2x2 face with three variants chosen by the wrestler's status
  (`+BC`, `+BD`, `+D1`); that they show hurt / down is *plausible*. It is mirrored on the left
  side.
- **Timer** `C0620D`: `$1A6F` counts 60 frames, then the BCD seconds `$1A70` and minutes `$1A71`
  go down. With `$1BCE` set (no time limit) it shows an infinity sign instead.
- **Tags** `C05FF6`: 1P / 2P (human, `+77`) or COM.
- **Score and wins** `C0631B`, `C062B5`: the BCD score `+1E4`-`+1E7` and the win count `+1ED`
  with a crown.
- **Labels** `C063C1`: blinking PRESS START, PLEASE WAIT, GAME OVER and the continue countdown,
  from a small string format (`FF` end, `FE` next row, `FD` tile runs, `FC` a digit).

## Font and message objects

Some messages are sprites, not BG3 text: the title logo, the letters of the pre-match
announcements, and *(plausible)* "TIE BREAK". They are pool objects that run auxiliary
animation scripts (see [Sprites](04-sprites-and-animation.md)).
