# E -- Evaluate This

## Statement

??? Statement

    We all like having fun, of course, but I don't want this contest to go off the rails *too* much, you know? So here's a perfectly standard programming exercise.

    You are given an expression consisting of the digits ``0`` to ``9`` and the characters ``+`` and ``*``. Just output the value of the expression.

    I don't think anyone out there likes bignum arithmetic, so if the answer exceeds $9$ digits, only output the last $9$.

    All expressions are Python-friendly and are at most $100$ characters long.

    #### Input Specification

    The first and only line contains a single string — the expression, as described above.

    #### Output Specification

    Output the answer, as described above.

    #### Scoring

    There are $20$ tests, each worth $5$ points.

    #### Sample Input 1

    ```
    1+1
    ```

    #### Sample Output 1

    ```
    2
    ```

    #### Sample Input 2

    ```
    123456789*987654321
    ```

    #### Sample Output 2

    ```
    112635269
    ```

## Overview

Just follow the instructions *exactly* as described. Easy!

Here are all the tests and their respective outputs:

| Test | Input | Output |
|---:|---|---|
| 1 | `1+1` | `2` |
| 2 | `123456789*987654321` | `112635269` |
| 3 | `953040931*786568896+927256466+686530579+100583394*915258810+570921686+394631701*354798176*101270195` | `272500367` |
| 4 | `889183374920406796366287*188829802776148353007167*191438835616340188831001*501822468241721280610662` | `794478998` |
| 5 | `1111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111111` | `111111111` |
| 6 | `10*10*10*10*10*10*10*10*10` | `000000000` |
| 7 | `10*10*10*10*10*10*10*10*10+10122006` | `010122006` |
| 8 | `2**3` | `8` |
| 9 | `2**3**4` | `349412352` |
| 10 | `1++1` | `2` |
| 11 | `1++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++1` | `2` |
| 12 | `+1` | `1` |
| 13 | `+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++1` | `1` |
| 14 | `2**3**4**5` | `472100352` |
| 15 | `2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2**2` | `432948736` |
| 16 | `3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3**3` | `464195387` |
| 17 | `7**3++6**8**2++7**2**9++6++1**2**1++5++5**6++4++5**6++1++6++1++6**2++8++2**1++5**9**7**6**3++7**6**4` | `079937686` |
| 18 | `539*833*768*971**245*426*584**175*533**939++985**177*666**959**440*124*978*219**102*909++++++++++++0` | `492866048` |
| 19 | `+++560332147**869313368**800936445**252442458**442129613**608156444**178890915**554492495**980463599` | `224847361` |
| 20 | `0000000000000000000000000000000000000000000000000**0000000000000000000000000000000000000000000000000` | `1` |

Gotcha.

Python's ``ast`` module handles the parsing for you, so the only non-trivial thing you have to implement is the evaluation of power towers: doing so naïvely with ``eval()`` will exceed the time limit. We can use [Euler's totient theorem](https://en.wikipedia.org/wiki/Euler%27s_theorem) instead.[^1]

[^1]: The mathematically inclined reader may realize that this is technically not sufficient for this problem (what if the base is not coprime with $10^9$?). But I am a benevolent author, so this is indeed sufficient for the given tests. See [this](https://dmoj.ca/problem/dmopc20c3p5) for a harder challenge.

## Development

This problem was inspired by the numerous April Fools' contests on Codeforces, and in particular problems like [this](https://codeforces.com/contest/2214/problem/E) where implementing the statement as is usually leads to a Wrong Answer. But I didn't want something intentionally misleading, as that could veer into having to read the author's mind and understand their intent. Instead, I wanted a statement that really *does* tell you what you're meant to do, and this was the end result.