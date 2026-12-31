# Lore mode

A game rule, added in **0.2.0**, that makes the Longinus gears as strong as they are in the story, and corrects the other
places balancing moved the mod away from it. It's for one world, and it's off by default. With it off, the game plays exactly
as the rest of this wiki says.

<div class="grid" markdown>

<figure markdown="span">
  ![The red panel at 13 stacks](assets/images/lore-panel-red.jpg){ loading=lazy }
  <figcaption>13 stacks, ×8,192, and the magicules' clock in place of a time limit.</figcaption>
</figure>

<figure markdown="span">
  ![The red panel at 23 stacks](assets/images/lore-panel-red-high.jpg){ loading=lazy }
  <figcaption>Past the pips, the panel counts: 23 stacks.</figcaption>
</figure>

<figure markdown="span">
  ![The white panel](assets/images/lore-panel-white.jpg){ loading=lazy }
  <figcaption>White: a pig Divided past every normal cap.</figcaption>
</figure>

</div>

## Turning it on

- **For a new world:** it's **Lore Mode** in the game rules on the Create World screen, in the Player section.
- **In a world you're playing,** as an operator:

```
/gamerule dxdLoreMode true
```

It acts at once, and you can flip it at any time. Flipping it off takes back what only it allowed: stacks over your normal cap
drop, an armour worn past its normal limit ends, and copies with no timer fade. Divides already landed wear off as usual.

It's the only switch. The numbers are in [`[lore_mode]`](reference/configuration.md#lore_mode), and none of them does anything
with the rule off.

## What changes

| | Normal game | Lore mode |
|---|---|---|
| [Boost's limit](#the-boost) | By the gauntlet's form | By your max EP, up to 30 stacks |
| Boost in the Scale Mail | A press reaches as far as your max EP does, up to your form's cap | A press reaches your limit |
| What the Boost multiplies | Bare fists | Every hit you land |
| Boost after a release | A 30 s wait | Ready at once |
| Transfer | Half the extra power | All of it |
| [Scale Mail time limit](#the-scale-mails) | Yes, with an upkeep | None, with 0.1% upkeep a second |
| Cooldown after the armour | 60 s, or 5 minutes after a long wear | Always 60 s |
| The Bargain's armour | 30 s | 10 s |
| [Divide](#divide) in the white armour | On a timer, up to a cap | A press each, up to 30 on one target |
| [The compress](#the-compress-and-half-dimension) | Vanishes mobs only, once per armour | Also bosses and players, no once-only |
| [Penetrate](#penetrate) | Up to Guardian | Past every level, armour and the Scale Mails' cut too |
| [Durandal](#durandal) | Burns a Devil | No burn, and full strength for the crystal's factor |
| [Promotion](#promotion) | A 60 s wait, the Queen pays | No wait, the Queen pays nothing |
| [The Evil Pieces](#the-evil-pieces) | Small bonuses | What they give in the story |
| [Promotion's armour forms](#promotions-armour-forms) | 0.6% to 2.5% upkeep, the True Queen has a price and a wait | 0.1% to 0.5% upkeep, no price or wait |
| [Sword Birth](#sword-birth) | 2 copies that fade | 16 copies that don't fade with time |
| [Forbidden Balor View](#forbidden-balor-view) | 2 to 6 s stops | Twice as long, a player still 3 s at most |
| [True Longinus](#true-longinus) | Holy damage equal to the hit | Three times the hit, and half prices |
| [Annihilation Maker](#annihilation-maker) | 4 to 10 Shadow, 4% held a point | Twice the Shadow, half the held magicules |
| [Incursio](#incursio) | A plate cuts its kind by 8% | By 16% |

## The Boost

### Your limit

Your body is the limit, as Issei's is: **one stack each time your max EP doubles from 100**. It's never less than your form's
cap, and never more than 30. It follows your max EP live.

| Max EP | Limit | Multiplier |
|---|---|---|
| 1,000 | 3 | ×8 |
| 6,400 | 6 | ×64 |
| 20,000 (Middle-class) | 7 | ×128 |
| 100,000 (High-class) | 9 | ×512 |
| 400,000 (Ultimate-class) | 11 | ×2,048 |
| 1,000,000 | 13 | ×8,192 |
| 10,000,000 | 16 | ×65,536 |
| 100,000,000 | 19 | ×524,288 |

A rage burst's +1 and the dragon's +2 go on top, still never past 30. Rival fights keep their own lift if it's higher.

### Its price

A stack up to your form's cap costs what it always did. Past the cap, every stack costs the last price under it: 200 magicules
in the Initial form, 1,600 in Base, 3,200 in the Gift. The dragon's stacks stay free, and body strain outside the armour stays.

### Its pace

| Where | By itself | By press |
|---|---|---|
| Gauntlet | 1 stack every 10 s, up to your limit | As usual: start charging, release an Explosion |
| Scale Mail | 1 every 10 s, up to your form's cap | 1 per press, up to your limit |
| The Bargain's armour | 1 every 5 s, up to your form's cap | 1 per press, up to your limit |
| The red dragon | 1 every second, up to your form's cap + 2 | 1 per press, up to your limit + 2 |

- A press has **no cooldown**. Every press counts, with its gem flash, its BOOST! and its clip, overlapping if you tap fast.
- At your limit the action bar says "Your body can't take any more." There's no stack and no price.
- During a rage burst a press does nothing, since the burst fills your stacks itself, to your limit + 1 for free.

### Every hit

In an Explosion or the armour, ×2ⁿ applies to **every hit you land**: your fist, a held weapon, Tensura's skills, magic,
projectiles and race powers.

- **Not added again:** Dragon Shot, both Longinus Smashers and the dragon's shockwave, which already carry the Boost, and
  Ascalon's holy strike, a share of a hit that already has it.
- **Not counted:** a hit on yourself, damage over time from an effect (burning, poison, a holy burn and the like) and your
  pets' or subordinates' hits.
- It doesn't touch your defence, and the Boost's speed keeps its +100% cap.

### After a release, and Transfer

Boost is **ready at once** after a release, though the Explosion still lasts 15 seconds. A **Transfer gives the whole ×2ⁿ**, to one
target, as in the story. Its reach and 30 seconds stay, and so does the
[overload](divine-dividing/balance-breaker.md) on a white rival.

## The Scale Mails

Both armours, red and white:

- **No time limit.** It lasts until you end it or your magicules run out, and the panel's clock shows what they can still pay.
- **Upkeep is 0.1% of your max magicules a second**, about 17 minutes from full.
- **The cooldown is always 60 seconds** when you let go. Running dry still means 5 minutes and exhaustion.
- **The Bargain's armour lasts 10 seconds**, as in the story. It still has no flight, and its 10-minute cooldown stays.

## Divide

### In the white armour and the white dragon

- **Each press lands one more Divide** on what you look at, on bosses too, up to **30** on one target. There's no cooldown, only half
  a second between presses so each slash plays out.
- The chain keeps its pace and stops at the normal cap. Past that it's your presses, so a strong enemy can't overflow your gauge
  without you asking.
- **The strain gauge stays.** Energy you can't hold fills it, your wings vent it, and overflowing it breaks the armour.

### Outside the armour

Still one every 10 seconds, but the chain doesn't stop at 3 Divides, or a boss's 2. It runs up to 30, for as long as the target stays in
range.

### The red Scale Mail, with Albion's power

Each press of [Divide](boosted-gear/divide.md) lands one more, half a second apart, also in the red dragon. **The life price
stays:** 2% a Divide, and at the 50% floor Ddraig refuses it. That's about 25 presses from full.

### Strength, the refusal and the wings

- **No cap on strength from Divides.** The bonus is still only what the target lost, so a weak mob still gives little.
- **The refusal reaches the armour too:** a Divide press or chain on something over 10 times your max EP is refused, as Vali couldn't
  Divide Loki. Half Dimension and Compression Divider aren't refused.
- **Flying on the wings is free.**

## The compress and Half Dimension

| Target | The compress |
|---|---|
| A mob at or under 70% of your max EP, or drained to 5% | Vanishes, as usual |
| A boss or a player at or under **50%** of your max EP | **Vanishes** |
| A boss or a player above that | Only compressed |
| Rias, or anything invulnerable | Only compressed |

- It still takes the white armour, full mastery and a target at its normal cap of Divides.
- It works **more than once** in an armour, and **Compression Divider and Half Dimension have no wait**.
- **A vanish is a real kill.** It counts as yours, with loot and EP. It goes past the
  [White Dragon Emperor](world/white-dragon-emperor.md)'s hit cap, as a win with his jewel. Totems and Tensura's death saves don't stop
  it.
- **On a player**, it follows the server's own PvP and team rules, and creative and spectator players can't be targeted. Rias's flyer can
  still catch someone who vanishes.

## Penetrate

With [Penetrate](boosted-gear/penetrate.md)'s toggle on, a gear hit also goes past Tensura's top barrier level, through vanilla
armour and through both Scale Mails' cut. Its 0.5% price stays. The Emperor's hit cap stays, since that's his fight and not a defence.
Only the gear's own hits penetrate, not a held weapon's.

## Durandal

[Durandal](durandal/index.md) never burns a Devil wielder. The Artificial Holy Factor is as strong as the natural one, and a Durandal
Replica has one fifth of the wave and the strike, in anyone's hand, and its attack grows only to about 32.

## Promotion

[Promotion](races/peerage.md) has no wait between Promotions, and a promoted Queen pays nothing. Enemy territory and the King's word
still decide when it works.

## The Evil Pieces

Every piece gives what it gives in the story, in place of its [normal strengths](races/peerage.md#the-pieces-strengths):

| Piece | Strengths |
|---|---|
| **Knight** | +60% speed (in the air too, outside an armour form), +1 attack speed, 25% to dodge melee and projectiles, walks up a full block. It gives up 4 armour |
| **Bishop** | +100% max magicules, +100% regeneration, +100% Demonic Power, magic 25% cheaper, chanting 50% faster |
| **Rook** | +1 attack per doubling of base max EP from 100 (at least +2, +9 at 100,000 EP), +12 armour, +8 toughness, no knockback, 30% off every hit, hits that throw further, mining twice as fast. It gives up 10% speed |
| **Queen** | All of it, with no weak points |

- **A Rook's cut** doesn't add to a Scale Mail's. The higher one counts.
- **Mob servants** get the same, by their own EP.
- **A Longinus holder's** [growth](races/peerage.md#growing-into-your-pawns) multiplies the strengths, not the traits, the cut or the weak points.
- Flipping the rule changes your numbers within a second, and a mob servant's at once.

The numbers are the `piece*` options in [`[lore_mode]`](reference/configuration.md#lore_mode).

## Promotion's armour forms

[The forms](boosted-gear/promotion-forms.md#in-lore-mode) cost far less: 0.1% upkeep for the Knight and Rook, 0.25% for the Bishop and 0.5% for the True Queen, who has no entry
price and no wait. The shots keep their price.

## Sword Birth

[Sword Birth](sword-birth/index.md) holds up to **16 copies**, and they don't fade with time. A dropped copy still fades, and so does one
replaced in the same hand or held at death.

## Forbidden Balor View

Every stop of [Forbidden Balor View](balor-view/index.md) lasts **twice as long**, and its panel's seconds say so. A player is still stopped
for 3 seconds at most.

## Salvation Rose

[Cycle of Salvation](salvation-rose/index.md#cycle-of-salvation) has no time limit. [The witch's](salvation-rose/index.md#the-witch) legs
strike 5 times as hard and reach twice as far, her pull reaches 48 blocks and drains three times as hard, and her raging strikes come twice
as often. On a server, Lore mode also lifts the [40% cap](reference/multiplayer.md#player-against-player) on one blow against a player.

## True Longinus

[True Longinus](true-longinus/index.md)'s holy damage on a dark being is **three times** the hit, Holy Radiance burns **10%** a second, the
Extension reaches **128 blocks**, and every price is halved. In its Balance Breaker the treasures' cooldowns are halved, the General bursts
for **10 ×** over 12 blocks, and there is no time limit.

## Annihilation Maker

[Annihilation Maker](annihilation-maker/index.md) has **twice the Shadow**, and each monster holds half the magicules. Shadow Maw costs half,
monsters form in half the time, a dead one's Shadow grows back in half the time, Shadelings come twice as fast, and an Anti-monster's 40%
are **80%**.

## Incursio

[Incursio](incursio/index.md)'s plates cut their kind by **16%** each, up to 80%. The armour's upkeep is the same, so it lasts as long as in
the normal game.

## What stays the same

- The Scale Mails' awakening and its countdown, stats, flight, the flat cut, Ddraig's fire and the white halving.
- The Juggernaut Drives' fuel, life debt and aftermath, though they take the same presses.
- Reflect and Reduce, the Brave Saints' hands and Twilight Healing's price. The story gives them no numbers.
- The [House powers](races/houses.md).
