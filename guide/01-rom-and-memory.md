# 1. ROM and memory

## The cartridge

| | |
|---|---|
| ROM | Saturday Night Slam Masters (USA), 3 MiB (3,145,728 bytes), no copier header |
| SHA-1 | `df427b086f61af56424a0a2fa912c82b2587bcb8` |
| header | file `0xFFC0`: title `S.Night SLAM MASTERS`, map mode `0x31` (HiROM, FastROM), cartridge type `0x00` (ROM only, no coprocessor, no SRAM) |
| mapping | HiROM: SNES address = file offset \| `0xC00000`; banks `C0`-`EF` |

Addresses in this guide are SNES CPU addresses (`C1F780` = bank `C1`, offset `F780`). WRAM
addresses are written `$1A70` (bank `7E`) or `7F0000`. Object fields are written `+4B`: an
offset from the object's base, which the game keeps in the direct-page register.

## What each bank holds

All the 65816 code lives in banks `C0`-`C2`. The rest of the ROM is data. The byte-level map,
with a name and a level for each range, is [`tables/rom-map.tsv`](../tables/rom-map.tsv).

| banks | content |
|---|---|
| `C0` | boot, task scheduler, video IRQ, menus and screen flow, HUD, text, character blocks, many small tables |
| `C1` | match code: per-frame object loop, state machine and state handlers, contact test, damage, throws, physics, AI, referee, sprite drawing |
| `C2` | animation interpreters, pool objects (effects, items, crowd), collision box loader, attack records, dialogue text |
| `C3` | auxiliary animation scripts, motion parameter blocks, AI instruction streams and directories |
| `C4` | wrestler animation scripts (one script table per character) |
| `C5` | OBJ chunk lists (graphics tables), base damage table, AI policy cells and state tables |
| `C6`-`CB` | sound: SPC700 driver and upload lists (`C6`), BRR samples (`C6`-`C9`), music and effect banks (`C9`-`CB`); colours (`CB`) |
| `CC`-`CF` | background graphics (mostly compressed), fonts, portrait tile maps |
| `D1`-`D4` | metasprite frame tables of the wrestlers and the referee, auxiliary frames |
| `D4`-`EE` | uncompressed OBJ tile graphics of the characters, one run of banks each |

About 36 KB are `FF` fill (unused space at the ends of banks).

## Progress

Every byte of the ROM is in the map (100%). By level:

| level | bytes | share |
|---|---:|---:|
| verified | 3,098,970 | 98.5% |
| plausible | 46,758 | 1.5% |
| open | 0 | 0% |

36,183 of the plausible bytes are `FF` fill, which no code reads; the rest are small pieces of
data or code no play session or forced run reaches. "Verified" for a data byte means
the original code was seen reading it as the format says. For a code byte it means the
instruction was executed (or forced) and its job checked. See [VERIFICATION.md](../VERIFICATION.md).

The CPU executes 80,879 distinct instruction bytes in the recorded play sessions. All of them
belong to a routine with a checked job. The 703 routine entries are listed in
[`tables/routines.tsv`](../tables/routines.tsv), with name, callees and the M / X register
widths seen at entry; 224 of them also have a one-line job.

## Work RAM

[`tables/ram.tsv`](../tables/ram.tsv) lists every WRAM byte that the recorded play sessions
touch (31,861 bytes), in 2,204 rows:

- `var`: bytes reached by direct addressing (2,875 bytes, 1,545 variables),
- `buf`: bytes reached only through indexes or pointers (28,762 bytes),
- `stack`: the stack page `$011F`-`$02FF`.

Each row has a width (byte, word, longer). It also has counts of the routines that read and
write it, and a meaning where one is known (266 rows). The width and access columns are verified against
a full trace. A meaning carries its own level.

Main areas:

| WRAM | use |
|---|---|
| `$0000`-`$00FF` | direct page: task scratch `$00`-`$3F`, task slots `$40`-`$AF`, pads `$B0`-`$D2`, video IRQ state `$D3`-`$EF`, sound queue pointers `$FE`/`$FF` |
| `$0100`-`$02FF` | stack |
| `$0300`-`$03FF` | high-score records `$0300`, button maps `$03B2`, RNG `$03C3`, SPC sequence byte `$03C5`, sound queue `$03E0` |
| `$0400`-`$07FF` | video queues: DMA records `$0400`, string queue `$0500`, HDMA tables `$0600`, draw lists `$0640`-`$07FF` |
| `$0800`-`$0FFF` | four wrestler / referee objects, `0x200` bytes each (`$0800`, `$0A00`, `$0C00`, `$0E00`) |
| `$1000`-`$11FF` | four item objects, `0x80` bytes each |
| `$1200`-`$19FF` | pool of 32 small objects, `0x40` bytes each (effects, crowd, markers) |
| `$1A00`-`$1E7F` | match and game globals: clock `$1A6F`-`$1A71`, camera `$1A84`/`$1A87`, game mode `$1BA0`, stage `$1B82`, frame counter `$1C8E`, HUD buffer `$1C9E` |
| `7E2000`-`7E2FFF` | BG map buffer (dialogue, portraits) |
| `7E3000`-`7E33FF` | CGRAM shadow (`7E3000`) and OAM shadow (`7E3200`) |
| `7E4000`-`7E7FFF` | product table for rotation (64 angles x 256 values) |
| `7E8000`- | decompression buffer |
| `7F0000`-`7F87FF` | crowd animation frames, unpacked at boot |

The fields of the big objects are described in [Objects](03-objects.md).

## Emulator symbol files

[`symbols/`](../symbols/) has the same names in formats emulators read:

- `ssm.mlb`: Mesen 2 labels. 703 ROM labels with a comment (the routine's job and level) and
  2,167 WRAM labels. Mesen shows the comment next to the routine in its debugger.
- `ssm.sym`: `BB:AAAA name` (bsnes / WLA-DX style).
- `ssm.wch`: BizHawk RAM watch list of the 1,639 verified WRAM variables.
