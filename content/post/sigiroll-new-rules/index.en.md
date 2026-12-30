+++
title = 'Dev Log: The Tutorial Rules Become the Real Rules'
description = 'The rules I have been trying out in the tutorial move into the 3D battles for real today: both sides throw a speed die every turn, being 5 faster deals 1 extra damage, and the dice icons are trimmed down to just the sword, blood drop and fire for now.'
slug = 'sigiroll-new-rules'
date = '2026-12-30T20:30:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Dice on Screen in Regular Battles Too](/en/p/sigiroll-battle-dice/).

A short one today, but a fairly big decision: **the rules from the tutorial are now the real rules.**

## Why change

Over the week or so I've spent on the tutorial, the rules kept getting simpler as I taught them: whoever is faster attacks first, being 5 faster hits a bit harder, and the icons on the dice make sense at a glance. Somewhere along the way I noticed that what the tutorial teaches is easier to understand than the original battle rules.

So players shouldn't have to finish the tutorial and then learn everything again in a real battle.

## The new rules

- **Speed die**: both sides throw a speed die every turn, and the higher roll goes first. Monster speed used to be a fixed number; now monsters throw dice too. Which die each monster throws is converted from its old speed for now.
- **5 faster, 1 extra damage**: just like Lesson 5 of the tutorial.
- **Only three icons for now**: sword, blood drop and fire. The other icons are switched off for the moment, and old dice count as swords for now, so save files aren't lost.
- Two small signs on the right side of the screen show who's faster this turn.

## Still to do

- The speed die only shows a number for now; it doesn't actually roll on screen yet.
- Monster strength needs another round of test fights under the new rules.
- Whether there will be new icons besides the sword and fire is still undecided.

Today's lesson: teaching someone else is the fastest way to find out what's too complicated 📏
