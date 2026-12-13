# F -- Fermi's Labors

## Statement

??? Statement

    **Please be mindful of the submission limit for this problem.**

    Here's a list of tasks that I completed over the course of a certain Sunday. Each task has a blank, which I filled in with a single **positive integer**.

    Please provide your best estimate of each blank.

    All tasks were completed in order, and I promise I haven't gamed any of the answers.

    #### Input Specification

    The first and only line contains a single integer between $1$ and $20$.

    #### Output Specification

    Output two **positive integers** $l$ and $r$ ($1 \leq l \leq r \leq 10^9$) — your lower and upper bounds for the corresponding blank.

    #### Scoring

    Your program will be tested once for each blank, from $1$ to $20$ in order.

    Each blank is worth $5$ points, for a maximum of $100$ points.

    For each blank, if the correct answer falls within the interval $[l, r]$ (inclusive), you will receive $5 \cdot \frac{l}{r}$ points. Otherwise, you will receive $0$ points.

    Scientific notation is **not allowed**. Invalid or malformed intervals will automatically receive $0$ points, so please double-check your work!

    #### The Labors

    1. First off, you don't even know what day it is, so let's have you guess that first. I could've just written the current date in ``YYYYMMDD`` format or something, but that'd be boring. My [blog](https://sanguinecha.me/) displays my age to $4$ decimal places, and I will open it now. It says I am currently $19$ point _____ years old. There's no leading zeros, so it's a legit $4$-digit number. I'm not a jerk.
    2. Okay, now let's do something simple: typing speed. I will open [Monkeytype](https://monkeytype.com/) and start a test (default settings) on my laptop. My recorded WPM is _____.
    3. Same Monkeytype test, but on my phone this time (held vertically, of course). My recorded WPM is _____.
    4. While I'm on my phone, let's look at some stats. I will open the Settings app now. There are currently _____ photos on my phone.
    5. Still in the Settings app. There are currently _____ videos on my phone.
    6. More stats incoming. I will open my smartwatch app now. As of this writing, I've used this watch for just over $2.5$ years. My lifetime total number of recorded steps is _____.
    7. But who cares about totals, anyway? What about the maximum? The highest number of steps I took in a single day is _____.
    8. Exiting the smartwatch app now. Back to the home screen. The badge count shown on my Gmail app icon is _____.
    9. On the topic of life admin, I've made a *lot* of slides throughout my time as a teaching assistant so far. I am opening Google Slides on my laptop now. The total number of slides across all presentations (of my own) on my work/school account is _____.
    10. I'm getting bored. Let's play some [Jstris](https://jstris.jezevec10.com/). I will play a single game of $40$-line Sprint. My final time is, rounded down, _____ seconds.
    11. But what about [classic Tetris](https://play.tetris.com/)? I will play a single game starting from Level $1$. My final score is _____.
    12. Whew, my hands are getting tired. I know just the right thing to help me unwind: [Sudoku](https://www.nytimes.com/puzzles/sudoku). I will play today's Easy puzzle now. My final time is _____ seconds.
    13. And just because I'm evil, the top row of the completed Sudoku is _____.
    14. Speaking of daily games, I almost forgot to play today's [Magnitudle](https://magnitudle.com/)! It was what inspired this whole problem in the first place. My score for today is _____ out of $100$.
    15. More thinky stuff coming up. [Project Euler](https://projecteuler.net/) is releasing a new problem today, and I will start solving it as soon as it releases. I assume today's won't be *too* difficult. The time from release until I submit the first accepted answer is, rounded down, _____ minutes.
    16. That wasn't too bad, was it? But that's enough thinky stuff for today. I will put on my watch now and head to the arcade. Then, I will play a single game of Pump It Up. The total score I get across all $3$ songs is _____.
    17. Time for a break. I will log in to my Pump It Up account on my phone. The total play count recorded on my account (on the latest version of Pump It Up, as of this writing) is _____.
    18. Apparently Pump It Up also has coins? Not sure what that's all about. But anyway, my account currently has _____ coins.
    19. Now I will spend the rest of the day frolicking about. Once I get home, I will take off my watch and check my step count. Today, I took _____ steps.
    20. Finally, I have one last trick up my sleeve. The sum of the largest prime factors across **all** $20$ blanks is _____.

    #### Sample Input

    ```
    1
    ```

    #### Sample Output

    ```
    1000 9999
    ```

## Overview

Here are all the answers along with photo evidence.

??? example "Task 1"
    
    I can tell you that these tasks were completed on July 5th, 2026. The answer for this one is $5668$.

    ![](leo20f/task1.png){style="width:80%;"}

??? example "Task 2"

    Are you impressed at all? The answer is $111$.

    ![](leo20f/task2.png){style="width:80%;"}

??? example "Task 3"

    Not as difficult as it sounds. The answer is $95$.

    ![](leo20f/task3.png){style="width:30%;"}

??? example "Tasks 4 and 5"

    I don't *think* this is a ton, right? The answers are $4\,407$ and $957$ respectively.

    ![](leo20f/task4-5.png){style="width:50%;"}

??? example "Tasks 6 and 7"

    The answers are $3\,358\,070$ and $28\,746$ respectively.

    For those who highballed the answer for Task 6, you may have missed one small detail in Task 16: I only put on my watch when I'm outside. Accounting for weekends and summer/winter holidays should give you a closer estimate.

    ![](leo20f/task6-7.png){style="width:30%;"}

??? example "Task 8"

    The answer is $24$.

    inbox zero ftw

    ![](leo20f/task8.png){style="width:50%;"}

??? example "Task 9"

    Another small trick: I only used my work email for Google Slides during one semester.

    Shout-out to that class btw, you guys rock.

    The answer is $1\,520$.

    ![](leo20f/task9.png){style="width:100%;"}

??? example "Task 10"

    Somewhat washed. The answer is $45$.

    ![](leo20f/task10.png){style="width:80%;"}

??? example "Task 11"

    The answer is $314\,686$.

    ![](leo20f/task11.png){style="width:80%;"}

??? example "Tasks 12 and 13"

    The answers are $396$ and $741538296$ respectively.

    Please don't make fun of me. 

    ![](leo20f/task12-13.png){style="width:80%;"}

??? example "Task 14"

    Meh, could've been worse. The answer is $88$.

    ![](leo20f/task14.png){style="width:80%;"}

??? example "Task 15"

    It was [Problem #1005](https://projecteuler.net/problem=1005). Luckily it was an easy one and it didn't eat up the rest of my day.

    The answer is $6$.

    ![](leo20f/task15.png){style="width:80%;"}

??? example "Task 16"

    The answer is $999\,360 + 994\,589 + 974\,174 = 2\,968\,123$.

    ![](leo20f/task16.png){style="width:80%;"}

??? example "Tasks 17 and 18"

    The answers are $274$ and $1\,981$ respectively. This was on the original Phoenix, before Phoenix 2 was released.

    ![](leo20f/task17-18.png){style="width:50%;"}

??? example "Task 19"

    Not too bad, eh? The answer is $8\,235$.

    ![](leo20f/task19.png){style="width:30%;"}

??? example "Task 20"

    Because this task references itself, you essentially have to solve for an unknown.

    There are two possible solutions: $10\,801\,308$ and $10\,802\,948$. Either one would be accepted.

    There's not really a way to estimate this, but you may note that the answer must be between $1$× and $2$× the sum of the largest prime factors of the first $19$ tasks.

## Development

Other than Magnitudle, I was also inspired by a Jane Street [estimathon](https://estimathon.com/) that I participated in. Now, I don't like Jane Street (it's a long story), but I can respect good questions when I see them.

A major drawback of estimathons (IMO) is that if the original answer is already an estimate, then you're basically asked to give an estimate of an estimate, so like, estimate squared. This is not ideal, so I wanted to avoid that completely for this problem.

One of the estimathon questions asked you to give the LCM of `HH`, `MM`, and `SS`, where `HH:MM:SS` was the exact moment the author wrote the question. I found it annoying during the competition itself, but the idea was quite funny, hence Tasks 13 and 20. I definitely didn't want to go overboard with it though. I think the rest of the tasks are fair, at least.

Fun fact: in the original Task 20, I was supposed to revisit my blog and record my age again, but I just forgot about it. This was a better replacement anyway :P


