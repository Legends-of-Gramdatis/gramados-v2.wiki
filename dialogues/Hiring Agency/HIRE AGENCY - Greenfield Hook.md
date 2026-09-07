# Shared Dialogue - Greenfield Hiring Agency Hook

> This is the shared destination used by every Greenfield Island job presentation when the player asks how to enter that line of work.

## Greenfield Hiring Agency Hook

**Dialogue ID:** *Unassigned*  
**Proposed source group:** `HIRE AGENCY - Greenfield Hook`

**Page Behavior**

* Shared by all job presentations in the Greenfield Island presentation.
* Starts **Step 2: Greenfield Hiring Agency** (`116`) when opened.
* Seeing this page unlocks the main dialogue at the Greenfield Island Hiring Agency.
* This is a terminal shared page; it does not return to a job branch or to the island presentation.

**NPC Text**

If this line of work interests you, your next stop is the Greenfield Island Hiring Agency.

The Hiring Manager there can explain which positions are available, confirm any requirements, and register you for work when you are ready. I have marked the agency as your next destination, so you can follow the location shown on your map.

**Player Input Options**

* I'll go and speak with the Hiring Manager.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Source Links

| Purpose | Target |
|---|---|
| Travel quest started by this page | **Step 2: Greenfield Hiring Agency** (`116`) |
| Quest destination | `Greenfield Hiring Agency` |
| Quest completer | `Hiring Manager` |
| Agency dialogue unlocked | `Dialogue - HIRE AGENCY GREENFIELD.md` |

## Availability Contract

After assigning this page a dialogue ID, the Greenfield Island Hiring Agency must use that ID as its unlock condition:

* Main agency dialogue: available **After the Greenfield hook page has been seen**.
* Local unavailable/fallback dialogue: available **Before the Greenfield hook page has been seen**.

The Greenfield agency must not use Gramados hook `623` as its unlock condition. Each island's GeoPres job branch unlocks only its own Hiring Agency.

## Quest Independence

Quest `116` remains the confirmed Greenfield travel quest, but it should be started by this page rather than automatically by quest `115`. Quest `115` must therefore have no `NextQuestId` link to `116`.

Rename quest `116` from **Step 2: Greenfield Hiring Agency** to **Greenfield Hiring Agency**, since it will no longer be the second step of a cross-island tour.
