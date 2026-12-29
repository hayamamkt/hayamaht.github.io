+++
title = 'Dev Log: Dice on Screen in Regular Battles Too'
description = 'The tutorial trick of throwing dice right onto the screen moves into regular battles today. In Lesson 8 the fairy now blocks the final hit for you, the phone version gets a little bouncing character on the loading screen, and the startup download slims down again.'
slug = 'sigiroll-battle-dice'
date = '2026-12-29T20:30:00+08:00'
image = 'battle_dice.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [The Tutorial in One Take](/en/p/sigiroll-one-take/).

Last night I decided on three things, and first thing this morning I got all of them done.

## Regular battles: dice go straight onto the screen too

Yesterday the tutorial dropped the tray and threw the dice right onto the screen, and it felt much cleaner. So regular battles get the same change.

The tray and the second view are gone, and the camera no longer has to look down at a tray. Dice always land flat and spread apart, so they never pile up where you can't read them. If you throw more than 14 at once, the whole group shrinks a little so they fit. The monster's dice still bounce in the box at its feet; that part hasn't changed.

![Regular battle: dice right on the screen](battle_dice.jpg)

## Lesson 8: the last drop, and I've got you

Lesson 8 was originally designed so that when your HP hit 0, the fairy would help you back up. But thinking it over, a tutorial shouldn't make you feel like you went down.

So now: the hit that would take you to 0 is blocked by the fairy, and the shield knocks its die away. She only speaks the first time she blocks:

> Phew! You're down to your last drop, but I blocked it for you!

I picked this line from a few options. One small detail to watch: the "+1" heals at the end of the turn, so while this line is still on screen, your HP goes from 1 to 2.

## Phone version: company while you wait

The phone web version takes a moment to open, and before there was just a "Please wait". Now there's a little bouncing character on the loading screen, and it keeps bouncing even while the game is busy. It goes away only when the game is ready, and if the game fails to open, it goes away too so you can see the error.

## Startup slims down again

- The Chinese font now keeps only the characters the game actually uses, going from 12 MB to 1 MB.
- The download went from about 33 MB to about 24 MB.
- I played through from start to finish and cleared out code that never ran, cutting the time to load the battle code by about 30%.

In the afternoon I tried it on the iPhone. By my own count it took about 23–24 seconds to start playing, a bit faster than the day before's 30 seconds. But the time the phone itself recorded actually got longer, and the biggest chunk was the step that "secretly draws everything once" the first time you open it. My guess is that the phone has to prepare the first time it draws something new and remembers it after that, but that isn't confirmed yet.

That's it for startup speed today. Time to call it a day.

## Still to do

- Faster startup would be great; when there's time, I'll take on the "secretly draw everything once" chunk.
- The latest Lessons 2–8 haven't been played on a phone yet.
- Whether the bouncing character keeps bouncing on the phone, and whether the sound is right, isn't confirmed yet.

Today's lesson: when something works well, use it everywhere 🎲
