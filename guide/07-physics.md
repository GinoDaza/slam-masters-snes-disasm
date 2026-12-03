# 7. Physics and the ring

## Coordinates

A wrestler has three coordinates, each 24-bit fixed point (a fraction byte, then a 16-bit
integer):

- **x** (`+12`-`+14`): left to right in the arena;
- **depth** (`+1A`-`+1C`): the y of the floor point the wrestler stands on (farther = smaller);
- **height** (`+16`-`+18`): above the floor, 0 standing.

Screen position: screen x = x − BG1 h-scroll; screen y = depth − height − BG1 v-scroll − 56.

Velocities are signed 8.8 words: `+1D` x, `+1F` height, `+21` depth (256 = 1 pixel a frame).

## The integration step `C18D22`

Each moving object calls `C18D22` once a frame:

1. clear the contact flags `+A1` / `+117`; rebuild the inside / outside class `+6F`;
2. save the old coordinates;
3. height += `+1F` (a negative result lands: height 0);
4. depth += `+21` and x += `+1D`, then clamp them to the ring or the arena;
5. keep the wrestler within 16 / 240 pixels of the camera.

The step never changes velocities. Gravity, launches and friction belong to the state
handlers, which read them from the motion parameter block.

## The ring is a trapezoid

On the ring (`+71` ≠ 0) the limits come from the character block (`+5D`):

- depth in [`[+04]`, `[+06]`];
- x in [`[+02]` + s, `[+00]` − s] with s = (368 − depth) / 2.

With Biff's values (480, 160, 312, 360), x runs 188-452 at the back (depth 312) and 164-476 at the
front (depth 360). Wider wrestlers have narrower limits (Oni and Scorpion 488 / 152, Tim 486 /
154, Stingray 492 / 148). The contact flags `+A1` tell which edge was touched (ropes).

Outside the ring the arena walls form a second trapezoid, with s' = (408 − depth) / 2, plus
the ring post columns.

## Motion parameters

`C18AB2` installs the character's motion block (pointers `C0:D42A`, data in bank `C3` from
`C3:052E`) in `+5A`. A block is 96 signed 8.8 words:

| offset | use |
|---|---|
| `+00`-`+3F` | walk speed (x, depth) for each pad direction (4 x d) |
| `+40`-`+7F` | run speed (x, depth) per direction |
| `+80` / `+82` | vertical jump launch (x / height) |
| `+8A` | vertical jump gravity |
| `+90`-`+97` | forward jump launch (x, height), by side |
| `+98`-`+9F` | forward jump drag and gravity |
| `+A0`-`+BF` | launches and accelerations of other jump states |
| `+84`-`+89`, `+8C`-`+8F` | no reader *(plausible: unused)* |

Examples (8.8 values, /256 for pixels):

| | Biff | Gunloc | Oni | Tim | Stingray | Haggar | Alexander | Rasta | Jumbo | Scorpion |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| jump launch (`+82`) | 1435 | 1613 | 1520 | 1512 | 2304 | 1613 | 1466 | 2074 | 1382 | 1634 |
| gravity (`+8A`) | −71 | −79 | −65 | −79 | −101 | −86 | −86 | −115 | −80 | −59 |

A vertical jump lasts about 2 x launch / gravity frames (Biff 40, Stingray 46).

## Camera

The camera position is `$1A84` (x) and `$1A87` (y). Pool objects subtract it to get their screen
position.

## Other movement code

| routine | job |
|---|---|
| `C1A49D` | aerial motion wrapper; dives from the top rope use a clamp through the ring geometry |
| `C19FA8` | top-rope dive test (single match only) |
| `C1A07F` / `C1A0AA` | rope and outside tests |
| `C14A16` | knock-back of a hit reaction |
| `C1A161` | per-step displacement from the script (throws) |
| `C1A10C` | 24-step division helper |
| `C222CA` | projectile physics |
