# R -- ████████

## █████████ {#statement}

??? statement "█████████"

    ███ ███ █████ █ ████ ████ $█$ █████ ████████ ████ $█$ ██ $█$.

    ███████ $█$ ███████, ████ ██████████ ██ ███ █████ $█$ ███ $█$ ($█ \leq █, █ \leq █$, $█ \neq █$).

    ███ ████ █████, ██████ ███ ██████ ██ ███ ████ ███████ █████ $█$ ███ $█$.

    #### █████ █████████████

    ███ █████ ████ ████████ █ ██████ ███████ $█$ ($█ \leq █ \leq █ \cdot ██^█$) — ███ ██████ ██ █████ ██ ███ ████.

    ████ ██ ███ ████ $█ - █$ █████ ████████ ███ ████████ $█$ ███ $█$ ($█ \leq █, █ \leq █$) — ███ █████ ██ ███ ████.

    ███ ████ ████ ████████ █ ██████ ███████ $█$ ($█ \leq █ \leq █ \cdot ██^█$) — ███ ██████ ██ ███████.

    ████ ██ ███ ████ $█$ █████ ████████ ███ ████████ $█$ ███ $█$ ($█ \leq █, █ \leq █$, $█ \neq █$) — ███ ███████.

    #### ██████ █████████████

    ███ ████ █████, ██████ ███ ██████.

    #### ███████

    █████ ███ $██$ █████, ████ █████ $█$ ██████.

    #### ██████ █████

    ```
    █
    █ █
    █ █
    █ █
    █ █
    █ █
    █ █
    █
    █ █
    █ █
    █ █
    ```

    #### ██████ ██████

    ```
    █
    █
    █
    ```

## Overview

For those who have done far too much competitive programming in their lives (guilty), this statement is shockingly readable.

The original, unredacted statement is as follows:

??? statement "Statement"

    You are given a tree with $n$ nodes numbered from $1$ to $n$.

    Process $q$ queries, each consisting of two nodes $u$ and $v$ ($1 \leq u, v \leq n$, $u \neq v$).

    For each query, output the length of the path between nodes $u$ and $v$.

    #### Input Specification

    The first line contains a single integer $n$ ($2 \leq n \leq 2 \cdot 10^5$) — the number of nodes in the tree.

    Each of the next $n - 1$ lines contains two integers $u$ and $v$ ($1 \leq u, v \leq n$) — the edges of the tree.

    The next line contains a single integer $q$ ($1 \leq q \leq 2 \cdot 10^5$) — the number of queries.

    Each of the next $q$ lines contains two integers $u$ and $v$ ($1 \leq u, v \leq n$, $u \neq v$) — the queries.

    #### Output Specification

    For each query, output the answer.

    #### Scoring

    There are $20$ tests, each worth $5$ points.

    #### Sample Input

    ```
    7
    1 2
    1 3
    2 4
    2 5
    3 6
    3 7
    3
    1 5
    2 6
    3 7
    ```

    #### Sample Output

    ```
    2
    3
    1
    ```

This is a standard LCA problem, which has been done to death on the internet.

## ███████████ {#development}

██'██ ██ █████████ ██ ████

███ ████ ███ █████ ███ ██ ██ █

█ ████ ██████████'█ ████ █'█ ████████ ██

███ ██████'█ ███ ████ ████ ███ █████ ███

█ ████ █████ ████ ███ ███ █'█ ███████

█████ ████ ███ ██████████

█████ █████ ████ ███ ██

█████ █████ ███ ███ ████

█████ █████ ███ ██████ ███ ██████ ███

█████ █████ ████ ███ ███

█████ █████ ███ ███████

█████ █████ ████ █ ███ ███ ████ ███