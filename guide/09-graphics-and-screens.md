# 9. Backgrounds, palettes and screens

All screens use BG mode 1: two 4bpp layers (BG1, BG2) and one 2bpp layer (BG3, used for text and
the HUD).

## Load lists

Backgrounds are built from three kinds of lists, all in bank `C0` and read with DB = `80`:

| list | pointer table | count | loader | entry |
|---|---|---:|---|---|
| VRAM | `C0:8BCE` | 90 | `C00643` (Y = 2 x list) | `[size u16, VRAM word address u16, src u16, bank u8]` |
| WRAM | `C0:933F` | 41 | `C0075A` | same; dest bit 0 picks `7E` / `7F`; bank bit 7 = raw copy |
| palette | `C0:9C62` | 32 | `C00E47` | `[colours u8, first colour u8, src u16]` (bank `CB`), 0 ends |

A VRAM or WRAM list ends with a word whose bit 0 is set. In a VRAM entry, a bank with bits 6-7
clear means the data is compressed. It is unpacked to `7E8000` through the WRAM port `$2180`,
then copied by DMA. Otherwise the data is copied directly (from ROM or WRAM). `C005E2` puts a
list's direct entries on the IRQ's DMA queue instead of loading them at once.

Palettes go to the CGRAM shadow `7E3000`, which the IRQ uploads.

## Compression `C006E7`

The data is a sequence of 16-byte blocks. The stream is decoded floor(size / 16) + 1 times, so
16 bytes past `size` are written. Each block is one of:

- byte `0x15`, then 16 literal bytes;
- a fill byte F, then a 16-bit mask (first byte first, most significant bit first): a 1 bit takes
  the next literal byte, a 0 bit writes F.

This is a simple scheme for tiles with lots of repeated colour. All packed streams in the ROM
tables decode with it.

## The arenas

The venue `$1B82` (1-9) is the **stage number** of single play, not the opponent. The tag bit
(`$1BA0` bit 6) picks the team-match arena. At the match start (`C01FB8`, `C02029`) the game
loads: the crowd slots (VRAM list 85), the arena list (`C0:A030[v]`, team `C0:A039[v]`), the
common lists, and the BG palettes from `CB:(C0:A041 + 2v)` into palettes 2-7. The venues share
their graphics and differ mainly in colours (the mat).

Match layers: BG1 map at `A800` and BG2 map at `B000`, both 64x32 entries of 16x16 tiles; BG3
(chars `8000`, map `9800`) is the HUD.

**Crowd animation.** WRAM list 36 unpacks `0xF5E0` bytes of crowd frames to `7F0000` at boot.
During a match the IRQ's DMA queue streams 2 KB blocks from there into six VRAM slots. Each slot
changes about every 30 frames, out of step with the others.

## Screens

Every screen is the ordered history of list loads since power-on, plus its layer settings.
[`tables/screens.tsv`](../tables/screens.tsv) gives, for 33 screens (title, menus, select, VS,
ring intro, match, results, continue, endings ...), the layer setup and the lists that build it.
A few lists are never loaded by any screen that was reached; their callers point at endings and
unused paths.

## Character portraits

- `C04244` builds a portrait (10x10 tiles) in the BG map buffer `7E2000` from the tile maps at
  `CF6D84 + 0x200 c` (20 maps), with optional mirroring.
- `C043A5` loads its palette from `CBDB20 + 0x180 c`.
- `C043FE` uploads the compressed portrait tiles.

## Effects

| routine | effect |
|---|---|
| `C0698C` | window colour cycle on HDMA channels 6 / 7 (an 8-frame cycle) |
| `C068AC` | window table for the two-sided wrestler presentation |
| `C2145A` | HDMA channel 6 effect driven by `$1A7D` |
| `C20BC0` | 3D point rotation and projection with the mode-7 multiplier (a pool object of the continue screen; what it draws is *open*) |
| `C02FB6` | screen wipe |
| `C0052E` / `C00563` | fade in / fade out of the brightness `$DB` |
