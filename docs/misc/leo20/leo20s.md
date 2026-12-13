# S -- Social Experiment

## Statement

??? Statement

    **Please be mindful of the submission limit for this problem.**

    For this problem **only**, your team may choose to discuss with other teams:

    - You may organize any form of private discussion with other teams.
    - For public discussion, please use the Discord server's ``#social-experiment`` channel.
    - You may lie about anything and everything.
    - You are allowed to keep your secrets.
    - You must **not** let the discussion devolve into any form of trading outside this problem, including (but not limited to) exchanging ideas or answers for other problems.
    - Do **not** blackmail, threaten, or harass other teams. Use common sense.

    That's it. There are no further instructions.

    All the best!

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output the flag as plaintext.

## Overview

At first, you try submitting something arbitrary, maybe ``a``. You get judge feedback that looks like this:

``` { .text .wrap }
834073505dcd36b36eba66ea7ae048ff4f2a3b2e0d4c8d529fbaec711b10071deef782c4a7a5d1353b4f38a393894c557b3b8549c2455d37b726d7a477203e4a30412469c2e1369dd219cf8e7b63754b6cee76b454dd6145bc8891913a6e2530a68fc10da159267e7bdabad3bdb7d576fdc2cddedae12bb30049ac87c6c1797be31
```

Okay, then what about ``b``?

``` { .text .wrap }
834073505dcd36b36eba66ea7ae048ff4f2a3b2e0d4c8d529fbaec711b10071deef782c4a7a5d1353b4f38a393894c557b3b8549c2455d37b726d7a477203e4a30412469c2e1369dd219cf8e7b63754b6cee76b454dd6145bc8891913a6e2530a68fc10da159267e7bdabad3bdb7d576fdc2cddedae12bb30049ac87c6c1797be31
```

Huh, it's the... same string. Maybe ``aa``?

``` { .text .wrap }
834073505dcd36b36eba66ea7ae048ff4f2a3b2e0d4c8d529fbaec711b10071deef782c4a7a5d1353b4f38a393894c557b3b8549c2455d37b726d7a477203e4a30412469c2e1369dd219cf8e7b63754b6cee76b454dd6145bc8891913a6e2530a68fc10da159267e7bdabad3bdb7d576fdc2cddedae12bb30049ac87c6c1797be31
```

Nope.

After some thought, you decide to submit ``a`` again:

``` { .text .wrap }
86b6b446d27d7af6a7a917d516f85699e1b9af2e29d46620693729461d6ac9ff1163892a757cb10fa9e84627f716e2f8ed5eee9732be1b92d169e23c0295d947aaf7cbc001beb0c4c4ae1b2aaa2ae0b36d4dd4b979d73e771bb765ae6591cdc940f61811b841b25bb0c07b8ba80285220df2ab8e3a0f68ac7d550ca25434ce6457c
```

Huh? It's a different string now? What's going on?

Not wanting to waste any more submissions, you decide to ask in ``#social-experiment``. Other teams have also reported seeing the same strings.

It turns out that the judge's feedback does not depend on what you submit. Instead, it is purely time-based: the string refreshes exactly every $10$ minutes.

Okay, that's something at least. But now what?

Eventually, a member of the Discord server pipes up. What if this is [Shamir's secret sharing](https://en.wikipedia.org/wiki/Shamir%27s_secret_sharing) scheme? It makes sense: after all, the statement seems to be pointing in that direction (*"You are allowed to keep your secrets..."*).

Suddenly, the channel goes very, *very* quiet.

A minimum of $30$ shares was required to solve this problem, but with the submission limit of $10$, no team could collect all of them alone. Collaboration was needed.

After enough shares were collected, teams could enter them into [this](https://iancoleman.io/shamir) online implementation of the scheme to recover the flag:

```
leo{Sh4r1ng_is_C4r1ng}
```

## Development

Despite the inherently competitive nature of this event, at the end of the day, I wanted something that would bring people together. Or, at the very least, something that would stir up drama. Who doesn't like drama?

My initial idea was similar to the [Prisoner's dilemma](https://en.wikipedia.org/wiki/Prisoner%27s_dilemma): retrieving a share would itself deduct points from a team. Trying to explain this in the statement was a logistical nightmare, so I ultimately decided to drop it in favor of this far cleaner formulation.

I have no idea whether the parameters I've chosen are fair. If this problem blows up, it's on me.