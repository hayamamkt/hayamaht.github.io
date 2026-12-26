+++
title = 'Dev Log: HP Becomes a Die'
description = 'More tutorial polish: little flames count how many more times fire will burn, getting hit plays out only once, and the sharp corners on dice icons get clean outlines. The biggest change is HP: it is now a die sitting in front of you, and the number on top is your HP.'
slug = 'sigiroll-life-die'
date = '2026-12-26T20:30:00+08:00'
image = 'life_die.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Christmas, and the Tutorial Jumps to Lesson 7](/en/p/sigiroll-lessons/).

Yesterday I rushed all the way to Lesson 7. Today I went back and polished them one by one. And somewhere along the way, I changed how HP is shown altogether.

## How many more burns? Count the flames

In Lesson 7, fire "burns for 2 turns". But "2 turns" is easy for players to misread, and nothing on screen showed it.

So the rule stays the same and only the visuals change: when the Scarecrow is on fire, little flames appear next to its health bar. Each flame means "one more burn", and one disappears each time it burns. If you're 5 faster, the flame is bigger and marked 2, meaning it burns 2 HP at once. The fairy no longer says "2 turns" either; she says "One flame gone!"

![Little flames next to the health bar](burn_marks.jpg)

## One hit, one animation

In the previous version, the number first slammed into the shield on the tray, then the monster hit you again after the camera looked up. It looked like you got hit twice.

Now when a monster attacks, your shield rises first, showing your Defense, while its red die waits beside it. Only at the moment of impact does it slam in: if it breaks through, the shield cracks; if not, it bounces off. Hitting the shield, cracking and losing HP all happen at the same moment.

![Your shield goes up first, with its die waiting beside it](guard_up.jpg)

![Impact, crack and damage, all at once](guard_broke.jpg)

## Sharp corners deserve clean lines

On the dice icons, sharp points like the tip of the sword, the blood drop and the flame had jagged black outlines. The outline was drawn by checking only 16 directions around each point, so sharp corners lost a chunk. Now it checks 40 directions and fills in an inner ring, and every 3D die looks clean.

## HP becomes a die

This is today's biggest change.

In yesterday's Lesson 7, the "blood drop" was a die you threw to heal yourself, but it only worked if it beat the enemy's Defense. Think about it and it's weird: why should the enemy's shield matter when you're healing yourself?

So I landed on something more direct: **your HP is a die.** It sits in front of you (bottom-left), and the number facing up is your HP. Each hit turns it down one step. A four-sided die holds up to 4 HP, a six-sided die up to 6.

![The fairy gives you a four-sided die, it goes right onto the heart, and your HP becomes 4](life_die.jpg)

The blood drop is now carved onto this HP die. You don't throw it, and Defense doesn't matter: it heals 1 HP at the end of each turn, at the same time the fire burns the enemy.

![End of the turn: fire burns it for 1, the blood drop heals you 1](life_drop.jpg)

Lesson 3 was rewritten to match: you start with just a little heart, the fairy gives you a four-sided die, it goes right onto the heart, and your HP becomes 4. Lesson 7 was reordered too: sword → switch to the HP die with a blood drop → sword again → fire → fire while 5 faster.

## Hits shown with pictures

From Lesson 5 on, hits no longer stamp "Slash!" or "A bit more!" across the Scarecrow. Instead, a picture appears next to it: normally one sword, and when you're 5 faster, "sword »» sword". Fire works the same way.

![5 faster: one extra sword](hit_more.jpg)

That said, once it was done, something about this picture still felt off to me. I'll think about it tomorrow.

## Still to do

- The hit picture in Lesson 5 needs more work.
- I'm still working out how to teach Lesson 8, the final review: fighting a goblin and choosing whether to throw the sword, blood drop or fire.
- The HP die is only used in the tutorial for now; how the real game changes hasn't been discussed yet.
- One thing that might confuse people: a four-sided die gives 4 in HP but only 1 in Defense. I'm leaving it for now to see whether play testers ask.

Today's lesson: sometimes the easiest way to show a number is just a die 🎲
