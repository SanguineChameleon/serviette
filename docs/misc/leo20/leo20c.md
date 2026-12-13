# C -- Crossword

## Statement

??? Statement

    ![](leo20c/crossword.png){ style="display:block;margin:0 auto 1rem;width:100%;max-width:24rem" }

    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(14rem,1fr));gap:0 2rem" markdown>
    <div markdown>
    <h5>Across</h5>
    <p>1A. Either way, it's a vehicle (7)</p>
    <p>8A. Greek character often found docile in fanfiction? (5)</p>
    <p>9A. Commitments made by payments after changing hands (9)</p>
    <p>10A. Feeling of Japanese teacher without closure (5)</p>
    <p>12A. Bloody confident (8)</p>
    <p>13A. Somewhat quiet after Thursday's strike (5)</p>
    <p>15A. I hide a long time after I leave Michael confused (9)</p>
    <p>17A. Around here's a lab hiding a powerful device (5)</p>
    <p>19A. Bash and hit Brady violently (8)</p>
    <p>21A. Grieving wife's maiden name forgotten in short period (5)</p>
    <p>24A. Dance score for children's game (9)</p>
    <p>25A. Former art returns outside (5)</p>
    <p>26A. Let loose about weed pipe (7)</p>
    </div>
    <div markdown>
    <h5>Down</h5>
    <p>1D. Slither sneakily with no time for pleasure (6)</p>
    <p>2D. A page out of ridiculous conspiracy for human preservation (8)</p>
    <p>3D. Curious [lecture hall](https://sanguinecha.me/lecture-hall-37) no longer offering the automata class? (8)</p>
    <p>4D. Royal authority sounds like it could be torrential (5)</p>
    <p>5D. Fall from Colosseum (4)</p>
    <p>6D. Frantically head off, given it could burst (4)</p>
    <p>7D. Cosmetics replacement (6)</p>
    <p>11D. Repeat in speech often (4)</p>
    <p>13D. One, often with suckers, that called regularly after ten (8)</p>
    <p>14D. Raw traces of experimental drugs consumed by collective (8)</p>
    <p>16D. Her old submarine (4)</p>
    <p>17D. Attorney from Wyoming invested in real return (6)</p>
    <p>18D. It's rough and sweet right out of scandalous lechery (6)</p>
    <p>20D. Something supplied power in broken unit (5)</p>
    <p>22D. Responsibility of assistant not keeping record (4)</p>
    <p>23D. Loud sound with radio amateur (4)</p>
    </div>
    </div>

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output the solved crossword in the following format:

    ```
    ???????.?.?.?
    ?.?.?.?.?????
    ?????????.?.?
    ?.?.?.?.?????
    ????????.?..?
    ?.?.?...?????
    ..?????????..
    ?????...?.?.?
    ?..?.????????
    ?????.?.?.?.?
    ?.?.?????????
    ?????.?.?.?.?
    ?.?.?.???????
    ```

    where each question mark (``?``) should be replaced with a capital letter.

    You may use placeholders if needed, but please ensure that the final output contains exactly $13$ non-empty lines, each consisting of $13$ non-whitespace characters.

    #### Scoring

    Let $L$ be the number of correct letters in your output. You will receive $100 \cdot \frac{L}{B}$ points, where $B$ is the total number of blanks. Here, $B = 123$.

## Overview

This is a [cryptic crossword](https://en.wikipedia.org/wiki/Cryptic_crossword). Each clue has a definition part (in bold below) and a wordplay part. Here are the answers and explanations for all the clues.

| Clue | Answer | Explanation |
| --- | --- | --- |
| 1A. Either way, it's **a vehicle** (7) | RACECAR | Reads the same both ways |
| 8A. **Greek character** often found docile in fanfiction? (5) | OMEGA | Double definition; no further comment |
| 9A. **Commitments** made by payments after changing hands (9) | LOYALTIES | (r→L)OYALTIES |
| 10A. **Feeling** of Japanese teacher without closure (5) | SENSE | SENSE(-i) |
| 12A. **Bloody** confident (8) | SANGUINE | Double definition |
| 13A. Somewhat quiet after Thursday's **strike** (5) | THUMP | THU(rsday) + MP (mezzo piano) |
| 15A. **I hide** a long time after I leave Michael confused (9) | CHAMELEON | (M(-i)CHAEL)* + EON |
| 17A. Around here's a lab hiding **a powerful device** (5) | LASER | (heRE'S A Lab)< |
| 19A. **Bash** and hit Brady violently (8) | BIRTHDAY | (HIT BRADY)* |
| 21A. **Grieving wife**'s maiden name forgotten in short period (5) | WIDOW | WI(-n(ame))DOW |
| 24A. Dance score for **children's game** (9) | HOPSCOTCH | HOP + SCOTCH |
| 25A. Former art returns **outside** (5) | EXTRA | EX + (ART)< |
| 26A. Let loose about weed **pipe** (7) | TWEEDLE | WEED in (LET)* |
| 1D. Slither sneakily with no time for **pleasure** (6) | RELISH | (SLI(-t(ime))HER)* |
| 2D. A page out of ridiculous conspiracy for **human preservation** (8) | CRYONICS | (CONS(-p(age))IR(-a)CY)* |
| 3D. Curious [lecture hall](https://sanguinecha.me/lecture-hall-37) no longer offering the **automata class**? (8) | CELLULAR | (LECTURE HALL - THE)* |
| 4D. **Royal authority** sounds like it could be torrential (5) | REIGN | Homophone of RAIN |
| 5D. **Fall** from Colosseum (4) | LOSS | coLOSSeum |
| 6D. Frantically head off, given **it could burst** (4) | VEIN | ((-g)IVEN)* |
| 7D. **Cosmetics** replacement (6) | MAKEUP | Double definition |
| 11D. **Repeat** in speech often (4) | ECHO | speECH Often |
| 13D. **One, often with suckers**, that called regularly after ten (8) | TENTACLE | TEN + ThAt CaLlEd |
| 14D. **Raw** traces of experimental drugs consumed by collective (8) | UNEDITED | E(xperimental) D(rugs) in UNITED |
| 16D. Her old **submarine** (4) | HERO | HER + O(ld) |
| 17D. **Attorney** from Wyoming invested in real return (6) | LAWYER | WY(oming) in (REAL)< |
| 18D. **It's rough and sweet** right out of scandalous lechery (6) | LYCHEE | (LECHE(-r(ight))Y)* |
| 20D. **Something supplied** power in broken unit (5) | INPUT | P(ower) in (UNIT)* |
| 22D. **Responsibility** of assistant not keeping record (4) | DUTY | D(-ep (record))UTY |
| 23D. **Loud sound** with radio amateur (4) | WHAM | W(ith) + HAM |

The completed grid is:

```
RACECAR.L.V.M
E.R.E.E.OMEGA
LOYALTIES.I.K
I.O.L.G.SENSE
SANGUINE.C..U
H.I.L...THUMP
..CHAMELEON..
LASER...N.E.L
A..R.BIRTHDAY
WIDOW.N.A.I.C
Y.U.HOPSCOTCH
EXTRA.U.L.E.E
R.Y.M.TWEEDLE
```

## Development

I'd written a few standalone cryptic clues for short puzzles before, but never an entire crossword, so I figured I might as well. The grid and its fill were (painfully) constructed using [Crosshare](https://crosshare.org/).

Surface readings mattered the most to me, so I hope you liked them. I'm not sure where that puts me on the cryptic political compass.

I am particularly proud of clue 3D. Clue 8A is a close second.

