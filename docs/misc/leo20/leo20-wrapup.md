# Wrap-Up

Hello hello, thank you for attending Leo's 20th Birthday Bash and for reading this wrap-up!

Before we get started, let me take a moment to congratulate the wonderful winners:

1. **James wu fan club**: $202\,433.6$ points, USD 512 + USD 64 (first to fully solve T)
2. **conquerors_of_temporary1**: $202\,421.6$ points, USD 256
3. **bzzt, i clue plum**: $202\,416.0$ points, USD 128

It was a very, *very* tight race all the way to the end! Sorry for spiking y'all's blood pressure :smiling_face_with_tear:

## Philosophy

### Motivation

I think *"standing on the shoulders of giants"* would be an accurate (if not overused) sentiment. Puzzle hunts [exist](https://www.puzzles.wiki/wiki/Main_Page). Programming contests [exist](https://en.wikipedia.org/wiki/Competitive_programming). Weird programming contests [exist(ed)](https://ipsc.ksp.sk/). Weird 24-hour team programming contests [exist](https://midnightcodecup.org/) (though they're on the more challenging side).

While originality was certainly something I kept in mind, the most important factor for me was **personality**: I didn't want to make the best problems per se, but to make the problems that only *I* could've [made](https://www.youtube.com/watch?v=BY5e95vSsMM&t=1266s).[^1]

[^1]: Catgirl VTuber is certainly one of the sources of all time, but I do genuinely think about what they said every now and then. 

This is also why everything was solo-run. I recognize that the power of teamwork makes many great things possible, and I am in a handful of such endeavors myself. However, this was (and always has been) a very personal event, and I'm happy to have spent much more time and energy than if I'd run this as a team. Not because I wanted it to be "perfect" (it definitely wasn't lol), but simply because that's what felt right.

### Platform

Choosing which platform to host the contest on was not easy, since it'd determine what would and would not be technically possible within the contest. Of course, a homemade site would've given me the most creative freedom, but I didn't want to put too much on my plate (for now).

Frameworks like [gph-site](https://github.com/galacticpuzzlehunt/gph-site) unfortunately don't support judge servers without a significant rewrite, and [CTFd](https://ctfd.io/) just scares me.[^2] So the least painful option would be to host on a (decently) well-known competitive programming platform.

Ultimately, I chose DMOJ because it was the most flexible in terms of supporting the kinds of wacky problems that would appear in the contest. This wasn't super ideal; there were some logistical issues that made the overall experience a bit jankier than I would've liked, but y'know, limitation breeds innovation.

[^2]: Okay fine, I promise I'll look at it properly some time.

### Format

Again, this was restricted by what platform I used, but I chose what felt best. Binary scoring is stinky and I don't support it,[^3] so partial scoring was a no-brainer. Ideally, I wouldn't have time penalties either, since they would put teams that didn't start on time at a disadvantage, but DMOJ doesn't offer that as an option (at least without making the staff's lives harder than they already are), so that's fine. I trusted that the top 3 scores would be unique anyway.

Ignoring the obvious outlier, all problems were weighted equally at $100$ points. I did (understandably) receive a few complaints about this choice. The truth is, I am very bad at estimating problem difficulty, so I personally think it'd be unfair if the weight distribution was anything but uniform! That being said, I put a bounty on T because I was afraid no team would even touch that problem. In reality, quite a number of teams made solid progress on it, so I'm not sure if this was ever an issue in the first place.

Lastly, some teams said the event was too long, some said it was too short, and some said it was just right. I chose 24 hours because:

1. It'd be long enough that it'd simultaneously destroy everyone's sleep schedule
2. It'd only ruin a weekend's worth of sleep (or the tail end of a work week)
3. I emotionally cannot bring myself to leave the event be and take a nap, so any longer than 24 hours and I would actually die xd

[^3]: Sorry, ICPC kiddies! I used to be one too.

### Accessibility

Let me preface this by saying I really didn't expect this event to reach such a wonderfully wide range of teams from me just asking around and promoting here and there.

That's very cool and all, but it's a double-edged sword. If a solver doesn't possess the (for lack of a better term) [elite ball knowledge](https://en.wiktionary.org/wiki/elite_ball_knowledge) required to solve something, then no matter how long they spend banging their head against the wall, they'll likely never get it, and the whole ordeal is just one frustrating mess.

In all honesty, I made this trade-off on purpose. The problems were biased toward my skill sets, because, well, that's what I'm most familiar with, but also, like I said earlier, I didn't want this to become Generic Puzzle Hunt X or Generic Programming Contest Y or Generic CTF Z or whatever. I am (allegedly) a human being with a variety of interests and niches, but the problem set was never going to be perfectly well-rounded. Sorry if your team was affected by this :pray:

Nevertheless, designing a good challenge is a delicate science: [you are ultimately playing to lose](https://web.mit.edu/dwilson/www/puzzles/puzzlewriting.html). I tried not to make the problems more obtuse than they needed to be. Any unfun experiences you may have had while solving can most likely be attributed to my stupidity rather than malice. 

## Problems

As a reminder, you can find the official solutions for each problem [here](index.md). This section serves as a companion to them with some more tidbits.

### [2006 -- 🥐](leo20mmvi.md) { #2006 }

I don't really think it fulfilled its original purpose of dissuading cheaters (oops), but judging by most people's experience, I think it was definitely a worthwhile addition to the contest.

The rigid requirements as stated gradually fell apart over the 24 hours (as I had anticipated), and there were a lot of issues and loopholes along the way, but it was silly, and that's what really matters. I'd like to see this kind of stunt appear more often in other events.

### [A -- Archive of Our Own](leo20a.md) { #a }

I designed this problem under the naive assumption that I'd have time to kill while hosting. In chess, this is known as a [blunder](https://en.wikipedia.org/wiki/Blunder_(chess)).

Thank you to all the teams that submitted something to this problem (including those that wrote their own!), and sorry if I took a long time to respond!

Fun fact: the *"before the start of the contest"* clause turned out to be very relevant when two completely unrelated teams submitted the *exact* same fic. Gave me an existential crisis. How does that even happen?

### [B -- Bad Matrix!!](leo20b.md) { #b }

Some teams were surprised to find that I originally solved this with a convolutional neural network. I am aware of at least one other team that also did this, so I don't think I'm totally insane in that regard.

**bzzt, i clue plum** asks how exactly I obtained the $48 \times 36$ images. To be honest, I don't remember, and I didn't save the code I used to generate them, but I'm pretty sure I used ``torchvision`` and not PIL, which likely explains any discrepancies you may have noticed.

**phenomist** from **Extolling Chameleon at r/PictureGame** has another neat solution [here](https://phenomist.wordpress.com/2026/12/14/problem-b-on-leos-birthday-bash/).

I promise this will be the last time I make a Bad Apple joke publicly.

### [C -- Crossword](leo20c.md) { #c }

Many teams enjoyed this one. I'm glad y'all liked it :3

A few teams had no idea what was going on, presumably because they thought this was a normal crossword. I should've made the title "Cryptic Crossword", sorry!

### [D -- Decrypt Them](leo20d.md) { #d }

I've since been informed that the extract corresponding to the Kapampangan slot (``pam``) is actually written [in Hebrew](https://pam.wikipedia.org/wiki/Parliament,_1920.) for some reason! That's the beauty of random, unsanitized data.

### [E -- Evaluate This](leo20e.md) { #e }

$0^0 = 1$ btw xd

### [F -- Fermi's Labors](leo20f.md) { #f }

Obviously this was impossible to full-solve, which meant it came down to how well teams could optimize. I expected that this would be somewhat controversial; most of the complaints were about how luck-based it felt.

I intentionally chose a few metrics that only I would know, and perhaps unsurprisingly, this appears to have backfired. I genuinely don't know how to fix this other than making the questions more estimable, but then you'd just be estimating Generic Human H, something something personality, you get the point.

It did not help that the scoring function was (in hindsight) very strict. I tried playing around with other scoring curves, but honestly I didn't have enough data points to make an informed decision. Maybe a relative scoring function would have been better? Or maybe this idea was doomed from the start. Let me know what you think.

### [G -- Get Up and Dance](leo20g.md) { #g }

This was admittedly a vent post disguised as a problem. Sorry if you found this one tedious; this is legitimately what I have to deal with if I want to play custom charts at the arcade :P

### [H -- Hard Problem](leo20h.md) { #h }

I decided to be nice and make the pattern be (somewhat) guessable, though really it's because I couldn't be bothered to design anything more complex than that.

Some lovely notes by **Incompleteusern** from **grabminseq**:

![](leo20-wrapup/grabminseq-h.png){style="width:90%;"}


### [I -- Is It My Birthday?](leo20i.md) { #i }

I saw some teams really struggle with this one, sorry :sob:

I brushed over the "0th birthday" debacle in the official solution, but since so many of y'all are complaining: [Wikipedia](https://en.wikipedia.org/wiki/Birthday) defines a birthday as *"the anniversary of the birth of a person"*, and as far as I can tell, no one ever celebrates the 0th anniversary of anything ever. Cry harder. Or don't. Language is a human construct anyway.

### [J -- Jukebox](leo20j.md) { #j }

According to the feedback, this problem was both the least liked *and* the hardest! I genuinely didn't see that coming.

A few teams raised their concerns about it being locked behind a substantial paywall (FL Studio is pretty pricey), so I'd like to mention that FL Studio does offer a free trial, and I know of some teams that solved it without installing anything. I probably should've made that clearer though.

You'll be glad to know that I'm no longer as interested in producing music (for unrelated reasons, don't worry!), so this will most likely be a one-off.

### [K -- Kolmogorov](leo20k.md) { #k }

This is honestly the only One Weird Trick that I know of, and I wanted to showcase it in its full glory. Congrats if your team managed to solve it, and apologies if your team didn't! I just really like reversing PRNGs.

Some teams were annoyed by the fact that DMOJ didn't have ``numpy`` or ``scipy``, while others liked having to dig through the library implementations. I have no idea how to deal with this.

From **bzzt, i clue plum**: *"seeing the exact distribution on the Kolmogorov-Smirnov test Wikipedia page was such a happy jumpscare"*.

**Nederlandse Informatica Olympiade**'s valiant (but sadly futile) effort to find the One Seed:

![](leo20-wrapup/nio-k.png){style="width:50%;"}

### [L -- Leo Was Here](leo20l.md) { #l }

I probably should've set a submission limit on this one.

### [M -- Monte Carlo](leo20m.md) { #m }

It was really interesting to see so many different approaches! Glad y'all enjoyed it >w<

### [N -- Now I Get to Play](leo20n.md) { #n }

Against my expectations, a lot of teams used a SAT solver instead of finding the original sudoku online. Sorry if your team felt cheated! I hope the SAT encoding made up for it.

From **bzzt, i clue plum**: *"Made the mistake of thinking a well-constrained puzzle could've been made just for this contest..."* Maybe one day I'll be able to set one I actually like. For now, I still suck at constructing logic puzzles :confounded:

### [O -- Online Encyclopedia of Integer Sequences](leo20o.md) { #o }

A few teams have rightfully pointed out that one of the top-scoring teams, **ants 🐜🐜🐜🐜**, had suspiciously solved sequence Q *before* the Kahoot quiz, even though it was *"intentionally designed to be impossible to guess"*.

I happen to be good friends with them, so I'll just leave this here:

![](leo20-wrapup/ants-q.png){style="width:70%;"}

### [P -- Please Submit a Prime](leo20p.md) { #p }

hehe gambling go brrrr

### [Q -- Quiz](leo20q.md) { #q }

Hopefully y'all had fun and weren't too annoyed with the questions! A lot of you also mentioned that only giving points to the top 3 was too harsh, which is totally valid (luckily it didn't affect the prize winners anyway). Honestly, the only reason I decided on it was because I was expecting like 10 teams to join the Kahoot quiz. Thank you all for completely blowing past that! :heart:

Sorry about the technical difficulties for those who participated live! Contrary to popular belief, I am actually computer illiterate AF.

![](leo20-wrapup/discord-q.png){style="width:85%;"}

### [R -- ████████](leo20r.md) { #r }

████, █ ████ ███████ ██'█ ██ █████ ██ ██ █████████ ████ ████. █████████ ██ ███ ███ ███-███████████-███████████ █████ ███ █████████ ████ ████ ███!

<!-- Yeah, I just thought it'd be funny to do something like this. Apologies to all the non-competitive-programming folks who struggled with this one! -->

### [S -- Social Experiment](leo20s.md) { #s }

I ended up having to give everyone two hints during the contest for this one. Admittedly, it wasn't playtested nearly as much as it should've been, sorry :sweat_smile:

I now know that this idea has been done [before](https://puzzles.mit.edu/2025/hunt/puzzles/%F0%9F%93%91%F0%9F%8D%9D), and arguably much better than I did! Regardless, I would rate this experiment a soft success.

### [T -- Time Traveler](leo20t.md) { #t }

``` { .text .wrap }
Hello, dear contestants.

Congratulations to everyone who successfully finished this problem.

Despite my best efforts of making the levels as fiendish as possible, it seems that you truly are expert decoders.

Thank you all, and farewell.

For now...

- Leo, Master of Enigmas



P.S.

Why do Adult Leo's events get so much traction, but mine don't?

It's so unfair. Ugh.
```

## Statistics

- $6\,474\,524.9$ total points were earned across $7\,150$ submissions from $91$ teams.
- $126$ tickets were created, and $182$ CroissantQuest™ photos were approved.

You know, I've always wanted to do one of those cool rank visualization things:

<div id="leo20-ranks" class="leo20-ranks"></div>

<script src="../misc/leo20/leo20-wrapup/ranks.js"></script>

Of the $91$ teams:

- $55\%$ labeled themselves as competitive programming kiddies;
- $25\%$ labeled themselves as CTF kiddies;
- $32\%$ labeled themselves as math olympiad kiddies;
- $25\%$ labeled themselves as puzzle hunt kiddies;
- $43\%$ said they were just here for the lolz.

Lastly, let's look at where teams were from:

--8<-- "docs/misc/leo20/leo20-wrapup/map.html"

Sincere thanks and apologies to everyone in North America! I can't exactly change the time zone I live in, so I hope the contest more than made up for it :P

## Gallery

(sorry if I didn't include your submission, there were just so many to pick from! >\_<)

I got sent a lot of fics for problem A, but one of my favorites is [*16 Days: The 9:02 Train to London*](https://archiveofourown.org/works/87332921). Thank you **Estrogen 2.5** for the delicious food :face_holding_back_tears: 

I did not expect to get fan art mid-contest! (**niekvd** from **Nederlandse Informatica Olympiade**)

![](leo20-wrapup/nio-croissant.jpg){style="width:65%;"}

**fishissushi** from **K-pop Puzzle Hunters** completed CroissantQuest™ on a plane:

![](leo20-wrapup/kph-plane.jpg){style="width:70%;"}

This croissant was brutally attacked (**pantomimic** from **K-pop Puzzle Hunters**):

![](leo20-wrapup/kph-cat.jpg){style="width:70%;"}

**jsannemo** from **Kodsport** baked some delicious Swedish saffron buns:

![](leo20-wrapup/kodsport-saffron.jpg){style="width:70%;"}

**BalintR** ruthlessly "borrowed" a croissant from another team:

![](leo20-wrapup/balintr-croissant.jpg){style="width:70%;"}

You can ``View as PDF`` to copy the statement btw (**Lilypad** from **conquerors_of_temporary1**)

![](leo20-wrapup/lilypad-h.png){style="width:65%;"}

**Nederlandse Informatica Olympiade**'s *"battle gear"*:

![](leo20-wrapup/nio-battle-gear.jpg){style="width:70%;"}

and their *"one last very tired pic"*:

![](leo20-wrapup/nio-group.jpg){style="width:70%;"}

Finally, here's what 1st place (**James wu fan club**) had to say:

![](leo20-wrapup/jwfc-chat.png){style="width:70%;"}

And yes, you should join [LIT](https://lit.lhsmathcs.org/)! (not sponsored)

## Timeline

- **Early May**: initial problem ideas were proposed
- **Late May**: contacted DMOJ staff, they agreed to host the contest
- **Early June** to **Mid-August**: problems gradually uploaded on DMOJ
- **Mid-August**: Discord server was created
- **Mid-August** to **Mid-September**: problems were test-solved
- **Mid-October** to **Early November**: official solutions written
- **Early November** to **Early December**: contest promotion
- **December 10th 2026, 04:40 AM UTC**: I turned 20!
- **December 12th 2026, 01:00 AM UTC**: contest started!
- **December 13th 2026, 01:00 AM UTC**: contest ended!

## Special thanks

Leo's 20th Birthday Bash would not have been possible without these wonderful people:

- The [DMOJ team](https://dmoj.ca/), for their amazing platform that handled the contest effortlessly; 
- [Riolku](https://dmoj.ca/user/Riolku), for being my main point of contact with DMOJ and for putting up with my nonsense;
- The testers ([dnialh_](https://dmoj.ca/user/dnialh_), [Sucram314](https://dmoj.ca/user/Sucram314), [ncyj](https://x.com/emivlpx)), for being the first people to be subject to the horrors;
- [quantum](https://dmoj.ca/user/quantum) and [BalintR](https://dmoj.ca/user/BalintR), for being the absolute GOATs and helping with raising the submission limit and preventing the contest from blowing up;
- [Puzzle Hunt Calendar](https://puzzlehuntcalendar.com/), [Puzzlehunt World](http://discord.gg/cH8SxxVV8f), [CTFtime](https://ctftime.org/), [csrelatedcompetitions](https://www.instagram.com/csrelatedcompetitions/), the [IOI Discord](https://discord.com/invite/agVcNtjYTu), the [OCPC Discord](https://discord.com/invite/yEWjcPs5qZ), and the [Project Euler Discord](https://discord.gg/ZyeyhAMwCn), for letting me promote my event!

Last but not least, thank **^^YOU^^** for joining Leo's 20th Birthday Bash! Y'all have added a dash of excitement and hope to my life, and I can't wait to show everyone what else I have in store :heart:

That's all for now. Cheers :3

*-- Leo*