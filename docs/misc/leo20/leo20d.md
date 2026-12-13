# D -- Decrypt Them

## Statement

??? Statement

    There are $345$* extracts [here](leo20d/decrypt-them.txt). They've been Base64'd after being encrypted.

    Decrypt them.

    To help you get started, the key used for extract $80$ is ``c3RpY2t5IG4=``.

    <hr style="width:10%; margin-top:0; margin-bottom:0;">
    <small>*FYI, there should be more now, but I don't wanna rewrite this problem >_< </small>

    #### Input Specification

    There is no input for this problem.

    #### Output Specification

    Output $345$ lines, one for each extract in order. Each line should contain the Base64'd key used to encrypt that extract.

    You may use placeholders if needed, but to avoid unexpected scores, please ensure that the final output contains exactly $345$ non-empty lines.

    #### Scoring

    Let $L$ be the number of correct lines in your output. You will receive $100 \cdot \frac{L}{345}$ points.

## Overview

The statement's wording is a reference to [Challenge 6](https://cryptopals.com/sets/1/challenges/6) of The Cryptopals Crypto Challenges:

!!! quote "Challenge 6"

    *There's a file here. It's been base64'd after being encrypted with repeating-key XOR.*

    *Decrypt it.*

In the challenge, you are given a file which has been encrypted with repeating-key XOR. Same deal for this problem: each extract has been encrypted with its own repeating key.

Let's try decrypting extract $80$ with the given key:

??? example "Extract 80"
    ``` { .text .wrap }
    Trichomorpha gracilis is a species of millipede in the Chelodesmidae family that can be found in San Vito, Costa Rica, where it was initially discovered on either 17 or 18 of April 1972.


    == Description ==
    The largest male specimen is 20 mm (0.79 in) long and 2 mm (0.079 in) wide, while the largest female specimen is 19 mm (0.75 in) in length and 2.5 mm (0.098 in) wide. The males are flatter than the females, and possess a smooth, shining dorsum. The species are colored  chestnut-brown, except for appendages and keels. A strong vertexial sulcus is located on the back of the head, next to the antennae.


    === Segment and setae description ===
    Their first segment has a strong rim, which is fine across the front and raised on the sides. The lateral margin is smooth and has setae in front of its posterior angle, surfacing strongly with transverse convex. Fur is present on metazonites segments 5–15 and sometimes 16. Segments 1–5 have a posterior margin which is triarcuate between angles, and therefore is almost straight. Segments 5–16 have a transverse sulcus, which is common among males. The sulcus is rarely present in females.


    == References ==
    ```

Ooh, a random Wikipedia article. Seems like all extracts will be like this.

But why $345$ extracts specifically? Well, that's where things get sneaky: $345$ ~~is~~ was the number of [language editions](https://meta.wikimedia.org/wiki/List_of_Wikipedias) of Wikipedia. Each article was selected from a different language edition. Subdomains are arranged alphabetically, so ``en`` was $80$-th. 

So do we need to do frequency analysis for $300$+ languages? No, that'd be painful, and besides, in UTF-8, a decent number of non-ASCII characters take up more than one byte. Trying to finagle our way around that would be even more painful.

Instead, we'll take inspiration from this [answer](https://crypto.stackexchange.com/a/35355) on Crypto Stack Exchange. First, it shows how to estimate the key length, though for this problem, you can make the most natural assumption that all keys are $8$ bytes long, like the given key.

Next, instead of comparing the ciphertext to a known distribution, we compare the ciphertext to itself: each byte of the key corresponds to a "mini" ciphertext, and we expect their plaintexts to have the same distribution. After this step, for an unknown key $x_1 \ldots x_8$, we will know the "relation" between each pair of key bytes, i.e., the value of $x_i \oplus x_j$ for all $(i, j)$.

Once we've found these relations, we're left with $2^8 = 256$ candidate keys to try, since the value of $x_1$ alone uniquely determines the rest of the key. At this point, you could probably eyeball it. But surely there's more to it?

It turns out that, when all $345$ keys are concatenated together, they form a short little story in English, written by yours truly. Thus, we can choose the candidate key whose frequency distribution resembles that of English the most. Bonus points if you sample your distribution from [my blog](https://github.com/SanguineChameleon/sanguinechameleon.github.io/tree/main/_posts).

My approach (which does everything programmatically with no manual labor) gets $324$ of the $345$ keys correct. Resolving the incorrect ones is left as an exercise for the reader.

Here is the complete story.

??? success "Crypto Pals"
    ``` { .text .wrap }
    On my way to class, I always pass by this massive bulletin board.

    Pretty much every student at this university leaves a note here.

    It's filled with what you'd expect: generic encouragement, overused words of wisdom, all that jazz.

    So yeah, nothing particularly interesting.

    That is, until today. Monday.

    I spot a small note near the bottom left corner.

    Garbled text. Handwritten.

    Of course, they don't call me a crypto nerd for nothing. I immediately recognize it as Base64.

    I take out my phone and start transcribing.

    I hit decode and...

    "If you can read this, you're a nerd."

    Well then.

    There's some space left on the sticky note, so I write my own Base64 message.

    "I guess I'm a nerd then. Hi."

    Tuesday.

    The note was replaced with a new one.

    More Base64. Interesting.

    Another quick transcription later...

    "Nerd."

    Sigh.

    Might as well write a reply.

    "So eloquent with your words, huh?"

    I quickly scribble the encoded text and head off to class.

    Wednesday.

    "Who are you anyway?" the new plaintext read.

    Hmm. Let's have some mischief.

    "I don't think that's any of your business."

    I could get used to this. Heh.

    Thursday.

    "Rude. You come here often?"

    "Evidently."

    Friday.

    "So why don't I ever see anyone here when I show up?"

    "I guess our schedules just don't align. Tough luck."

    Monday.

    "What about the weekend? It's Saturday right now."

    "Well, I've only just read your message today. Monday. So no."

    Tuesday.

    "Lame."

    "Why would I go here if I don't have class?"

    Wednesday.

    "Don't you wanna meet this mysterious stranger?"

    "Depends. You a guy or a girl?"

    Thursday.

    "Male. You?"

    "Also male."

    Friday.

    "Interesting."

    "Indeed."

    Monday.

    "Well, you'll be glad to know this mysterious stranger is very handsome."

    "Okay, but would you call yourself cute?"

    Tuesday.

    "Perhaps."

    "Noted."

    Wednesday.

    "I come here at 8 AM every day, just so you know."

    "Meh, that'd be too easy. Feels anticlimactic."

    Thursday.

    "Nerd. You wanna meet me or no?"

    "Of course. But I like someone who plays hard to get, you know?"

    Friday.

    "Got it. I have an idea."

    "Hit me."

    Monday.

    I hit decode as usual, but it doesn't work. It's just gibberish.

    Huh. That's weird.

    I double-check my transcription. It looks correct.

    Hmm. I should head to class soon. I'm gonna be late.

    At home, I take a closer look at the ciphertext.

    Maybe he used a key to encrypt it? Repeating-key XOR? That's not too obscure.

    Does he expect me to know the key?

    No, that wouldn't really make sense.

    I guess I could try some frequency analysis.

    I write up some code. A few hours pass.

    I press run, and lo and behold, there's the plaintext.

    "Hi hi, my phone number is the key. See you at the campus park tomorrow, 7 PM?"

    Ah.

    He's definitely a keeper.
    ```

## Development

Besides Cryptopals, this problem was also inspired by [Languages](https://ioinformatics.org/files/ioi2010problem4.pdf) from IOI 2010, which was frankly way ahead of its time.

The story is obviously very self-indulgent, and, much like all my [other works](https://archiveofourown.org/users/SanguineChameleon), is probably an allegory for something if you squint hard enough.