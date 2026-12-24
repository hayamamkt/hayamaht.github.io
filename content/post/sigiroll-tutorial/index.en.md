+++
title = 'Dev Log: Teaching Starts with a Single Die'
description = "A Christmas Eve dev day: another pass over the 3D battle screen through a beginner's eyes, making it clear when a monster hits you, and finally three tutorial lessons: one wooden die, one little dice tutor, one thing at a time."
slug = 'sigiroll-tutorial'
date = '2026-12-24T20:30:00+08:00'
image = 'lesson_1.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Looking After New Players First](/en/p/sigiroll-newbie/).

Yesterday I said I'd look after new players first. So today I spent the whole day being a new player: starting from the Scarecrow and asking at every screen, "Would someone playing for the first time understand this?"

## Another pass over the battle screen

I listed 12 problems and fixed them in three groups:

**Things covering text**
- The red "Might break" tag now hangs off the bottom edge of the card, so it no longer covers the material label.
- Stats you see by tapping a monster all go into the info card instead of sitting on the monster's face.

**Things that were confusing**
- "Threshold 2" is now plain words: "Roll 2 or higher to hit."
- When a triangular D4 stops, a big number appears on top, so beginners can read it easily.
- "Defeated!" waits until the die actually hits, instead of spoiling the result early.

![When the D4 stops, a big number sits right on top](d4_num.jpg)

**Things that were hard to read**
- All text is bolder, and the wooden cards are brighter.
- Dice you didn't pick are only slightly dimmed, so they don't look broken.
- Info cards now use a cream background with dark, bold text.

![The cream info card: for a monster you've never seen, its moves, HP and target roll are all question marks](cream_card.jpg)

I also fixed a leak: for a monster you haven't fought yet, the Threshold is supposed to be a secret, but the tray was printing the number right there while you rolled. Now it depends on how much you know: if you know nothing it says "What do you need? Try it and see!", once you've narrowed it down it says "Around 2–4", and only when you've figured it out does it show the number.

## When a monster hits you, you should see why

Before, when a monster hit you, the "-1" and "Miss" were tucked away in the top-left corner, while everyone's eyes were on the monster. The monster's dice weren't shown either, so you couldn't tell why it missed or why it went first.

Now a box pops up under the monster that's attacking, saying what it rolled and what it needs to hit you. The damage number is bigger, claw marks slash across the middle of the screen, and the edges flash red. You won't miss getting hit.

![A monster hits you: the box explains why, and the screen edges flash red](foe_hit.jpg)

The claw marks had a little story of their own: on my own screen they showed up in the top-left corner. It turned out a high-resolution screen draws everything scaled up, and the claw position forgot to multiply by the scale. All my earlier screenshots were at 1x, so I never caught it.

The prep screen got tidied too: confusing abbreviations are spelled out, locked materials are marked "Locked", and monsters you haven't beaten no longer leak their names from other pages.

## Three tutorial lessons

Now the main event. Looking back at yesterday's "beginner's start", it still taught too much at once. So today I started from zero: **one wooden D4 sword die, one little dice tutor, and one thing per lesson.**

### Lesson 1: Throw the die

Just one die, thrown 3 times to knock down the Scarecrow. In this lesson you always hit, the Scarecrow never fights back, and **there are no numbers on screen at all**. The tutor only says "It's a sword!", and "Slash!" pops up above the Scarecrow.

![Lesson 1: the little dice tutor appears](lesson_1.jpg)

Why remove even the numbers? Because while play testing, I caught myself asking, "I rolled a 3, why did it only do 1?" The number only decides whether you hit; a sword that hits always does 1. Put the two numbers side by side and beginners naturally think "roll = damage." So Lesson 1 is only about the sword.

### Lesson 2: The number has to be big enough

Numbers appear in this lesson. Your first roll is always a 1 (miss), and your second is always a 3 or 4 (hit), so everyone sees both outcomes with their own eyes. After that it's real luck, and two slashes knock the Scarecrow down.

### Lesson 3: HP

You have to feel it once before HP makes sense. The Scarecrow fights back for the first time, and your HP drops from 2 to 1. The tutor gives you a die; one press puts it into "HP", and your HP becomes 4.

![Lesson 3: the tutor gives you a die to put into HP](lesson_3.jpg)

This is the first lesson where HP shows up in the top-left, and it only shows how many you have left. Don't worry, you can't lose this lesson: if you're down to 1 HP after equipping it, the Scarecrow stops attacking.

The die rolls for 3 seconds the first time, with the camera moving in, and gets faster after that. If it's too slow, press Enter to fast-forward.

## Bonus: the Works Museum on the hayama.one island

Around noon I snuck off to build a new house on the little island of my website, [hayama.one](https://hayama.one/): the **Works Museum**, the entrance to the portfolio page.

I wanted it to feel like a museum but still fit in with the other houses on the island, so it's a small museum with a glass dome, white columns and a red roof. The four banners on the front are the four galleries: software, games, websites and graphics, numbered the same as on the portfolio page. I'd planned stone lions by the door, but in the end they became two stone slimes 🟦

![The Works Museum](museum_preview.jpg)

At night the dome and windows light up:

![The museum lit up at night](museum_night.jpg)

There's a ring of trees around it, with the ones in front kept low so they don't block the door and banners, and it has its own comments when you take photos on the island. It's live now, so feel free to visit.

## Still to do

- When several monsters attack in turn, you wait almost 7 seconds. I'll decide how fast it should be after playing it myself.
- Lesson 4 onward (speed and so on) isn't made yet. Still one thing per lesson.
- The three lessons aren't hooked into the real game yet.
- The new text in the 3D prototype isn't translated into English yet.

Today's lesson: the hard part of a tutorial isn't explaining clearly. It's holding back from explaining everything at once 🎄
