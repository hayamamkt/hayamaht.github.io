+++
title = 'Dev Log: The Mimic Goes Posh, and the Goblin Finally Gets Angry'
description = 'The Giant Mimic gets a silver-blue outfit with gold trim, the Rage Goblin puts on a bone helmet and picks up a cleaver, and both of them quietly learned a new move (details classified). Plus every monster now gets a single clean outline, and the treant joins the low-poly club.'
slug = 'sigiroll-new-tricks'
date = '2026-12-09T20:00:00+08:00'
image = 'huge_feet.jpg'
categories = ['Game Development']
tags = ['Sigiroll Chronicles', 'Dev Log', '3D', 'Blender', 'Low Poly']
+++

> This translation is an AI draft and may read a little awkwardly.

> This is a dev log for [*Sigiroll Chronicles*](/en/p/sigiroll-chronicles/), a turn-based dice battle game I'm making. The previous entry: [Makeover Day at the Monster Clinic](/en/p/sigiroll-monster-clinic/).

Yesterday was the monster cosmetic clinic. Today was more like **monster personality school**.

Two stars of the show: the Giant Mimic and the Rage Goblin. Both got a new look, and both quietly picked up a new trick. What trick? I'm keeping that a secret for now. You'll find out in battle (the hard way). Along the way I also cleaned up the outlines on every monster, and dragged the treant into the low-poly club.

One at a time.

## Giant Mimic: new clothes, one new trick

### A posh silver-blue chest

The old Giant Mimic was just a regular mimic scaled up with a crown on top. Today I handed over a reference picture of a silver-blue chest with gold trim and said: make it look like this.

The new look: a dark blue-gray box, a silver frame, two gold bands front and back, gold spikes on the corners, gold handles on the sides, a gold carrying handle on top, a gold hasp hanging down the front, and silver leaf patterns on the panels. The inside of the mouth (teeth, tongue, red eyes, shadow) is the same as every other mimic, so the moment it opens you know it's family.

And the crown? Gone. **The crown is reserved for a future "Mimic King."** This one hasn't earned it yet.

After the redesign something felt off: with a background behind it, the mimic looked like it was sinking into the ground. I measured it, and it was actually sitting exactly on the floor. The problem was the flat bottom plus the gold corner spikes touching the ground, which made it look like it was growing out of the dirt. The fix was simple: **four little gold feet to lift it up a bit.** With a sliver of gap underneath, it instantly reads as "standing" instead of "buried."

![The Giant Mimic on its new gold feet (big one on the left, regular mimic on the right)](huge_feet.jpg)

### New move: classified

Now for the main event. I wanted a move that feels very *mimic*, something a regular mimic would never do. Claude and I went back and forth on the rules, and they're locked in now.

All I'll say is: it needs the tongue, it needs a very big mouth, and after it lands you might start worrying about your shards. The animation got a lot of love (and a lot of slime), right down to how it looks when it's *full*.

![The Giant Mimic: what is that mouth for?](huge_skill.jpg)

The rest stays under the lid until it shows up in the game 🤐

## Outline spring cleaning

### Step one: same thickness everywhere

While working on the Giant Mimic I noticed the outlines were thick in some places and thin in others, and the seam between the lid and the box had turned into a broken, jagged dotted line. There were a few causes: the outlines on small parts were set very thin to begin with, the seam was two outlines squeezed together, and the lid's frame stuck out further than the one below it, casting a shadow that turned into dashes.

Once the Giant Mimic was fixed, I liked the thick lines so much that **every monster got the same treatment**: outlines have a minimum thickness, and tiny patterns and engravings don't get outlined at all. Every model was regenerated, and I checked all twenty monsters in side-by-side pairs.

![Left: before. Right: thicker, consistent outlines](lines_before_after.jpg)
![Armored Turtle and Knight](lines_turtle_knight.jpg)

### Step two: outline only the silhouette

Thicker lines brought a new problem: **on small monsters with lots of parts, every part had its own outline, and they all crowded together and looked messy.** The skeleton was the worst. Ribs, arms, shield, sword, each with its own border, like someone had gone over the whole thing with a ballpoint pen.

I tried three versions: the original, outline only the silhouette, and a thick outer line with thin inner lines. After comparing them, I picked **silhouette only**.

The trick works a bit like a rubber stamp. Every part of a monster first stamps an invisible mark onto the screen. The outline is drawn last, and only where there's no stamp, so all that's left is the outermost edge of the whole monster. Each monster has its own stamp, so when two monsters overlap there's still a line where they meet.

![Top: before. Bottom: silhouette only](skel_silhouette.jpg)

The skeleton looked so much cleaner that every other monster switched over too.

![Goblin and Rage Goblin: silhouette only](sil_goblins.jpg)
![Armored Turtle and Knight: silhouette only](sil_turtle_knight.jpg)

The outlines changed direction twice in one day, but that's just how development goes: you build it first, then you look at it and find out what you actually wanted.

## Rage Goblin: from "red goblin" to actually raging

### New outfit

The old Rage Goblin was, honestly, just a regular goblin with red skin and a pair of eyebrows. The eyebrows were little blocks, and with outlines on them they looked even stranger. It didn't feel raging at all, so I handed over a reference picture of a goblin in a skull helmet: meaner, armed, bigger, more accessories.

The new look:

- A bone helmet with red-and-white striped horns and three red scratch marks.
- Eyebrows rebuilt as polygons stuck to the head, low on the inside and high on the outside: textbook angry brows.
- Glowing orange eyes with slit pupils, and a necklace of teeth.
- A ragged red loincloth, spiked bracers, a shoulder guard, spiked anklets and claws on its feet.
- A bone cleaver in its right hand, with jagged teeth along the back of the blade.
- Shirtless, barefoot, and scaled up to 1.2× size.

The goblin in the reference picture had dark green skin, and the first version followed that. After seeing it, I still felt red had more rage to it, so it went back to red.

![The new Rage Goblin (front, side, back, poses)](rage_goblin.jpg)

### New move: also classified

With a meaner look, it needed a meaner move. The old "charge up" move is gone, replaced by something that fits the word *rage* much better. One hint: this move is about **you**. Think before you hit it 😏

As for the animation, the new move is just frantic hacking, faster than usual, with the whole goblin shaking. When it dies, it borrows from the dirty goblin's greatsword: it falls backward hugging the cleaver, the blade slams onto its own belly, and its arms and legs bounce up.

![Top: frantic hacking. Bottom: death (falling backward with the cleaver)](rage_moves.jpg)

### No clipping allowed

The first version of the swing borrowed the longsword's "raise overhead, then chop down." The problem is that the bone cleaver is wide, and when it went overhead the whole blade stabbed straight into the goblin's ear.

So now it goes: cleaver raised in front of the right shoulder → a fast chop down → **stop, whole body jolts** → lift and pull to the right → sweep across to the left → recover. That little pause in the middle matters a lot. It's what gives the swing its weight. The new move is several rounds of chop-and-sweep with no pause, which looks much more out of control.

The clipping checker got upgraded to handle the bone cleaver too: attack, new move, idle and death all come out to **0 frames of clipping**.

![Chop → pause → sweep → recover](rage_swing.jpg)

## Odds and ends

### 3D no longer blurry on big screens

The scarecrow on the prep screen looked hazy on a big monitor. That's because the 3D was drawn on a small 1280×720 canvas and then stretched to fill the screen. Text and buttons get redrawn at the screen's real size, so only the 3D was being blown up.

Now the 3D is drawn at the screen's actual resolution, one pixel per pixel. The health bars and text over the monsters, and the spots you tap to select a monster, are recalculated too, so they line up whether you switch between portrait and landscape or resize the window.

![On a 2× screen: monsters and the text above them are both sharp](hires_3d.jpg)

### The goblin's socks

Goblins have pink cloth wrapped around their ankles, and their green shins were poking right through it. The wraps were straight rings while the shins are angled, and even more so when the knees bend during walking. Making the wraps a bit bigger and the bottom of the shin a bit slimmer did the trick.

![Goblin feet: the wraps no longer get poked through](goblin_socks.jpg)

## Treant: joining the low-poly club

Last patient of the day. Following the 12/7 plan to turn every monster low poly, it was the treant's turn.

The body is an eight-sided trunk with one flat face right at the front, and the face and bark lines sit on it: big dark eyes with a little purple glow, blush, and a tiny smile. On top there's one big and two small clumps of leaves, deliberately pushed a bit uneven so they look more like a real tree crown. The Elder Treant also has a white beard, a mustache and white eyebrows, very much the village elder.

The root feet were moved outside the body, so when the body hops or squishes, the roots stay planted on the ground instead of floating along with it.

![Treant and Elder Treant (front, three-quarter, side, back)](treant_lowpoly.jpg)
![Treant attack](treant_attack.jpg)

## Today's decisions

- The Giant Mimic is now a silver-blue chest with gold trim, no crown. The crown is saved for a future Mimic King.
- The Giant Mimic and the Rage Goblin each have a new move (details classified).
- All 3D monster outlines are the same thickness, and only the silhouette is outlined.
- Rage Goblin: bone helmet, cleaver, bigger body, and it keeps its red skin.
- The swing goes "chop → pause → sweep."

## Next up

Two monsters learned new tricks today, but a few things haven't caught up yet:

- The treant only has its own animations for attacking and getting hit. Its other moves still use the shared ones.
- The trees and rocks in the background still outline every part separately. I might switch them to silhouette-only later.
- The Mimic King doesn't exist yet. The crown is ready and waiting.

That's it for today. I can't shake the feeling that a chest somewhere is watching me 👀

---

You can try the game on itch.io: <https://hayamamkt.itch.io/sigiroll-chronicles>. The current demo is still the 2D version. The 3D work is a separate experiment and isn't in the game yet. If you play it, I'd love to hear what you think in [the survey](https://forms.gle/inYmWGE49dwsY4sH9) 🎲
