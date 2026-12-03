# How this was verified

Every finding here was checked against the original game running in an emulator. This page
explains how, at a high level. The tools themselves are not published.

## The setup

- **A tracing emulator.** The snes9x emulator, modified to log every CPU instruction executed and
  every memory read and write (with the address, the value and the instruction that did it).
  Two runs with the same inputs give identical logs, byte for byte.
- **Recorded play sessions.** 29 fixed input recordings, each started from power-on: single
  matches with every playable wrestler, team battles with a multitap, two-player versus, the
  attract demos, the options screen, a full single-player campaign to the bosses and the
  ending, and seeded random play. Together they execute 80,879 distinct instruction bytes.
- **Forced runs.** Code that no recording reaches is run anyway. A small piece of 65816 code is
  placed in unused ROM space, sets up the registers and memory, calls the original routine and
  returns. Or the emulator stops at a point of a real session, changes one value, and lets the
  game continue (a "fork").

## What a check is

A finding is written as an independent model: a description of a format or a rule, turned into
a small program that predicts what the game will do. The check then compares the model with the
original code running in the emulator:

- a **data format** is right when, for every entry, the bytes the original code reads and the
  values it writes to memory are exactly the ones the model predicts;
- a **routine's job** is right when, for every call in the recordings (often hundreds of
  thousands), the original routine writes the same values to the same addresses in the same
  order, reads the same ROM bytes, and returns the same results as the model;
- a **game rule** (damage, collision, time over ...) is right when the game's real behaviour
  matches the model over sweeps of positions, values or situations.

One more rule makes a check count: **it must be seen to fail.** For each check, one byte of the
ROM (or one value of the model) is deliberately changed, and the check must report the
difference. A check that cannot fail proves nothing, so it is not accepted.

## Levels

Every finding carries one of three levels:

| level | meaning |
|---|---|
| **verified** | passed a check as above, including the deliberate failure |
| **plausible** | read from the code, seen once, or checked only in part; probably right, not proven |
| **open** | a question |

Names of things (what a routine "is", what an effect object "looks like", a move's official name)
are plausible unless stated otherwise. A check proves what the code does, not what the
designers called it.

## What the numbers cover

- **98.5% of the ROM is verified.** Every data byte in that share was seen read by the original
  code as the format says. Every code byte was executed, or forced, under a checked job. The
  remaining 1.5% is plausible, and most of it is unused `FF` fill.
- A "verified" routine is verified for the inputs it was checked on: every call in the
  recordings, plus the forced cases. A path no input reaches is marked as such in the notes of
  that routine.
- The disassembly behind this work reassembles to a ROM with the original SHA-1. That proves the
  instruction bytes, but not by itself the split between code and data. The execution traces
  settle that split.

## Reproducing a finding

You can check any finding yourself with your own copy of the ROM and a debugging emulator
(Mesen 2, bsnes-plus):

1. load the symbol file [`symbols/ssm.mlb`](symbols/ssm.mlb) (Mesen) or
   [`symbols/ssm.sym`](symbols/ssm.sym);
2. set a breakpoint on the routine or on the WRAM address of interest;
3. compare what the game does with the description in the [guide](guide/).

Formats can be checked the same way, by decoding the ROM bytes at the given address by hand.
