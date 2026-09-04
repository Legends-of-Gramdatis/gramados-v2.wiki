# Dialogue - Starter Jobs Tour

> Generated from the live CustomNPCs data at main-repository revision `8b58c03`.
> Page IDs, links, quest triggers, locks, and commands are retained for maintenance.

## p0 - welcome

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/369.json -->
**Dialogue ID:** `369`
**Source group:** `HIRE AGENCY - Gramados`

**Availability**

* Dialogue **p0.0 - Welcome** (`345`) must be already seen (After).

**NPC Text**

Welcome to the Gramados Island Hiring Agency! Here, we help newcomers get started with one of our starter jobs. Whether you're looking to chop wood, work with concrete, or craft terracotta, we've got something to suit your skills.

Before we proceed, here's what you can do:

1. You can take a tour of the starter worksites to get a feel for the jobs available here.

2. If you've already completed the tour, you can ask me directly to get hired for one of the jobs—provided you don't already have one.

3. If you currently have a job on this island and want to switch, you can choose to quit your job. Just remember, you can only quit after holding the job for at least 1 real-life day.

Also, keep in mind: you can only have one starter job per region. But you're free to take a different starter job on another island later.

**Player Input Options**

* I'd like to take a tour of the worksites. — opens **p1 - Tour of the Starter Worksites** (`370`)
* I'm ready to get hired for a job. — opens **p2 - Get Hired for a Job** (`371`)
* I want to quit my current job. — opens **p3 - Quit Your Job** (`376`)

---

## p1 - Tour of the Starter Worksites

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/370.json -->
**Dialogue ID:** `370`
**Source group:** `HIRE AGENCY - Gramados`

**Availability**

* Quest **Step 1: Concrete Factory** (`117`) must be not finished (Before).

**NPC Text**

Great choice! Head to the Concrete Factory, the Terracotta Factory, and the Lumberjack's Worksite to check them out. Use the Dynmap if you need help finding a location. Once you've visited all three, come back here, and we'll get you started on your new career. Have fun exploring!

> Starts quest: **Step 1: Concrete Factory** (`117`).

**Player Input Options**

* *No player options are configured.*

---

## p2 - Get Hired for a Job

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/371.json -->
**Dialogue ID:** `371`
**Source group:** `HIRE AGENCY - Gramados`

**Page Behavior**

* Uses the dialogue-choice wheel.

**Availability**

* Quest **Step 4: Return to Hire Manager** (`120`) must be finished (After).

**NPC Text**

Now that you've seen what Gramados has to offer, it's time to get you hired! Select one of the jobs below, and I'll assign it to you immediately. Remember, you can only pick one starter job on this island, but you're free to take a different starter job on another island later.

**Player Input Options**

* I want to be a Lumberjack. — opens **Getting Hired (Lumberjack Gramados)** (`59`)
* I want to work at the Concrete Factory. — opens **Getting Hired (Concrete Gramados)** (`54`)
* I want to work at the Terracotta Factory. — opens **Getting Hired (Gramados Terracotta)** (`61`)

---

## p3 - Quit Your Job

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/376.json -->
**Dialogue ID:** `376`
**Source group:** `HIRE AGENCY - Gramados`

**Availability**

* Dialogue **Region Gramados** (`379`) must be already seen (After).

**NPC Text**

So, you want to quit your current job? That's fine, but remember: you can only quit a job after working for at least 1 real-life day. Quitting your job will allow you to pick another starter job on this island. Are you sure you want to proceed?

**Player Input Options**

* Yes, I want to quit my job. — opens **p3.1 - Confirm Job Quitting** (`446`)
* No, I've changed my mind. — opens **p3.2 - Cancel Quit Starter Job** (`378`)

---

## p3.2 - Cancel Quit Starter Job

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/378.json -->
**Dialogue ID:** `378`
**Source group:** `HIRE AGENCY - Gramados`

**NPC Text**

No problem! Let me know if there's anything else I can help with.

**Player Input Options**

* *No player options are configured.*

---

## p-1 - unavailable

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/385.json -->
**Dialogue ID:** `385`
**Source group:** `HIRE AGENCY - Gramados`

**Availability**

* Dialogue **p0.0 - Welcome** (`345`) must be not yet seen (Before).

**NPC Text**

Hello there! It seems you're eager to learn about job opportunities, but I can't assist you just yet. If you're new to Gramados, I recommend visiting the Gramados Guide at the Town Hall first. He'll provide you with all the essential information to get started, including how to unlock discussions with hiring managers like me. Once you've spoken with him, feel free to return!

**Player Input Options**

* *No player options are configured.*

---

## p3.1 - Confirm Job Quitting

<!-- Source: world/customnpcs/dialogs/HIRE AGENCY - Gramados/446.json -->
**Dialogue ID:** `446`
**Source group:** `HIRE AGENCY - Gramados`

**Page Behavior**

* Uses the dialogue-choice wheel.

**NPC Text**

What job do you wish to quit?

(only possible if you have had that job for over 24h)

**Player Input Options**

* I want to quit Gramados Lumberjack — opens **Quitting (Gramados Lumberjack)** (`441`)
* I want to quit Gramados Terracotta Factory — opens **Quitting (Gramados Terracotta)** (`445`)
* I want to quit Gramados Concrete Factory — opens **Quitting (Gramados Concrete)** (`436`)
