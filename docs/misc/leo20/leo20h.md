# H -- Hard Problem

## Statement

??? Statement

    **Please be mindful of the submission limit for this problem.**

    Below is a finite set $S$ of $k$-tuples of integers, where $k = 25$:

    $$
    \begin{align*}
    S =
    \{ & (-1, 0, 0, 0, 1, 0, 1, 1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, 1, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, 0, -1, -2, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, 0, -1, 1, -2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, 0, -2, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (1, m, 0, 0, -1, -1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, -1, 0, 0, 0, -1, 1, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, -1, 0, 0, 0, 0, -1, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, -1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, -1, 0, 0, 0, -1, 1, 0, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (-1, 0, 1, 1, 0, -1, 1, 0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 1, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (-1, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (1, 0, 0, -1, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 1, -1, 0, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, -1, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, -1, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, 0, 0, 0), \\
    & (0, -1, -1, 1, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, -1, 0, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1, 0, 0, 0), \\
    & (0, -1, 0, 0, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 0, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0, 0), \\
    & (0, 1, 0, -1, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 1, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, -1, 0), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1, 0, 1), \\
    & (0, 0, 0, -1, 0, 0, -1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, -1), \\
    & (0, 0, 0, 0, 0, -1, 1, 0, 0, 0, 0, 0, 0, 0, 0, 0, 0, 1, 0, 0, 0, 0, 0, 0, -1) \}
    \end{align*}
    $$

    Note that one element of $S$ contains an entry determined by a positive integer $m$.

    A Nim-style game is played as follows. At the start of the game, the $k$-tuple $(n, 0, 0, \ldots, 0)$ is written on the blackboard, where $n$ is a positive integer.

    Two players take turns making legal moves. A legal move consists of erasing the tuple $(a_1, a_2, \ldots, a_k)$ which is written on the blackboard and replacing it with $(a_1 + b_1, a_2 + b_2, \ldots, a_k + b_k)$, where $(b_1, b_2, \ldots, b_k)$ is an element of the set $S$.

    The first to write a negative integer loses. If neither player is ever forced to write a negative integer, the game ends in a draw.

    Given $m$, find the smallest positive integer $n$ such that the first player has a winning strategy. Since this number can be large, output it modulo $998\,244\,353$.

    #### Input Specification

    The first and only line contains a single positive integer $m$ ($1 \leq m \leq 2015$).

    #### Output Specification

    Output the answer modulo $998\,244\,353$.

    #### Scoring

    There are $10$ tests, each worth $10$ points.

    #### Sample Input

    ```
    1
    ```

    #### Sample Output

    ```
    1
    ```

## Overview

The wording of the statement is directly ripped from [Problem 6](https://artofproblemsolving.com/community/p5017871) of USA's 2015 TST Selection Test (TSTST). This is further confirmed by $m$'s upper bound of $2015$.

Naïve brute force will take too long, even when run locally for small values of $m$. Instead, observe that the given construction closely resembles that in Evan Chen's [write-up](https://web.evanchen.cc/exams/sols-TSTST-2015.pdf) for the problem.

In particular, the first move of the game uses the first (in the statement's order) element of $S$: this is the "Init" move. Under perfect play, that move is never used again for the rest of the game. Then, the first player must ensure that the second player's only legal response (excluding "Init") is the second element of $S$: this is the "Sleep" move. This highly restricts the first player's possible options and prunes the search space enough for brute force. Understanding the whole construction may be gratifying for some, but it is not needed for this problem.

Trying a few small values of $m$ is enough to reveal the pattern: the answer is $\operatorname{lcm}(1, 2, \ldots, m)$.

## Development

I saw this problem while reading Evan Chen's [MOHS scale](https://web.evanchen.cc/upload/MOHS-hardness.pdf) and instantly fell in love with it. The initial concept involved having to reverse-engineer a naïve, literal implementation of the problem statement, but we basically already have [another problem](leo20n.md) like that anyway, and this presentation has a much more menacing aura to it. 

Building machines like this is fun. Explaining them very much isn't. I will instead leave you with my highly unintelligible [notes](leo20h/notes.png) that I wrote while sleep-deprived at work.