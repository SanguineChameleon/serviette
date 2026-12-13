# P -- Please Submit a Prime

## Statement

??? Statement

    A *prime number* (or *prime* for short) is a positive integer greater than $1$ that has no positive divisors other than $1$ and itself.

    Your task is simple: please submit a prime.

    #### Input Specification

    There is no input for this problem.

    #### Scoring

    If your submission is not a prime, you will receive a Wrong Answer verdict and score $0$ points.

    If your submission is a prime, you will receive an Accepted verdict and score $100$ points.

## Overview

Try submitting anything sane at first and you will most likely get a Wrong Answer and judge feedback that looks something like:

```
7964048 is not prime.
```

Try submitting one more time and you might get something like:

```
7964049 is not prime.
```

The odd wording (and lack of *Output Specification*) in the statement helps to demystify all this: you are judged solely on whether or not your *submission ID* is a prime.

So do exactly that: wait until the next submission ID is prime (when you're signed out, the front page of DMOJ shows the total number of submissions), and then submit. Be careful not to race condition yourself with everyone else on DMOJ.

```
7964051 is prime!
```

## Development

The main reason I chose DMOJ over other popular online judges was that it just straight up lets you do stuff like this.