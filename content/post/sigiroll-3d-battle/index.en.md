+++
title = 'Dev Log: Turning the Dice Battle into 3D (and Teaching a Bomb to Kick)'
description = 'Look down to roll, look up to watch. Seven scenes, a slime that melts, a bomb in work boots, and a die that landed on 5 but counted as 1.'
slug = 'sigiroll-3d-battle'
date = '2026-12-01T19:00:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D']
image = 'battle3d_v2.jpg'
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [I Want My Dice Game in 3D, but I Know Nothing About 3D](/en/p/sigiroll-3d-style/).

Last time I figured out lighting and the camera. Today's goal was bigger: **a 3D prototype of a whole dice battle**. A low poly forest, dice you can actually throw, monsters with personality, and finally, hooking it all up to the real rules of the game.

## Start by subtracting: remove all the text

The first step wasn't adding things. It was removing them.

- **All** the explanatory text on screen: gone.
- Health bars moved from the corner to **above each monster's head**, so you can see how much HP a monster has just by looking at it.
- Up to 10 monsters, in a **front row of 5 and a back row of 5**. You have to clear the front row before you can hit the back row.

With the text gone, the screen suddenly felt much cleaner. My eyes finally knew where to look.

## Too many dice for the tray

Once you have a lot of dice, the tray at the bottom can't fit them. I didn't want to keep making the tray bigger until it pushed the monsters off screen.

So I changed the flow:

1. **Normally**: you only see the monsters. No tray.
2. **Press Enter to "look down"**: the tray appears, and you pick and roll your dice.
3. **"Look up" after the roll**: the camera goes back to the monsters, and you watch your dice hit.

Just like rolling dice on a real table: look down to roll, look up to see what happens.

![Left to right: watch the monsters → look down and pick dice → roll → dice settle into a row → look up and watch](flow_all.jpg)

In the version above, every face of every die had a different symbol. It looked lively, but that's not how the game's rules work. So I made another version that follows the real rules: faces show numbers, each die has one symbol, and materials are shown by color (wood is brown, crystal is light blue…). A die only hits if its number is ≥ the enemy's Threshold.

![Dice that follow the real rules: numbers on the faces, the Threshold in the top-left corner](flow_d6.jpg)

## Monsters on a grid

Monsters now stand on a grid. When the front row is wiped out, the back row steps up to fill in. Empty back-row spots can also be used to **summon new monsters**, which will come in handy later for wizard-type enemies that call for backup.

![Left: both rows full with 10 monsters / Middle: only the front row left / Right: the back row steps up](rows.jpg)

## Seven scenes, press B to switch

The "next steps" in my last post said: **give the battle scene a story**, so you can tell where the fight is happening at a glance.

So this time I made 7 scenes in one go:

- **Forest**
- **Snow**
- **Volcano**: with smoke
- **Desert**
- **Beach**: the waves move
- **Cave**: glowing crystals and mushrooms
- **Castle**

Press B to switch. Same monsters, different background, completely different feel.

![Forest, snow, volcano, desert, beach, cave, castle](biomes7.jpg)

## Every monster gets its own moves

Monsters have 5 animations: idle, walk, attack, hurt, and death. The key point is that **each monster's are different**. It's not one set of animations with a new skin.

Take the slime:

- When idle, it wobbles like jelly.
- When attacking, it **jumps up and body-slams you**.
- When it dies, it **melts into a puddle**.

![The slime's five animations: idle, walk, attack, hurt, death](slime_anim.jpg)

## The Bomb Bug gets a makeover (and a new name)

Last time I also said the monsters were too "clean" and lacked personality. So I took the round orange **Bomb Bug** from the last post and rebuilt it from scratch, based on a reference image. By the end it didn't look like a bug at all, so it's **getting a new name** too: **Bomb Monster** (the old name is still in the screenshots, please pretend you didn't see it 🙈):

- A black bomb body with a white skull on it.
- An orange blindfold, with only a pair of **glowing yellow eyes** peeking out.
- Thick black legs in **big work boots**.
- A rope fuse sticking up like a tuft of hair.

Normally, it just **kicks you** with those big boots.

Once the fuse is lit, everything changes: the legs tuck in and it turns back into a plain bomb; the eyes become **red, angry half-moons**; the fuse sparks and burns shorter with every tick of the countdown. When the count hits 0, the fuse is gone, the bomb swells up, and then it explodes.

The rules changed too: once the fuse is lit, it **only counts down and doesn't attack anymore**. You've got just those few turns to figure something out.

![Left: yellow eyes normally / Middle, right: fuse lit, eyes turn red, fuse burns shorter](bomber_eyes.jpg)

## An art direction fail: a fine figurine in a block world

I hit a wall while making this bomb, and I think it's worth writing down.

At first I wanted the monsters to look more polished, so I gave it a **shiny metal and ceramic look**. On its own, it looked great. In the scene, it was all wrong:

> Like a finely crafted figurine dropped into a world built from toy blocks.

The scene was flat, angular low poly, but the monster was all glossy and shiny. They were speaking different languages. In the end I made the monsters **low poly and matte, with no reflections** too, so they speak the same language as the scene, and the picture finally came together. Same with the explosion: it went from a cartoon-style effect to an angular low poly fireball.

![The bomb after switching to low poly and matte: idle, walk, hurt, countdown](bomber_lowpoly.jpg)

Compare it with the image above and the difference is obvious. The one above is still smooth and shiny; this one is angular and matte, and it finally looks like it belongs in the same world as the trees.

Last time I learned "don't mix too many styles." Today I actually mixed them myself and found out just how badly they clash 😂

## Hooking up the real rules: 3D just performs

At this point the visuals were there, but it was all still a "fake battle." The next step was connecting the 3D view to **the original game's battle rules**: enemy intents, the Tower, the bomb's countdown, all of it real.

There's only one copy of the rules, and the 3D part just **performs** them. That way, when I change the rules later, the 2D and 3D versions won't drift apart.

The attack animation changed too: the dice you roll **line up at the bottom of the screen**, and when it's a die's turn, it flies off and smashes into a monster.

![A real battle: check the monsters' intents → roll dice → dice line up at the bottom → they fly out one by one, and the bomb starts its countdown](battle3d_v2.jpg)

## Two bugs caught in playtesting

As soon as the real rules were hooked up, playtesting caught two bugs.

**Bug #1: from the second turn on, you couldn't select dice.**

Worn-out, broken dice get sorted to the end of the list, so the order no longer matched what was on screen. You were actually selecting a different die.

**Bug #2: the die clearly landed on 5, but counted as 1.**

This one is more interesting. The 3D dice really roll with physics, so physics decides which face lands up. But the game's rules have already rolled the number. Each side was doing its own math, so of course they didn't match.

Here's the fix:

1. First, **secretly roll the die in the background at 8× speed** and record the whole thing.
2. See which face ends up on top, and **swap that face's number for the real rolled number**.
3. Then **play the recording back for you**.

So the face you see when the die stops is always the real number. It looks like the die is rolling on its own, but the ending was decided all along.

## Today's decisions

- 3D monsters and scenes both go **low poly**: flat angles, matte, no reflections.
- 3D battles use the original game's rules. **There's only one copy of the rules.**
- Finish **one battle** completely first, then build monsters one by one in level order.
- **Every monster gets its own set of animations.**

## What I learned today

- **Subtract first**: removing text and moving health bars onto the monsters made the screen clear right away.
- **Materials have to match the world**: something that looks great on its own still sticks out in the wrong world.
- **Keep visuals and rules separate**: write the rules once and let the visuals just perform, so changing either side won't make a mess.
- **Actually play it yourself**: both bugs were only caught by real playtesting.

## Next steps

- All the dice are still cubes. D4, D8, and D20 need their own shapes.
- The dice selection screen needs to show durability and other info.
- When enemies hit the player, there's only floating text right now. That needs a proper animation.
- There are only two 3D monsters so far, the slime and the bomb. The rest are placeholders, and I'll build them one by one.

---

You can play the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current playable build is still 2D; the 3D work is a separate experiment and isn't in the game yet. If you try it, I'd love your feedback in [this survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
