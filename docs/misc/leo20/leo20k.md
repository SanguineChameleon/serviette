# K -- Kolmogorov

## Statement

??? Statement

    [Here](leo20k/kolmogorov.txt) is a list of $100\,000$ [random variates](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.rv_continuous.rvs.html). Just output the list.

    You will receive points for each line you output **exactly**.

    You are reminded that DMOJ's submission size limit is $65\,536$ characters.

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output $100\,000$ lines — the list of random variates. 

    You may use placeholders if needed, but to avoid unexpected scores, please ensure that the final output contains exactly $100\,000$ non-empty lines.

    #### Scoring

    Let $L$ be the number of correct lines in your output. You will receive $100 \cdot \frac{L}{100\,000}$ points.

## Overview

We are told that these are random variates, but we do not know which probability distribution they were sampled from. So the first order of business is to figure that out: we can use the aptly named [Kolmogorov--Smirnov test](https://en.wikipedia.org/wiki/Kolmogorov%E2%80%93Smirnov_test), and indeed, SciPy has this as a [built-in](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.kstest.html). The probability distribution we are looking for is, rather fittingly, the Kolmogorov distribution itself, ``kstwobign``.

Thus, we can guess that the code used to generate the text file looks something like this:

```python
import numpy as np
np.savetxt("kolmogorov.txt", kstwobign.rvs(size = 10 ** 5))
```

Is there another trick here? Was a funny number perhaps used as the RNG seed? Nope. We are going to have to do this the hard way and reverse-engineer pretty much everything.

First, how do you sample from a non-uniform distribution, anyway? Let's take a look at the official [implementation](https://github.com/scipy/scipy/blob/v1.17.1/scipy/stats/_distn_infrastructure.py#L1049-L1058):

```python
def _rvs(self, *args, size=None, random_state=None):
    U = random_state.uniform(size=size)
    Y = self._ppf(U, *args)
    return Y
```

Straightforward enough: a uniformly random number $U$ in $[0, 1)$ is generated, and then $F^{-1}(U)$ is computed, where $F^{-1}$ is the inverse cumulative distribution function of ``kstwobign`` (SciPy calls this the percent point function, ``ppf``).

So to recover the original uniform values, we can apply ``kstwobign``'s CDF to the given variates:

```python
import numpy as np
from scipy.stats import kstwobign
a = np.loadtxt("kolmogorov.txt")
c = kstwobign.cdf(a)
```

Now, how are the uniform values generated? SciPy actually defers that to NumPy's random number generator, ``numpy.random.RandomState``. Crucially, the [documentation](https://numpy.org/doc/stable/reference/random/legacy.html#numpy.random.RandomState) states that it uses the [Mersenne Twister](https://en.wikipedia.org/wiki/Mersenne_Twister), which is known to be crackable. Things are looking good.

How does NumPy convert the Mersenne Twister's output into real numbers? With some digging, we can find its implementation [here](https://github.com/numpy/numpy/blob/v2.5.4/numpy/random/src/mt19937/mt19937.h#L56-L59), written in C.

```c
static inline double mt19937_next_double(mt19937_state *state) {
  int32_t a = mt19937_next(state) >> 5, b = mt19937_next(state) >> 6;
  return (a * 67108864.0 + b) / 9007199254740992.0;
}
```

``mt19937_next`` advances the generator by one step and returns a $32$-bit unsigned integer. It is called twice here; let the generated values be $x$ and $y$ respectively. We right-shift both values and store them in $a$ and $b$, where $a$ keeps the $27$ most significant bits of $x$ and $b$ keeps the $26$ most significant bits of $y$. Finally, we return $\frac{a \cdot 2^{26} + b}{2^{53}}$ as our generated real number.

Thus, multiplying each uniform value from earlier by $2^{53}$ and rounding to the nearest integer more or less lets us recover the values of $a$ and $b$. Due to precision issues, though, it's best to err on the side of caution and drop the trailing bits of $b$. For what it's worth, keeping only the $13$ most significant bits of $b$ is enough to recover one possible initial state of the Mersenne Twister.

The standard Mersenne-Twister-cracking exercise requires $624$ *complete* values, but solving it for truncated values isn't too hard either if you use an SMT solver like ``z3``. You can yoink an implementation such as [this one](https://github.com/icemonster/symbolic_mersenne_cracker/), and $10^5$ values is more than enough for state recovery.

Once the PRNG has been cracked, something like this should reproduce the text file exactly (at least on SciPy 1.17 or older):

```python
import numpy as np
from scipy.stats import kstwobign
rng = np.random.RandomState()
rng.set_state(YOUR_STATE_HERE)
a = [kstwobign.ppf(rng.random()) for _ in range(10 ** 5)]
np.savetxt("kolmogorov.txt", a)
```

Unfortunately, DMOJ doesn't have SciPy or NumPy! We are *still* not done.

It's time for more archaeology. SciPy further defers the implementation of ``kstwobign.ppf`` to [xsf](https://github.com/scipy/xsf), which in turn uses code from the Cephes Mathematical Library. Its implementation in ``_kolmogi``, along with the relevant helper functions, can be found [here](https://github.com/scipy/xsf/blob/v0.2.2/include/xsf/cephes/kolmogorov.h#L70-L337). So the next step is to just translate all that nonsense into our language of choice.

Let's stick with Python. To output the random variates, we would do something like this:

```python
for _ in range(10 ** 5):
    p = rng.random()
    x = _kolmogi(1 - p, p)
    print("%.18e" % x)
```

*Unfortunately*, it is inevitable that some values of $x$ will be off by the tiniest amount, meaning their string-formatted counterparts won't match the text file exactly. My implementation gets $94\,381$ of the $10^5$ lines exactly right. Close, but no cigar.

We are almost there though. One final observation is needed: when $x$ is generated, it can be seen (at least for my approach) that one of the $9$ values in

$$
[x - 2^{-51}, x - 2^{-52}, x - 2^{-53}, x - 2^{-54}, x, x + 2^{-54}, x + 2^{-53}, x + 2^{-52}, x + 2^{-51}]
$$

matches the corresponding line exactly. We can thus hard-code a string of $10^5$ digits ranging from $0$ to $8$ and compress it with something like ``zlib``. When the program runs, each generated value is adjusted according to our decompressed string. We are truly done now!

## Development

This was by far the most technically involved problem in the entire set. The idea came about by pushing the concept of [Kolmogorov complexity](https://en.wikipedia.org/wiki/Kolmogorov_complexity) to its logical extreme. Honestly, I'm just relieved it all worked out in the end.