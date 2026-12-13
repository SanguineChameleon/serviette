# M -- Monte Carlo

## Statement

??? Statement

    **Please be mindful of the submission limit for this problem.**

    A point is selected uniformly at random on each side of the unit square. Find $p$, the probability that the quadrilateral formed by these $4$ points has exactly $2$ obtuse angles.

    #### Input Specification

    The first and only line contains a single integer $d$ between $1$ and $20$.

    #### Output Specification

    Output a single integer — the $d$-th digit of $p$ **after** the decimal point.

    #### Scoring

    Your program will be tested once for each digit, from $1$ to $20$ **in order**.

    Each digit is worth $5$ points, for a maximum of $100$ points.

    Note that **short-circuit** grading is enabled. In other words, grading will terminate immediately if your program outputs an incorrect answer.

    #### Sample Input

    ```
    1
    ```

    #### Sample Output

    ```
    6
    ```

## Overview

Let the $4$ points (in clockwise order) be $A(0, a)$, $B(b, 1)$, $C(1, 1 - c)$, $D(1 - d, 0)$, where $a$, $b$, $c$, and $d$ are independent uniform random variables on $[0, 1]$. Denote the $4$ angles of quadrilateral $ABCD$ as $\angle A$, $\angle B$, $\angle C$, and $\angle D$, respectively.

We can express the condition for each angle to be obtuse via dot products as follows:

$$
\begin{align*}
\angle A > 90^\circ &\iff (B - A) \cdot (D - A) < 0 \\
\angle B > 90^\circ &\iff (C - B) \cdot (A - B) < 0 \\
\angle C > 90^\circ &\iff (D - C) \cdot (B - C) < 0 \\
\angle D > 90^\circ &\iff (A - D) \cdot (C - D) < 0
\end{align*}
$$

Next, expand everything out to get:

$$
\begin{align*}
\angle A > 90^\circ &\iff b(1 - d) + (1 - a)(-a) < 0 \\
\angle B > 90^\circ &\iff (1 - b)(-b) + (-c)(a - 1) < 0 \\
\angle C > 90^\circ &\iff (-d)(b - 1) + (c - 1)c < 0 \\
\angle D > 90^\circ &\iff (d - 1)d + a(1 - c) < 0
\end{align*}
$$

Then, some rearranging:

$$
\begin{align*}
\angle A > 90^\circ &\iff a(1 - a) > b(1 - d) \\
\angle B > 90^\circ &\iff b(1 - b) > c(1 - a) \\
\angle C > 90^\circ &\iff c(1 - c) > d(1 - b) \\
\angle D > 90^\circ &\iff d(1 - d) > a(1 - c)
\end{align*}
$$

Lastly, solve the inequalities:

$$
\begin{align*}
\angle A > 90^\circ &\iff \begin{cases} 4b(1 - d) < 1 \\ \frac{1 - \sqrt{1 - 4b(1 - d)}}{2} < a < \frac{1 + \sqrt{1 - 4b(1 - d)}}{2} \end{cases} \\[0.5em]
\angle B > 90^\circ &\iff \begin{cases} 4c(1 - a) < 1 \\ \frac{1 - \sqrt{1 - 4c(1 - a)}}{2} < b < \frac{1 + \sqrt{1 - 4c(1 - a)}}{2} \end{cases} \\[0.5em]
\angle C > 90^\circ &\iff \begin{cases} 4d(1 - b) < 1 \\ \frac{1 - \sqrt{1 - 4d(1 - b)}}{2} < c < \frac{1 + \sqrt{1 - 4d(1 - b)}}{2} \end{cases} \\[0.5em]
\angle D > 90^\circ &\iff \begin{cases} 4a(1 - c) < 1 \\ \frac{1 - \sqrt{1 - 4a(1 - c)}}{2} < d < \frac{1 + \sqrt{1 - 4a(1 - c)}}{2} \end{cases}
\end{align*}
$$

We are now ready to tackle the problem. Let $X$ be the total number of obtuse angles; we wish to compute $P(X = 2)$. Note that $P(X = 4) = 0$ (a quadrilateral cannot have $4$ obtuse angles) and $P(X = 0) = 0$ (all angles would have to be $90^\circ$, so this case takes up an infinitely thin slice of the $4$-dimensional space).

Therefore:

$$
P(X = 1) + P(X = 2) + P(X = 3) = 1 \tag{1}
$$

Additionally, by linearity of expectation:

$$
\begin{align*}
\mathbb{E}[X] &= P(\angle A > 90^\circ) + P(\angle B > 90^\circ) \\
&+ P(\angle C > 90^\circ) + P(\angle D > 90^\circ)
\end{align*}
$$

and hence by symmetry:

$$
P(X = 1) + 2P(X = 2) + 3P(X = 3) = \mathbb{E}[X] = 4 P_\text{one} \tag{2}
$$

where $P_\text{one} = P(\angle A > 90^\circ)$. We'll come back to this later.

Now let $Y$ be the total number of *pairs* of obtuse angles. Clearly, $Y = \frac{X(X - 1)}{2}$, which means:

$$
\mathbb{E}[Y] = P(X = 2) + 3P(X = 3)
$$

However, by linearity of expectation, we also have:

$$
\begin{align*}
\mathbb{E}[Y] &= P(\angle A > 90^\circ \text{ and } \angle B > 90^\circ) \\
&+ P(\angle A > 90^\circ \text{ and } \angle C > 90^\circ) \\
&+ P(\angle A > 90^\circ \text{ and } \angle D > 90^\circ) \\
&+ P(\angle B > 90^\circ \text{ and } \angle C > 90^\circ) \\
&+ P(\angle B > 90^\circ \text{ and } \angle D > 90^\circ) \\
&+ P(\angle C > 90^\circ \text{ and } \angle D > 90^\circ)
\end{align*}
$$

Again, by symmetry:

$$
P(X = 2) + 3P(X = 3) = \mathbb{E}[Y] = 4P_\text{adj} + 2P_\text{opp} \tag{3}
$$

where $P_\text{adj} = P(\angle A > 90^\circ \text{ and } \angle B > 90^\circ)$ and $P_\text{opp} = P(\angle A > 90^\circ \text{ and } \angle C > 90^\circ)$.

From $(1)$, $(2)$, and $(3)$, we conclude that:

$$
P(X = 2) = 12P_\text{one} - 8P_\text{adj} - 4P_\text{opp} - 3 \tag{4}
$$

Now we can really lock in. I'll be using Mathematica for the rest of this solution because that's what I'm used to, but many other computer algebra systems are available for free.

First, we compute $P_\text{one}$ like this:

```mathematica
x = b (1 - d);
Integrate[
  Boole[4 x < 1 && (1 - Sqrt[1 - 4 x])/2 < a < (1 + Sqrt[1 - 4 x])/2],
  {a, 0, 1}, {b, 0, 1}, {c, 0, 1}, {d, 0, 1}
]
```

which outputs $\frac{4}{9}$.

Next, we compute $P_\text{adj}$ like this:

```mathematica
x = b (1 - d);
y = c (1 - a);
Integrate[
  Boole[4 x < 1 && (1 - Sqrt[1 - 4 x])/2 < a < (1 + Sqrt[1 - 4 x])/2 &&
        4 y < 1 && (1 - Sqrt[1 - 4 y])/2 < b < (1 + Sqrt[1 - 4 y])/2],
  {a, 0, 1}, {b, 0, 1}, {c, 0, 1}, {d, 0, 1}
]
```

which outputs $\frac{31}{180}$.

Computing $P_\text{opp}$ is a "little" trickier and requires some more care because this will hang:

```mathematica
x = b (1 - d);
y = d (1 - b);
Integrate[
  Boole[4 x < 1 && (1 - Sqrt[1 - 4 x])/2 < a < (1 + Sqrt[1 - 4 x])/2 &&
        4 y < 1 && (1 - Sqrt[1 - 4 y])/2 < c < (1 + Sqrt[1 - 4 y])/2],
  {a, 0, 1}, {b, 0, 1}, {c, 0, 1}, {d, 0, 1}
]
```

Instead, note that the above is equivalent to:

```mathematica
x = b (1 - d);
y = d (1 - b);
Integrate[
  Boole[4 x < 1 && 4 y < 1],
  {b, 0, 1}, {d, 0, 1},
  {a, (1 - Sqrt[1 - 4 x])/2, (1 + Sqrt[1 - 4 x])/2},
  {c, (1 - Sqrt[1 - 4 y])/2, (1 + Sqrt[1 - 4 y])/2}
]
```

Furthermore, observe that $a$ and $c$ don't actually appear in the integrand itself, so we really only care about the lengths of their corresponding intervals. Thus, this simplifies to:

```mathematica
x = b (1 - d);
y = d (1 - b);
Integrate[
  Boole[4 x < 1 && 4 y < 1] * Sqrt[1 - 4 x] * Sqrt[1 - 4 y],
  {b, 0, 1}, {d, 0, 1}
]
```

At this point, we can just give up and evaluate this numerically:

```mathematica
x = b (1 - d);
y = d (1 - b);
inner = Integrate[
  Boole[4 x < 1 && 4 y < 1] * Sqrt[1 - 4 x] * Sqrt[1 - 4 y],
  {b, 0, 1}
];
NIntegrate[inner, {d, 0, 1}, WorkingPrecision -> 100]
```

On my machine, this outputs:

```
0.0747245873978726294842664687616108310643...
```

Plugging everything into $(4)$ gives us the final answer:

```
0.6566572059640650376184896805091122312981...
```

By the way, the exact closed form is $\frac{3\pi^2}{8} - \frac{137}{45}$. It was revealed to me in a dream.

## Development

This problem was inspired by Jane Street's [Beside the Point](https://www.janestreet.com/puzzles/beside-the-point-index/), along with countless other Project Euler probability problems where I just bashed Mathematica and called it a day. I really like Mathematica bash, alright?

An earlier version accidentally coincided with another well-known [problem](https://math.stackexchange.com/questions/126719/whats-the-probability-that-three-points-determine-an-acute-triangle). I'm quite pleased this one turned out to be original and surprisingly non-trivial.