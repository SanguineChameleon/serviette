# O -- Online Encyclopedia of Integer Sequences

## Statement

??? Statement

    There are $10$ integer sequences. Please determine the missing number of each one.

    Some things to note:

    - An ellipsis ($\ldots$) at the start of a sequence indicates that previous terms have been omitted.
    - Similarly, an ellipsis at the end of a sequence indicates that more terms follow.
    - Sequences that do not have ellipses at the end are complete (as of the time of this contest).
    - To keep things reasonably fair, all sequences are either related to me or to this contest.

    Here are the sequences:

    - ``A``$\enspace ?,\, 1,\, 14,\, 7,\, 21,\, 9,\, 14,\, 5,\, \ldots$
    - ``B``$\enspace \ldots,\, 1702183200,\, 1733805600,\, 1765341600,\, ?$
    - ``C``$\enspace \ldots,\, 2356,\, 2385,\, 2374,\, 2344,\, ?$
    - ``E``$\enspace ?,\, 185,\, 10,\, 141,\, 836,\, 1,\, 2,\, 3,\, 4,\, 5,\, \ldots$
    - ``I``$\enspace \ldots,\, 343,\, 351,\, 349,\, ?,\, 362,\, 330,\, \ldots$
    - ``N``$\enspace \ldots,\, 2100,\, 2101,\, 2103,\, 2106,\, 2109,\, ?$
    - ``P``$\enspace \ldots,\, 100,\, 100,\, 100,\, 100,\, 100,\, ?$
    - ``Q``$\enspace 8623,\, 50246,\, 62813,\, 69681,\, 70482,\, 72159,\, ?,\, \ldots$
    - ``T``$\enspace 6,\, 4,\, 5,\, 7,\, 10,\, 2,\, 3,\, 8,\, ?,\, 9$
    - ``V``$\enspace 97,\, 259,\, 226,\, 98,\, 99,\, 100,\, ?,\, 101,\, 234,\, 103,\, \ldots$

    #### Input Specification

    The first and only line contains a single character from the string ``ABCEINPQTV``.

    #### Output Specification

    Output the missing number of the corresponding sequence.

    #### Scoring

    Each sequence is worth $10$ points.

## Overview

Here are the answers. Each sequence's label is the initial letter of a relevant keyword.

??? example "Sequence A"

    $\boxed{19},\, 1,\, 14,\, 7,\, 21,\, 9,\, 14,\, 5,\, \ldots$

    <ins>A</ins>lphabet: This is ``SANGUINECHAMELEON`` converted to A1Z26.

??? example "Sequence B"

    $\ldots,\, 1702183200,\, 1733805600,\, 1765341600,\, \boxed{1796877600}$

    <ins>B</ins>irthday: These are the Unix timestamps for my birthdays in chronological order. I was born at 11:40 AM UTC+7.

??? example "Sequence C"

    $\ldots,\, 2356,\, 2385,\, 2374,\, 2344,\, \boxed{2408}$

    <ins>C</ins>odeforces: My most recent ratings. I'm retired now :smiling_face_with_tear:

??? example "Sequence E"

    $\boxed{159},\, 185,\, 10,\, 141,\, 836,\, 1,\, 2,\, 3,\, 4,\, 5,\, \ldots$

    <ins>E</ins>uler: Problems I solved on Project Euler in chronological order. More lore in my [tier list](https://sanguinecha.me/project-euler-tier-list).

??? example "Sequence I"

    $\ldots,\, 343,\, 351,\, 349,\, \boxed{351},\, 362,\, 330,\, \ldots$

    <ins>I</ins>nternational Olympiad in Informatics: Number of official contestants at each IOI. There were $351$ in 2023.

??? example "Sequence N"

    $\ldots,\, 2100,\, 2101,\, 2103,\, 2106,\, 2109,\, \boxed{3230}$

    <ins>N</ins>ational University of Singapore: Required CS modules for the AY2024/25 cohort, sorted by increasing code (ignoring letter suffixes). The last one is CS3230.

??? example "Sequence P"

    $\ldots,\, 100,\, 100,\, 100,\, 100,\, 100,\, \boxed{200600}$

    <ins>P</ins>oints: Point values of all problems in Leo's 20th Birthday Bash in non-decreasing order :stuck_out_tongue:

??? example "Sequence Q"

    $8623,\, 50246,\, 62813,\, 69681,\, 70482,\, 72159,\, \boxed{108523},\, \ldots$

    Positions of the occurrences of the string ``2006`` in the digits of $\pi$.

    This sequence is intentionally designed to be impossible to guess. [Problem Q](leo20q.md)'s <ins>Q</ins>uiz would have revealed the answer in one of its questions.

??? example "Sequence T"

    $6,\, 4,\, 5,\, 7,\, 10,\, 2,\, 3,\, 8,\, \boxed{1},\, 9$

    <ins>T</ins>ests: The order in which the sequences were tested on DMOJ. So Test $6$ is for Sequence A, Test $4$ is for Sequence B, and so on. Surely you'd have noticed this while submitting to this problem!

??? example "Sequence V"

    $97,\, 259,\, 226,\, 98,\, 99,\, 100,\, \boxed{273},\, 101,\, 234,\, 103,\, \ldots$

    <ins>V</ins>ietnamese: Unicode code points of the letters in the Vietnamese alphabet.

## Development

This is completely and wholeheartedly a self-indulgent problem.