# 11. Sound and music

The SNES sound chip (SPC700 with its own 64 KB of audio RAM, ARAM) runs a driver that the game
uploads at boot. After that the CPU only sends commands through the four I/O ports
`$2140`-`$2143`.

## Uploads

The upload directory at `C6:0000` has 57 entries `[address u16, bank − C6]` (`C00B57`). Most
entries are **block lists**:

```
[size u16, ARAM destination u16, size bytes of data] ... [0, entry point]
```

- List 0 goes through the boot ROM handshake (wait for `BBAA` on `$2140`/`$2141`). It installs the
  driver at ARAM `02C0`-`0D6B` (2,732 bytes, entry `02C0`) and its parameter data at
  `0D90`-`0DA3`.
- The other lists go to the running driver (command `F9` / `FA`). Lists 17-50 each load one
  block at `0DA4`: the 34 songs. Lists 1, 51 and 52 load at `1BA4`: the sound effect banks.
  Lists 2 and 53-56 load three blocks each, *plausibly* sample sets.
- Entry 3 (`C6:2FA3`) is the **sample index**: 84 records, each a 12-byte header (loop offset,
  ARAM table entries) followed by the BRR data. The samples fill `C6:309F`-`C9:D9FE` with no
  gap.

`C00D90` (songs) and `C00DD1` (screen sound sets) choose which lists to upload.

## The command queue

The game never writes the ports directly during play. Sound requests go through a 16-slot queue
of 2-byte entries at `$03E0`-`$03FF` (producer offset `$FE`, consumer offset `$FF`):

| routine | queues |
|---|---|
| `C00B2C` | sound A, parameter 0 |
| `C00B46` | command A, parameter Y |
| `C00B20` / `C00B26` | system commands `F6` / `F0` |

Once a frame the scheduler sends one queued command, but only when the driver has acknowledged
the previous one: port 2 must return the sequence byte `$03C5`. It then writes `$2141` =
parameter (for `F0`-`FF` also `$2142` = 0, `$2143` = parameter), and finally `$2140` = command.

Commands `01`-`EF` are sounds; `F0`-`FF` are system commands (table at ARAM `0546`):

| command | job |
|---|---|
| `F0` / `F1` / `F2` | stop music and effects / effects / music |
| `F3` / `F4` | pause / resume music |
| `F5` / `F6` | fade music |
| `F7` / `F8` | stereo / mono |
| `F9` / `FA` | receive a block list (`FA` then starts the song at `0DA4`) |
| `FB` | start the song already in ARAM |
| `FC` / `FD` | tempo / pitch offset |
| `FE` / `FF` | master volume ramp |

## Sound effects

An effect bank (at ARAM `1BA4`) has a count byte (35 / 59 / 27 for lists 1 / 51 / 52), a gain
byte, and that many big-endian pointers to effect headers. Sound `s` selects header
`s mod count`. A header is `[priority u8, eight track pointers]`. Priority 0 starts the header
as music; a positive priority takes effect voices, highest priority first.

## Music and effect streams

Songs and effects are byte streams of events, fetched by one driver instruction (ARAM `08C7`):

- bytes `20` and up: notes and rests;
- `00`-`03`: no operand;
- `04`-`1D`: commands with one or more operand bytes (instrument, volume, pan, tempo, loops,
  repeats ...).

The operand lengths of every opcode were checked by logging the driver's own fetches while it
played all 34 songs and 121 effect headers.

## Hidden sound test

`C01ACD` / `C00E1B` implement a sound test screen. Its records are at `C0:9B30`-`C0:9C61`.
