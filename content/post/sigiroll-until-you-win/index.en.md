+++
title = 'Dev Log: Until You Win, It Still Counts as a First Encounter'
description = "Three days ago I sketched out the First Encounter rules. Today I settled every remaining detail and built them in: losing doesn't make you miss the challenge, what you've seen is remembered, and the bestiary got a new challenge list."
slug = 'sigiroll-until-you-win'
date = '2026-12-18T21:00:00+08:00'
image = 'map_unknown.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', 'Game Design']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Three Monsters Get Ready to Move to the hayama.one Island](/en/p/sigiroll-island-guests/).

A few days ago I worked out how [information about a monster you've never met becomes clear in three stages](/en/p/sigiroll-first-look/), and put a first version into the game. But I left a few questions open. The biggest one: **if you don't win the first time, do you miss the First Encounter challenges?**

Today I settled all of those questions at once and built them into the 2D version.

## A bit of tidying first

Before starting, I merged the last couple of days of work back into the main line: the new rules, plus some small things that were half done. I ran all the tests and nothing fought. A few rules I'm still unsure about stay as they are until after playtesting.

## Until you win, it's still a first encounter

The answer: **you don't miss it.**

As long as you haven't beaten a monster yet, it keeps counting as a "first encounter." Losing or running away is fine. Come back next time and the challenges still count.

What you've already seen is remembered too: how far you've uncovered its Threshold, how far you've uncovered its HP, and which moves it has used. All of it is saved and carries over to the next fight, so you don't start guessing from zero every time.

![A monster you haven't beaten yet: name, Threshold and HP are question marks, and its actions only say "Seen: Attack (may have others)"](map_unknown.jpg)

## To read the Threshold, you need a hit and a miss

The old version was: "if any of your dice rolled against it this turn, move forward one stage." In practice that was too easy. Just throw any one die.

Now it's: **in the same turn, your dice against that monster need at least one hit and at least one miss** to move forward a stage. If everything hits or everything misses, you only learn "it's above this" or "it's below this." You need a high and a low to pin down a range. That feels more like actually probing it.

Big moves and Meteors, which ignore the Threshold, count as neither a hit nor a miss.

## What you can see after a loss

- Moves it has used show up above its head. Moves it hasn't used are only described roughly.
- A move's **name** only appears after you win. That goes for battles, the stage map and the bestiary.
- The tutorial stages are the exception: everything is shown.

## Who gets the kill?

If a monster goes down from poison, fire or an explosion's splash damage, whose kill is it? The rule is simple: **if your dice caused it, you beat it.** A monster blowing itself up doesn't count.

## A new "Challenges" page in the bestiary

The bestiary has a new "Challenges" tab that lists every challenge for every stage:

- Completed ones get a ✓
- Ones you can get right now get a ○
- Locked ones are grayed out, with how to unlock them in brackets

I counted: 284 in total. What do they say? Still a secret for now 🤫

Also, the hidden effect of the Eye symbol on dice got a small tweak. It's a hidden effect, so I'm not saying.

## Not done yet

- You can retry a first encounter as often as you like, but your dice wear down faster and repairs cost more Shards. I'll watch during playtesting whether that hurts too much.
- The 3D version shares the battle rules with 2D, so the rules changed there too, but I haven't looked closely at the 3D screens yet.
- A few small rules are still undecided. They'll wait until after playtesting.

The question marks I left three days ago got straightened out one by one today. The rest can stay above the monsters' heads.
