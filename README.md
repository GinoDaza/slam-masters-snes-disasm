# Saturday Night Slam Masters (SNES): how it works

How **Saturday Night Slam Masters** (Capcom, 1994, SNES, USA version) works inside: a map of
the whole ROM, the formats of its data, what its routines and RAM variables do, and the rules
of the game as the code implements them.

This repository holds **documentation only**: no ROM, no code or graphics from the game, no
disassembly listing. To use it you need your own copy of the ROM:

| | |
|---|---|
| file | Saturday Night Slam Masters (USA).sfc, 3 MiB, no header |
| SHA-1 | `df427b086f61af56424a0a2fa912c82b2587bcb8` |

## Status

- 100% of the ROM is mapped as code or data; **98.5% is verified** against the running game
  (the rest is mostly unused fill).
- 703 routines with names, 2,204 WRAM ranges, the formats of sprites, animation, collision boxes,
  backgrounds, text, AI and sound, and frame data for every character.

How the findings were checked: [VERIFICATION.md](VERIFICATION.md). What is still unknown:
[OPEN.md](OPEN.md).

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/rom-map-dark.svg">
  <img alt="ROM map: one row per bank, one cell per KB" src="images/rom-map-light.svg">
</picture>

## Contents

**[guide/](guide/)**: how the game works, by subsystem.

1. [ROM and memory](guide/01-rom-and-memory.md)
2. [Engine: tasks, frames and video](guide/02-engine.md)
3. [Objects](guide/03-objects.md)
4. [Sprites and animation](guide/04-sprites-and-animation.md)
5. [Collision boxes, hits and damage](guide/05-collision-and-combat.md)
6. [Moves and the state machine](guide/06-moves-and-states.md)
7. [Physics and the ring](guide/07-physics.md)
8. [Computer opponents](guide/08-ai.md)
9. [Backgrounds, palettes and screens](guide/09-graphics-and-screens.md)
10. [Text, dialogue and the HUD](guide/10-text-and-hud.md)
11. [Sound and music](guide/11-audio.md)
12. [Match rules, stages and difficulty](guide/12-match-rules-and-flow.md)

**[tables/](tables/)**: reference tables (TSV): the ROM map, routines, RAM, state tables,
grapple commands, screens and per-character frame data. Columns are described in
[tables/README.md](tables/README.md).

**[symbols/](symbols/)**: labels for emulator debuggers: Mesen 2 (`.mlb`, with the routines' jobs as
comments), bsnes / WLA-DX (`.sym`) and a BizHawk RAM watch list (`.wch`).

## Using it with a debugger

Open your ROM in Mesen 2 and import `symbols/ssm.mlb` with the debugger's label import. The
disassembly view then shows the routine names, their jobs as comments, and named RAM variables.
Mesen disassembles the code itself from your ROM.

## Conventions

- Addresses are SNES CPU addresses: `C1F780` is bank `C1`, offset `F780`. The ROM is HiROM, so
  the file offset is the address minus `C00000`.
- `$1A70` is a WRAM address (bank `7E`). `+4B` is a field of the current object: the game runs
  each object with the direct-page register pointing at it.
- Numbers in code context are hexadecimal unless written as words or with thousands
  separators.
- Facts are verified unless marked *plausible* or *open*.

## Legal

Saturday Night Slam Masters is © Capcom. This project is not affiliated with or endorsed by
Capcom or Nintendo. It contains no game data. The documentation is released under
[CC BY 4.0](LICENSE).
