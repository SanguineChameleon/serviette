# G -- Get Up and Dance

## Statement

??? Statement

    **Please be mindful of the submission limit for this problem.**

    I like rhythm games, especially dancing ones: Pump It Up, Dance Dance Revolution, all that jazz. Unfortunately, step files are a mess.

    Say I wanna play something on StepMania. Then there are like three different formats: ``.sm``, ``.sma``, and ``.ssc`` or whatever. But then Pump It Up has its own thing, ``.ucs``. And guess what? None of these formats are compatible with each other. Are you kidding me?

    This is just unacceptable, so I've been hard at work building the ultimate converter. It takes in a video of you playing the chart and spits out whatever file format you want. Simple.

    I'll need a lot of training data for this to work, though. That's where you come in!

    [Here](leo20g/get-up-and-dance.mp4) is a video of me playing a Pump It Up chart (it's a cute song, I like using it as a warm-up). Your task is to provide the corresponding ``.ucs`` file.

    Shouldn't be too hard, right?

    Some things to note:

    - Sorry about the low-res grayscale footage. Must've been some weird filter on my phone.
    - Sorry I only recorded the dance pad. You'll just have to work with what you have.
    - Sorry about the missing audio too. I guess my phone really is a potato, huh?
    - There are some ghost steps at the beginning, but please don't include those in your ``.ucs`` file.
    - I don't mean to brag, but I got a Perfect Game on the chart.

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output $1578$ lines — the contents of the ``.ucs`` file.

    You may use placeholders if needed, but to avoid unexpected scores, please ensure that the final output contains exactly $1578$ non-empty lines.

    #### Scoring

    Let $L$ be the number of correct lines in your output. You will receive $100 \cdot \frac{L}{1578}$ points.

## Overview

First of all, this is an official chart, so we *should* be able to identify it.

One peculiar thing we (or at least, we rhythm gamers) can notice right away is that the foot movements do *not* line up with the standard $4/4$ time. In fact, this song appears to be in $3/4$ instead. That already cuts the search space way down.

We can then measure the absurdly high BPM using a site like [this](https://www.all8.com/tools/bpm.htm) (just tap along with the video), giving us an estimate of $240$–$250$ BPM. This, along with the fact that the song is *"cute"*, should be enough to identify it as [*Windmill*](https://www.youtube.com/watch?v=8o1iPCvI4VM) by Yak Won. Specifically, this is the S13 chart. You can get further confirmation by overlaying the audio with the footage like [this](leo20g/get-up-and-dance-audio.mp4) and checking the chart gameplay on [YouTube](https://www.youtube.com/watch?v=lov48h4aM8A).

Now for the real challenge (as if that wasn't already hard enough). Pump It Up is not officially available to play on PC (except for Rise, apparently), but there exist fan-made simulators of... dubious legality. Nevertheless, Andamiro has never taken them down, so it should be fine to download them.[^1] I found at least two (very old but reasonably safe) pages that host the chart we are looking for: [here](https://shanered.blogspot.com/2013/05/download-simfiles-pump-it-up-fiesta-2.html), and [here](https://stepf2.blogspot.com/p/descargasdownloads.html) (though that one requires you to download the whole simulator). Either way, you should be able to obtain a file that looks like [this](leo20g/Windmill.sma.txt).

[^1]: This is not legal advice.

Unfortunately, as warned in the statement, this is not a ``.ucs`` file! There's no choice but to fulfill the prophecy: manually convert it to a ``.ucs`` yourself. Even if you do it programmatically, there are still a bunch of inconsistencies that are just worth resolving by hand.

The official ``.ucs`` header for the song (obtainable [here](https://www.pumpproplus.com/song-details-piu.aspx?id=859a7656-4c67-40c9-bf93-27c5e4aaded5)) looks like this:

```
:Format=1
:Mode=Single
:BPM=246
:Delay=750
:Beat=3
:Split=4
```

No idea what ``Format`` is. ``Mode``, ``BPM`` and ``Delay`` should hopefully be self-explanatory.

``Beat`` and ``Split`` are somewhat badly named: for this chart, all they mean is that each *bar* is $3$ beats long, and each *beat* is further subdivided into $4$ *lines* in the ``.ucs`` file. The math checks out: $1578$ lines means a total of $\frac{1578 - 6}{3 \cdot 4} = 131$ bars.

I did most of this by hand (except for the initial finding-and-replacing of characters), so I can confirm that it wasn't *too* painful. You can debug your work on [this page](https://infhyroyage.github.io/PIUUCSMaker/). It's a real lifesaver.

For your reference, the official solution for this problem can be found [here](leo20g/CS162.ucs.txt).

## Development

Andamiro *please* just make your game files open-source I'm begging you