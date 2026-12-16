+++
title = "Dev Log: New Monster? Don't Throw Every Die at Once"
description = "A monster you've never met no longer lays its Threshold and HP on the table right away. The longer you watch, the clearer they get. No code today, just rules."
slug = 'sigiroll-first-look'
date = '2026-12-15T21:00:00+08:00'
image = 'reveal_en.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [The Rock Monster Was Reborn Three Times and Became a Golem](/en/p/sigiroll-rock-golem/).

Today was a very quiet day: **not a single line of code changed.**

In the morning I opened the 3D prototype just to play around. When I was done I didn't save anything, just dusted myself off and walked away. I spent the rest of the day thinking about one thing.

## The problem: everyone throws everything at new monsters

I noticed something: when people meet a monster they've never seen, they all do the same thing. **They throw every die in their hand.**

Fair enough. The monster's Threshold, HP and moves are all right there on screen, so you do the math, throw everything, done. But that makes your first meeting with a monster feel exactly like your hundredth, which is a bit of a waste.

What I want: **when you face an unfamiliar monster, saving your dice and taking a careful look should pay off.**

## Information comes in three stages

So a monster you haven't met no longer lays everything on the table from the start:

![Mock-up (not an in-game screenshot): information becomes clearer in three stages](reveal_en.jpg)

- **Threshold** (the number a die has to reach to count): first you only know whether it's high or low → then you get a range → only at the end do you see the exact number.
- **HP**: hidden at first → then a health bar → finally the bar plus the number. The damage numbers you deal still pop up as usual, so at least you know whether you hit.
- **Speed**: you can see who acts first.
- **Heavy moves on turn one get a warning**: you shouldn't get one-shot the moment you meet a monster and only then go, "Oh, so it can do that."

## First Encounter Challenges

Since a first meeting is this special, it deserves a little reward: when there's a monster you haven't met, special "First Encounter" challenges show up. They play more like puzzles. Details are secret for now 🤫

Also, the Eye symbol picked up two new hidden effects when you put it in a stat slot. They're hidden effects, so hidden they stay.

## Not done yet

Today I only worked out the rules. Tomorrow they go into the game. A day of pure thinking and no building looks like slacking off, but it's actually when my brain burns the hottest 🔥
