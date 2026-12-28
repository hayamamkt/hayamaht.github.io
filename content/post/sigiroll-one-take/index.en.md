+++
title = 'Dev Log: The Tutorial in One Take'
description = 'Following a script I wrote myself, Lessons 1–8 of the tutorial are now one continuous run, from the first slash all the way to the goblin. Then I played it on my iPhone, hit stutter after stutter, and hunted them down: dice thrown right onto the screen, dialogue moved to the bottom, and a close-up of the fairy when she talks.'
slug = 'sigiroll-one-take'
date = '2026-12-28T20:30:00+08:00'
image = 'lesson2_questions.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Pick Up the Sword and Actually Swing](/en/p/sigiroll-real-slash/).

Over the past few days I built the tutorial one lesson at a time. Each lesson started and ended on its own, so playing it felt like flipping channels. Today's goal: **play Lessons 1 through 8 in one go, without a break.**

## First, a script

This time I wrote a dialogue script myself. I wrote Lessons 1 and 2 in my own voice, and had Claude draft Lessons 3–8 in the same tone. With a script, I could see where each lesson needed to lead.

Lesson 1: look at the sword die, throw it once, slash, and the Scarecrow falls. Then the fairy asks, "What's the number on top for?"

![End of Lesson 1: what is the number for?](lesson1_number.jpg)

The Scarecrow in Lesson 1 actually has 1 HP left, so it gets back up on its own and Lesson 2 continues the same fight, with no reload. In Lesson 2 you first throw a 1 and it hops aside, then throw a 4 and knock it down. At the end, question marks pop up everywhere: so many questions!

![End of Lesson 2: so many questions, one at a time](lesson2_questions.jpg)

Every lesson after that answers one of these questions. For example, you missed in Lesson 2 because it has Defense, so Lesson 6 brings out two shields: its is 1, and yours is... 0?

![Lesson 6: where's your shield?](lesson6_shields.jpg)

Finally, in Lesson 8 a goblin steps in, and you choose whether to use the sword or fire. This lesson is still a proposal; I'll decide after playing it.

![Lesson 8: sword or fire, your call](lesson8_choose.jpg)

## Playing on the iPhone: stutter, stutter, stutter

Once it was done, I wanted to try it on my own iPhone. Building an app means installing Xcode first, but I only have 36 GB of disk left, so for now I'm playing it in the phone's browser over home Wi-Fi.

The result: stutter.

The first round found the "big" stutters: every lesson change threw away the whole scene and rebuilt it, and the dice tray was only drawn for the first time when you first threw. Now things that have been used are kept, and while the "Please wait" screen is up, everything gets drawn once in secret. Along the way, the game download went from 76 MB to 26 MB.

Played again: still stuttering. This time the log showed it wasn't just lesson changes: **every single frame** took over 0.07 seconds, barely a dozen or so frames per second.

## Simplify the whole thing

If it's one continuous run, it should be built as one scene:

- Lessons 1–8 all happen in the same scene; only Lesson 8 swaps the Scarecrow for the goblin.
- Dice no longer sit in a tray. They're thrown right onto the screen: yours at the bottom, the monster's at the top.
- The forest used to draw every tree and every blade of grass separately. Now they're stuck together into a few big chunks. It looks the same, and the things to draw per frame went from 1026 down to 209.

![Dice thrown right onto the screen: you at the bottom, the monster at the top](dice_on_top.jpg)

Back on the iPhone: everything else was smooth, except **when something catches fire**. The first time, it froze for 1.7 seconds. The reason: the 3D "On fire!" text and the see-through glow ring were appearing for the first time, so the phone had to prepare a new way of drawing on the spot. Now the text is flat, the sparks use a drawing method that's already prepared, and the flames are built ahead of time while the fairy is talking.

## Tidying up the dialogue too

Since the dialogue box moved to the bottom, I also cleaned up how talking works:

- Everything is left-aligned, and "Continue" has no text, just a bobbing arrow.
- Important lines are split into two, and key words get bigger and change color.
- When the fairy shrinks, she becomes a face close-up.
- Tap while the text is still typing out and the whole line appears; tap again for the next line.
- The fairy no longer has a black outline; instead there's a slowly drifting golden glow.

![Face close-up, with "fire" in color](face_talk.jpg)

## Still to do

- The latest version hasn't been tried on the iPhone yet.
- Loading at the start is still too long; I'll look at the iPhone numbers before deciding how to split things up.
- Lesson 8 waits until I've played it.
- Whether to use on-screen dice in regular battles too is still undecided.

Today's lesson: smooth on the computer doesn't mean smooth on the phone. Pick it up and play it once, and nothing stays hidden 📱

## Same-night postscript

After this post went out, I did one more round of changes. In Lesson 8 you no longer choose: the sword and fire are thrown together, and the goblin's HP went up from 5 to 7. The blue dice are now 3D, and when a die stops, it lies down flat like it should. Opening it on the iPhone, the time the phone itself recorded dropped from 38.6 seconds to 23.9 seconds.
