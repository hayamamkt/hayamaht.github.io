+++
title = 'Dev Log: Christmas, and the Tutorial Jumps to Lesson 7'
description = 'The tutorial guide is now a dice fairy with real expressions, and in one day the lessons went from 3 to 7: HP, Speed, "5 faster, a bit more", Defense and Symbols. "Threshold" is also officially renamed "Defense".'
slug = 'sigiroll-lessons'
date = '2026-12-25T20:30:00+08:00'
image = 'lesson7_fire.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Teaching Starts with a Single Die](/en/p/sigiroll-tutorial/).

Merry Christmas 🎄 Yesterday I made three tutorial lessons; today I went all the way to Lesson 7. Same method as before: finish a lesson, play it myself, tweak while playing, and only merge it into the main branch once it feels right.

## Nine faces of the dice fairy

The tutorial guide is now a dice fairy. Before, only "Ouch" had its own face and every other gesture used the same smile. Now every gesture has its own expression: a gentle smile when explaining, raised eyebrows when she lifts her hand, and eyes squeezed shut with laughter when she cheers. When she lowers her hands, the mood stays on her face for a bit instead of snapping back to a smile.

![The dice fairy's nine faces](fairy_faces.jpg)

Her way of talking changed too: livelier and a little mischievous. Lines that come up a lot (throw the die, nice hit, who goes first) have two or three versions that take turns, so she doesn't keep repeating herself.

## Lesson 3: HP (rewritten)

After playing it, I felt HP shouldn't start at 2. Now it goes: HP 1 → you get hit to 0 → the fairy brings you back to 1 → you open the stats table and put a die into "HP" → HP becomes 4.

The stats table looks the same as the one on the prep screen, but for now only the "HP" row is shown; rows you haven't learned yet stay blank. When your HP goes up, the screen edges glow green and green arrows shoot upward.

![Lesson 3: HP goes up](lesson3_up.jpg)

Also, in the tutorial you'll never miss twice in a row: after one miss, the next roll always hits. Otherwise unlucky players would be questioning their life choices by Lesson 3.

## Lesson 4: Speed

This lesson tries a new idea: **Speed is rolled too.**

There are two trays at the bottom: the wood-framed one is yours and the red one is the enemy's. Each side rolls its own Speed die (blue) and attack die. When they stop, the blue Speed dice are compared first, the faster side gets a "First!" tag, and only then do the attacks count. With no Speed die equipped, your Speed is 0.

![Two trays: your Speed is 4, the Scarecrow's is 1, you go first](lesson4_trays.jpg)

At first there was only one tray, with a 4 on the table and a 3 below it, and even I couldn't tell which die was which. Hence two trays. For now this rule is only being tried in Lesson 4; other battles haven't changed.

## Lesson 5: 5 faster, a bit more

The fairy gives you a D6 to put into Speed, so your two dice add up to 2–10. If your Speed beats the enemy's by 5 or more, you deal **a bit more** damage.

![8 faster, one extra slash!](lesson5_more.jpg)

I first wanted to call it "an extra hit", but settled on "a bit more": it's easy to remember, and spells can use the same phrase later.

## "Threshold" is now "Defense"

What Lesson 6 teaches used to be called "Threshold", a word new players don't really get. So today it's officially renamed **Defense**, across the game, dialogue and descriptions. The rule got tidied up too:

- With no dice equipped, Defense is 0.
- You need to roll **higher** than the Defense to hit; a tie is blocked.

Before, an empty slot meant 1, and adding a D4 made it 2, which was confusing. After the change, every monster's Defense number is exactly 1 lower, and the check went from "greater than or equal" to "greater than", so the difficulty hasn't changed at all.

All seven stat icons were redrawn as a flat set with no black outlines: a heart for HP, a purple shield for Defense, three arrows for Speed, a four-leaf clover for Luck...

![New name, new icons](defense.jpg)

## Lesson 6: Defense

This lesson takes a deliberate detour. First the Scarecrow hits you even with a roll of 1, which is sure to feel unfair. Only then does the fairy say: "Remember how your 1 couldn't hit the Scarecrow? That's because it has Defense! So go get some too!"

Blocks are drawn instead of written: the number flies over and slams into the other side's shield. If it's higher, the shield cracks; if not, it bounces off in a shower of sparks.

![Numbers fly into the shield: it either cracks or bounces off](fly.jpg)

## Lesson 7: Symbols

The rules for dice symbols had gotten a bit too complicated. This lesson starts with the simplest version, one sentence per symbol, and only three of them:

- **Sword**: on a hit, deals 1 damage right away.
- **Blood drop**: heals you 1 HP.
- **Fire**: burns 1 HP per turn for 2 turns.

The fairy hands you the dice one at a time, spinning a real 3D die so you can see it. She *gives* them to you rather than transforming your die, on purpose; otherwise players might think they can swap faces mid-battle.

![The fairy gives you a blood drop](lesson7_gift.jpg)

Finally you burn the Scarecrow down. If you're 5 faster, the fire burns a bit more too:

![The Scarecrow is on fire](lesson7_fire.jpg)

![All three are yours now](lesson7_three.jpg)

The tutorial is planned at 8 lessons. The enemy in the first 7 is always the Scarecrow; only Lesson 8, the final review, switches to a goblin. The fairy will probably say something like "Finally, a different monster!"

## Other bits

- The 3D version finally has music and sound volume controls, and the sound button now always sits in the top-right corner.
- Fixed health bars overflowing their frame when a monster first appears.

## Still to do

- Rolled Speed, "5 faster, a bit more" and the simpler symbols aren't decided for the real game yet.
- Lesson 8, the final review, isn't made yet.
- The tutorial lines aren't translated into English yet.

Today's lesson: Santa gives presents, the dice fairy gives dice, and everyone's busy 🎁
