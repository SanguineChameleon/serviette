# T -- Time Traveler

## Statement

??? Statement

    ```
    Hello hello. This is Leo from the future speaking.

    Well, like a week into the future.

    I come bearing good and bad news.

    Good news: the contest was a huge success! Thank you all for participating :D

    Bad news: this problem was too hard.

    No team managed to score anything. Not even a single point.

    So that's why I'm here.

    To fix things once and for all.

    I've left a secret message somewhere on my website.

    Find it first, and then we'll talk.

    See you on the other side.

    - Leo
    ```

## Overview

<style>
.md-typeset table:not([class]):not(:has(th:not(:empty))) thead {
  display: none;
}
.md-typeset table:not([class]):not(:has(th:not(:empty))) tbody tr:first-child td {
  border-top: none;
}
</style>

The first of many, *many* steps is to find the hidden message on my blog, ``sanguinecha.me``. The natural thing to try is to view the source code on various pages in search of clues. Sure enough, my most recent [post](https://sanguinecha.me/ecph-3) (as of the time of this contest) contains this HTML comment:

```html
<!--------------------------------------*
| Woops. If you want to get the message |
| out, you'll have to dig deeper, I     |
| guess...                              |
|                                       |
| - Leo                                 |
*--------------------------------------->
```

Dig deeper, eh?

Since my blog is hosted on GitHub Pages, it has a publicly available [GitHub repository](https://github.com/SanguineChameleon/sanguinechameleon.github.io/commits/main/), which means you can inspect its commit history. Indeed, not far along, there's a [comment](https://github.com/SanguineChameleon/sanguinechameleon.github.io/commit/b56e24f79345ace8de394a94a77d858c9f2e395e#commitcomment-212208879) encouraging you to *"Keep going"*.

There was something fishy going on back in May 2026. [``f169ef6``](https://github.com/SanguineChameleon/sanguinechameleon.github.io/commit/f169ef63ab5a6c0e728bbfcc63ac420a3b544edd) (*"Totally unsuspicious commit"*) modifies the (rather ironic) [404 page](https://sanguinecha.me/404). [``317b91b``](https://github.com/SanguineChameleon/sanguinechameleon.github.io/commit/317b91b2c2974c857d44c7fc5b470d4726cf61da) (*"You didn't see anything"*) reverts those changes and surreptitiously adds a typo, which is then immediately fixed in the next commit, [``05b626d``](https://github.com/SanguineChameleon/sanguinechameleon.github.io/commit/05b626de5b1421f7e2ad68869faae48cd7c1e255).

In particular, ``f169ef6`` changes the title of the 404 page to ``WOOPS`` and replaces the entire text with an image named ``just-decoys-this-way.jpg``:

[![](leo20t/just-decoys-this-way.jpg){style="width:75%;"}](leo20t/just-decoys-this-way.jpg)

The picture itself is irrelevant (there's even a literal red herring if you look closely), but the names certainly aren't: *"WOOPS"* and *"Just decoys this way"* are both references to [this image](https://i.imgur.com/m9sYK.jpeg) from the first Cicada 3301 puzzle:

![](leo20t/3301.jpg){style="width:60%;"}

As extra confirmation, the HTML comment from earlier echoes 3301's wording (*"Woops"*, *"get the message out"*, *"guess"*), and it's followed by exactly 3301 blank lines in the source code.

The original puzzle required the steganographic tool OutGuess to extract the message, as hinted at by the odd words *"out"* and *"guess"*. Doing the same on the given image reveals the following:

!!! quote "Past Leo"

    ``` { .text .wrap }
    Hi hi, this is Past Leo speaking. Good job making it this far!

    Anyway, I have a real problem right now.

    By design, I had to hide this message (and make the GitHub commits) months in advance.

    Naturally, that means I haven't written the rest of this puzzle.

    In fact, I haven't even written any of the other problems for this contest.

    I don't even know if this contest will be a reality yet!

    Hmm...

    Well, if you're reading this, that means you're either stalking me way too closely (please stop),

    or the contest is actually happening right now! How wonderful.

    But back to the present. Or... well, your past. This is a bit confusing.

    How can I allow myself to postpone writing the rest of this puzzle?

    Maybe I can create a channel of communication between the past and the future.

    Then the rest of this becomes Leo's future problem.

    ...

    Oh! Yes! That gives me an idea!

    Please send an email to leosfutureproblem@gmail.com.

    You'll receive further instructions on how to proceed.

    Now all Future Leo has to do is set up an autoresponder.

    Heh, I'm such a smart cookie.

    - Leo
    ```

Sending an email to the aforementioned address gives this response:

!!! quote "Present Leo"

    Hi hi, this is Leo from the... present. Sorry, even I'm getting confused now.

    I had the rest of this puzzle finished already, but then I bumped into... a certain 13-year-old boy.

    When I told him what I was up to, he got all giddy and excited.

    Naturally, he asked– no, *insisted*– that he write the rest of this puzzle for me instead.

    Well, I did warn him that his standards were probably not as high as mine, but he didn't seem to care.

    I don't really think I can say no to him, so...

    I hope you don't mind the slight derailment?

    [``https://drive.google.com/file/d/1bK1JrP-GwhWPTO8cLJlMVkbkbcwGeI9_/view?usp=sharing``](https://drive.google.com/file/d/1bK1JrP-GwhWPTO8cLJlMVkbkbcwGeI9_/view?usp=sharing)

    – Leo

The Google Drive URL links to an MP3 file:

!!! quote "``mwahahaha.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/see-google-drive-for-original.mp3"></audio>

    *[Zipper sound]*

    **Kid Leo** *(distorted)*

    Well, well, well... it looks like you've fallen into my trap.

    You see, while your timeline's "Adult Leo" was frolicking through time and space, he accidentally stumbled into *my* timeline.

    I have him exactly where I want him to be: trapped in a cellar 10 feet underground, forced to do nothing but solve puzzles for the rest of eternity.

    Who does he think he is, anyway? Asking you to join his silly little contest?

    I may be 7 years younger than him, but *I* will always be more creative than him. Smarter than him.

    I am the one and only Leo! The Master of Enigmas! Mwahahaha-

    *[Knock knock knock]*

    **Adult Leo** *(muffled)*

    Yo are you still recording? I kinda need my laptop right now-

    **Kid Leo**

    S-sorry! I'm almost done! Just 2 more minutes!

...You try voice-acting your younger self.

Anyway, for such a short audio clip, this file seems awfully big. Upon further inspection, it turns out that there's a giant ZIP file tacked onto the end of the original MP3 file. This explains why Google Drive's interface has trouble inferring the actual length of the audio, and it's also why there's a zipper sound at the start. You can simply change the file extension from ``.mp3`` to ``.zip``, open it with WinRAR or 7-Zip, and poof, there it is.

Inside the ZIP is yet another ZIP file, ``01.zip``, along with the following message:

!!! quote "``README.txt``"

    ``` { .text .wrap }
    Hello, dear contestant.

    Congratulations on making it this far.

    As a reward, you may claim your first 40 points on this problem with this flag...

    leo{M4st3r_0f_En1gm4s}

    But the journey is not over yet. There is much more to do.

    Along with this README file, you should also see a ZIP file, 01.zip. This is Level 01.

    Inside 01.zip are two files. One is another ZIP file, 02.zip, which is password-protected.

    The other conceals a code that you must determine. That code is the password for 02.zip.

    Once you unlock 02.zip, you move on to Level 02.

    Same thing for 02.zip: one file concealing a code, and the ZIP file for the next level.

    In total, there are 29 levels.

    All codes consist of exactly 29 lowercase English letters. They may not necessarily form coherent English.

    Each solved level is worth 2 points. To claim them, submit a flag using the usual leo{...} format.

    So if the code for Level 01 is abcdefghijklmnopqrstuvwxyzabc, then you can submit leo{abcdefghijklmnopqrstuvwxyzabc}.

    Because I'm feeling nice, points are accumulated automatically:

    If you submit the correct code to Level 11, you will receive 40 + 2 * 11 = 62 points,

    regardless of whether you submitted any of the previous flags.

    After completing Level 29, you will find one final flag, which is worth 2 points.

    The math checks out, of course. 40 + 29 * 2 + 2 = 100.

    Okay, that's all I have to say for now.

    Good luck...

    - Leo, Master of Enigmas



    UPDATE: Adult Leo just told me that solving for 29-character-long gibberish is "tedious" and "bad puzzle design".

    So, he's making me clarify that brute-forcing the last few missing characters of a code is... allowed. I guess.

    He's also making me include the SHA-256 checksums of all 29 codes.

    Ugh. Whatever.

    I can't believe I'm gonna grow up to be him.

    01. a6b701099935dbc20e8130b75744d1960a2fec5816d8c7bd217e64c7bd095fc8
    02. 574e21adadc4276df35df5dbe3083c780b529abd96f93b5b1bd109676307f970
    03. bcc8a29bb627fc4940ed6b7cfea6add42264eb73ed42cec53d91e6162da4fa7e
    04. e471a83125aed8cbe67e4b3414b2509c81890e635d777f59ad4a62385dd8ed51
    05. 912c21d8fd992bd645c35d84d7a2264e4f61a519d348bf37af3add0459fe9345
    06. f4f4633888efa303659b47503e014b78c0e4d96bbe76571753645d72b52a538e
    07. a90ab1a85617a82526eb65df3f70cd087344ae053cbcc813bfd8ba8136f45e7b
    08. 295b9b58661777b318b6c8d1b788dfd5e14fd4d397f8b29efd154c628543020e
    09. 0a2aa10ae23bfacf60f8f38b80473d3f230d7da0264dc6e7818342ec3e9465af
    10. 24a09e6c3f0a8829de0aaf3c994ced2fdc343437ddcd1d80240ee8e26bf61383
    11. dc739b872e71907249f8f463efa91d22d8e362c465fb8eab5847e6476bfb8d9e
    12. 1fd96e848af85d1a64bfb2b1e67c13c7e4fecdab8a3499fca4f0d20913fe5786
    13. 25763fc1c45eedb46429f7402d7b10d65be479604a268bbfc5bbdd6a81433f05
    14. 6fd8df60978dc80116914b0874fb1e96eef4532bee77e44c5ee2688530d7fc15
    15. ac963cd99840ea8e841a8bf36f9254c2130ebbceed2d4eb53a87553bb9eec38d
    16. 09023167f12fc1b46af3675b109860617e1153e40afa4b2d0367731d92f44c8d
    17. fc6e9a44f1baf2d7fdf813a056dc757e64b2d22ab7c758c30bbddc1dbbfbc721
    18. 46ab9b01e5a3510826d203d011bc7eb64a051ce9e42974b7bbcea7e2e72c1ca3
    19. 82d1737538ff0799483da44adf9b37226f11e2f9c19275f7de30b47209587c5c
    20. ea8e84f37a02225b595b38e65c6abb51cd585a6df8c3cae7f7bd1702ced67508
    21. 07fbb31431ff56ffdd3c06cd446686a0e6f4110baac198f14f7c40f38372f181
    22. ed6bf4522260f9fc7cf53d485f18d3aa74e21c9eb20bc605253a83f9c881c936
    23. 34f92c41754b9b67ca9a9030d679c5e88a052313caf3251a362477a27e2b0e99
    24. 2c562f98b2296125594cad723e5adeeafd772a6a9b08b0ae025a1fe4eb6b8e2d
    25. 64d82643dffb8ac9ef20fc40d1c00f30392a28def7562ea22499f844af95f906
    26. bb97cda08fd4c453b3c9a121cd7d15a5f9f1629295e243d3e55af1c6ea3007db
    27. 3b867dd76b1c5397d6e94892725015523ca6bcd6303e1c56f14bc5cb734fe9cc
    28. 685490468fa71f0dac561c4b6b818fe680a28880fb7384182550f24b64ceb16d
    29. 4efe1d7612a36360c90769e508282327874cab8229e013f0d11df3545c7814ff
    ```

Fasten your seatbelts. The fun is just about to begin.

??? example "Level 01 - ``spooky_sam.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/spooky_sam.mp3"></audio>

    ??? success "Solution"

        Reverse the audio and listen to what [SAM](https://discordier.github.io/sam/) has to say:

        <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/spooky_sam_reversed.mp3"></audio>

        !!! quote "SAM"

            Zulu. Uniform. Yankee. Romeo. Alfa. Yankee. Oscar. November. Oscar. Mike. India. Oscar. Romeo. Echo. Tango. Hotel. Romeo. Alfa. Romeo. Juliett. India. Charlie. Delta. Zulu. Delta. Alfa. Romeo. X-Ray. Victor.

        These words come from the [NATO phonetic alphabet](https://en.wikipedia.org/wiki/NATO_phonetic_alphabet). Taking the corresponding letter of each word gives the code:

        ```
        zuyrayonomiorethrarjicdzdarxv
        ```

??? example "Level 02 - ``printer_jam.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/printer_jam.mp3"></audio>

    ??? success "Solution"

        This is [Morse code](https://en.wikipedia.org/wiki/Morse_code), but sped way up. Here it is at $1/4$ speed:

        <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/printer_jam_slowed.mp3"></audio>

        ``` { .text .wrap }
        -- -.- ... .. .--. .-. --. --- .... -- --- -- .. .-.. ...- -..- -.. .-. ..- ... .... . -..- .... .- .... .- -.-- --
        ```

        Decoding the Morse gives the code:

        ```
        mksiprgohmomilvxdrushexhahaym
        ```

??? example "Level 03 - ``tqbfjotld.jpg``"

    [![](leo20t/tqbfjotld.jpg){style="width:50%;"}](leo20t/tqbfjotld.jpg)

    ??? success "Solution"

        ``tqbfjotld`` are the initial letters of the classic pangram "The quick brown fox jumps over the lazy dog".

        This is a book cipher. For each tuple $(x, y)$, take the $y$-th letter of the $x$-th word.

        |   |   |   |   |   |
        |:-:|:-:|:-:|:-:|:-:|
        | $(2, 5)$ quic<ins>k</ins> | $(6, 1)$ <ins>o</ins>ver | $(1, 2)$ t<ins>h</ins>e | $(5, 4)$ jum<ins>p</ins>s | $(6, 4)$ ove<ins>r</ins> |
        | $(5, 2)$ j<ins>u</ins>mps | $(6, 2)$ o<ins>v</ins>er | $(6, 2)$ o<ins>v</ins>er | $(1, 2)$ t<ins>h</ins>e | $(1, 3)$ th<ins>e</ins> |
        | $(1, 3)$ th<ins>e</ins> | $(8, 2)$ l<ins>a</ins>zy | $(6, 4)$ ove<ins>r</ins> | $(3, 5)$ brow<ins>n</ins> | $(3, 4)$ bro<ins>w</ins>n |
        | $(1, 3)$ th<ins>e</ins> | $(9, 1)$ <ins>d</ins>og | $(2, 3)$ qu<ins>i</ins>ck | $(2, 3)$ qu<ins>i</ins>ck | $(3, 5)$ brow<ins>n</ins> |
        | $(8, 1)$ <ins>l</ins>azy | $(1, 1)$ <ins>t</ins>he | $(6, 2)$ o<ins>v</ins>er | $(8, 1)$ <ins>l</ins>azy | $(1, 1)$ <ins>t</ins>he |
        | $(3, 5)$ brow<ins>n</ins> | $(2, 5)$ quic<ins>k</ins> | $(2, 3)$ qu<ins>i</ins>ck | $(4, 3)$ fo<ins>x</ins> |  |

        ```
        kohpruvvheearnwediinltvltnkix
        ```

??? example "Level 04 - ``black_screen_of_death.png``"

    [![](leo20t/black_screen_of_death.png){style="width:50%;"}](leo20t/black_screen_of_death.png)

    ??? success "Solution"

        Use any image editing software to crank up the brightness and contrast:

        [![](leo20t/black_screen_of_death_brightened.png){style="width:50%;"}](leo20t/black_screen_of_death_brightened.png)

        ```
        fmptmayecahoeosjdcarlekfomita
        ```

??? example "Level 05 - ``Dont_Tell_My_Friends.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/Dont_Tell_My_Friends.mp3"></audio>

    ??? success "Solution"

        The capital letters of ``Dont_Tell_My_Friends`` spell out [DTMF](https://en.wikipedia.org/wiki/DTMF_signaling). Decoding the DTMF tones gives the following digits:

        ```
        1503252213211518201610120325021718160401031115051912212021
        ```

        The digits can then be paired up and decoded using A1Z26:

        ```
        15 03 25 22 13 21 15 18 20 16 10 12 03 25 02 17 18 16 04 01 03 11 15 05 19 12 21 20 21
         o  c  y  v  m  u  o  r  t  p  j  l  c  y  b  q  r  p  d  a  c  k  o  e  s  l  u  t  u
        ```

        ```
        ocyvmuortpjlcybqrpdackoeslutu
        ```

??? example "Level 06 - ``scrambled.jpg``"

    [![](leo20t/scrambled.jpg){style="width:60%;"}](leo20t/scrambled.jpg)

    ??? success "Solution"

        Just solve the jigsaw puzzle. You can of course use code for this, but I can attest that it's doable by hand.

        [![](leo20t/unscrambled.jpg){style="width:60%;"}](leo20t/unscrambled.jpg)

        ```
        hthreennhoevpgvsldgremcberzea
        ```

??? example "Level 07 - ``martin.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/martin.mp3"></audio>

    ??? success "Solution"

        This is an [SSTV](https://en.wikipedia.org/wiki/Slow-scan_television) [signal](https://sanguinecha.me/signal). Decode it using Martin 1 mode:

        [![](leo20t/martin_decoded.jpg){style="width:50%;"}](leo20t/martin_decoded.jpg)

        ```
        kgqdwbjrvoeuqnuitfaoorsgytjnx
        ```

??? example "Level 08 - ``magic.png``"

    [![](leo20t/magic.png){style="width:80%;"}](leo20t/magic.png)

    ??? success "Solution"

        This is an [autostereogram](https://en.wikipedia.org/wiki/Autostereogram), or magic eye. No need to hurt your eyes over this; there are plenty of [online solvers](https://magiceye.ecksdee.co.uk/):

        [![](leo20t/magic_solved.png){style="width:80%;"}](leo20t/magic_solved.png)

        ```
        mgolfhotcexeluqndxgxerscorewh
        ```

??? example "Level 09 - ``ghostly.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/ghostly.mp3"></audio>

    ??? success "Solution"

        Inspect the audio's [spectrogram](https://en.wikipedia.org/wiki/Spectrogram):

        [![](leo20t/ghostly_spectrogram.png){style="width:100%;"}](leo20t/ghostly_spectrogram.png)

        ```
        hgidskvbeyiainxdiasevecabndwh
        ```

??? example "Level 10 - ``sanguine.png``"

    [![](leo20t/sanguine.png){style="width:50%;"}](leo20t/sanguine.png)

    ??? success "Solution"

        Decompose the image into its three color channels and view only the red (``sanguine``) channel. The code is barely visible.

        [![](leo20t/sanguine_red.png){style="width:50%;"}](leo20t/sanguine_red.png)

        ```
        scportelulnfgbndpmceprzscgorp
        ```

??? example "Level 11 - ``chameleon.png``"

    [![](leo20t/chameleon.png){style="width:50%;"}](leo20t/chameleon.png)

    ??? success "Solution"

        This is a graphical representation of the hex dump of a file. The first few pixels on the very top row are ``#FFFFFF``, ``#D8D8D8``, ``#FFFFFF``, and ``#E0E0E0``, and ``FF D8 FF E0`` is a [hex signature](https://en.wikipedia.org/wiki/List_of_file_signatures) for JPEG files.

        Dumping all the raw bytes (excluding the sea of black at the end, ``#000000``) into a file gives the full image:

        [![](leo20t/chameleon_decoded.jpg){style="width:50%;"}](leo20t/chameleon_decoded.jpg)

        ```
        esvnmqnaxevapenhfbobotielzxkt
        ```

??? example "Level 12 - ``see_no_evil.png``"

    [![](leo20t/see_no_evil.png){style="width:30%;"}](leo20t/see_no_evil.png)

    ??? success "Solution"

        This is [Braille](https://en.wikipedia.org/wiki/Braille) (``see_no_evil``). Split the grid into $2 \times 3$ chunks and decode accordingly:
        
        ```
        # .   # #   # .   # .   # .   # .
        # #   . #   . #   # #   . #   . #
        . .   # #   # .   # .   . .   . .
         h     y     o     r     e     e

        # .   # #   # .   # .   # .   # .
        . .   # .   # .   # .   # #   . #
        # #   . .   . .   . .   . .   # #
         u     f     b     b     h     z

        # .   . #   # #   # #   # #   # .
        # .   # #   . #   . .   . #   . #
        . .   # .   # .   # #   . .   . .
         b     t     n     x     d     e

        # #   # .   . #   # #   # .   . #
        # #   # #   # .   . .   . #   # #
        . .   # .   # .   . .   # .   . .
         g     r     s     c     o     j

        # .   # .   # .   # .   # .
        . .   # #   . .   # #   . #
        . .   # .   # #   # .   . .
         a     r     u     r     e
        ```

        ```
        hyoreeufbbhzbtnxdegrscojarure
        ```

??? example "Level 13 - ``hear_no_evil.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/hear_no_evil.mp3"></audio>

    ??? success "Solution"

        This is the opening theme for the anime [*mono*](https://www.youtube.com/watch?v=OssMWb7KIO8). Downmix the audio file from stereo to mono and turn the volume way up:

        <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/hear_no_evil_mono.mp3"></audio>

        It's SAM again!

        !!! quote "SAM"

            Papa. Kilo. Alfa. Papa. Uniform. November. Zulu. Alfa. Whiskey. Uniform. Alfa. Sierra. November. Alfa. India. Foxtrot. Oscar. Kilo. Romeo. Tango. Oscar. Sierra. Charlie. Mike. Zulu. India. Uniform. Bravo. Foxtrot.

        ```
        pkapunzawuasnaifokrtoscmziubf
        ```

??? example "Level 14 - ``speak_no_evil.jpg``"

    [![](leo20t/speak_no_evil.jpg){style="width:80%;"}](leo20t/speak_no_evil.jpg)

    ??? success "Solution"

        This is the [American manual alphabet](https://en.wikipedia.org/wiki/American_manual_alphabet), which is used in American Sign Language.

        ```
        fgvluyzulruplimbaftlhfrreesie
        ```

??? example "Level 15 - ``permute.jpg``"

    [![](leo20t/permute.jpg){style="width:40%;"}](leo20t/permute.jpg)

    ??? success "Solution"

        The image consists of the logo for the [Lexical](https://lexical.dev/) text editor framework, along with this string:

        ```
        ABCDEFVRPoMkTrxWpiYGymzfULcgXdqnwvjuIHQbZNstaSlhJeKO
        ```

        Observe that this is a permutation of the $52$ uppercase and lowercase letters of the English alphabet. In lexicographical order (uppercase letters first), the ($1$-based) rank of this permutation, which can be computed programmatically, is:

        $$
        1824161815011209210319031425040414030205010618190317200621
        $$

        Now pair up the digits and decode using A1Z26:

        ```
        18 24 16 18 15 01 12 09 21 03 19 03 14 25 04 04 14 03 02 05 01 06 18 19 03 17 20 06 21
         r  x  p  r  o  a  l  i  u  c  s  c  n  y  d  d  n  c  b  e  a  f  r  s  c  q  t  f  u
        ```

        ```
        rxproaliucscnyddncbeafrscqtfu
        ```

??? example "Level 16 - ``Lagymanyosi.png``"

    [![](leo20t/Lagymanyosi.png){style="width:50%;"}](leo20t/Lagymanyosi.png)

    ??? success "Solution"

        (FYI, ``Lagymanyosi`` is just where I took this picture. It's not relevant.)

        Each row of the image contains exactly one pure red (``#FF0000``) pixel. Cyclically shift the rows so that the red pixels are aligned in the first column:

        [![](leo20t/Lagymanyosi_aligned.png){style="width:50%;"}](leo20t/Lagymanyosi_aligned.png)

        ```
        orenggjrjulhisaykmlaxenttyumn
        ```

??? example "Level 17 - ``eratosthenes.png``"

    [![](leo20t/eratosthenes.png){style="width:50%;"}](leo20t/eratosthenes.png)

    ??? success "Solution"

        The original image is $500 \times 500$, which means there are $250\,000$ pixels in total. Now consider the primes (``eratosthenes``) below $250\,000$: there are $22\,044$ of them, which is precisely $668 \times 33$.

        Extract the pixels corresponding to prime positions (in reading order, counting from $1$) and arrange them in a $668 \times 33$ image:

        [![](leo20t/eratosthenes_sieved.png){style="width:100%;"}](leo20t/eratosthenes_sieved.png)

        ```
        ietldovgfoarnfmsirelgsrfrasje
        ```

??? example "Level 18 - ``karnaugh.png``"

    [![](leo20t/karnaugh.png){style="width:60%;"}](leo20t/karnaugh.png)

    ??? success "Solution"

        For your reference, the circuit is Pythonically equivalent to:

        ```python
        def karnaugh(in4, in3, in2, in1, in0):
            out4 = (
                (not in4 and not in3 and in1 and not in0) or
                (not in4 and in3 and not in2 and in1 and in0) or
                (in4 and not in2 and in1 and not in0) or
                (in4 and in2 and in1 and in0) or
                (not in3 and not in2 and not in1 and in0) or
                (in3 and in2 and not in1) or
                (in3 and in2 and not in0) or
                (in3 and not in1 and not in0)
            )
            out3 = (
                (not in4 and not in3 and in2 and not in1) or
                (not in4 and not in3 and in2 and in0) or
                (not in4 and in3 and not in2 and in1 and in0) or
                (in4 and in3 and not in1 and in0) or
                (in4 and in3 and in1 and not in0) or
                (in4 and in2 and not in1 and in0) or
                (in4 and in2 and in1 and not in0) or
                (not in3 and not in2 and not in1 and not in0)
            )
            out2 = (
                (not in4 and not in3 and in2) or
                (not in4 and not in3 and in0) or
                (not in4 and in3 and not in2 and not in0) or
                (in4 and in2 and not in1 and not in0) or
                (not in3 and in2 and in0) or
                (not in3 and not in1) or
                (not in2 and not in1 and in0)
            )
            out1 = (
                (not in4 and not in3 and not in1) or
                (not in4 and in3 and in2) or
                (not in4 and in3 and in1 and in0) or
                (in4 and not in3 and not in2) or
                (in4 and not in2 and not in1 and not in0) or
                (not in3 and not in2 and not in0) or
                (in2 and in1 and in0)
            )
            out0 = (
                (not in4 and in3 and not in2 and not in0) or
                (in4 and not in3 and not in1 and not in0) or
                (in4 and in3 and in1) or
                (in4 and not in2 and in0) or
                (in4 and in1 and in0) or
                (not in3 and not in2 and in1 and in0) or
                (in3 and in2 and in0) or
                (in2 and in1 and not in0)
            )
            return out4, out3, out2, out1, out0
        ```

        For each $n$ from $1$ to $29$, convert it to $5$-bit binary and feed them as inputs into the circuit, with $\text{in}_4$ being the most significant bit. Then, interpret the output as a $5$-bit binary number ($\text{out}_4$ is the MSB) and decode using A1Z26:

        | $n$ | $\text{in}_4 \rightarrow \text{in}_0$ | $\text{out}_4 \rightarrow \text{out}_0$ | Value | Letter |
        |:-:|:-:|:-:|:-:|:-:|
        | $1$ | $00001$ | $10110$ | $22$ | ``v`` |
        | $2$ | $00010$ | $10010$ | $18$ | ``r`` |
        | $3$ | $00011$ | $00101$ | $5$ | ``e`` |
        | $4$ | $00100$ | $01110$ | $14$ | ``n`` |
        | $5$ | $00101$ | $01110$ | $14$ | ``n`` |
        | $6$ | $00110$ | $10101$ | $21$ | ``u`` |
        | $7$ | $00111$ | $01110$ | $14$ | ``n`` |
        | $8$ | $01000$ | $10101$ | $21$ | ``u`` |
        | $9$ | $01001$ | $00100$ | $4$ | ``d`` |
        | $10$ | $01010$ | $00101$ | $5$ | ``e`` |
        | $11$ | $01011$ | $11010$ | $26$ | ``z`` |
        | $12$ | $01100$ | $10010$ | $18$ | ``r`` |
        | $13$ | $01101$ | $10011$ | $19$ | ``s`` |
        | $14$ | $01110$ | $10011$ | $19$ | ``s`` |
        | $15$ | $01111$ | $00011$ | $3$ | ``c`` |
        | $16$ | $10000$ | $01111$ | $15$ | ``o`` |
        | $17$ | $10001$ | $10111$ | $23$ | ``w`` |
        | $18$ | $10010$ | $10010$ | $18$ | ``r`` |
        | $19$ | $10011$ | $00011$ | $3$ | ``c`` |
        | $20$ | $10100$ | $00101$ | $5$ | ``e`` |
        | $21$ | $10101$ | $01100$ | $12$ | ``l`` |
        | $22$ | $10110$ | $01001$ | $9$ | ``i`` |
        | $23$ | $10111$ | $10111$ | $23$ | ``w`` |
        | $24$ | $11000$ | $10010$ | $18$ | ``r`` |
        | $25$ | $11001$ | $01101$ | $13$ | ``m`` |
        | $26$ | $11010$ | $11001$ | $25$ | ``y`` |
        | $27$ | $11011$ | $00001$ | $1$ | ``a`` |
        | $28$ | $11100$ | $10100$ | $20$ | ``t`` |
        | $29$ | $11101$ | $11001$ | $25$ | ``y`` |

        ```
        vrennunudezrsscowrceliwrmyaty
        ```

??? example "Level 19 - ``marine1.jpg``"

    [![](leo20t/marine1.jpg){style="width:80%;"}](leo20t/marine1.jpg)

    ??? success "Solution"

        These are [international maritime signal flags](https://en.wikipedia.org/wiki/International_maritime_signal_flags).

        ```
        ohlroenesevybeknundeoqearscmf
        ```

??? example "Level 20 - ``marine2.jpg``"

    [![](leo20t/marine2.jpg){style="width:70%;"}](leo20t/marine2.jpg)

    ??? success "Solution"

        These are stylized [semaphore flags](https://en.wikipedia.org/wiki/Flag_semaphore). Each ring has exactly two dots which correspond to the flag positions. The colors are irrelevant and only serve as a visual aid. Letters are read outwards starting from the innermost ring:

        | Ring | Flags | Letter |
        |:-:|:-:|:-:|
        | $1$ | W + NW | ``o`` |
        | $2$ | E + W | ``r`` |
        | $3$ | NE + S | ``e`` |
        | $4$ | E + SW | ``m`` |
        | $5$ | SW + NW | ``i`` |
        | $6$ | NE + NW | ``u`` |
        | $7$ | N + SW | ``k`` |
        | $8$ | NE + S | ``e`` |
        | $9$ | S + W | ``b`` |
        | $10$ | N + E | ``j`` |
        | $11$ | NE + W | ``q`` |
        | $12$ | N + NW | ``t`` |
        | $13$ | E + NW | ``y`` |
        | $14$ | SW + W | ``h`` |
        | $15$ | E + W | ``r`` |
        | $16$ | N + NW | ``t`` |
        | $17$ | NE + S | ``e`` |
        | $18$ | NE + W | ``q`` |
        | $19$ | NE + S | ``e`` |
        | $20$ | NE + SW | ``l`` |
        | $21$ | NE + NW | ``u`` |
        | $22$ | SE + SW | ``n`` |
        | $23$ | N + SE | ``v`` |
        | $24$ | N + S | ``d`` |
        | $25$ | NE + S | ``e`` |
        | $26$ | E + W | ``r`` |
        | $27$ | SE + W | ``s`` |
        | $28$ | N + E | ``j`` |
        | $29$ | SW + W | ``h`` |
        
        ```
        oremiukebjqtyhrteqelunvdersjh
        ```

??? example "Level 21 - ``rules_are_rules.png``"

    [![](leo20t/rules_are_rules.png){style="width:80%;"}](leo20t/rules_are_rules.png)

    ??? success "Solution"

        The image is divided into a $6 \times 5$ grid of tiles. You may notice that some of the tiles resemble the [Rule 110](https://en.wikipedia.org/wiki/Rule_110) cellular automaton, and indeed this level revolves around that family of automata.

        Additionally, the first row of every tile is the same; interpreting it as binary (white is $0$, black is $1$) and decoding it as $8$-bit ASCII gives ``Wolfram``. Thus, the goal is to identify the [Wolfram code](https://en.wikipedia.org/wiki/Wolfram_code) of the various automata on display. There is enough information to uniquely identify each one; pedants can note that the boundary cells' neighbors wrap around like a cylinder.

        Lastly, treat the corresponding Wolfram codes as ASCII codes and convert them to lowercase letters:

        | Tile | Wolfram code | Letter |
        |:-:|:-:|:-:|
        | $1$ | $122$ | ``z`` |
        | $2$ | $99$ | ``c`` |
        | $3$ | $111$ | ``o`` |
        | $4$ | $109$ | ``m`` |
        | $5$ | $114$ | ``r`` |
        | $6$ | $104$ | ``h`` |
        | $7$ | $122$ | ``z`` |
        | $8$ | $101$ | ``e`` |
        | $9$ | $116$ | ``t`` |
        | $10$ | $97$ | ``a`` |
        | $11$ | $121$ | ``y`` |
        | $12$ | $102$ | ``f`` |
        | $13$ | $111$ | ``o`` |
        | $14$ | $97$ | ``a`` |
        | $15$ | $106$ | ``j`` |
        | $16$ | $115$ | ``s`` |
        | $17$ | $120$ | ``x`` |
        | $18$ | $116$ | ``t`` |
        | $19$ | $114$ | ``r`` |
        | $20$ | $111$ | ``o`` |
        | $21$ | $112$ | ``p`` |
        | $22$ | $121$ | ``y`` |
        | $23$ | $103$ | ``g`` |
        | $24$ | $122$ | ``z`` |
        | $25$ | $121$ | ``y`` |
        | $26$ | $116$ | ``t`` |
        | $27$ | $102$ | ``f`` |
        | $28$ | $105$ | ``i`` |
        | $29$ | $110$ | ``n`` |

        ```
        zcomrhzetayfoajsxtropygzytfin
        ```

??? example "Level 22 - ``cry.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/cry.mp3"></audio>

    ??? success "Solution"

        Identify the 29 Pokémon cries in order, then decode the corresponding Pokédex numbers using A1Z26:

        | Cry | Pokémon | Pokédex number | Letter |
        |:-:|:-:|:-:|:-:|
        | $1$ | Charmander | $4$ | ``d`` |
        | $2$ | Blastoise | $9$ | ``i`` |
        | $3$ | Bulbasaur | $1$ | ``a`` |
        | $4$ | Kakuna | $14$ | ``n`` |
        | $5$ | Beedrill | $15$ | ``o`` |
        | $6$ | Fearow | $22$ | ``v`` |
        | $7$ | Charmeleon | $5$ | ``e`` |
        | $8$ | Weedle | $13$ | ``m`` |
        | $9$ | Pidgey | $16$ | ``p`` |
        | $10$ | Wartortle | $8$ | ``h`` |
        | $11$ | Pidgey | $16$ | ``p`` |
        | $12$ | Venusaur | $3$ | ``c`` |
        | $13$ | Ivysaur | $2$ | ``b`` |
        | $14$ | Raichu | $26$ | ``z`` |
        | $15$ | Charmeleon | $5$ | ``e`` |
        | $16$ | Pidgeot | $18$ | ``r`` |
        | $17$ | Blastoise | $9$ | ``i`` |
        | $18$ | Beedrill | $15$ | ``o`` |
        | $19$ | Kakuna | $14$ | ``n`` |
        | $20$ | Metapod | $11$ | ``k`` |
        | $21$ | Bulbasaur | $1$ | ``a`` |
        | $22$ | Charmander | $4$ | ``d`` |
        | $23$ | Blastoise | $9$ | ``i`` |
        | $24$ | Bulbasaur | $1$ | ``a`` |
        | $25$ | Wartortle | $8$ | ``h`` |
        | $26$ | Rattata | $19$ | ``s`` |
        | $27$ | Kakuna | $14$ | ``n`` |
        | $28$ | Raichu | $26$ | ``z`` |
        | $29$ | Pidgeot | $18$ | ``r`` |

        ```
        dianovemphpcbzerionkadiahsnzr
        ```

??? example "Level 23 - ``fmrtlyagvgtdoooajpls.khddpfkl.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/fmrtlyagvgtdoooajpls.khddpfkl.mp3"></audio>

    ??? success "Solution"

        Here's the audio at $1/10$ speed:

        <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/fmrtlyagvgtdoooajpls.khddpfkl_slowed.mp3"></audio>

        This is [Humoresque Op. 101 No. 7](https://en.wikipedia.org/wiki/File:Dvo%C5%99%C3%A1k_-_Humoresque_Op._101_No._7.ogg) by Antonín Dvořák.

        Notice that the file name (without the ``.mp3``) is, suspiciously, exactly 29 characters long. If you press the keys for the file name on a QWERTY keyboard, but with the layout set to Dvorak instead, the letters that actually register would be:

        ```
        umpynfaikiyerrrahlnovtdeelutn
        ```

??? example "Level 24 - ``dash.mp3``"

    <audio controls style="display:block;margin:0 auto;" src="../misc/leo20/leo20t/dash.mp3"></audio>

    ??? success "Solution"

        Identify the 29 Geometry Dash song excerpts in order, then decode the corresponding main level numbers using A1Z26:

        | Excerpt | Level | Level number | Letter |
        |:-:|:-:|:-:|:-:|
        | $1$ | Clubstep | $14$ | ``n`` |
        | $2$ | Dry Out | $4$ | ``d`` |
        | $3$ | Base After Base | $5$ | ``e`` |
        | $4$ | Theory of Everything 2 | $18$ | ``r`` |
        | $5$ | Geometrical Dominator | $19$ | ``s`` |
        | $6$ | Polargeist | $3$ | ``c`` |
        | $7$ | Geometrical Dominator | $19$ | ``s`` |
        | $8$ | Electrodynamix | $15$ | ``o`` |
        | $9$ | Theory of Everything 2 | $18$ | ``r`` |
        | $10$ | Base After Base | $5$ | ``e`` |
        | $11$ | Cycles | $9$ | ``i`` |
        | $12$ | Geometrical Dominator | $19$ | ``s`` |
        | $13$ | Base After Base | $5$ | ``e`` |
        | $14$ | Electrodynamix | $15$ | ``o`` |
        | $15$ | Dash | $22$ | ``v`` |
        | $16$ | Base After Base | $5$ | ``e`` |
        | $17$ | Stereo Madness | $1$ | ``a`` |
        | $18$ | Clubstep | $14$ | ``n`` |
        | $19$ | Electrodynamix | $15$ | ``o`` |
        | $20$ | Time Machine | $8$ | ``h`` |
        | $21$ | Stereo Madness | $1$ | ``a`` |
        | $22$ | Electrodynamix | $15$ | ``o`` |
        | $23$ | Deadlocked | $20$ | ``t`` |
        | $24$ | Base After Base | $5$ | ``e`` |
        | $25$ | Hexagon Force | $16$ | ``p`` |
        | $26$ | Blast Processing | $17$ | ``q`` |
        | $27$ | Can't Let Go | $6$ | ``f`` |
        | $28$ | Theory of Everything | $12$ | ``l`` |
        | $29$ | Dash | $22$ | ``v`` |

        ```
        nderscsoreiseoveanohaotepqflv
        ```

??? example "Level 25 - ``pump.jpg``"

    [![](leo20t/pump.jpg){style="width:30%;"}](leo20t/pump.jpg)

    ??? success "Solution"

        There are 29 (slightly squished) rows of [Pump It Up](leo20g.md) arrows. Within each row's columns, write a $1$ if there's an arrow there, and a $0$ otherwise. Treat the result as $5$-bit binary and decode with A1Z26:

        ```
        X..X. -> 10010 -> 18 -> r
        .X..X -> 01001 ->  9 -> i
        .X... -> 01000 ->  8 -> h
        XX... -> 11000 -> 24 -> x
        X...X -> 10001 -> 17 -> q
        .XXX. -> 01110 -> 14 -> n
        X.X.. -> 10100 -> 20 -> t
        ..X.. -> 00100 ->  4 -> d
        .X..X -> 01001 ->  9 -> i
        .X.X. -> 01010 -> 10 -> j
        ....X -> 00001 ->  1 -> a
        X..XX -> 10011 -> 19 -> s
        .X.X. -> 01010 -> 10 -> j
        .X..X -> 01001 ->  9 -> i
        ..X.X -> 00101 ->  5 -> e
        X..X. -> 10010 -> 18 -> r
        X..X. -> 10010 -> 18 -> r
        ....X -> 00001 ->  1 -> a
        ....X -> 00001 ->  1 -> a
        X.X.X -> 10101 -> 21 -> u
        .X.XX -> 01011 -> 11 -> k
        X.X.X -> 10101 -> 21 -> u
        ..XX. -> 00110 ->  6 -> f
        ..XX. -> 00110 ->  6 -> f
        ..XXX -> 00111 ->  7 -> g
        .XXX. -> 01110 -> 14 -> n
        ..X.. -> 00100 ->  4 -> d
        ..X.X -> 00101 ->  5 -> e
        X..X. -> 10010 -> 18 -> r
        ```

        ```
        rihxqntdijasjierraaukuffgnder
        ```

??? example "Level 26 - ``PARTY.jpg``"

    [![](leo20t/PARTY.jpg){style="width:80%;"}](leo20t/PARTY.jpg)

    ??? success "Solution"

        Each image corresponds to a $5$-letter word. For each $i$ from $1$ to $5$, write a $1$ if the $i$-th letter of that word matches that of ``PARTY``, and $0$ otherwise, à la [Wordle](https://www.nytimes.com/games/wordle/index.html). Treat the result as $5$-bit binary and decode with A1Z26:
        
        | Image | Word | Binary | Value | Letter |
        |:-:|:-:|:-:|:-:|:-:|
        | $1$ | ``CARVE`` | $01100$ | $12$ | ``l`` |
        | $2$ | ``PIETY`` | $10011$ | $19$ | ``s`` |
        | $3$ | ``PERKY`` | $10101$ | $21$ | ``u`` |
        | $4$ | ``HARDY`` | $01101$ | $13$ | ``m`` |
        | $5$ | ``PANSY`` | $11001$ | $25$ | ``y`` |
        | $6$ | ``LEFTY`` | $00011$ | $3$ | ``c`` |
        | $7$ | ``CACTI`` | $01010$ | $10$ | ``j`` |
        | $8$ | ``WARTY`` | $01111$ | $15$ | ``o`` |
        | $9$ | ``SALTY`` | $01011$ | $11$ | ``k`` |
        | $10$ | ``WARTY`` | $01111$ | $15$ | ``o`` |
        | $11$ | ``HONEY`` | $00001$ | $1$ | ``a`` |
        | $12$ | ``PIETY`` | $10011$ | $19$ | ``s`` |
        | $13$ | ``HARDY`` | $01101$ | $13$ | ``m`` |
        | $14$ | ``PESTO`` | $10010$ | $18$ | ``r`` |
        | $15$ | ``DERBY`` | $00101$ | $5$ | ``e`` |
        | $16$ | ``DERBY`` | $00101$ | $5$ | ``e`` |
        | $17$ | ``PULSE`` | $10000$ | $16$ | ``p`` |
        | $18$ | ``HONEY`` | $00001$ | $1$ | ``a`` |
        | $19$ | ``PULSE`` | $10000$ | $16$ | ``p`` |
        | $20$ | ``PULSE`` | $10000$ | $16$ | ``p`` |
        | $21$ | ``HONEY`` | $00001$ | $1$ | ``a`` |
        | $22$ | ``PESTO`` | $10010$ | $18$ | ``r`` |
        | $23$ | ``SALTY`` | $01011$ | $11$ | ``k`` |
        | $24$ | ``WARTY`` | $01111$ | $15$ | ``o`` |
        | $25$ | ``PAUSE`` | $11000$ | $24$ | ``x`` |
        | $26$ | ``EARTH`` | $01110$ | $14$ | ``n`` |
        | $27$ | ``HARDY`` | $01101$ | $13$ | ``m`` |
        | $28$ | ``EARTH`` | $01110$ | $14$ | ``n`` |
        | $29$ | ``HARDY`` | $01101$ | $13$ | ``m`` |

        ```
        lsumycjokoasmreepapparkoxnmnm
        ```

??? example "Level 27 - ``life.png``"

    [![](leo20t/life.png){style="width:50%;"}](leo20t/life.png)

    ??? success "Solution"

        This is [Conway's Game of Life](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life). Alive cells are white, and dead cells are black:

        ```
        #.....#......#.#.#...#...#.#.........
        ..##...#.##..#.#.#....#.....#..#..##.
        .#.##...#.#.##...#.#.#.###.###..##...
        .#####..##.#.#..#..#####.###.#.#.##..
        .......#.......##..#.#.#....#..#..##.
        ..#..#.######.###...#.##....#.##..#..
        #.##.#....#...##.#........#...##..#..
        ..##...###..##..########...####......
        ......##..#........#......#..#.#.##..
        .##.#.##..##.#..##....#..###...#####.
        .#.#.##...##.##.#.##.##..#.##.#..#..#
        ..######.##...##.###.##....#.....#...
        #..#.#.#..............#......#...#...
        #.#..##.###...####.####.##......####.
        .....#...#..##.........###...###.....
        #....##..##...###...##.......##..#..#
        .####.##.......#.#.##..#.#.......##..
        ..##...#.##.##.#.#.#.###.#.#.###.##..
        .....#....####...##..##....####......
        #####...##.#..###.##..#...######.####
        ....#..###....#..###...##.###.#..#...
        ..##....#.....##...........#.##..#.##
        ...........#..##.#.#...#.#..#.##.#...
        #..###.####..#..#.####.#.###.###..###
        #.##..##.##.......#...##..........#..
        ..##.##..##.#....#.#.#.####.#########
        ......#......##...#......##..#.##.#..
        ....###..###.#...#.#...#.##...#.###..
        ...####.##...#.###.#####.##.####.####
        ....#..##..#.#.....#.##....#..#####..
        #....#.....#.#...#...........#.##....
        ```

        Simulating one time step reveals the code:

        ```
        .....................................
        .####..#####.#...#..####.#...#..###..
        .#...#.#.....#...#.#.....#...#.#...#.
        .#...#.#####.#####.#.....#...#.#...#.
        .#...#.#.....#...#.#......#.#..#...#.
        .####..#####.#...#..####...#....###..
        .....................................
        .####..#####.#####.####...###...###..
        .#...#....#..#.....#...#.#...#.#...#.
        .####....#...#####.####..#...#.#...#.
        .#......#....#.....#...#.#..#..#...#.
        .#.....#####.#####.#...#..##.#..###..
        .....................................
        .#...#.####..####...###..#...#.####..
        .#..#..#...#.#...#.#...#.#...#.#...#.
        .###...####..####..#####.#...#.####..
        .#..#..#...#.#...#.#...#..#.#..#...#.
        .#...#.####..#...#.#...#...#...####..
        .....................................
        .#####.#...#..###...###..#.....#####.
        ....#..#..#..#...#.#...#.#.......#...
        ...#...###...#...#.#...#.#.......#...
        ..#....#..#..#...#.#..#..#.......#...
        .#####.#...#..###...##.#.#####.#####.
        .....................................
        .#####..####.#...#.#...#..####.......
        ...#...#.....##..#.##.##....#........
        ...#....###..#.#.#.#.#.#....#........
        ...#.......#.#..##.#...#.#..#........
        ...#...####..#...#.#...#..##.........
        .....................................
        ```

        ```
        dehcvopzerqokbravbzkoqlitsnmj
        ```

??? example "Level 28 - ``chased.jpg``"

    [![](leo20t/chased.jpg){style="width:100%;"}](leo20t/chased.jpg)

    ??? success "Solution"

        Arrange the $52$ cards in a standard deck in [CHaSeD order](https://en.wikipedia.org/wiki/Si_Stebbins_stack), starting with the 6♥. For each card in the image, map its position in CHaSeD order to a letter. Specifically, positions $1$ to $26$ map to the uppercase ``A`` to ``Z``, and positions $27$ to $52$ map to the lowercase ``a`` to ``z``, like so:

        | Position | Card | Letter | Position | Card | Letter |
        |:-:|:-:|:-:|:-:|:-:|:-:|
        | $1$ | 6♥ | ``A`` | $27$ | 6♦ | ``a`` |
        | $2$ | 9♠ | ``B`` | $28$ | 9♣ | ``b`` |
        | $3$ | Q♦ | ``C`` | $29$ | Q♥ | ``c`` |
        | $4$ | 2♣ | ``D`` | $30$ | 2♠ | ``d`` |
        | $5$ | 5♥ | ``E`` | $31$ | 5♦ | ``e`` |
        | $6$ | 8♠ | ``F`` | $32$ | 8♣ | ``f`` |
        | $7$ | J♦ | ``G`` | $33$ | J♥ | ``g`` |
        | $8$ | A♣ | ``H`` | $34$ | A♠ | ``h`` |
        | $9$ | 4♥ | ``I`` | $35$ | 4♦ | ``i`` |
        | $10$ | 7♠ | ``J`` | $36$ | 7♣ | ``j`` |
        | $11$ | 10♦ | ``K`` | $37$ | 10♥ | ``k`` |
        | $12$ | K♣ | ``L`` | $38$ | K♠ | ``l`` |
        | $13$ | 3♥ | ``M`` | $39$ | 3♦ | ``m`` |
        | $14$ | 6♠ | ``N`` | $40$ | 6♣ | ``n`` |
        | $15$ | 9♦ | ``O`` | $41$ | 9♥ | ``o`` |
        | $16$ | Q♣ | ``P`` | $42$ | Q♠ | ``p`` |
        | $17$ | 2♥ | ``Q`` | $43$ | 2♦ | ``q`` |
        | $18$ | 5♠ | ``R`` | $44$ | 5♣ | ``r`` |
        | $19$ | 8♦ | ``S`` | $45$ | 8♥ | ``s`` |
        | $20$ | J♣ | ``T`` | $46$ | J♠ | ``t`` |
        | $21$ | A♥ | ``U`` | $47$ | A♦ | ``u`` |
        | $22$ | 4♠ | ``V`` | $48$ | 4♣ | ``v`` |
        | $23$ | 7♦ | ``W`` | $49$ | 7♥ | ``w`` |
        | $24$ | 10♣ | ``X`` | $50$ | 10♠ | ``x`` |
        | $25$ | K♥ | ``Y`` | $51$ | K♦ | ``y`` |
        | $26$ | 3♠ | ``Z`` | $52$ | 3♣ | ``z`` |

        Here are all the mapped letters:

        ```
        O s c a r A l f a T a n g o H o t
        e l R o m e o E c h o F o x t r o
        t E c h o U n i f o r m M i k e I
        n d i a K i l o W h i s k e y R o
        m e o J u l i e t t E c h o D e l
        t a J u l i e t t R o m e o I n d
        i a T a n g o G o l f H o t e l T
        a n g o W h i s k e y C h a r l i
        e U n i f o r m L i m a R o m e o
        ```

        This is the NATO phonetic alphabet yet again.

        ```
        oathrefeumikwrjedjritghtwculr
        ```

??? example "Level 29 - ``leo_loves_you.jpg``"

    [![](leo20t/leo_loves_you.jpg){style="width:80%;"}](leo20t/leo_loves_you.jpg)

    ??? success "Solution"

        Identify the 29 drawings on my [art page](https://sanguinecha.me/art) in order, then decode the corresponding entry numbers using A1Z26:

        | Drawing | Caption | Entry number | Letter |
        |:-:|:-:|:-:|:-:|
        | $1$ | ``listless`` | $4$ | ``d`` |
        | $2$ | ``i drew this on the bus`` | $7$ | ``g`` |
        | $3$ | ``smile`` | $16$ | ``p`` |
        | $4$ | ``listless`` | $4$ | ``d`` |
        | $5$ | ``and yet you're still here`` | $8$ | ``h`` |
        | $6$ | ``silly boy`` | $9$ | ``i`` |
        | $7$ | ``shrug`` | $2$ | ``b`` |
        | $8$ | ``puppetry`` | $12$ | ``l`` |
        | $9$ | ``hurt`` | $19$ | ``s`` |
        | $10$ | ``GUILLOTINE`` | $25$ | ``y`` |
        | $11$ | ``shrug`` | $2$ | ``b`` |
        | $12$ | ``silly boy`` | $9$ | ``i`` |
        | $13$ | ``you can do it!`` | $24$ | ``x`` |
        | $14$ | ``what are you looking at?`` | $14$ | ``n`` |
        | $15$ | ``bleh`` | $26$ | ``z`` |
        | $16$ | ``listless`` | $4$ | ``d`` |
        | $17$ | ``i drew this on the bus`` | $7$ | ``g`` |
        | $18$ | ``shrug`` | $2$ | ``b`` |
        | $19$ | ``puppetry`` | $12$ | ``l`` |
        | $20$ | ``i'm just not that interested`` | $18$ | ``r`` |
        | $21$ | ``why can't i get it right`` | $6$ | ``f`` |
        | $22$ | ``what is this place?`` | $1$ | ``a`` |
        | $23$ | ``unimpressed`` | $3$ | ``c`` |
        | $24$ | ``i'm so done`` | $20$ | ``t`` |
        | $25$ | ``what are you looking at?`` | $14$ | ``n`` |
        | $26$ | ``waffle`` | $11$ | ``k`` |
        | $27$ | ``whiteboard`` | $5$ | ``e`` |
        | $28$ | ``why can't i get it right`` | $6$ | ``f`` |
        | $29$ | ``i'm so done`` | $20$ | ``t`` |

        ```
        dgpdhiblsybixnzdgblrfactnkeft
        ```

Whew. After all that nonsense, here are the 29 codes in order:

```
zuyrayonomiorethrarjicdzdarxv
mksiprgohmomilvxdrushexhahaym
kohpruvvheearnwediinltvltnkix
fmptmayecahoeosjdcarlekfomita
ocyvmuortpjlcybqrpdackoeslutu
hthreennhoevpgvsldgremcberzea
kgqdwbjrvoeuqnuitfaoorsgytjnx
mgolfhotcexeluqndxgxerscorewh
hgidskvbeyiainxdiasevecabndwh
scportelulnfgbndpmceprzscgorp
esvnmqnaxevapenhfbobotielzxkt
hyoreeufbbhzbtnxdegrscojarure
pkapunzawuasnaifokrtoscmziubf
fgvluyzulruplimbaftlhfrreesie
rxproaliucscnyddncbeafrscqtfu
orenggjrjulhisaykmlaxenttyumn
ietldovgfoarnfmsirelgsrfrasje
vrennunudezrsscowrceliwrmyaty
ohlroenesevybeknundeoqearscmf
oremiukebjqtyhrteqelunvdersjh
zcomrhzetayfoajsxtropygzytfin
dianovemphpcbzerionkadiahsnzr
umpynfaikiyerrrahlnovtdeelutn
nderscsoreiseoveanohaotepqflv
rihxqntdijasjierraaukuffgnder
lsumycjokoasmreepapparkoxnmnm
dehcvopzerqokbravbzkoqlitsnmj
oathrefeumikwrjedjritghtwculr
dgpdhiblsybixnzdgblrfactnkeft
```

The final ZIP contains the following message, along with a QR code:

!!! quote "``README.txt``"

    ``` { .text .wrap }
    Well, well, well. It seems that I have been defeated.

    Fair's fair. You can scan the QR code for the final flag.

    Until we meet again...

    - Leo, Master of Enigmas
    ```

![](leo20t/end.png){style="width:40%;"}

Under *no* circumstances should you scan the QR code. Just don't.

Instead, notice that the QR code is $29 \times 29$, and there are 29 codes, each of length 29.

Hmm...

Overlaying the QR code on top of the 29 codes and keeping only the white pixels gives this:

```
.......nom.oret.r...ic.......
.ksipr.o...mi......s.e.hahay.
.o...u.v.eearn.ed.i..t.l...i.
.m...a.ec.ho.os..carle.f...t.
.c...u.r...l.yb.r..ack.e...t.
.three.n.o.v........em.berze.
.......r.o.u.n.i.f.o.r.......
mgolfhot.e..lu.nd...erscorewh
..i.sk..eyi..n.diaseve...n..h
...o.telu.n....d...e.r.sc.or.
es.......ev..enh..o..t.el...t
h..reeu.......n.de.rsco..r..e
p.ap...a.u..n.ifo.r....mz.u..
...lu.zul.u.lim.a.t.h.r.eesie
r..r.a..u...n..d...e..rsc....
ore...j..ul.i........e.tt.u.n
i.......fo.r..msi.e...r.ras.e
v.e.nun.de.r.sco.r.eli..m.at.
.h.r.e.esev..e.nunde....rsc..
oremi.ke...t.hr.e.e.un.ders..
.co.r..e...fo...xtro.....t.in
dianovem....b.eri.n..dia.s...
.......i...err.ah..o.t.e.lu.n
.dersc.ore.se.ve.n.h.ote...l.
.i...n.di.as.ierr.au.....nder
.s...c.o.....r.epap.ar.o....m
.e...o.zer.o.brav...o.li...m.
.athre.e.mik...e..ri.ght.cu.r
.......l.yb........r.ac..ke.t
```

Reading off the letters and adding appropriate punctuation and spacing reveals one last message from the Master of Enigmas:

!!! quote "Master of Enigmas"

    No more tricks I promise, haha. You've earned it.

    Lima. Echo. Oscar. Left curly bracket. Three. November. Zero. Uniform. Golf. Hotel. Underscore. Whiskey. India. Seven. Hotel. Underscore. Seven. Hotel. Three. Underscore. Papa. Uniform. Zulu. Zulu. Lima. Three. Sierra. Underscore. Juliett. Uniform. Sierra. Seven. Underscore. Lima. Three. Seven. Underscore. Mike. Three. Underscore. Foxtrot. India. November. India. Sierra. Hotel. Underscore. Seven. Hotel. India. Sierra. Underscore. Papa. Romeo. Zero. Bravo. Lima. Three. Mike. Right curly bracket.

Decoding the NATO words (which you must be so done with by now) gives the final flag:

```
leo{3n0ugh_wi7h_7h3_puzzl3s_jus7_l37_m3_finish_7his_pr0bl3m}
```

## Development

This was originally problem R and hardly had anything to do with time travel. In fact, I only started leaning much more into this theme and the nostalgia it'd bring about (for certain audiences, at least) as the overall structure and prose were fleshed out.

There are far too many influences to list here, but off the top of my head: Cicada 3301, Do Not Believe His Lies, op011, The Theorist Gateway... All are unfortunately defunct now, and so too is the direct inspiration for this problem: I once hosted an ARG that also involved a layered ZIP, but with 100 levels instead of a mere 29. The original files are long gone, so I hope this is a decent facsimile of it, with some higher-quality flourishes now that I'm no longer, well, thirteen.

I knew from the start that this was gonna be The Long One™. Usually, with these sequential riddle trails, the levels get progressively harder. However, this was meant for a timed environment, so puzzle fatigue would very much be a real issue. So I made sure to include a handful of giveaway levels along the way while still raising the overall difficulty.

I don't say this as often anymore, but Time Traveler truly is dedicated to Kid Leo.