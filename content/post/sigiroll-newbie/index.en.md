+++
title = 'Dev Log: Looking After New Players First'
description = "Looking back, I realized the 3D battle had been built for people who already know the game. Today I made a real beginner's start: just 3 dice and a Roll button, a red tag warning you before you throw too many, and a practice stage that won't break your dice on day one."
slug = 'sigiroll-newbie'
date = '2026-12-23T20:30:00+08:00'
image = 'spill_tag.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Spring Cleaning the 3D Battle Screen](/en/p/sigiroll-ui-cleanup/).

Just a few days after cleaning up the 3D battle screen, I got another wake-up call: **what I have now feels like it was made for people who already know the game well.**

A long row of dice, lots of buttons, and fast animations are fine if you've played many rounds. Someone opening the game for the first time probably just sees a mess. So today's theme: look after new players first.

## A real beginner's start

I made a "just starting" prototype: you begin with only 3 dice, one Roll button and a single hint. Everything else is hidden for now and opens up one piece at a time as you get the hang of it.

The animations are slower too. With only a few dice, they roll the original, unhurried way, about 5 seconds a round, so newcomers can see what's happening.

## What if you throw too many?

In this game, if you throw a big handful of dice at an enemy that's almost down, the extra dice might break.

The trouble is, the Scarecrow on the first stage has just 1 HP. A new player will naturally throw all 3 dice at once and break 2 of them in the very first fight. That's way too harsh.

So now it's taught in three steps:

1. **Practice stage (the Scarecrow)**: extra dice don't break. After the fight you just get a reminder: "From the next stage on, dice can break."
2. **Later stages**: when the enemy is almost down and you've picked too many, the extra die gets a red tag: "Might break".
3. **The first time one actually breaks**: only then does the game explain the full rule.

![Extra dice get a red tag first](spill_tag.jpg)

The wording on the tag changed several times. At first it said "It's almost down, just throw the right amount," but new players have no idea what "the right amount" is. Then it pointed straight at which die to take back. In the end it became "Might break": if an earlier die misses, the extra one won't actually break, so "might" is more honest.

The key point: **warn before anything breaks**, and players who don't throw too many never have to hear the explanation at all.

After beating the Scarecrow, the next stage is the little Treant. I let the computer play a few fights: throwing 1 die a round lost both times (it heals), and throwing 3 won both times. So the second stage is a nice way to learn that "fewer isn't always better."

## And when you have lots of dice?

I also thought about the opposite case: later on, when players have twenty-something dice, will each round take forever? Could there be no limit at all?

I prototyped a few ideas, hidden behind a switch so they don't show up normally:

- However many dice there are, the animation finishes in a fixed time.
- Identical dice stack together, and you can pick a whole stack.
- "Pick for me": it picks a set that's just right for you.
- A warning when you've picked too many.

![With lots of dice: identical ones stack, plus "Pick for me"](help_pick.jpg)

These will come out once players actually have lots of dice.

## The Scarecrow's hat

Finally, a small fix. During a play test I noticed that when the Scarecrow gets knocked flying, its hat is solid, like a cookie. Now the hat is hollow, so when it flies you can see the dark hole inside, and the yellow hatband now goes all the way around.

![The Scarecrow's hat is hollow now](crow_hat.jpg)

## Still to do

- The 3D battle UI needs another full pass; for example, the red tag covers the material label.
- I haven't asked yet whether new players understand the word "Threshold".
- When to turn on stacking and "Pick for me" isn't decided.
- The new text in the 3D prototype isn't translated into English yet.

Today's lesson: after making a game for a while, the hardest part is pretending you're playing it for the first time 🔰
