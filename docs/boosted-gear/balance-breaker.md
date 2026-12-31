# Balance Breaker

The Boosted Gear's limit, broken: the **Red Dragon Emperor's Scale Mail** over your whole body, with dragon wings on
its back. It is the Boosted Gear's mode 4.

<figure markdown="span">
  ![The Scale Mail](../assets/images/scale-mail-remade.jpg){ loading=lazy }
  <figcaption>The Scale Mail (smooth look) next to a player.</figcaption>
</figure>

## Awakening

Balance Breaker starts locked. There are two ways to unlock it.

**A crisis, in the Boosted Gear Gift.** While an Explosion runs, a hit from a **worthy enemy** that leaves you alive
under **30% health** is a crisis, and Ddraig rolls the awakening (at most once per Explosion). A worthy enemy is another
player, a boss, or anything with at least half your EP.

| Crisis | Chance |
|---|---|
| First | 10% |
| Each miss | +10% |
| Tenth | certain |

A miss gets "Not yet, partner. But I can feel it." A success puts the armour on ("Welsh Dragon Balance Breaker!"),
heals you to half health, and unlocks the Balance Breaker mode for good.

**Ddraig's Bargain.** Before the awakening, Ddraig may offer you a deal when you're close to death. It unlocks an early,
limited Scale Mail at a permanent price. See [Ddraig's Bargain](ddraig.md#ddraigs-bargain).

## Putting it on

1. **Press Balance Breaker.** A countdown starts while you keep fighting: **10 s** at first, trained down to **1 s**
   after 10 minutes worn in total. Pressing again cancels it at no cost.
2. **At zero the Scale Mail forms**, unless the gauntlet was dismissed or another transformation (or Magic
   Interference) is on you.
3. **The cutscene.** The camera takes over. The first time it is a full one of about 13 seconds, remade in **0.5.0**
   and filmed shot for shot after the anime: the jewel on the gauntlet fills with light and bursts green with "WELSH
   DRAGON", the plates slam on one by one in close cuts with "BALANCE BREAKER!" on Ddraig's call, the camera climbs
   through a fan of rays as the wings open, then the jewel's ball of light, the helmet face on, and a wipe of fire back
   to the game. After that it is a short one of 3 seconds.
    - On your own screen a dark crimson backdrop stands in for the world while it plays.
    - You stand still and can't be hurt while it plays.
    - The armour's time limit and upkeep count from the cutscene's end.
    - **Sneak** skips the rest; the armour still forms.
    - Players around you see the poses and effects but keep their own camera.
    - The client setting `cutscenes` turns them off for you, and the armour forms at once.

<figure markdown="span">
  ![The Balance Breaker cutscene](../assets/images/cutscene-balance-breaker.jpg){ loading=lazy }
  <figcaption>The first cutscene, before its 0.5.0 remake: the jewel, "WELSH DRAGON", the armour forming, and the wings.</figcaption>
</figure>

## Wearing it

| | |
|---|---|
| Armour | +20 armour, +8 toughness |
| Knockback resistance | +50% |
| Speed | a little faster, or the [Boost's speed](modes.md#boost) when that is the faster |
| Every hit | 30% less, after armour and Tensura's resistances (not `/kill` or the void) |
| Fire | vanilla fire does nothing and never sets you alight; Tensura's flame spells and skills hurt half |
| Flight | creative-style; the wings unfold with a whoosh as you take off, and you lean into it flying forward |
| Upkeep | 0.6% of your max magicules per second |
| Time limit | 3 minutes |

Your worn armour, elytra and cape are hidden under it.

**A fire dragon's armour.** The 30% cut and the fire immunity are the same in Ddraig's Bargain armour and in the
[Juggernaut Drive](juggernaut-drive.md) dragon.

**A race's wings.** In the armour, your race key on the ground stays silent and the armour's wings stay as they are. In the air it starts your flight.

### The Boost inside

Charging starts by itself at the normal pace, a stack every 10 seconds up to your form's cap, and your bare fist gets the ×2ⁿ the whole time, no Explosion
needed. There is no body strain. Dragon Shot and Transfer still spend the stacks, and charging just carries on.

**Each Boost press adds a stack at once** (since 0.2.35), at the usual price and with no cooldown, as far as your max EP reaches. Past that, the charging
takes you the rest of the way.

| Max EP | A press reaches | Power |
|---|---|---|
| Under 6,250 | 1 stack | ×2 |
| 6,250 | 2 | ×4 |
| 12,500 | 3 | ×8 |
| 25,000 | 4 | ×16 |
| 50,000 | 5 | ×32 |
| 100,000 | 6 | ×64 |

- **Your form's cap** is still the top: 2 in the Initial form, 5 in Base and 6 in the Gift. All six stacks cost 6,300 magicules.
- **Every press** has its gem flash, its BOOST! and its "Boost!" clip, overlapping if you tap fast.
- **Past your reach,** "Your body can't push it any faster. The Boost climbs on by itself." Ddraig tells you so once.
- **After a Dragon Shot or a Transfer,** tapping climbs back at once. A [rage burst](#the-rage-meter)'s extra stack can be pressed back too.
- **The Bargain's armour** takes presses too, up to your form's cap.
- **In a [rival fight](../divine-dividing/index.md#rival-fights)** the press does nothing, and the Boost keeps the fight's pace. [Juggernaut Drive](juggernaut-drive.md)'s dragon has
  its own pace too.

Server owners can move the line with `scaleMailPressFullEp` or turn presses off with `scaleMailBoostPress`. [Lore mode](../lore-mode.md#the-boost) goes further: a press there
reaches as far as your EP allows, past the form's cap.

## The wings and the tail

Since **0.2.35** the wings are modelled after the anime: a high wrist with a gold horn, stepped plates along the top, fingers set with dark diamonds, and pale leather between
the bones, with folds, mottling and faint veins. The thrusters are built into the back plate. On the ground the wings fold away, as they always did.

**The armour is alive:**

- **The wings** answer your flight. They burst open with an overshoot as you take off, beat heavily as you hover, grow and quicken as you climb, and sweep toward your feet
  flat out, then settle when you stop.
- **Only the leather moves.** The red bones stay rigid, and each panel of leather bellies and ripples between them.
- **The tail** follows your movement, on the ground too. It streams out on a sprint, swings on a turn or a step, whips as you land, and lashes now and then when you stand still.

The client setting **Living wings** (`wingMotion`) turns all of it off.

<div class="grid" markdown>

<figure markdown="span">
  ![The Scale Mail hovering, wings spread](../assets/images/scale-mail-wings-remade.jpg){ loading=lazy }
  <figcaption>The wings in a hover.</figcaption>
</figure>

<figure markdown="span">
  ![A close view of the wings' leather](../assets/images/scale-mail-leather.jpg){ loading=lazy }
  <figcaption>The leather's folds and veins.</figcaption>
</figure>

</div>

## Promotion's forms

A Pawn in the armour can promote anywhere, and the armour changes shape: a fast Knight, a heavy Rook, a Bishop with cannons, and the crimson True Queen. See
[Promotion's armour forms](promotion-forms.md).

## The rage meter

Taking hits fills it: a hit for your whole health bar gives 35%, counted before armour. Each bare-handed hit you land
adds a little too. It drains after 10 seconds out of a fight.

When it is full: **"Boost! Boost! Boost!"** Quick half-stack boosts (×1.41 each) take you **one stack over your cap**
(×128 in the Gift form), and that extra stack stays until the armour comes off. A dark red aura wraps you, pulsing with
each boost, and the edges of your screen throb red.

<figure markdown="span">
  ![A rage burst](../assets/images/rage-burst.jpg){ loading=lazy }
  <figcaption>A rage burst: "BOOST! BOOST! BOOST!"</figcaption>
</figure>

!!! danger "Near death"
    If the rage meter fills while you are under 20% health, something else answers instead. See
    [Juggernaut Drive](juggernaut-drive.md).

## Ending it

Press the mode again or dismiss the gauntlet. Your stacks are released (the Boost cooldown starts) and Balance Breaker
goes on a cooldown that depends on how it ended:

| How it ended | Balance Breaker cooldown |
|---|---|
| You let go within the first 1.5 minutes | 60 s |
| You let go after that | 5 minutes |
| The 3 minutes ran out | 5 minutes |
| Death, or something removed it | 60 s |
| **Your magicules ran out**: the armour shatters | 5 minutes, plus Weakness and Slowness for 60 s |
| The early Scale Mail from the Bargain ended | 10 minutes |

Letting go yourself with **under 5 seconds of magicules left** counts as running out. Ddraig warns you when you have
about 20 seconds left.

## The panel

In the armour the Sacred Gear panel reads **SCALE MAIL**:

- a gold ring for the countdown;
- the rage meter under your stacks, with the time left; the clock turns orange once letting go would cost the 5 minute
  cooldown;
- an orange ring and a gold extra pip during a rage burst;
- your Balance Breaker key, with Cancel or Release.

!!! note "Operators and testing"
    `/tensura edit ability mastery @s dxdtensura:boosted_gear max`, then get hit hard by another player or a boss during
    an Explosion until it awakens.
