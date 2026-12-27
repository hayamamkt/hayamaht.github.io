+++
title = 'Dev Log: Pick Up the Sword and Actually Swing'
description = "Yesterday's \"sword »» sword\" picture looked like the sword got upgraded. Today I dropped the picture: in tutorial Lessons 1–7 the sword now actually slashes, twice if you're 5 faster. Misses and blocks play out differently, healing becomes a green +1, and there's a new lesson menu."
slug = 'sigiroll-real-slash'
date = '2026-12-27T20:30:00+08:00'
image = 'double_slash.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [HP Becomes a Die](/en/p/sigiroll-life-die/).

Yesterday I said the hit picture "felt off". Today I figured out why: "sword »» sword" looks like the **sword got upgraded**, not "you hit a bit more".

If what I want to say is "slash", then... just slash.

## The sword actually swings

Now after you throw, the die stays down below so you can see the number, and the sword flies over and slashes the Scarecrow on its own. If you're 5 faster, it slashes twice, and the second slash has golden light and sparks, so "a bit more" is obvious at a glance.

![5 faster: the second slash is golden](double_slash.jpg)

I didn't drop this straight into the lessons. First I built a practice scene just for tuning the slash: the motion, the speed and the sound. The speed is "fast", the sword itself doesn't change color, and only the second slash's effect stands out. The hit sound, the "whoosh" of a miss and the "thud" when the Scarecrow hits you were all picked by ear, one by one.

![Practice scene: one slash, two slashes, every speed](slash_practice.jpg)

And now that there's an attack animation, the die doesn't need to fly out and smack the Scarecrow anymore.

## A miss and a block are not the same

Misses used to be shown with text. Now there's no text, it just plays out:

- **Miss** (Lesson 5): the Scarecrow hops aside and the sword swings at air.
- **Block** (Lesson 6 on, once it has a shield): the sword hits the shield and bounces back.

The fairy's lines were matched up too. In Lesson 6 she used to say "You missed!", even though the screen clearly showed a shield block. Now she says "Blocked by the shield!"

![Left: it went first and you whiffed. Right: blocked by the shield](lesson_miss.jpg)

## Healing: a green +1

Yesterday I carved the blood drop onto the HP die. Then, looking at it myself, I realized that swapping the heart for a blood drop made no sense at all.

So now: the heart always means "your HP". When you heal, a green "+1" pops out and flies into the heart, and only then does the number change. The +1 stays hidden the rest of the time, and it's slowed down so you can actually see it.

![+1 pops out and flies into the heart](life_plus.jpg)

## The earlier lessons switch too

After Lessons 5–7 got the slash, going back to Lessons 1–4 felt like a different game, with dice still flying around. So Lessons 1–4 were switched over as well, and when the Scarecrow hits you, it really swings its arm. Now the sword slashes the same way in all seven lessons.

I also fixed a small bug: in the lessons, the sword and sparks kept landing off to the right instead of on the Scarecrow. The scene shifts sideways, and that distance wasn't being counted. It's fixed now, with a test so it won't drift again.

## A lesson menu

Playing from the start every time I wanted to check one lesson was a pain, so I made a lesson menu: press 1–7 to jump straight in, and Esc during a lesson to come back.

![Which lesson do you want to play?](lessons_menu.jpg)

## Still to do

- The fire in Lesson 7 is still thrown; it doesn't have its own animation yet.
- Whether each monster should have its own hit sounds is still undecided.
- How to teach Lesson 8, the final review, hasn't been discussed yet.
- Not tested on a real phone yet.

Today's lesson: rather than drawing a picture to explain "slash", just slash ⚔️
