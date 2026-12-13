# I -- Is It My Birthday?

## Statement

??? Statement

    No really, is it?

    #### Input Specification

    The first and only line contains a date in ``YYYY-MM-DD`` format.

    #### Output Specification

    Output ``YES`` if it is my birthday, and ``NO`` otherwise.

    #### Scoring

    There are $20$ tests, each worth $5$ points.

    #### Sample Input 1

    ```
    2026-12-12
    ```

    #### Sample Output 1

    ```
    NO
    ```

    #### Sample Input 2

    ```
    2026-12-13
    ```

    #### Sample Output 2

    ```
    NO
    ```

## Overview

The unfortunate thing about life is that your birthday doesn't always fall on a weekend.

My actual date of birth is `2006-12-10`, which you should be able to find easily by peeking at the source code of [my blog](https://sanguinecha.me/leon).

If the given date is not December 10th, then it's automatically ``NO``. Otherwise, there's one more sneaky check: if the year is before $2006$, then I hadn't been born yet!

On that note, there is the philosophical question of whether or not your birth date technically counts as your $0$-th birthday. I say it doesn't (for no particular reason), but you can just try both answers anyway.

## Development

The "gift" problem for all participants. Surely when you show up to someone's party, you should know their birthday, right?