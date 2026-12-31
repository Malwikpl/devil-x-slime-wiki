# Incursio

A fourth Sacred Gear of our own, added in **0.5.0**: a living armour made from a dragon, kept sealed in a key sword.
Call it and you fight in white plate and a long cape, with your fists first and the spear **Neuntote** for two moves.
The armour is alive: it learns what hurts you, bites back, hides you and drops you from the sky. It is a Tensura
**Unique Skill** (`dxdtensura:incursio`), and only **one player in a world** can hold it.

!!! note "More comes in the next update"
    The armour can grow twice more when you're cornered: the two **Molts**, and the **Hunger** they feed. They come in
    the next update, and the `Molt` mode waits until then.

## Getting it

- **Only the reincarnation roll**, at the same odds as the other gears, and only for a
  [human](../getting-started/first-gear.md#only-in-humans).
- **One holder per world.** While someone holds it, the roll skips it and every other way to gain it is refused. It is
  free again when its holder loses it or an operator releases it (an away holder loses it at their next login). With
  the server's auto-release on, a holder away for that many days loses it too, as with Divine Dividing.
- Learning it costs 30,000 magicules.
- **One Sacred Gear per player.** A holder reborn as another race in Tensura's race menu loses it.
- It isn't a Longinus. Its holder counts as a dragon **only while the armour is on**, so [Ascalon](../boosted-gear/ascalon.md)
  and the rest that hunt dragons hurt more then, and not a moment longer.

## Modes

| # | Mode | Opens at | Price | Cooldown new / mastered |
|---|---|---|---|---|
| 0 | **Call / Release** | the start | none | 20 s / 10 s after the armour comes off |
| 1 | **Neuntote Lunge** | the start | 3% | 6 s / 3 s |
| 2 | **Neuntote Cast** | 25% mastery | 5% | 14 s / 8 s |
| 3 | **Unseen** | 25% mastery | 6% | 40 s / 25 s after it ends |
| 4 | **Molt** | the next update | | |
| 5 | **Descent** | 75% mastery | 10% | 45 s / 25 s |

Prices are a share of your max magicules. Every mode but Call works only in the armour. The mode key and the
[mode wheel](../getting-started/mode-wheel.md) skip a mode until it opens.

## The Call

Out of the armour, the key starts the Call. It costs nothing, and it needs **solid ground under you**, because the sword
is driven into it: in the air, in water or riding something it is refused with "Incursio needs the ground under you."

- **The first Call is filmed**, about 20 seconds. You drive the sealed key sword into the ground, its jewel wakes and
  its guard flies open in sparks and blue lightning, red light runs from the point, and behind you a giant chained
  armour rises out of the ground. Its faceplate cracks, the helm opens into a dragon's maw and roars, and its hands
  close round you in a shell of red fire. A helm forms over your face, one eye red. Then the shell bursts in yellow
  light, the cape is thrown wide, and you stand in the armour as a ring of dust runs out.
- **Every Call after** is a second and a half where you stand: the sword planted, the giant flashing behind you, the
  shell and the burst.
- While either plays you can't be hurt and you stand still. In the full scene, mobs within 48 blocks are held still.
  Players never are.
- **Sneak skips** the full scene to the burst. With the client setting `cutscenes` off you always get the short one, and
  the server's `dxdFullCutscenes` game rule plays the full one every time.
- Others near you see the sword planted, the red light, the giant's flash and the burst in the world. Only your camera
  moves.

## The armour

| What | In the armour |
|---|---|
| Damage taken | 20% less |
| Knockback | half |
| Fall damage | none |
| Jump | a block higher |
| Running | 10% faster |

- **Upkeep, no timer.** The armour costs **0.2% of your max magicules a second**, so a full bar lasts 8 minutes 20
  seconds if you spend nothing else. The panel shows it.
- **It comes off** when you press **Release**, when you can't pay the upkeep, and when you die, log out or change
  dimension. The plates break off as shards and the cape burns away.
- Worn armour, an elytra and a cape are hidden under it.
- The client setting `incursioMovingHighlight` lets the light slide over the metal and the cloth as they move. Off, the light is
  painted on.

## The fists

With an **empty main hand**, the attack key is a three-hit chain. With an item in your hand it swings that item as
always.

| Hit | × the fist's attack |
|---|---|
| **Punch** | 1.0 |
| **Hook** | 1.1 |
| **Kick**, which throws what it hits 5 blocks | 1.5 |

The fist's attack is **14**, rising in a line to **34** at full mastery, on top of your own attack.
Every move below is measured in the fist's attack too.

## Neuntote

The spear appears in your hands for its two moves.

- **Neuntote Lunge.** The spear carries you **7 blocks** the way you look, through everything in the way, for
  **1.4 ×**. It stays in your hands for 3 seconds after.
- **Neuntote Cast**, from **25% mastery**. You raise it over your shoulder and throw it **36 blocks** through a line of
  enemies: **2 ×** to the first and **1.2 ×** to the rest. The first one is **pinned** for 1.5 seconds, a boss or a
  player for half a second.

## The living armour

All of this works only while the armour is on, and all of it goes when the armour comes off.

### Adapting

The armour sorts every hit you take in it into one of **nine kinds**, each with its own colour. What a hit is made of
comes before how it came, so a flaming arrow is fire.

| Kind | What counts |
|---|---|
| **Blade and blow** | melee hits, and whatever fits nowhere else |
| **Shot** | arrows and thrown things |
| **Fire** | fire, lava, flames of every kind |
| **Frost and water** | freezing, ice, drowning, water and sea powers |
| **Lightning** | lightning |
| **Light** | light and holy damage |
| **Dark** | wither, black flames, curses, destruction and dark magic |
| **Venom** | poison, stings, corrosion, sickness and drains |
| **Magic and blast** | other magic (wind, earth, gravity, mind attacks) and explosions |

- Each **6% of your max health** a kind really takes from you, after every other cut, grows a **plate** against it. A
  plate cuts that kind by **8%**, and a kind can have 5 (40%).
- The armour holds **5 plates** in all at the start and **9** at full mastery. When it is full, a new plate pushes out
  the oldest plate of another kind.
- **Damage nobody dealt** (lava, fire you stand in, drowning, freezing, a sickness) teaches twice as fast, and with 5
  plates of its kind it does nothing to you any more.
- A ripple in the kind's colour runs over the plates from where you were hit and the armour growls for each new plate.
  The seams glow in the colours you hold, and the panel shows every plate.
- **Plates fade out of a fight.** 20 seconds after the last blow you took or landed, the oldest plate goes, then one
  more every 20 seconds. They all go with the armour.
- It learns nothing from the void, `/kill`, hunger, the world border, or a price you pay yourself.

**Time stops.** Each time stop that catches you in the armour lasts a quarter less than the one before: the whole time,
then 75%, 50% and 25%, and never less. That goes for every time stop in the mod, and the count starts over when the
armour comes off. The server can switch it off with `timeStopAdapts`.

### The Jaw

A single hit that someone or something dealt, worth more than **25% of your max health** after every other cut, is
**halved**: the dragon's head bursts out of the armour where the hit lands and snaps shut on it. Once every **15
seconds**, 10 at full mastery. The fang on the panel shows when it is ready.

### Unseen

From **25% mastery**. The armour fades from the feet up and hides you for **8 seconds**, 15 at full mastery. A second
press ends it early, and the cooldown counts from its end.

- **Mobs lose you**, up to 100 blocks away. Bosses, and anything with at least twice your max EP, still sense you. A
  mob already swinging still lands that one blow.
- **Players** can't see you or your name. They see dust when you sprint and a shimmer from closer than 4 blocks. You
  see your own arms as a haze with a thin pale line.
- Your **first blow** out of it does **1.5 ×** and ends it.
- A hit you take shows the armour for a moment, and Unseen goes on.
- It isn't the game's invisibility: what you wear and hold is hidden with you, and milk doesn't end it. Only you hear
  it start and end.
- With a shader pack, or with the client setting `gearEffects` off, Unseen shows as a faint see-through armour to
  those within 4 blocks, since the haze can't be drawn.

### Descent

From **75% mastery**. You leap **10 blocks** up, hang for a moment, and dive fist first onto whoever you look at or the
spot you look at, up to **24 blocks** away. Everything within **6 blocks** of the landing is hit and thrown 4 blocks
outward: **3.5 ×** the fist's attack in the middle down to **1.5 ×** at the edge. Walls shield what stands behind them.

- It needs **solid ground** to leap from: not from the air, from water or from a mount.
- Under a low roof the leap is lower, and with no room at all it is refused. A Descent that can't be done costs nothing
  and has no cooldown.
- Something that flies is met in the air if the leap reaches it. If not, you land on the ground under it.
- The cracks in the ground are only drawn and fade after a few seconds. **No block breaks.**
- No other move starts until you have landed, and the first fall after a Descent doesn't hurt.

## Lore mode

With [Lore mode](../lore-mode.md) on, a plate cuts its kind by **16%**, up to 80%.

## Mastery and the panel

Mastery is Tensura's bar for the skill, 1,000 points to full. You earn a point for each hit of the fists that hurt
something, each Neuntote move that did, each kill in the armour, and the first plate of a kind each time you wear the
armour. A Descent that hurts anyone earns 3. A hit on something that loses no health, such as Tensura's Training Dummy,
earns nothing.

The panel right of your hotbar shows the red jewel, the mode with its price or cooldown, the upkeep a second while the
armour is on, your plates in their colours, the Jaw's fang and Unseen's ring counting down.

## Settings and commands

- The server's `[incursio]` section holds every number on this page: see
  [Configuration](../reference/configuration.md#incursio).
- `/dxdtensura incursio holder`, `release [player]`, `mastery <percent> [player]`, `call full|short`, `armour off`,
  `plates`, `jaw`, `unseen` and `descent`: see [Commands](../reference/commands.md#incursio).
- `/dxdtensura cutscene play incursio full|short` replays the Call as a preview for anyone, holder or not. Nothing is
  used up, nobody is held, and the armour it shows goes when it ends.
