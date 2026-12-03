# 2. Engine: tasks, frames and video

## Boot

The reset code at `C00000` sets up the hardware and enters the task scheduler. The boot task
`C0120B` checks the 22 high-score records at `$0300` (8 bytes each: four BCD bytes, three
letters, one more byte) and restores defaults if they are bad. It then uploads the sound driver
and starts the title task.

The NMI vector is not used: it points at a loop that never runs. All per-frame video work is
done by **timer IRQs** (native IRQ vector `00:FFEE` → `C0023A`).

## Task scheduler `C000F8`

The game runs as up to seven cooperative tasks. Each task has its own stack, and a task gives
up the CPU by calling a wait routine.

- Task slots are 16 bytes at `$40 + 0x10 k` (k = 0..6). Byte `+0` is the state: `01` = start the
  task at the word `+2` + 1; `40` = waiting, with `+1` frames left and the saved stack pointer in
  `+4`.
- Every frame the scheduler (`C000F8`):
  1. resets S to `$02FF` and waits (`WAI`) until the IRQ sets `$EC`;
  2. sends one queued sound command to the SPC700 (see [Audio](11-audio.md));
  3. adds 1 to the frame counter `$1C8E`;
  4. visits the seven slots: it starts new tasks and resumes those whose wait ran out
     (`PLP / PLY / PLX / RTS` from the task's own stack);
  5. builds the OBJ tile DMA list for the next frame (`C00971`) and starts again.
- `C001B5` waits A frames, `C001CA` waits one frame (a yield), `C001D6` replaces the current
  task with another one.

## Game states

The main task `C01D19` dispatches on the game state `$56` through the table `C0:1D36`
(`JSR ($1D36,X)`). Each state handler is a long-running routine, so a new value of `$56` is
read only when the current handler returns. States seen:

| `$56` | screen |
|---|---|
| `00` | boot, title |
| `04` | mode select (single match / team battle royal) |
| `0C` | player select |
| `0E` / `10` | VS screen |
| `12`-`18` | ring introduction, match setup (`C02029` at state `18`) |
| `1A` | the match itself |
| `1C` / `1E` | match end, ratings |
| `20` / `22` | winner / continue |
| `26` | endings (sub-state `$1B23`, table at `C0:701A`) |
| `2A` | tie break |
| `2E` | boss challengers |

Inside the title and attract screens a second level of sub-states uses `$46` (screen) and
`$47` (step).

## The video IRQ `C0023A`

The IRQ saves the registers, sets D = 0, DB = `80`, and dispatches on `$EF` (table `C0:0254`).
The main pass (`$EF` = 0) runs in a forced blank at the bottom of the screen. If the frame is
ready (`$EC` = 0), it does, in order:

1. OAM upload from the shadow `7E3200` (channel 3, `0x220` bytes);
2. CGRAM upload from the shadow `7E3000` when `$D5` is set;
3. BG map clears requested by bits of `$D6`;
4. the HUD block (`$F0`) from `$1C9E` to the BG3 map;
5. the string queue at `$0500` (see [Text and HUD](10-text-and-hud.md));
6. the DMA queue at `$0400` (8-byte records: mode, VRAM address, size, source);
7. the HDMA tables `$0600` → `$0620` when `$E9` is set.

Then, every frame, it writes the scroll registers from `$DC`-`$E7` and the HDMA pointers, and
programs the next IRQ. The later IRQs of the frame (`$EF` = 2, 4, 6) change the screen
mid-frame. They are used for split screens (the HUD band, the endings).

Pads are read inside the IRQ by `C01038`: the current words are `$B0`-`$B9` (five pads) and the
new presses are `$BA`-`$C3` ((current XOR old) AND current). A multitap in port 2 is detected
by a serial signature and sets `$D2` bit 7. Then pads 3-5 are read as well.

## Getting sprites on screen

Two jobs prepare the OBJ layer for the next frame:

- **OBJ pass `C1F5A2`** (each frame of the match). The objects to draw are kept in four lists
  (`$0700`, `$0740`, `$0780`, `$07C0`; lengths in `$F6`-`$F9`). The first three are sorted by
  depth, farthest first (`C1F934`, equal keys keep their order). Each object is then drawn by
  one of three metasprite drawers (`C1F6C7`, `C1F74C`, `C1F7BB`, the last one hides pieces behind
  the ring post) into the OAM shadow.
- **OBJ tile DMA list `C00971`**. Character graphics are not all in VRAM at once. When a
  wrestler's frame changes, the chunk list of the new frame is queued (see
  [Sprites](04-sprites-and-animation.md)). `C00971` turns the queues into DMA records with a
  budget of `0x1800` bytes a frame. The tiles arrive one frame after the OAM that uses them.

## Random numbers

`C007EB` is the random-number routine. Its state is at `$03C3`.

## Main routines

| routine | job |
|---|---|
| `C00000` | reset |
| `C000F8` | scheduler frame head |
| `C001B5` / `C001CA` | task wait (A frames) / yield (one frame) |
| `C0023A` | video IRQ |
| `C00971` | OBJ tile DMA list builder |
| `C01038` | pad reading |
| `C0120B` | boot task |
| `C01D19` | main task, game state dispatch |
| `C1F5A2` | OBJ pass (sort and draw) |
