# Oath of Dawn

A third Sacred Gear of our own, added in **0.5.0**: a knight's holy sword whose blade is hidden in wind. It cuts with
wind and gold light, its scabbard keeps you alive, and it has a dark side: fill its Shadow and the sword falls, and you
with it, into the black armour of the **Fallen Oath**. It is a Tensura **Unique Skill** (`dxdtensura:oath_of_dawn`), and
only **one player in a world** can hold it.

## Getting it

- **Only the reincarnation roll**, at the same odds as the other gears, and only for a
  [human](../getting-started/first-gear.md#only-in-humans).
- **One holder per world.** While someone holds it, the roll skips it and every other way to gain it is refused: "Oath
  of Dawn already has a holder in this world." It is free again when its holder loses it or an operator releases it (an
  away holder loses it at their next login). With the server's auto-release on, a holder away for that many days loses
  it too, as with Divine Dividing.
- Learning it costs 30,000 magicules.
- **One Sacred Gear per player.** A holder reborn as another race in Tensura's race menu loses it.
- No dragon lives in it, and it isn't a Longinus.

## Modes

The same five keys serve both forms.

| # | Light form | Fallen Oath | Opens at | Price | Cooldown new / mastered |
|---|---|---|---|---|---|
| 0 | **Summon / Dismiss** | **Summon / Dismiss** | the start | none | none |
| 1 | **Gale Release** | **Dark Blast** | the start | 3% | 8 s / 4 s |
| 2 | **Burst Step** | **Dark Burst** | the start | 2% | 6 s / 3 s |
| 3 | **Dawnbreak** | **Duskfall** | 25% mastery | 15% (Duskfall 20%) | 60 s / 30 s |
| 4 | **The Fall** | **Rise** | 50% mastery and a full Shadow | none | 3 minutes after the form ends |

Prices are a share of your max magicules. The mode key and the [mode wheel](../getting-started/mode-wheel.md) skip a mode
until it opens.

## The sword

- **Summon** calls it out of a gust into your main hand, and **Dismiss** unravels it into wind. It has no sheath.
- You hold it **in both hands**, in your own view and from outside.
- **The wind veil.** The gold-and-blue hilt shows, and the blade is a swirl of pale wind in its shape. The blade is
  **bare**, silver with gold engraving, for 5 seconds after Gale Release, while Dawnbreak charges, and for 10 seconds
  after it.
- It's an item in your main hand. It can't be dropped, stored or held by anyone else, and it goes back into the wind
  when you die, dismiss it, change slot or log out. With no room to free your hand, it stays away.
- **Its attack is 16**, rising in a line to **40** at full mastery. "The blade's attack" below is your whole attack
  while you hold it, your own strength included.

## The cut chain

With the sword out, the attack key plays the next of **three cuts**, each click one cut.

| Cut | What it is | Hits | × the blade's attack |
|---|---|---|---|
| 1 | **The falling diagonal**, wound up over the right shoulder | a 140° arc, 3.5 blocks | 1.0 |
| 2 | **The rising cut** back up to the right | a 140° arc, 3.5 blocks | 1.0 |
| 3 | **The thrust**, with a lunge. It throws a crescent of wind | a line 4 blocks long, then the crescent 4 blocks on, 2.5 wide | 1.0, the crescent 0.6 |

- A click within about a third of a second of a cut's end goes on to the next cut. Later, the chain starts over.
- **With the blade bare** every cut does **20% more** and lunges **2 blocks** in gold light.

## Gale Release

A quarter second of wind winding round the blade, then a tunnel of wind **14 blocks long and 3 wide** bursts out along
your look: **1.6 ×** the blade's attack and a hard throw back. It never goes through a wall and breaks no block. The
blade flashes bare at the release and stays bare for 5 seconds.

## Burst Step

A burst of blue light throws you **8 blocks** the way you look, up included, and cuts everything on the path for
**1.2 ×**. You're unhurt for its fifth of a second. It stops at walls, never ends inside a block, and works once in the
air before you land.

## Dawnbreak

From **25% mastery**. Hold the key: the wind tears off the blade, you raise it in both hands, and light climbs it into a
pillar. You walk at about a third of your pace while holding.

- **The charge.** A quick press is **60%** strength, and 2 seconds of holding is full. Held for 6 seconds, it fires by
  itself.
- **Released**, one swing down sends a wave of gold light along the ground, **40 blocks long and 9 wide**, for **4 ×**
  the blade's attack at full charge.
- **From 75% mastery** the wave is **12 wide**, and a pillar of light rises where it ends: **2 ×** to everything within
  6 blocks.
- **It's holy:** harder on Devils, the undead and Stray Devils. A Devil holder isn't burned by their own light.
- **Every Dawnbreak is filmed:** 7 seconds the first time, 3 seconds after. Mobs within 48 blocks are held still while
  it plays, you can't be hurt, and Sneak skips it.
- The blade stays bare for 10 seconds after it.

## The scabbard's gift

In the light form, with the sword out:

- you heal **1% of your max health every 2 seconds**;
- **once every 10 minutes**, a hit that would kill you leaves you at 1 health instead, with a gold flash and 2 seconds
  in which nothing hurts you.

The gift is off in the Fallen Oath and for 60 seconds after it. The panel shows when it comes back.

## The Shadow

The panel shows a Shadow from 0 to 100. It fills as you fight:

| What | Shadow |
|---|---|
| Each 2% of your max health you lose | +1 |
| Each foe you hit (at most 2 a second) | +1 |
| Each kill | +4 |

- It fills **1.5 times faster** at night or in Hell, and 1.5 times faster for a Devil or Fallen Angel holder, at most
  twice as fast in all.
- After 30 seconds out of a fight it drains, 1 every 2 seconds. A full Shadow waits a minute first.
- It's kept when you log out. It doesn't fill in the Fallen Oath or for 60 seconds after it.

## The Fall

From **50% mastery**, with a **full Shadow**. Dark strands and ribbons rise out of a black pool at your feet, you raise
your hand and bring the sword down, the ground cracks under the swing, and black armour climbs you plate by plate until
the visor shuts.

- **The scene** is about 22 seconds the first time and 2 seconds after. Mobs within 48 blocks are held still while it
  plays, you can't be hurt, and Sneak skips it.
- The Fallen Oath's **song** plays from the Fall's first second and through the form, on the Jukebox volume slider. The
  client setting `fallenOathSong` turns it off, and so does `gearSongs` on `OFF`.

## The Fallen Oath

Black plate with glowing red veins, a visor over the eyes, and the sword turned black with no wind round it.

- **1.3 ×** the attack, **15% less** damage taken, **10% faster**. No scabbard's gift.
- **It lasts while the Shadow burns** from 100 to 0: **45 seconds**, or **75** at full mastery. Each kill gives 3
  seconds back. The panel counts it down.
- **Rise** ends it early. Death and logging out end it at once.
- After it: 60 seconds with no gift and no Shadow gain, and the Fall cools for 3 minutes.

### The dark chain

The three cuts become heavier and slower: an overhead chop, a wide flat sweep, and a **slam** that bursts black flame
**3 blocks** round its point for **0.8 ×**.

### Dark Blast

A blast of black and red, **18 blocks long and 4 wide**: **2 ×** the blade's attack, a hard throw back and 3 seconds of
Slowness II.

### Dark Burst

The dash is **10 blocks** for **1.5 ×** on the path, and where you stop a ring of black flame hits everything within
**3 blocks** for **0.8 ×**.

### Duskfall

From 25% mastery, held and released as Dawnbreak. A black wave with a red edge runs **48 blocks, 11 wide** (14 from 75%
mastery) for **5 ×** the blade's attack at full charge. It is not holy.

- **The trench.** The wave cuts a trench a block deep along its path, and where it ends the ground bursts into a crater
  7 blocks in radius.
- **The great Duskfall.** From 75% mastery, a **full charge** raises a black dome **64 blocks** in radius where the wave
  lands. It hits everything inside for **2 ×** as it implodes and leaves a crater 24 blocks in radius. Its scene is
  about 14 seconds. After it, Duskfall is **spent until your next Fall**.
- **Blocks break only where the world allows it:** with the `mobGriefing` rule and Tensura's skill griefing on, and
  never inside a claim. The damage lands either way.

## Looks

The client setting `fallenOathLook` picks the Fallen Oath's armour, visor and effects: `REMAKE` (the default) or
`CLASSIC`, the first ones, kept to compare.

## Mastery and the panel

You earn 1 mastery point for each move that hits and each kill with the sword, 3 for each Dawnbreak or Duskfall that
hits, and 5 for each Fall.

The panel right of your hotbar shows the mode with its price and cooldown, Dawnbreak's charge, the Shadow, and in the
Fallen Oath the seconds left. After the form it shows when the scabbard's gift returns.

## Settings and commands

- The server's `[oath_of_dawn]` section holds every number on this page: see
  [Configuration](../reference/configuration.md#oath_of_dawn).
- `/dxdtensura oath_of_dawn release <player>`, `holder`, `mastery <percent>` and `shadow <0-100>`: see
  [Commands](../reference/commands.md#oath-of-dawn).
