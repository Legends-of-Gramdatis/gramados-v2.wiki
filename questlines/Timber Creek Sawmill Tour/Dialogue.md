# Dialogue - Timber Creek Sawmill Tour

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## p0-1 Welcome

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/615.json -->
**Dialogue ID:** `615`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Welcome to the Greenfield Hire Agency. If you are looking for work on this island, I can help you understand how employment works here.

**Player Input Options**

* What do you mean by "how employment works"? — opens **p0-2** (`619`)

---

## p1-1 Tour

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/616.json -->
**Dialogue ID:** `616`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

A tour is a good place to start. I will show you how work is structured here on Greenfield.

**Player Input Options**

* Alright, show me. — opens **p1-2 Tour** (`625`)

---

## p2-1 Join Entry

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/617.json -->
**Dialogue ID:** `617`
**Source group:** `HIRE AGENCY - Greenfield`

**Availability**

* Dialogue **p1-6 Tour Choice** (`629`) must be already seen (After).

**NPC Text**

You want to register for a profession. I can guide you through what is available here on Greenfield.

**Player Input Options**

* What can I register for? — opens **p2-2 Join Choice** (`645`)

---

## p3-1 Leave Entry

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/618.json -->
**Dialogue ID:** `618`
**Source group:** `HIRE AGENCY - Greenfield`

**Availability**

* Dialogue **p2-2 Join Choice** (`645`) must be already seen (After).

**NPC Text**

You want to leave a profession. I can record that for you.

**Player Input Options**

* What can I leave? — opens **p3-2 Leave Jobs List** (`651`)

---

## p0-2

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/619.json -->
**Dialogue ID:** `619`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Not every profession is entered the same way. Some lines of work can be declared immediately, while others depend on what you have already achieved or acquired.

**Player Input Options**

* So some jobs are open right away, and others are not? — opens **p0-3** (`624`)

---

## p0.1 Hub first time

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/621.json -->
**Dialogue ID:** `621`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

I can give you a tour of the work available on Greenfield, help you join a profession, or help you leave one.

**Player Input Options**

* I would like a tour first. — opens **p1-1 Tour** (`616`)
* I want to join a job. — opens **p2-1 Join Entry** (`617`)
* I want to leave a job. — opens **p3-1 Leave Entry** (`618`)

---

## p0.2 Hub repeat

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/622.json -->
**Dialogue ID:** `622`
**Source group:** `HIRE AGENCY - Greenfield`

**Availability**

* Dialogue **p0.1 Hub first time** (`621`) must be already seen (After).

**NPC Text**

Welcome back to the Greenfield Hire Agency. Do you want to review available work, register for a profession, or leave one you already hold?

**Player Input Options**

* I would like a tour first. — opens **p1-6 Tour Choice** (`629`)
* I want to join a job. — opens **p2-1 Join Entry** (`617`)
* I want to leave a job. — opens **p3-1 Leave Entry** (`618`)
* Remind me how employment works. — opens **p0-2** (`619`)

---

## p0-3

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/624.json -->
**Dialogue ID:** `624`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

That is correct. My role is to guide you through what is available, help you enter a profession, or record that you are leaving one.

**Player Input Options**

* Alright. What can I ask you to do? — opens **p0.1 Hub first time** (`621`)

---

## p1-2 Tour

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/625.json -->
**Dialogue ID:** `625`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

You will not be taking any position yet. This is only to help you understand what paths are available to you.

**Player Input Options**

* Good, I want to understand first. — opens **p1-3 Tour** (`626`)

---

## p1-3 Tour

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/626.json -->
**Dialogue ID:** `626`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Work on this island follows two main approaches. Understanding the difference will help you choose what suits you best.

**Player Input Options**

* What are those two approaches? — opens **p1-4 Tour Explain** (`627`)

---

## p1-4 Tour Explain

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/627.json -->
**Dialogue ID:** `627`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Some activities can be started immediately. You simply decide to do them, and begin working right away.

Others require something more - experience, ownership, or proof that you are capable of sustaining the work.

**Player Input Options**

* So it's immediate work versus earned work? — opens **p1-5 Tour Explain** (`628`)

---

## p1-5 Tour Explain

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/628.json -->
**Dialogue ID:** `628`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

That is one way to put it. Both paths are important, and many people move between them over time.

**Player Input Options**

* I would like to see an example. — opens **p1-6 Tour Choice** (`629`)

---

## p1-6 Tour Choice

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/629.json -->
**Dialogue ID:** `629`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

We can begin with work that is immediately available, or look at paths that must be unlocked.

**Player Input Options**

* Show me work I can start immediately. — opens **p1.1-1 Tour Accessible Jobs List** (`632`)
* Show me work I need to unlock. — dialogue

---

## p1.1.1-1 Tour Lumberjack

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/630.json -->
**Dialogue ID:** `630`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

The lumberjack works at the lumberyard, where specific tree species are planted and harvested to supply the island with wood.

**Player Input Options**

* How does that work in practice? — opens **p1.1.1-2 Tour Lumberjack** (`633`)

---

## p1.1-1 Tour Accessible Jobs List

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/632.json -->
**Dialogue ID:** `632`
**Source group:** `HIRE AGENCY - Greenfield`

**Page Behavior**

* Uses the dialogue-choice wheel.

**NPC Text**

Some work can be started immediately, without investment. These roles focus on gathering and supplying essential resources across the island.

Here are a few examples available on Greenfield.

**Player Input Options**

* What does lumberjack work involve? — opens **p1.1.1-1 Tour Lumberjack** (`630`)
* What does [job name] work involve? — disabled

---

## p1.1.1-2 Tour Lumberjack

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/633.json -->
**Dialogue ID:** `633`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

You plant, cut, and collect logs, then bring them to the appropriate place for processing or sale.

**Player Input Options**

* I understand. What should I do now? — opens **p1.1.1-3 Tour Lumberjack** (`634`)

---

## p1.1.1-3 Tour Lumberjack

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/634.json -->
**Dialogue ID:** `634`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

I will send you to the lumberyard. Speak with the worker there, they will explain the process in detail.

Return to me once you are done.

> Starts quest: **To Timber Creek** (`164`).

**Player Input Options**

* I will go to the lumberyard.

---

## p2-2 Join Choice

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/645.json -->
**Dialogue ID:** `645`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Some work can be declared immediately. Other paths require ownership, experience, or prior steps.

**Player Input Options**

* Show me work I can start immediately. — opens **p2.1-1 Join Accessible** (`646`)
* Show me work I need to unlock. — opens **p2.2-1 Join Unlockable** (`649`)

---

## p2.1-1 Join Accessible

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/646.json -->
**Dialogue ID:** `646`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

These roles can be declared right away. You can begin working as soon as you are registered.

**Player Input Options**

* I want to become a lumberjack. — opens **p2.1.1-1 Join Lumberjack Confirm** (`647`)
* Tell me more before I decide. — opens **p1.1-1 Tour Accessible Jobs List** (`632`)
* I changed my mind. — opens **p0.2 Hub repeat** (`622`)

---

## p2.1.1-1 Join Lumberjack Confirm

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/647.json -->
**Dialogue ID:** `647`
**Source group:** `HIRE AGENCY - Greenfield`

**Availability**

* Quest **Back to the Agency** (`170`) must be finished (After).

**NPC Text**

You wish to register as a lumberjack. This will allow you to officially sell harvested wood and operate within Timber Creek.

**Player Input Options**

* Yes, register me as a lumberjack. — opens **Getting Hired (Lumberjack Greenfield)** (`56`)
* Not yet, I have a question. — opens **p2.1.1-2 Join Lumberjack Info** (`648`)

---

## p2.1.1-2 Join Lumberjack Info

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/648.json -->
**Dialogue ID:** `648`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

As a lumberjack, you will harvest trees at the lumberyard, prepare crates, and sell them at the warehouse.

You are free to organize your work as you see fit.

**Player Input Options**

* Alright, register me. — opens **Getting Hired (Lumberjack Greenfield)** (`56`)
* I will come back later.

---

## p2.2-1 Join Unlockable

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/649.json -->
**Dialogue ID:** `649`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

These professions require more than registration. You must first meet their conditions before I can formalize them.

**Player Input Options**

* What kind of conditions? — opens **p2.2-2 Join Unlockable Explain** (`650`)
* I understand. — opens **p0.2 Hub repeat** (`622`)

---

## p2.2-2 Join Unlockable Explain

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/650.json -->
**Dialogue ID:** `650`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Some require land, equipment, or a proven activity. Once those conditions are met, you may return here to register.

**Player Input Options**

* I will keep that in mind.

---

## p3-2 Leave Jobs List

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/651.json -->
**Dialogue ID:** `651`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Here are the professions you are currently registered in.

**Player Input Options**

* I want to leave the lumberjack profession. — opens **p3.1.1-1 Leave Lumberjack Confirm** (`652`)
* I want to leave the [job name] profession. — opens **p0.2 Hub repeat** (`622`); disabled
* I want to leave the [job name] profession. — disabled
* I want to leave the [job name] profession. — disabled
* I want to leave the [job name] profession. — disabled
* I changed my mind. — opens **p0.2 Hub repeat** (`622`)

---

## p3.1.1-1 Leave Lumberjack Confirm

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/652.json -->
**Dialogue ID:** `652`
**Source group:** `HIRE AGENCY - Greenfield`

**Availability**

* Dialogue **Getting Hired (Lumberjack Greenfield)** (`56`) must be already seen (After).

**NPC Text**

You are registered as a lumberjack. Leaving this profession will prevent you from selling wood through official channels.

**Player Input Options**

* I still want to leave. — opens **p3.1.1-2 Leave Lumberjack Warning** (`653`)
* I will keep working for now.

---

## p3.1.1-2 Leave Lumberjack Warning

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Greenfield/653.json -->
**Dialogue ID:** `653`
**Source group:** `HIRE AGENCY - Greenfield`

**NPC Text**

Be aware that a profession cannot be left within 24 hours of joining it.

If you joined recently, this request will be refused.

**Player Input Options**

* Understood. Proceed anyway. — opens **Quitting (Greenfield Lumberjack)** (`442`)
* I will wait.

---

## rep intro 1

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/635.json -->
**Dialogue ID:** `635`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **To Timber Creek** (`164`) must be finished (After).
* Quest **Across the Street** (`166`) must be not finished (Before).

**NPC Text**

You must be here from the hiring agency. This is the Timber Creek office, where everything is managed.

**Player Input Options**

* Yes, I was sent here to learn about the work. — opens **rep intro 2** (`636`)

---

## rep intro 2

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/636.json -->
**Dialogue ID:** `636`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

We handle tools, equipment, and saplings here. The wood itself comes from the lumberyard and is processed through our facilities.

**Player Input Options**

* Where does the wood go after that? — opens **rep intro 3** (`637`)

---

## rep intro 3

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/637.json -->
**Dialogue ID:** `637`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

Across the street, at the warehouse. That is where crates are handled and wood is sold.

You should take a look there first.

**Player Input Options**

* I will go to the warehouse.

---

## rep process 1

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/638.json -->
**Dialogue ID:** `638`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **Across the Street** (`166`) must be finished (After).
* Quest **The Lumberyard** (`168`) must be not finished (Before).

**NPC Text**

You’ve seen the warehouse. That is where your work is turned into earnings.

**Player Input Options**

* Yes, I saw the trailer and the crates. — opens **rep process 2** (`639`)

---

## rep process 2

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/639.json -->
**Dialogue ID:** `639`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

You gather logs, pack them into crates, and sell them there. Only prepared crates are accepted, not loose logs.

**Player Input Options**

* Is there more to it? — opens **rep process 3** (`640`)

---

## rep process 3

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/640.json -->
**Dialogue ID:** `640`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

Different tree species have different values, and those values change over time. Focusing on only one type is rarely the best approach.

**Player Input Options**

* So I should vary what I harvest? — opens **rep process 4** (`641`)

---

## rep process 4

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/641.json -->
**Dialogue ID:** `641`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

Exactly. A mix of wood types increases the value of your crates.

Now, you should see the lumberyard where everything begins.

**Player Input Options**

* I will head to the lumberyard.

---

## rep final 1

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/642.json -->
**Dialogue ID:** `642`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **The Lumberyard** (`168`) must be finished (After).
* Quest **Back to the Agency** (`170`) must be not finished (Before).

**NPC Text**

You’ve seen the lumberyard. That is where the trees are planted and harvested.

**Player Input Options**

* Yes, I understand how the work is done. — opens **rep final 2** (`643`)

---

## rep final 2

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/643.json -->
**Dialogue ID:** `643`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

You can purchase axes, saplings, and equipment here. Some trees require more space or grow differently, so plan your work accordingly.

**Player Input Options**

* There is more to it than I thought. — opens **rep final 3** (`644`)

---

## rep final 3

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/644.json -->
**Dialogue ID:** `644`
**Source group:** `Job Tour - Timber Creek Sawmill`

**NPC Text**

There always is. If you want to take this further, return to the hiring agency.

They will register you for the work.

**Player Input Options**

* I will go back to the agency.

---

## rep default hired

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/658.json -->
**Dialogue ID:** `658`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **Back to the Agency** (`170`) must be finished (After).

**NPC Text**

Good to see you again. If you're here to work, you'll find everything you need at Timber Creek.

Axes, saplings and equipment are available here, while filled crates are sold across the street at the warehouse.

**Player Input Options**

* Thanks, I'll get back to work.

---

## rep default toured

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/659.json -->
**Dialogue ID:** `659`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **Back to the Agency** (`170`) must be finished (After).
* Dialogue **Getting Hired (Lumberjack Greenfield)** (`56`) must be already seen (After).

**NPC Text**

You've already seen how the sawmill operates. If you've decided this is the right line of work for you, the Greenfield Hire Agency can register you as a lumberjack.

**Player Input Options**

* I'll head to the hiring agency.
* Maybe another time.

---

## rep default unknown

<!-- Source: world/customnpcs/dialogs/Job Tour - Timber Creek Sawmill/660.json -->
**Dialogue ID:** `660`
**Source group:** `Job Tour - Timber Creek Sawmill`

**Availability**

* Quest **To Timber Creek** (`164`) must be not finished (Before).

**NPC Text**

Interested in lumberjack work? The Greenfield Hire Agency offers guided tours before you commit to a profession.

Come back once they've sent you here, and I'll gladly show you how everything works.

**Player Input Options**

* I'll visit the hiring agency first.
