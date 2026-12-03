# 12. Match rules, stages and difficulty

## How a match ends

The manual's rules: win by pin, give-up hold, or count out (20 seconds outside the ring). At
time up, the wrestler with more life wins. A draw goes to a tie break, and a second draw makes
both lose.

In the code, a set of global flags records how the round ended. The round-end message
`C069F8` reads them in this priority order (singles):

| flag | meaning | message index |
|---|---|---:|
| `$1A63` | *(open)* | 0 |
| `$1A62` = `01` | count out | 1 |
| `$1A66` | give up | 2 |
| `$1A64` | no contest / both lose | 3 |
| `$1ACC` | tie break pending | 4 |
| otherwise | normal finish (pin, time) | 5 |

`$1A61` marks a fall (a pin counted to three). When the referee's pin count (state `0A`) sees it,
the referee names the winner through `C10663`, and the round-end message is skipped.

### Time over

The HUD timer counts down `$1A71`:`$1A70` (BCD minutes and seconds). When the minutes go below
zero, `C06232` sets the time-over flag (`$1A65` = `FF`), unless `$1BCE` (no time limit) is set.

The referee's judge `C10626` then compares the raw life `+79` of the two wrestlers. It uses the
exact value, not the shown bar, so 128 beats 127.

- Different: the one with more life wins (`$1C8D` = winner 1 or 2, the loser's `+00` = 1).
- Equal, first time: `$1ACC` = 1 and a tie break round follows, with 1:00 on the clock
  ("TIE BREAK", state `2A`).
- Equal again in the tie break: both lose (`$1A64` + 1).

The next frame the game state goes to `1C` (match end), then `20` (win), `22` (continue) or `2A`
(tie break).

## Single play: stages and opponents

Single play is nine stages. The venue `$1B82` is the stage number (1-9), whoever the opponent is.

- Stages 1-7: the seven other playable wrestlers, in one of **four orders** per player
  character. The order is the variant `$1B84`, set at a new game from `C0:A3A9[$1C8E & 0F]`
  (16 cells: variant 0 in 2 of them, 1 in 3, 2 in 5, 3 in 6). `$1C8E` is the frame counter, so the order
  depends on the exact frame the player confirms the character (a 16-frame cycle). The order
  lists are at `C0:A3B9 + (player x 4 + variant) x 8`. A stage takes the first wrestler of the
  list not yet beaten (`$1BA2` bits).
- Stage 8: always Jumbo Flapjack.
- Stage 9: always The Scorpion.
- After stage 9 the game wraps to stage 1 with `$1B83` = 1 (a second loop).
- A lost match that is continued repeats the same stage and opponent.

Opponent ids follow the select-cursor order: 0 Jumbo, 1 Biff, 2 Gunloc, 3 Oni, 4 Titanic Tim,
5 Stingray, 6 Haggar, 7 Alexander, 8 Rasta Mon, 9 Scorpion. (This differs from the character
index of [chapter 3](03-objects.md).)

In a four-slot (team) match the CPU opponents come from 36 rows at `C0:A4F9`, one per stage and
variant (`C041AD`).

## Difficulty: the rank

The CPU wrestlers' damage level `+7A` is the **rank** divided by 8 (`$1B63` = rank >> 3).
Humans always have level 16. The rank `$1AB4` is updated at the start of each match (`C06B87`,
`C06C15`):

- at the first stage of a new game it starts from `C0:ABA1[$03B0]`; that `$03B0` is the 1-8
  star difficulty of Option Mode is *plausible*. This start value is also kept in `$1B77`;
- it grows with how the player plays. There are terms for the attack presses counted in
  `$1B65`, two more counters (`$1B69`, `$1B73`), and points from `$1AB0` / `$1AB2`;
- it shrinks with continues used (`C0:ABB3`) and by a small pseudo-random term from the frame
  counter;
- it never drops below the start value `$1B77`.

In the attract demo both wrestlers get level 31.

## Versus and challengers

When a second player presses Start during a single-play match, "HERE COMES A NEW CHALLENGER"
interrupts it, and the challenger picks a wrestler (the champion keeps theirs). In a versus
rematch, a player who keeps the same wrestler gets level 17 instead of 16 (`C06BEE`).

**Game bug.** `C06BEE` computes the object page of player 2 wrongly. The increase lands on
`$097A` (inside player 1's object) instead of `$0A7A`, so player 2 never gets the bonus. And
since `$1B81` is a single byte, when both players keep their wrestlers only the later one
counts, so nobody gains.

## Team Battle Royal

Up to four wrestlers in two teams of two (`$1BA0` bit 6). Four pads need a multitap. Jumbo and
Scorpion are playable here. The HUD, the contact roots, the match setup and the rank all have
team branches. The team rank is `C06E73`.

## Endings

The ending is game state `26` with `$1C86` = `FE`. Its sub-state `$1B23` runs through the table at
`C0:701A` (11 entries): the champion on the belt with captions, the "CONGRATULATIONS" ceremony,
the boss challengers, and the CAPCOM logo. Which wrestler an ending shows is *open*.
