+++
title = 'Dev Log: Spring Cleaning the 3D Battle Screen'
description = "The 3D battle screen had too much text and too many buttons. Today I listed everything on it, sorted it into three piles (always shown, shown when needed, never shown), and made the 3D dice land on the right face."
slug = 'sigiroll-ui-cleanup'
date = '2026-12-20T20:30:00+08:00'
image = 'b3d_ui_pc.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'UI', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [The Lamppost Clocks In, and Every Slime Gets a Core](/en/p/sigiroll-lamppost/).

I've been working on the 3D battle for a while, and things kept piling up. One day I opened it and found text, buttons, health bars and info boxes all crammed onto the screen. Even I couldn't tell what was going on. So today was cleaning day.

## Take stock first, then make three piles

Step one wasn't changing anything. It was listing **every single** UI element on the screen: where it sits, what it shows, and when it appears. I took screenshots in both portrait and landscape and didn't skip a thing.

Then I sorted them into three piles:

- **Always shown**: the move above each enemy, health bars, your own HP, the Roll button with its left and right arrows, and the row of dice you rolled.
- **Shown when needed**: detailed enemy stats, info cards, and battle messages.
- **Never shown**: dev buttons like "change stage" and "change camera". Players don't need them, so they went into a debug mode.

## What changed

- **Above the enemy**: it used to say things like "Self-destruct" or "Attack D6". Now it's an icon plus a number. The Bomb Monster's countdown is folded into its move too, so there are no more two stacked lines of text.
- **Health bars**: they come in three looks depending on how much you know about the monster: just a question mark, a bar, or a bar with numbers. A monster you've never seen shows nothing but a question mark.
- **Stats and info cards**: they only open when you tap the target monster (or press I). Dice info cards appear when you swipe over, long-press, or hover for a moment.
- **Battle messages**: only the key line flashes in the middle of the screen, like "Hit!", "Defeated!" or "Stunned!". The full history lives in the Log (J). The Threshold is only shown next to the tray while dice are rolling.

![Portrait: before on the left, after on the right](b3d_ui_phone.jpg)

![Landscape: before on the left, after on the right](b3d_ui_pc.jpg)

Side by side, the right one is much cleaner, right? I blurred the big block of text on the left because it happens to describe a symbol's hidden effect... which stays a secret 🤫

## Dice should land on the right face

In this game the result is decided by the rules first, and the 3D dice are just a show. The catch: when the die stops, the face pointing up has to be exactly that number.

The old way was a bit of a cheat: it just rearranged the numbers on the die so the top face became the right one. That meant the layout of numbers changed every roll, which looks odd if you pay attention.

Now the numbers on the die never move. Instead, it finds an angle where the die "looks exactly the same after turning", so the face that already has that number ends up on top. I tried it on everything from D4 to D20, and they all land properly.

## Tests

All the automated tests pass. The tests for the old toggle buttons now use the new buttons, and I added checks for expanding stats, the Log, long-press, and the Threshold display. After a play test it felt good, so it's merged into the main branch.

## Still to do

- In English mode, the key line in the middle doesn't flash yet (the translations aren't in).
- I'd like to fit the whole UI into a phone-sized frame later. Still talking it over.

Today's lesson: a screen is like a room. More stuff isn't better, and it needs tidying now and then 🧹
