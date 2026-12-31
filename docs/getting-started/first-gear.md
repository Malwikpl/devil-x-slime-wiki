# Your first Sacred Gear

Devil x Slime's Sacred Gears are Tensura **Unique Skills**. There are twelve: the rival Heavenly Dragons, Asia's healing
rings, Kiba's swords, Gasper's eyes, Saji's lines, Cao Cao's spear, Leonardo's monsters, and four gears of our own:
Salvation Rose, Crimson Elegy, Oath of Dawn and Incursio.

| Sacred Gear | Inside | What it is |
|---|---|---|
| [Boosted Gear](../boosted-gear/index.md) | Ddraig, the Red Dragon Emperor | A crimson gauntlet that doubles your power again and again |
| [Divine Dividing](../divine-dividing/index.md) | Albion, the White Dragon Emperor | Wings of light that halve your enemy's power and take it for you |
| [Twilight Healing](../twilight-healing/index.md) | no dragon | Two silver rings that heal with a touch, arrows of light and a field |
| [Sword Birth](../sword-birth/index.md) | no dragon | Fading copies of swords, in your hand or bursting out of the ground |
| [Forbidden Balor View](../balor-view/index.md) | no dragon | A time stop in your eyes: what you look at hangs in the air until its time is up |
| [Absorption Line](../absorption-line/index.md) | Vritra, the Prison Dragon | Black lines that tie enemies down, drink their power and pass it on |
| [Salvation Rose](../salvation-rose/index.md) | no dragon | A ring with a pink gem and a bow of rose and light: seeking arrows, a rain of arrows and a winged goddess form |
| [True Longinus](../true-longinus/index.md) | no dragon | Cao Cao's holy spear, the strongest Longinus: a blade that extends, a spinning guard, a beam of light, and the Seven Treasures. One holder per world |
| [Annihilation Maker](../annihilation-maker/index.md) | no dragon | Leonardo's Longinus: monsters made from your shadow that fight for you. One holder per world |
| [Crimson Elegy](../crimson-elegy/index.md) | no dragon | A long curved sword fought with still sheathed: quick-draw cuts, a towering red cut and Red Rain. One holder per world |
| [Oath of Dawn](../oath-of-dawn/index.md) | no dragon | A holy sword hidden in wind: wind cuts, a wave of gold light, and a dark form, the Fallen Oath. One holder per world |
| [Incursio](../incursio/index.md) | a dragon made into armour | A living armour called out of a key sword: fists, the spear Neuntote, plates that learn what hurts you. One holder per world |

## Getting one

**Reincarnate as a human.** When Tensura rolls a human's Unique Skill, all twelve gears are in the roll, with the same
odds as every other skill in it.

- **One Sacred Gear per player.** You can never hold two. If you have one, no other can be given to you in any way:
  "Albion and Ddraig can't share a host.", or "You already carry a Sacred Gear."
- **One Divine Dividing per world.** While a player holds Divine Dividing, the roll skips it. Its other way in is the
  [White Dragon Emperor](../world/white-dragon-emperor.md)'s jewel.
- **One holder per world** for Crimson Elegy, True Longinus, Annihilation Maker, Oath of Dawn and Incursio too: the
  roll skips each while someone holds it.
- **The Holy Factor shuts out the dragons.** A player with the [Holy Factor](../durandal/index.md#the-holy-factor) never
  rolls the Boosted Gear or Divine Dividing. The other gears are fine.
- Tensura's plundering skills can't steal any of them.

### Only in humans

Since **0.1.84**, as in DxD, a Sacred Gear is born only in a human: Tensura's **Human** line (Human, Enlightened Human,
Human Saint, Divine Human).

- **The roll.** Only a human's reincarnation roll has the gears in it. Pick any other race and you roll a normal Unique
  Skill; you never lose a roll to them.
- **Albion's jewel** gives Divine Dividing only to a human.
- **Keeping it.** Your gear stays through everything DxD and Tensura's evolution do to you: an Evil Piece making you a
  Devil, a Brave Saint card making you an Angel, an Angel's fall, Tensura's own evolutions.
- **Losing it.** Pick another race in **Tensura's race menu** (a Race Reset Scroll, the Reincarnation spell) and the gear
  leaves you: Ddraig or Albion says goodbye, and you roll a new Unique Skill in its place. The race menu warns you first:
  "Pick Human to keep your Boosted Gear." Divine Dividing goes back into the roll for someone else. A Juggernaut Drive's
  life debt stays with you.
- **Another road.** Since **0.2.35**, a gear that reaches a non-human any other way leaves within a second, or at their next login: another mod's pick, or another mod's rebirth into a
  race from Tensura's race menu. "A Sacred Gear only lives in a human, so yours left you." You get a new Unique Skill in its place. Evil Pieces, Brave Saint cards, evolution, falling
  and an operator's `/tensura edit` commands keep the gear as before.
- **Gears from older worlds.** A Devil, Angel, Fallen Angel, someone of the Vampire line or a Wight keeps a gear held from before 0.1.84 until their next race-menu pick. Anyone else, on a
  race no lawful road leads to, loses it at their next login, for a new Unique Skill.

So the road to a Devil with a Sacred Gear is Issei's: start human, roll a gear, then take an
[Evil Piece](../races/peerage.md).

<figure markdown="span">
  ![The race menu's warning](../assets/images/rebirth-warning.jpg){ loading=lazy }
  <figcaption>The race menu warns a gear holder first.</figcaption>
</figure>

!!! info "For server owners"
    [`humanOnly`](../reference/configuration.md#sacred_gears) in `[sacred_gears]` turns the rule off. Which races count
    as human is a race tag, `dxdtensura:sacred_gear_hosts`, that a datapack can add to.

!!! note "Operators and testing"
    With cheats on (or operator level 2), you can grant a gear straight away:

    ```
    /tensura edit ability grant @s dxdtensura:boosted_gear
    /tensura edit ability grant @s dxdtensura:divine_dividing
    /tensura edit ability grant @s dxdtensura:twilight_healing
    /tensura edit ability grant @s dxdtensura:sword_birth
    /tensura edit ability grant @s dxdtensura:forbidden_balor_view
    /tensura edit ability grant @s dxdtensura:absorption_line
    /tensura edit ability grant @s dxdtensura:salvation_rose
    /tensura edit ability grant @s dxdtensura:crimson_elegy
    /tensura edit ability grant @s dxdtensura:true_longinus
    /tensura edit ability grant @s dxdtensura:annihilation_maker
    /tensura edit ability grant @s dxdtensura:oath_of_dawn
    /tensura edit ability grant @s dxdtensura:incursio
    ```

    Commands give a gear to any race, for testing.

## Putting it on a key

1. Open Tensura's **Status Menu** (default **B**) and put the skill on one of your ability slots.
2. Press that slot's key. Tensura's defaults are **Z**, **X** and **C** for slots 1 to 3.
3. The first press **summons** the gear ("Boosted Gear!" or "Divine Dividing!"). It costs nothing. Once it is out, each
   press uses the slot's mode.

**Switching modes.** Hold **Left Alt** (Tensura's "Next Ability Mode" key) and press the slot key: the
[mode wheel](mode-wheel.md) opens round the crosshair. Move the mouse toward a mode and let go of Alt, and the key is on
that mode. A quick tap flips back to the mode before. With the client setting **New ability controls** off, Alt + the
slot key steps to the next mode instead, as in Tensura. You can also put a different mode of the same gear on each
slot, so Boost is on Z and Dragon Shot on X, for example.

You can also set a slot with a command: `/ability set <skill> <mode> <slot>`. For example,
`/ability set dxdtensura:boosted_gear 0 1` puts Boost on slot 1.

**Modes you haven't unlocked yet** are skipped when you switch. A slot still set to one just tells you when it unlocks.

## How magicules come back

Since **0.5.0**. Many powers of the mod cost a share of your maximum magicules. What those take comes back at **0.1% of
your maximum a second**, the same for a small pool and a big one, wherever you are: a 4% move in 40 seconds, a 30% one
in 5 minutes. Aura that race powers take as a share works the same way.

- Refill bonuses speed it up. Sleep, potions and drained magicules fill the whole bar.
- What Tensura's own skills and spells take, and powers with a fixed price such as Boost, refill by the place you're
  in, as Tensura always does it.
- Server owners can change the speed: [`gearRefillPercent`](../reference/configuration.md#sacred_gears) in
  `[sacred_gears]`.

## Mastery

Using your gear earns Tensura **mastery** for it, the bar in Tensura's skill screen. Mastery is how the gears grow:

- The Boosted Gear's gauntlet **evolves** at 40% and at 100%, unlocking new modes. See
  [Forms and mastery](../boosted-gear/forms-and-mastery.md).
- Divine Dividing can **Divide deeper** and **fly faster** as its mastery grows, and its Balance Breaker can awaken
  from 40%. See [Divine Dividing](../divine-dividing/index.md).
- Twilight Healing opens **Healing Arrows** at 40% and the **Healing Field** at 70%, and heals more for less once
  mastered. See [Twilight Healing](../twilight-healing/index.md).
- Sword Birth opens **Blade Line** at 40%, its **elements** at 50% and **Blade Ring** at 70%, and lasts longer for less
  once mastered. See [Sword Birth](../sword-birth/index.md).
- Forbidden Balor View opens **Forbidden View** at 40% and **Stop the World** at 70%, and stops longer on shorter cooldowns
  once mastered. See [Forbidden Balor View](../balor-view/index.md).
- Absorption Line opens **Shadow Prison** at 40%, **Blaze Black Flare** at 70% and **Delete Field** at full mastery, with more
  lines as it grows. See [Absorption Line](../absorption-line/index.md).
- Salvation Rose opens **Arrow Rain** at 40%, **Purify** and its Balance Breaker's contract at 70% and the **Wish Arrow** at full
  mastery, and splits its arrows into more as it grows. See [Salvation Rose](../salvation-rose/index.md).
- Crimson Elegy opens **Red Rain** at 40%, its Great Cut hits all round from 70%, and six bolts follow it at full mastery; the
  sword's attack grows from 16 to 40. See [Crimson Elegy](../crimson-elegy/index.md).
- True Longinus opens **Holy Radiance** at 50% and **Spear of Destiny** at 75%, and its Balance Breaker can awaken from
  40%; the spear's attack grows from 25 to 75. See [True Longinus](../true-longinus/index.md).
- Annihilation Maker opens the **Soldier** and **Anti-monsters** at 25%, the **Wyvern** and the **Horde** at 50% and the
  **Goliath** at 75%, and its Shadow grows from 4 to 10. See [Annihilation Maker](../annihilation-maker/index.md).
- Oath of Dawn opens **Dawnbreak** at 25% and **the Fall** at 50%, widens both great waves at 75%, and its dark form
  lasts longer once mastered. See [Oath of Dawn](../oath-of-dawn/index.md).
- Incursio opens **Neuntote Cast** and **Unseen** at 25% and **Descent** at 75%, and holds more plates as it grows. See
  [Incursio](../incursio/index.md).

## The Sacred Gear panel

While your gear is out, a panel to the right of your hotbar shows its state: a ring around the gear's jewel with a
countdown, the gear's name, your power, your form and mastery, and the key of your first slot with its mode. Only you
see it, and **F1** hides it. Each gear's page explains what its panel shows.

## Your partner

The dragon sealed in a Heavenly Dragon gear talks to you (Twilight Healing, Sword Birth, Forbidden Balor View, Salvation Rose, Crimson Elegy, True Longinus, Annihilation Maker, Oath of Dawn and Incursio have no voice, and Absorption Line's Vritra says little). Ddraig (Boosted Gear) and Albion (Divine Dividing) teach you each power the
first time you use it, warn you when you're running low, and react to what you do, in a small speech box above the
panel. The client setting `ddraigLines` sets how much of them you see. See [Ddraig and his Bargain](../boosted-gear/ddraig.md).

## Server owners: the reincarnation roll

Tensura picks the reincarnation Unique Skill from a list in its own config file,
`config/tensura/reincarnation_config.toml`, under `[Skills] startingSkills`. To join that roll, **Devil x Slime writes
its gears into that list** every time a world or server starts:

- `"dxdtensura:boosted_gear"`, switched by `addToReincarnationPool` in `config/dxdtensura-server.toml`;
- `"dxdtensura:divine_dividing"`, switched by `addDivineDividingToReincarnationPool`;
- `"dxdtensura:twilight_healing"`, switched by `addTwilightHealingToReincarnationPool` (in `[twilight]`);
- `"dxdtensura:sword_birth"`, switched by `addSwordBirthToReincarnationPool` (in `[sword_birth]`);
- `"dxdtensura:forbidden_balor_view"`, switched by `addBalorViewToReincarnationPool` (in `[balor_view]`);
- `"dxdtensura:absorption_line"`, switched by `addAbsorptionLineToReincarnationPool` (in `[absorption_line]`);
- `"dxdtensura:salvation_rose"`, switched by `addSalvationRoseToReincarnationPool` (in `[salvation_rose]`);
- `"dxdtensura:crimson_elegy"`, switched by `addCrimsonElegyToReincarnationPool` (in `[crimson_elegy]`), and skipped while
  someone in the world holds it;
- `"dxdtensura:true_longinus"`, switched by `addTrueLonginusToReincarnationPool` (in `[true_longinus]`);
- `"dxdtensura:annihilation_maker"`, switched by `addAnnihilationMakerToReincarnationPool` (in `[annihilation_maker]`);
- `"dxdtensura:oath_of_dawn"`, switched by `addOathOfDawnToReincarnationPool` (in `[oath_of_dawn]`);
- `"dxdtensura:incursio"`, switched by `addToReincarnationPool` in `[incursio]`. Each of these four is skipped while
  someone in the world holds it.

It adds each entry once and leaves the rest of the file alone. Set a switch to `false` and the next start **removes**
that entry, even one you added by hand. If you uninstall Devil x Slime, a leftover entry is harmless: Tensura skips
skill ids it doesn't know.
