# L -- Leo Was Here

## Statement

??? Statement

    <div style="display:grid;grid-template-columns:repeat(auto-fit,minmax(14rem,1fr));gap:1rem 2rem;align-items:start" markdown>
    <div markdown>

    I took this photo after a convention. Please answer the following questions:

    1. ($30$ points) At which booth did I make the pin on my bag? There's a bit of ambiguity here, so I will accept one of two booth numbers.
    2. ($30$ points) Nearby, I had the chance to play the demo of a cute visual novel. What is the full name of the pink-haired character? I do not trust him at all.
    3. ($40$ points) What are the coordinates of where I took the photo? Your answer will be accepted if it's within $20$ meters of my answer. I've tried to be as accurate as reasonably possible.

    </div>
    <div markdown>

    [![](leo20l/leo-was-here.jpg){ style="width:100%" }](leo20l/leo-was-here.jpg)

    </div>
    </div>

    #### Input Specification

    The first and only line contains a single integer $t$ ($1 \leq t \leq 3$).

    #### Output Specification

    - If $t = 1$, output a single alphanumeric, case-insensitive string — the booth number.
    - If $t = 2$, output two alphabetic, case-insensitive strings — the character's first and last name.
    - If $t = 3$, output two real numbers — the latitude and longitude of the coordinates.

    #### Sample Input 1

    ```
    1
    ```

    #### Sample Output 1

    ```
    L30
    ```

    #### Sample Input 2

    ```
    2
    ```

    #### Sample Output 2

    ```
    Trevor Rainbolt
    ```

    #### Sample Input 3

    ```
    3
    ```

    #### Sample Output 3

    ```
    37.421542 -122.085589
    ```

## Overview

The natural first step is to identify which convention I went to. I didn't post about it explicitly on my [blog](https://sanguinecha.me/all), but I did upload almost the exact same image to [Instagram](https://www.instagram.com/p/DYHkTKXE9bx/) (which is also available on my [art](https://sanguinecha.me/art#33) page), fittingly captioned ``leo was here``.

The original image helpfully includes a date we can use: ``09-May-2026``. We don't know what country I was in at the time, but we can make an educated guess that I was still in Singapore, since [exams](https://nus.edu.sg/registrar/docs/default-source/calendar/ay2025-2026.pdf) had just ended for me.

What flavor of convention, then? Well, I'm really only publicly known to be into furry-adjacent and anime-adjacent stuff, so it should be one of those. Indeed, a search like ``may 9 2026 anime convention singapore`` brings it up: I was at **Doujin Market 2026**.

Let's now take a look at the [event wayfinder](https://neotokyoproject.com/doujima/wp-content/uploads/2026/04/event_wayfinder_2026.png) (as it's called). We know the answer for question 1 isn't unique (*"There's a bit of ambiguity here..."*) and that the Indie Games Showcase section is right next to the booth (*"Nearby, I had the chance to play..."*), so most likely we're dealing with one of the central exhibits that take up more than one booth number. Among those, there's really only one that sounds like it makes pins, and that is **Arrtx**'s exhibit. Either ``R01`` or ``R02`` would be accepted for question 1.

For question 2, there are only 8 indie game booths to cycle through, or you could just get lucky with a search. The game is [Jest Messters](https://elseth.itch.io/jest-messters) by Papertrail Studios, and the pink-haired character is ``Phoenix Edelnight``.

Question 3 is a classic Rainbolt-esque geolocation. I don't really have any tips for this, but I can assure you that it's possible because I had to redo it myself after I realized my phone's recorded coordinates were way off. The official answer is ``1.293881 103.859311``. You can convince yourself that this is [correct](https://maps.app.goo.gl/TnjYXAN5xFNh4HEJ9).

## Development

The convention wasn't really that great tbh, not to mention the whole controversy surrounding it. I just wanted a nice OSINT puzzle, and I hope I've delivered on that.