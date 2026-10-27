# Dialogue - Police Quests

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## Start

<!-- Source: world/customnpcs/dialogs/Borderguard/20.json -->
**Dialogue ID:** `20`
**Source group:** `Borderguard`

**NPC Text**

Hello there citizen, what do you need?

**Player Input Options**

* Hello, could i pass trough please? - opens **No entry** (`21`)
* I want to go through please, john sent me. - opens **Teleport question** (`22`)
* Ok, bye [Exit]

---

## No entry

<!-- Source: world/customnpcs/dialogs/Borderguard/21.json -->
**Dialogue ID:** `21`
**Source group:** `Borderguard`

**NPC Text**

No sorry, i can't let anyone through while the road is being built, nevertheless all the bandits that are out there, its best you just stay here.

**Player Input Options**

* John sent me... - opens **Teleport question** (`22`)
* Oh ok then... [Exit] - dialogue
* Talk - dialogue

---

## Teleport question

<!-- Source: world/customnpcs/dialogs/Borderguard/22.json -->
**Dialogue ID:** `22`
**Source group:** `Borderguard`

**Availability**

* Quest **Bribery is a valid way through Life** (`4`) must be finished (After).

**NPC Text**

Oh... heh well then, I'll let you trough then, &l&4but i can only do so at &l&4night ,&r can't let anyone see us you know?

**Player Input Options**

* Yep, teleport me please! [Enter Forest] - opens **Teleported** (`23`)
* Yep Teleport me please [Only Possible at Night] - opens **Teleportdenied** (`24`)
* Oh well, not now. Thanks anyways. [Exit] - dialogue

---

## Teleported

<!-- Source: world/customnpcs/dialogs/Borderguard/23.json -->
**Dialogue ID:** `23`
**Source group:** `Borderguard`

**Availability**

* Time-of-day condition code: `1`.

**NPC Text**

Okay, here you go!

> Runs page command: `/tp @dp -2150 75 207`

**Player Input Options**

* *No player options are configured.*

---

## Teleportdenied

<!-- Source: world/customnpcs/dialogs/Borderguard/24.json -->
**Dialogue ID:** `24`
**Source group:** `Borderguard`

**Availability**

* Time-of-day condition code: `2`.

**NPC Text**

Sorry mate, i can't let you through during the day, remember? Wait until night!

**Player Input Options**

* *No player options are configured.*

---

## Lockpick Quest

<!-- Source: world/customnpcs/dialogs/Crate/15.json -->
**Dialogue ID:** `15`
**Source group:** `Crate`

**NPC Text**

Okay, if i manage to get a  lockpick ill be able to open the crate and steal whatever's inside!

> Starts quest: **Find Lockpick** (`5`).

**Player Input Options**

* *No player options are configured.*

---

## Inspect

<!-- Source: world/customnpcs/dialogs/Crate/16.json -->
**Dialogue ID:** `16`
**Source group:** `Crate`

**Availability**

* Time-of-day condition code: `1`.

**NPC Text**

Theres a lock on the crate, it's simple and seems easy to pick, with a lockpick i'll be able to open it up.

**Player Input Options**

* Pick the lock with a lockpick [Quest] - opens **Lockpick Quest** (`15`)
* Pry open the crate with a crowbar [Quest] - opens **Crowbar Quest** (`18`)
* Walk Away - dialogue

---

## Start

<!-- Source: world/customnpcs/dialogs/Crate/17.json -->
**Dialogue ID:** `17`
**Source group:** `Crate`

**NPC Text**

&7&oIt's a crate. It's shut tight, maybe theres a way to get it to open.

**Player Input Options**

* Inspect it - opens **Inspect** (`16`)
* Inspect it [Can not do during day] - opens **Inspectdenied** (`25`)
* Back away

---

## Crowbar Quest

<!-- Source: world/customnpcs/dialogs/Crate/18.json -->
**Dialogue ID:** `18`
**Source group:** `Crate`

**NPC Text**

Alright, with a crowbar i'll be able to pry the crate open without any problems, however someone may hear me so i should only do this at night.

> Starts quest: **Find Crowbar** (`6`).

**Player Input Options**

* *No player options are configured.*

---

## Inspectdenied

<!-- Source: world/customnpcs/dialogs/Crate/25.json -->
**Dialogue ID:** `25`
**Source group:** `Crate`

**Availability**

* Time-of-day condition code: `2`.

**NPC Text**

If i search the crate now, someone WILL see me. I should try during the night.

**Player Input Options**

* *No player options are configured.*

---

## Start

<!-- Source: world/customnpcs/dialogs/Guard1/10.json -->
**Dialogue ID:** `10`
**Source group:** `Guard1`

**NPC Text**

Hello there Citizen. Sorry, we can not allow anyone to drive by right now. The road is badly damaged.

**Player Input Options**

* But i really need to get through. - opens **Dialouge1** (`11`)
* Hey. I paid you the Money! [Info] - opens **Info** (`14`)

---

## Dialouge1

<!-- Source: world/customnpcs/dialogs/Guard1/11.json -->
**Dialogue ID:** `11`
**Source group:** `Guard1`

**NPC Text**

Well what a pity. I am not going to let you trough. It's my pay afterall.

**Player Input Options**

* Well, what if i were to pay you money? - opens **Bragquestion** (`12`)

---

## Bragquestion

<!-- Source: world/customnpcs/dialogs/Guard1/12.json -->
**Dialogue ID:** `12`
**Source group:** `Guard1`

**NPC Text**

Well now that you mention it. I AM a little bit short on money. If you were to provide me with some of it. Say 300 G. I could let you through.

**Player Input Options**

* Yes, sure i will provide you with 300 G [Quest] - opens **Bragdone** (`13`)
* No way, thats way too much!

---

## Bragdone

<!-- Source: world/customnpcs/dialogs/Guard1/13.json -->
**Dialogue ID:** `13`
**Source group:** `Guard1`

**NPC Text**

Hah. Thanks buddy. Ill provide you with further info when you give me the money

> Starts quest: **Bribery is a valid way through Life** (`4`).

**Player Input Options**

* *No player options are configured.*

---

## Info

<!-- Source: world/customnpcs/dialogs/Guard1/14.json -->
**Dialogue ID:** `14`
**Source group:** `Guard1`

**Availability**

* Quest **Bribery is a valid way through Life** (`4`) must be finished (After).

**NPC Text**

Ah yeah... sorry i can't open the gate. If i were to they would fire me. However theres a path to the forest a little bit to the South of me. Tell them John sent you. However there may be bandits in the forest. Take care!

**Player Input Options**

* *No player options are configured.*
