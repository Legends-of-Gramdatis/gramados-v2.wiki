# Dialogue - IVLabs

> Generated from the live CustomNPCs data at main-repository revision `962d385`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## rd_start

<!-- Source: world/customnpcs/dialogs/IVLabs/74.json -->
**Dialogue ID:** `74`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.no`

**Availability**

* Quest **Cardly Valuable** (`16`) must be available to start (Can Start).
* Dialogue **rd_intro_whoareyou** (`655`) must be already seen (After).
* Faction condition: mode `2`, faction `7`, stance `0`.

**NPC Text**

I've gots a lotta paperwork ahead of me, after losing my company ID card...

**Player Input Options**

* I could help you find it! (quest) — opens **rd_quest** (`76`)
* Too bad, I hope you can get a new one quick. (close)

---

## rd_getlost

<!-- Source: world/customnpcs/dialogs/IVLabs/75.json -->
**Dialogue ID:** `75`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.no`

**Availability**

* Quest **Cardly Valuable** (`16`) must be not active.
* Faction condition: mode `1`, faction `7`, stance `0`.

**NPC Text**

Get outta here you mafia lackey, before I make a nice fancy rug out of you!

**Player Input Options**

* *No player options are configured.*

---

## rd_quest

<!-- Source: world/customnpcs/dialogs/IVLabs/76.json -->
**Dialogue ID:** `76`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**NPC Text**

You'd do that 'fer me? That's mighty kind! I reckon I'd last had it 'round Petrolton, during my last business trip. I'd be obliged to 'ya if I got it back!

> Starts quest: **Cardly Valuable** (`16`).

**Player Input Options**

* Right away! (close)
* Talk — disabled

---

## rd_quest_info

<!-- Source: world/customnpcs/dialogs/IVLabs/80.json -->
**Dialogue ID:** `80`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**Availability**

* Quest **Cardly Valuable** (`16`) must be active.

**NPC Text**

The last time I recollect havin' my card was out in some part of the edge of Petrolton, in that crowded shoppin' center... mighta been near an office tower, 'ya reckon?

**Player Input Options**

* *No player options are configured.*

---

## rd_favors

<!-- Source: world/customnpcs/dialogs/IVLabs/81.json -->
**Dialogue ID:** `81`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**Availability**

* Quest **Cardly Valuable** (`16`) must be finished (After).
* Faction condition: mode `2`, faction `7`, stance `0`.

**NPC Text**

I got a few more favors for ya, if you're willin' and feelin' right kindly.

**Player Input Options**

* Kill 10 Mafia Lakeys (quest) — opens **rd_favors_mafiakill** (`83`)
* Get 1x Red Port Wine & 1x Root Beer (quest) — opens **rd_favors_alachol** (`84`)
* Yeesh, maybe later (close)

---

## rd_favors_alldone

<!-- Source: world/customnpcs/dialogs/IVLabs/82.json -->
**Dialogue ID:** `82`
**Source group:** `IVLabs`

**Availability**

* Quest **Cardly Valuable** (`16`) must be completed and ready to turn in.
* Faction condition: mode `2`, faction `7`, stance `0`.

**NPC Text**

*No text is currently configured.*

**Player Input Options**

* *No player options are configured.*

---

## rd_favors_mafiakill

<!-- Source: world/customnpcs/dialogs/IVLabs/83.json -->
**Dialogue ID:** `83`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.trading`

**NPC Text**

The mafia around here is getting a bit too rowdy, and I don't need them extorting me at the moment. Go knock several of their lackeys up something good and I'll have a fair payment in it for you.

> Starts quest: **Don Your Weapons** (`17`).

**Player Input Options**

* Right away! (close)

---

## rd_favors_alachol

<!-- Source: world/customnpcs/dialogs/IVLabs/84.json -->
**Dialogue ID:** `84`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.trading`

**NPC Text**

All this jawin' and heaps of paperwork have got me plumb stressed, and I ain't got my wine or root beer deliveries yet. I'm itchin' for my sarsparilla fix... Reckon you can rustle some up for me?

> Starts quest: **Wine Some More, won't you?** (`18`).

**Player Input Options**

* Okay (close)

---

## shop_denied_quest

<!-- Source: world/customnpcs/dialogs/IVLabs/85.json -->
**Dialogue ID:** `85`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `ivv:robot.pdu.chatter`

**Availability**

* Quest **Cardly Valuable** (`16`) must be not finished (Before).
* Faction condition: mode `2`, faction `7`, stance `0`.

**NPC Text**

These engine listings are off-limits to unauthorized personnel.

Sorry!

**Player Input Options**

* Aw shucks (close)

---

## sr_menu

<!-- Source: world/customnpcs/dialogs/IVLabs/86.json -->
**Dialogue ID:** `86`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `customnpcs:human.female.villager.hm`

**NPC Text**

What can I help you with?

**Player Input Options**

* Can I buy my vehicle with different parts equipped? — opens **sr_engines** (`87`)
* What paintjobs are available? — opens **sr_paint** (`89`)
* How does pricing work? — opens **sr_pricing** (`93`)
* Nothing (close)

---

## sr_engines

<!-- Source: world/customnpcs/dialogs/IVLabs/87.json -->
**Dialogue ID:** `87`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `customnpcs:human.female.villager.uhuh`

**NPC Text**

Yes!

During the purchase of any IVLabs vehicle, you can choose to have it equipped with alternative drivetrain options listed near the vehicle stand, as well as any other listed parts like spoilers, truck beds, et cetera.

**Player Input Options**

* Oh, okay — opens **sr_menu** (`86`)
* What if I install an aftermarket part? — opens **sr_engines_aftermarket** (`88`)

---

## sr_engines_aftermarket

<!-- Source: world/customnpcs/dialogs/IVLabs/88.json -->
**Dialogue ID:** `88`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `customnpcs:human.female.villager.hm`

**NPC Text**

Unfortunately, neither IVLabs nor Larinae Auto Insurance covers aftermarket parts installation, nor parts not explicitly listed on your insurance plan.

Should your vehicle require repair or replacement, the parts listed in the vehicle's factory assembly blueprints or your insurance policy will be used.

**Player Input Options**

* Oh, okay — opens **sr_menu** (`86`)

---

## sr_paint

<!-- Source: world/customnpcs/dialogs/IVLabs/89.json -->
**Dialogue ID:** `89`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `customnpcs:human.female.villager.hm`

**NPC Text**

Over each vehicle display you'll see an assortment of colored blocks, these represent the different colors available for each vehicle.

If wool carpet is shown on top of a block, that skin is a two tone color.

**Player Input Options**

* Oh, okay — opens **sr_menu** (`86`)

---

## cm_menu

<!-- Source: world/customnpcs/dialogs/IVLabs/91.json -->
**Dialogue ID:** `91`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**NPC Text**

How can I help you?

**Player Input Options**

* Why are some parts not for sale? — opens **cm_blocked** (`92`)
* Why do some of the seller NPCs have asterisks? — dialogue
* No thanks (close)

---

## cm_blocked

<!-- Source: world/customnpcs/dialogs/IVLabs/92.json -->
**Dialogue ID:** `92`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**NPC Text**

Some parts are listed as Not For Sale due to several reasons.

Sometimes, a variation of this part simply doesn't exist and therefore a placeholder is used to signify that is, in fact, not for sale.

Other times this part is determined to be defective or illegal and is temporarily taken off-sale until it is fixed, or a substitute is found.

Often times though, it's likely just restricted for certain jobs due to abusability, and you'll likely be able to purchase it with assistance from a moderator.

**Player Input Options**

* Oh, okay — opens **cm_menu** (`91`)

---

## sr_pricing

<!-- Source: world/customnpcs/dialogs/IVLabs/93.json -->
**Dialogue ID:** `93`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `customnpcs:human.female.villager.hm`

**NPC Text**

The vehicle's base price accounts for its immediate stock engine option, although certain paintjobs or drivetrain options may add to or reduce the vehicle's price.

**Player Input Options**

* Oh, okay — opens **sr_menu** (`86`)

---

## cm_asterisk

<!-- Source: world/customnpcs/dialogs/IVLabs/94.json -->
**Dialogue ID:** `94`
**Source group:** `IVLabs`

**Page Behavior**

* Sound: `minecraft:entity.villager.ambient`

**NPC Text**

These NPCs are marked with asterisks (*) to indicate that they sell aftermarket/non-stock parts.

This is used in MSRP pricing to indicate that these parts cannot be included in the MSRP itself, and that they aren't applicable for insurance coverable.

**Player Input Options**

* Oh, okay — opens **cm_menu** (`91`)

---

## rd_intro

<!-- Source: world/customnpcs/dialogs/IVLabs/654.json -->
**Dialogue ID:** `654`
**Source group:** `IVLabs`

**Availability**

* Quest **Cardly Valuable** (`16`) must be not finished (Before).
* Dialogue **rd_quest** (`76`) must be not yet seen (Before).

**NPC Text**

Howdy, there. I'm right sorry I can't help ya now, I'm plum busy at the moment. My faithful staff's always ready to lend a hand, though.

**Player Input Options**

* Who are you? (meet) — opens **rd_intro_whoareyou** (`655`)
* You look troubled... (quest) — opens **rd_start** (`74`)
* Goodbye (close)

---

## rd_intro_whoareyou

<!-- Source: world/customnpcs/dialogs/IVLabs/655.json -->
**Dialogue ID:** `655`
**Source group:** `IVLabs`

**NPC Text**

My name's Armentarius Cosmos, but some folks 'round here call me the Cosmic Cowboy. You can call me whatever suits ya, I reckon.

I'm the manager of this here Atlas Motors Dealership! We take pride in our cars that are fast, cheap, and reliable. You could also say I got a few shares in Atlas's parent company, International Vista Laboratories, or IVLabs... but for all them connections and resources I got, ever'body's gotta keep puttin' in their hard work too.

**Player Input Options**

* Ah, interesting! (continue) — opens **rd_intro_alt** (`657`)

---

## rd_intro_alt

<!-- Source: world/customnpcs/dialogs/IVLabs/657.json -->
**Dialogue ID:** `657`
**Source group:** `IVLabs`

**Availability**

* Quest **Cardly Valuable** (`16`) must be not finished (Before).
* Dialogue **rd_quest** (`76`) must be not yet seen (Before).

**NPC Text**

What else brings 'ya to me?

**Player Input Options**

* Wait... who are you again? (dialog) — opens **rd_intro_whoareyou** (`655`)
* You look troubled... (quest) — opens **rd_start** (`74`)
* Goodbye (close)

---

## Cowboy's Cosmic Bless

<!-- Source: world/customnpcs/dialogs/Random Locks/604.json -->
**Dialogue ID:** `604`
**Source group:** `Random Locks`

**Page Behavior**

* Sound: `minecraft:entity.cat.purreow`

**Availability**

* Quest **Cardly Valuable** (`16`) must be finished (After).

**NPC Text**

Just one last checkbox, and... done! That should be your access to the Extended Parts Catalogue, nya. This is a special kind of privilage, and you'll be able to buy every engine, wheel, or component you want. There's no discount, nya, but at least you're able to buy parts that are out of production, highly exclusive, or otherwise hard to come by!

**Player Input Options**

* Awesome!

---

## Cowboy's Cosmic Bless Lock

<!-- Source: world/customnpcs/dialogs/Random Locks/605.json -->
**Dialogue ID:** `605`
**Source group:** `Random Locks`

**Availability**

* Dialogue **Cowboy's Cosmic Bless** (`604`) must be not yet seen (Before).

**NPC Text**

Hold your horses, partner! These shelves shimmer with cosmic rarity, and only the Cosmic Cowboy himself can grant the blessing to trade here. Until he tips his hat your way, the shop stays locked tighter than a starry night saddlebag.

Try checking with the Atlas Motors (IVLabs) Dealership in Gramados City!

**Player Input Options**

* *No player options are configured.*

---

## Related dialogue maintained elsewhere

These pages reference this questline but belong to another questline's source dialogue folder:

* **hobo_takethis** (`77`) → [Petrolton](../Petrolton/Dialogue.md)
* **hobo_beg** (`78`) → [Petrolton](../Petrolton/Dialogue.md)
