# Greenfield Hiring Agency - Dialogue Tree

## Entry Availability

The agency is unlocked by the **Greenfield Hiring Agency Hook** in `HIRE AGENCY - Greenfield Hook.md`.

### p-1 Unavailable

**Dialogue ID:** *Unassigned*

**Availability:** Before **Greenfield Hiring Agency Hook** (`710`) has been seen.

**NPC Text:**
Hello. Before I can register you for work, speak with a local guide and review the jobs available on Greenfield Island. Once that guide directs you to this agency, return and I will explain your options.

**Player Input:**

* I will speak with a local guide first. *(→ close)*

---

# Welcome branch

### p0-1 Welcome

**Dialogue ID:** `615`

**Availability:** After **Greenfield Hiring Agency Hook** (`710`) has been seen.

**NPC Text:**
Welcome to the Greenfield Hire Agency. If you are looking for work on this island, I can help you understand how employment works here.

**Player Input:**

* What do you mean by "how employment works"?

---

### p0-2

**NPC Text:**
Not every profession is entered the same way. Some lines of work can be declared immediately, while others depend on what you have already achieved or acquired.

**Player Input:**

* So some jobs are open right away, and others are not?

---

### p0-3

**NPC Text:**
That is correct. My role is to guide you through what is available, help you enter a profession, or record that you are leaving one.

**Player Input:**

* Alright. What can I ask you to do?

---

### p0.1 Hub first time

**NPC Text:**
I can give you a tour of the work available on Greenfield, help you join a profession, or help you leave one.

**Player Input Options:**

* I would like a tour first.
* I want to join a job.
* I want to leave a job.

---

### p0.2 Hub repeat

**NPC Text:**
Welcome back to the Greenfield Hire Agency. Do you want to review available work, register for a profession, or leave one you already hold?

**Player Input Options:**

* I would like a tour.
* I want to join a job.
* I want to leave a job.
* Remind me how employment works.

---

# Tour Trunk

### p1-1 Tour

**NPC Text:**
A tour is a good place to start. I will show you how work is structured here on Greenfield.

**Player Input:**

* Alright, show me.

---

### p1-2 Tour

**NPC Text:**
You will not be taking any position yet. This is only to help you understand what paths are available to you.

**Player Input:**

* Good, I want to understand first.

---

### p1-3 Tour

**NPC Text:**
Work on this island follows two main approaches. Understanding the difference will help you choose what suits you best.

**Player Input:**

* What are those two approaches?

---

## Core explanation (important abstraction layer)

### p1-4 Tour Explain

**NPC Text:**
Some activities can be started immediately. You simply decide to do them, and begin working right away.

Others require something more - experience, ownership, or proof that you are capable of sustaining the work.

**Player Input:**

* So it's immediate work versus earned work?

---

### p1-5 Tour Explain

**NPC Text:**
That is one way to put it. Both paths are important, and many people move between them over time.

**Player Input:**

* I would like to see an example.

---

### p1-6 Tour Choice

**NPC Text:**
We can begin with work that is immediately available, or look at paths that must be unlocked.

**Player Input Options:**

* Show me work I can start immediately.
* Show me work I need to unlock.

---

# Tour Branches

## Accessible works trunk

### p1.1-1 Tour Accessible Jobs List

**NPC Text:**
Some work can be started immediately, without investment. These roles focus on gathering and supplying essential resources across the island.

Here are a few examples available on Greenfield.

**Player Input:**

* What does lumberjack work involve?
* What does [job name] work involve?

---

## Lumberjack Tour

### p1.1.1-1 Tour Lumberjack

**NPC Text:**
The lumberjack works at the lumberyard, where specific tree species are planted and harvested to supply the island with wood.

**Player Input:**

* How does that work in practice?

---

### p1.1.1-2 Tour Lumberjack

**NPC Text:**
You plant, cut, and collect logs, then bring them to the appropriate place for processing or sale.

**Player Input:**

* What should I do now?

---

### p1.1.1-3 Tour Lumberjack

**NPC Text:**
I will send you to the lumberyard. Speak with the worker there, they will explain the process in detail.

Return to me once you are done.

**Player Input:**

* I will go to the lumberyard.

> Triggers quest

# Join Trunk

### p2-1 Join Entry

**NPC Text:**
You want to register for a profession. I can guide you through what is available here on Greenfield.

**Player Input:**

* What can I register for?

---

### p2-2 Join Type Choice

**NPC Text:**
Some work can be declared immediately. Other paths require ownership, experience, or prior steps.

**Player Input Options:**

* Show me work I can start immediately.
* Show me work I need to unlock.

# Join Branches

## Accessible Join Trunk

### p2.1-1 Join Accessible

**NPC Text:**
These roles can be declared right away. You can begin working as soon as you are registered.

**Player Input Options:**

* I want to become a lumberjack.
* Tell me more before I decide.
  *(→ optional loop back to tour or explanation)*
* I changed my mind. *(→ back to hub)*

## Unlockable Join Trunk

### p2.2-1 Join Unlockable

**NPC Text:**
These professions require more than registration. You must first meet their conditions before I can formalize them.

**Player Input Options:**

* What kind of conditions?
* I understand. *(→ back to hub)*

---

### p2.2-2 Join Unlockable Explain

**NPC Text:**
Some require land, equipment, or a proven activity. Once those conditions are met, you may return here to register.

**Player Input:**

* I will keep that in mind. *(→ close)*

---


## Lumberjack Join

### p2.1.1-1 Join Lumberjack Confirm

**NPC Text:**
You wish to register as a lumberjack. This will allow you to officially sell harvested wood and operate within Timber Creek.

**Player Input Options:**

* Yes, register me as a lumberjack.
* Not yet, I have a question.

---

### p2.1.1-2 Join Lumberjack Info *(optional clarification node)*

**NPC Text:**
As a lumberjack, you will harvest trees at the lumberyard, prepare crates, and sell them at the warehouse.

You are free to organize your work as you see fit.

**Player Input Options:**

* Alright, register me.
* I will come back later.

### Getting Hired (Lumberjack Greenfield)

**NPC Text:**
Very well. You are now registered as a lumberjack of Greenfield.

You may begin working at Timber Creek whenever you are ready.

**Player Input Options:**

* Thank you.


Got it — we’ll mirror the **Join structure**, but adapted for quitting:

* One **job selection node**
* One **confirmation flow**
* A **single final page** (since backend handles conditions)
* Include the **24h restriction warning** clearly before confirmation
* Keep it scalable for future jobs

---

# Leave Trunk

### p3-1 Leave Entry

**NPC Text:**
You want to leave a profession. I can record that for you.

**Player Input:**

* What can I leave?

---

### p3-2 Leave Jobs List

**NPC Text:**
Here are the professions you are currently registered in.

**Player Input Options:**

* I want to leave the lumberjack profession.
* I want to leave the [job name] profession.
* I changed my mind. *(→ back to hub)*

---

# Lumberjack Leave

### p3.1.1-1 Leave Lumberjack Confirm

**NPC Text:**
You are registered as a lumberjack. Leaving this profession will prevent you from selling wood through official channels.

**Player Input Options:**

* I still want to leave.
* I will keep working for now.

---

### p3.1.1-2 Leave Lumberjack Warning

**NPC Text:**
Be aware that a profession cannot be left within 24 hours of joining it.

If you joined recently, this request will be refused.

**Player Input Options:**

* Understood. Proceed anyway.
* I will wait.

---

### Quitting (Greenfield Lumberjack)

**NPC Text:**
Very well. I will process your request.

If you are eligible, you will be removed from the lumberjack registry.

**Player Input:**

* Understood.
