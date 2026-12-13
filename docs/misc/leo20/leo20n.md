# N -- Now I Get to Play

## Statement

??? Statement

    *"...let's get cracking!"*

    [now-i-get-to-play.cpp](leo20n/now-i-get-to-play.cpp)

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output the flag as plaintext.

## Overview

The main challenge is really just understanding what on earth is going on with the code.

We have a ginormous $81$-level nested for-loop. All loop variables range from $1$ to $9$, and their names (``r1c1``, ``r1c2``, ..., ``r9c9``) indicate that we are iterating over all possible $9 \times 9$ grids of some sort. This smells an awful lot like Sudoku.

Indeed, there are constraints that force certain sets of cells to contain unique digits. For example, this checks whether row $1$'s digits are all unique:

```cpp linenums="168"
set<int> set1;
if (!set1.insert(grid[1][1]).second) {
    continue;
}
if (!set1.insert(grid[1][2]).second) {
    continue;
}
if (!set1.insert(grid[1][3]).second) {
    continue;
}
// and so on...
```

(For those not familiar with C++, ``#!cpp insert(x)`` returns a pair whose second value is a Boolean indicating whether ``x`` was actually inserted into the set and was not already in it.)

Curiously, all the rows and columns of the $9 \times 9$ grid follow the usual rules, but not all the regular $3 \times 3$ boxes do. Instead, we have some additional sets (or *cages*). Here's what they look like:

```
A A A . . B B B B
A A A . B B B B B
A A A . . . . . .
. . . . C C C . .
. . . . C C C . .
. . . . C C C . .
D D D . . . . . .
D D D E E E E . .
D D D E E E E E .
```

This suggests we are dealing with a variant of classic Sudoku.

Moving on, we have this horrific section:
```cpp linenums="819"
queue<pair<int, int>> q;
visited[si][sj] = true;
q.push(make_pair(si, sj));
while (!q.empty()) {
    pair<int, int> c = q.front();
    q.pop();
    int ci = c.first;
    int cj = c.second;
    if (ci > 1) {
        int s = grid[ci][cj] + grid[ci - 1][cj];
        bool p = true;
        if (s == 1) {
            p = false;
        }
        for (int d = 2; d < s; d++) {
            if (s % d == 0) {
                p = false;
            }
        }
        if (p) {
            if (!visited[ci - 1][cj]) {
                visited[ci - 1][cj] = true;
                q.push(make_pair(ci - 1, cj));
            }
        }
    }
    if (cj < 9) {
        int s = grid[ci][cj] + grid[ci][cj + 1];
        bool p = true;
        if (s == 1) {
            p = false;
        }
        for (int d = 2; d < s; d++) {
            if (s % d == 0) {
                p = false;
            }
        }
        if (p) {
            if (!visited[ci][cj + 1]) {
                visited[ci][cj + 1] = true;
                q.push(make_pair(ci, cj + 1));
            }
        }
    }
    // similarly for ci < 9 and cj > 1...
}
```

This runs a flood fill (BFS) from the cell in row ``si`` and column ``sj``. Two orthogonally adjacent cells are connected if and only if their sum is prime; otherwise, you can imagine there's a boundary between them. The code then checks if there are exactly $2$ connected regions.

Lastly, we have some special cells that contain *arrows*. Here's one of them:

```cpp linenums="1008"
int cnt5 = 0;
int i6 = 7;
int j6 = 1;
while (i6 > 1) {
    int s = grid[i6][j6] + grid[i6 - 1][j6];
    bool p = true;
    if (s == 1) {
        p = false;
    }
    for (int d = 2; d < s; d++) {
        if (s % d == 0) {
            p = false;
        }
    }
    if (!p) {
        cnt5++;
    }
    i6--;
}
if (cnt5 != grid[7][1]) {
    continue;
}
```

Essentially, we're moving from the starting cell in a certain direction (northward from R7C1 in this case) and counting the total number of boundaries we see until we reach the end of the grid. The code then checks whether this count matches the value of the starting cell itself.

Note that some arrow cells point in more than one direction, and thus are traversed multiple times, once for each direction. In that case, the cell's value is compared with the total count across all its directions.

Here are all the arrow cells in the grid:

| Cell | Direction(s) |
|------|--------------|
| R3C5 | North, South |
| R4C2 | West, South |
| R6C5 | East |
| R7C1 | North |
| R7C3 | West, South |
| R8C1 | North |
| R9C5 | North, West, East |
| R9C6 | West |
| R9C8 | West |

That's all the rules we have. At this point, you could just whack a SAT solver at it or attempt to solve it by hand, but there is a much, *much* easier (and sillier) way.

The title and flavor text combine to form Simon's signature catchphrase on [Cracking the Cryptic](https://www.youtube.com/@CrackingTheCryptic):

!!! quote "Simon Anthony"

    *Now I get to play --- let's get cracking!*

This suggests that all this nonsense is merely a programmatic implementation of a puzzle Simon has attempted on the channel. But which one is it?

Luckily, instead of having to dig through thousands of videos, we can refer to the fan-made [catalog](https://docs.google.com/spreadsheets/d/1rVqAjm-l_Urjd3TNmIc3SmTmz_OlgSoBuhY7RPgiuRg/edit?usp=sharing), which also helpfully includes the constraints of each puzzle. Searching for keywords such as ``primes`` and ``regions`` is enough to find what we're looking for: this is *Dueling Dragons* by IcyFruit. You can view the puzzle [here](https://logic-masters.de/Raetselportal/Raetsel/zeigen.php?chlang=en&id=000M54) and watch Simon's solve [here](https://www.youtube.com/watch?v=vMdx3kmNFh4). This is what it looks like:

![](leo20n/grid.png){style="width:50%;"}

We can then read off of Simon's hard work to get the solved grid:

```
3 8 5 4 9 2 1 6 7
2 1 6 7 3 5 4 9 8
7 4 9 1 2 3 6 8 5
8 3 4 9 5 6 7 1 2
1 6 7 5 8 9 2 4 3
9 5 2 8 1 4 3 7 6
4 9 3 2 6 7 8 5 1
5 2 1 6 7 8 9 3 4
6 7 8 3 4 1 5 2 9
```

At long last, we can hard-code these values into the grid and run the rest of the code:

```cpp linenums="1194"
unsigned long long x = 0;
x = x * 10 + grid[1][1];
x = x * 10 + grid[1][2];
x = x * 10 + grid[1][3];
// and so on...
```

(Note that C++'s ``#!cpp unsigned long long`` silently wraps around modulo $2^{64}$.)

```cpp linenums="1276"
x ^= 5787075679987742683ull;
string flag = "leo{";
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += x & 255;
x >>= 8;
flag += "}";
cout << flag << endl;
```

The final flag is ``leo{B0bb1nZ!}``, which is a reference to another one of Simon's catchphrases:

!!! quote "Simon Anthony"

    *Bobbins!*

## Development

This problem was probably subconsciously inspired by [*Halting Problem*](https://puzzles.mit.edu/2013/coinheist.com/get_smart/halting_problem/) from MIT Mystery Hunt 2013. I just really like the idea of needlessly overcomplicating stuff with code, mainly because that's what I do all the time.

The original title was *Noise Reduction*, and I had intended to name all the variables ``noisenoisenoisenoise`` in various mixed cases. Tragically, though, I ended up scrapping that pun for the Cracking the Cryptic theme.

I chose this particular video because it was the channel's longest one at the time. Certainly on-brand for my (questionable) style of problem setting. There has since been a new [longest video](https://www.youtube.com/watch?v=i28jeABUr_g) posted to the channel, but it looks terrifying and I would never dare implement it with code.