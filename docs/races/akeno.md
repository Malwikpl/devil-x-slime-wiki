# Akeno Himejima

Akeno Himejima, the Priestess of Thunder, is [Rias's](rias.md) Queen. An NPC, added in **0.5.0**. There's one Akeno per
world, in the clubroom beside Rias from the start. She holds her Queen piece outside Rias's 15, so every piece, the
Queen too, stays open to players.

She, Rias and [Asia](asia.md) share one kind of whole-body model: pixel-art faces, and long hair in overlapping strands that
hangs, bends and follows them as they move. The three models are Malwik's.

## At home

In the clubroom she stands by Rias's desk, sits on a sofa, looks out of the window, and can't be hurt. A hit on her
counts as a hit on Rias. Talk to her:

- **Tea, please** fills your magicules and aura, once an in-game day. It's not for someone who hit her or Rias in the
  last 5 minutes.
- **Practise with me** gives a [Holy Lightning](holy-lightning.md) holder 25 mastery points once an in-game day.

## Out with you

Rias's servants can take her along (**Come with me**, one player at a time). Asia can be out at the same time. She
follows a few blocks behind, and past 24 blocks she catches up by a circle.

She only assists. She strikes:

- what attacks you, your allies or her;
- what hurt you or her in the last 10 seconds;
- what you hit in the last 10 seconds.

She strikes a player only in defence, and never anything you spare.

## Her lightning

She raises her hand, and half a second later Holy Lightning falls, at High-class strength.

| Strike | Damage | Radius | Every | When |
|---|---|---|---|---|
| **Holy Lightning** | 48 holy, with the holy burn | 2 blocks | 5 s | by default |
| **Increased Power** | 144 holy, with the holy burn | 3 blocks | 7 s | on a target with 200 max health or more |

- The bolt hurts only what she's fighting, so a village is safe beside her.
- **Her kills are yours:** the experience and the loot.
- **Her magicules** pay for each strike. Under 10% she stops and says so. She strikes again from 50%, and refills from
  empty in 10 minutes.

## Danger

Out, she can be hurt, and what she strikes may turn on her. The blow that would kill her knocks her out instead: she's
taken home and rests until the next in-game day.

**Go home** sends her back. Logging out, leaving Rias, an hour out (`asiaOutMinutes`, shared with Asia) or going where
our circles can't open ends it too, and if you die she comes back when you respawn.

## Her voice

Her lines show in the speech box in black and violet with thunder gold.

## What she can't be

Named, taken by Evil Pieces or Brave Saints' cards, mind-controlled, possessed, plundered or commanded by Excalibur
Ruler.

## Commands and settings

See [Commands](../reference/commands.md#akeno-himejima) and [`[akeno]`](../reference/configuration.md#akeno).
