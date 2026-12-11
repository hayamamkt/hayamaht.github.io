+++
title = 'Dev Log: Settling on a Mixed Art Style, and Moving 70 Monsters into 3D in One Day'
description = 'Three art styles tried, one hybrid chosen: thick black outlines for the world, pastel for the monsters. A scarecrow that spins to attack, all 71 stages playable in 3D, and about 70 monsters rebuilt in five batches.'
slug = 'sigiroll-3d-monsters'
date = '2026-12-02T20:00:00+08:00'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D']
image = 'mon3d_batch5.jpg'
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Turning the Dice Battle into 3D (and Teaching a Bomb to Kick)](/en/p/sigiroll-3d-battle/).

Last time I finished one full 3D battle, but only two monsters, the slime and the bomb, actually had 3D models. Everything else was a placeholder. Today's plan was optimistic: **lock in the art style, then move the whole game into 3D.**

And… it actually happened.

## Three art styles: press Y to switch

The 3D prototype started out with a clay look. Then I came across two pieces on Sketchfab that I really liked: one with **black outlines and flat colors**, thick lines and bold colors; the other made of **small pastel low-poly models**, soft and cute.

Of course I had to try them. So I added a style switch. Press Y to cycle through three looks:

1. **Clay**: the original look.
2. **Black outline + flat color**: thick lines, like a comic.
3. **Pastel low poly**: light colors, few polygons.

![Top: clay / Middle: black outline + flat color / Bottom: first pastel attempt, with a dark purple sky and color fringing](styles.jpg)

Look at the bottom row: the first pastel version went a little overboard. A dark purple sky plus red-blue chromatic aberration made the whole thing look like **a bad trip** 😵‍💫. Both were removed right away.

(Yes, the screenshots still say "Bomb Bug." The UI hasn't caught up with the rename yet 🙈)

For the flat style, I added a bunch of toggles: outline thickness, shading, colors, background. Instead of imagining which one looks better, just build them all and compare side by side.

![Flat-style toggles compared. Top: thin outlines, with shading / Bottom: thick outlines, no shading, softer colors](mix.jpg)

## The bomb is too black, so the scarecrow steps in as a model

While comparing styles, I ran into a problem: the bomb is **completely black**, so black outlines are basically invisible on it. Testing a black frame on a black cat? You won't see a thing.

So, using a reference image, I built a colorful **3D scarecrow** as a test subject:

- A body made of wooden sticks, **blue overalls**, and an **orange plaid shirt**.
- Straw hair and a brown hat.
- A **stitched smile** on its face.

It got a full set of animations too: idle, walk, attack (**a full spin, sweeping with its arms**), hurt, and a death where **its hat flies off**.

![The 3D scarecrow's animations: idle, walk, spin attack, hurt, death (there goes the hat)](scarecrow.jpg)

The scarecrow is the very first monster in the game anyway, so that's one finished early.

## The verdict: "Mixed"

In the end I liked both styles, but each had a problem:

- **Black outline + flat color** looks great on the background and dice. But monsters shrink once they're in battle, and the **thick outlines turn into a black smudge**. Ugly.
- **Pastel** monsters stay readable when small, but a fully pastel screen feels a bit washed out and loses its punch.

So… why not both? The new style is called "**Mixed**":

- **Background and dice**: flat color, thick black outlines.
- **Monsters**: pastel, **no outlines**.

All the battle screenshots below use the Mixed style. Look closely: the trees and grass have thick black outlines, the monsters don't.

Last time I said "don't mix too many styles," and today I mixed two myself 😂. But this isn't a random mix, it's **a division of labor**: the outlines give the world its character, and the pastel keeps monsters readable even when they're small. Each style owns its own territory, and together they actually fit.

That's the art direction locked in, **replacing the original clay look**.

## All 71 stages playable in 3D

With the style settled, the next job was moving the 2D gameplay into 3D. I set the order like this:

1. Every stage is playable.
2. All battle info is in place.
3. Real 3D monster models.
4. Menu screens: decide later.

Step one: **all 71 stages playable in 3D**. Press Tab to open the stage list and jump to any of them.

Monsters without a 3D model yet get a stand-in: **a colored ball with a pair of eyes**. Very bare-bones, but at least you can tell who's who and where they're standing.

![Monsters that aren't done yet use a colored ball with eyes as a stand-in (this white ball is a Skeleton Soldier)](standin.jpg)

Obviously I wasn't going to play all 71 stages by hand. I had the computer **auto-play every single stage** to make sure none of them get stuck.

## Filling in the battle info

Playable doesn't mean pleasant to play. Everything the 2D version shows, the 3D version needs too:

- **Moves, HP, and status** above each monster's head.
- The player's HP.
- **Dice info cards**: details about a die while you're picking it.
- Battle messages.

All of this **shares the same rules as the 2D version**, so one change fixes both. "One set of rules, 3D just performs it," from last time, really paid off today.

![Above each monster: its move, HP bar, and status. Battle messages in the top left, player HP and dice at the bottom](info3d_look.jpg)

![When picking dice, the card at the top shows the die's symbol, material, and condition](info3d_pick.jpg)

Then I finished off the remaining battle features:

- **Symbol effects**.
- **The results window**.
- **Automatic multi-column layout** when you have lots of dice, so they don't spill off screen.
- Fleeing takes **two presses** to confirm, so you don't flee by accident.

![With lots of dice (14 here), the layout switches from two columns to three](many_dice.jpg)

![The victory window: Shards earned, challenges cleared, dice that broke](result3d.jpg)

![Fled successfully: no win, no loss, and no Shards](flee3d.jpg)

## About 70 monsters, rebuilt in five batches

This was the most time-consuming part: replacing the stand-in balls with real 3D monsters one by one, and **every monster gets its own attack animation**.

Each image below comes in pairs: left is the monster's normal pose, right is the moment it attacks.

### Batch 1: forest and mountain path (17 monsters)

Treants, rock monsters, goblins, and hedgehogs. Each family has its own variants: **the Elder Treant has a white beard**, **the Fire Rock is on fire**, and **the Hedgehog King wears a crown**.

![Batch 1: treants, rock monsters, goblins, hedgehogs](mon3d_batch1.jpg)

### Batch 2: skeletons, gargoyles, mimics (12 monsters)

My favorite is the mimic: normally **its lid flaps open and shut**, and when it attacks, **it lunges forward and bites**.

![Batch 2: skeletons, gargoyles, mimics](mon3d_batch2.jpg)

### Batch 3: seven kinds of monsters (9 monsters)

Miasma mushroom, bat, assassin, gale wolf, steel-shell turtle, knight, and lich.

![Batch 3: miasma mushroom, bat, assassin, gale wolf, steel-shell turtle, knight, lich](mon3d_batch3.jpg)

### Batch 4: the Symbol Tower (14 monsters)

This is the weirdest crowd: a mantis swordsman, a thousand-eyed monster, a clock bug, a cursed doll, a chain ghost, a thundercloud sprite, a firework sprite… each with its own attack animation. The clock bug is basically an alarm clock that walks, and the thundercloud drops a bolt of lightning when it attacks ⚡

![Batch 4: monsters of the Symbol Tower](mon3d_batch4.jpg)

### Final batch: the bosses

Big Bomb Monster, Bomb Monster King, Slime King, Sun & Moon Twins, the dragon, the Void Mist, and the Bulwark Colossus. Bosses need a few tricks of their own:

- **The dragon**: **takes flight** when its HP drops to half.
- **The Void Mist**: **gets smaller the more you hit it**.

![Final batch: the bosses](mon3d_batch5.jpg)

The dragon in that picture… well, judge for yourself. Doesn't it look a bit like a horse? 🐴 That one's on the to-fix list.

With this batch done, **every monster has a 3D model**. From picking an art style in the morning to replacing the whole bestiary by evening, this might be the most explosive day of progress so far.

## Squashing a bug along the way: the shrinking window

I also caught a small bug in the middle of all this: after maximizing the window, **switching stages made it "jump" back to a small window in the middle of the screen**.

The cause: every time a scene reloaded, it reset the window size. Now it's only **set once, the first time the game opens**, and left alone after that.

## Today's decisions

- The art direction is locked in as "**Mixed**": flat colors with thick black outlines for the background and dice, pastel with no outlines for the monsters. It replaces the original clay look.
- The order for moving 2D to 3D: ① every stage playable → ② battle info → ③ real 3D monsters → ④ menu screens, decide later.

## What I learned today

- **Test with the right subject**: testing black outlines on an all-black monster shows you nothing. Switch to a colorful scarecrow and the difference is obvious.
- **Mixing isn't the same as a mess**: when two styles each own their own part of the screen, the result can beat picking just one.
- **Make everything work first, then make it pretty**: stand-ins made all 71 stages playable, then real monsters replaced them batch by batch. There was something playable at every step.
- **Let the computer play the stages**: auto-playing all 71 stages is way faster than testing by hand.

## Next steps

- Symbol effects are still 2D pixel art and don't fit the 3D look. They need redoing.
- A few monsters could use some polish: the mantis swordsman's head is too small, the dragon **looks a bit like a horse** 🐴, and the Bomb Monster King's crown is hidden behind the text above its head.
- I'm still deciding whether to use Blender to sculpt more detailed monsters.

---

You can play the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current playable build is still 2D; the 3D work is a separate experiment and isn't in the game yet. If you try it, I'd love your feedback in [this survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
