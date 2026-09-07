# Shared Dialogue - Gramados Hiring Agency Hook

> This replaces the previous generic **Unavailable** page. It is the shared destination used by every Gramados Island job presentation when the player asks how to enter that line of work.

## Gramados Hiring Agency Hook

**Dialogue ID:** `623` *(reused from the replaced generic page)*  
**Source group:** `HIRE AGENCY - generic`

**Page Behavior**

* Shared by all job presentations in the Gramados Island presentation.
* Starts **Step 1: Gramados Hiring Agency** (`115`) when opened.
* Seeing this page unlocks the main dialogue at the Gramados Island Hiring Agency.
* This is a terminal shared page; it does not return to a job branch or to the island presentation.

**NPC Text**

If this line of work interests you, your next stop is the Gramados Island Hiring Agency.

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
| Travel quest started by this page | **Step 1: Gramados Hiring Agency** (`115`) |
| Quest destination | `Gramados Hiring Agency` |
| Quest completer | `Hiring Manager` |
| Agency dialogue unlocked | `Dialogue - HIRE AGENCY GRAMADOS.md` |

## Availability Contract

The Gramados Island Hiring Agency must use this page as its unlock condition:

* Main agency dialogue: available **After Dialogue `623` has been seen**.
* Local unavailable/fallback dialogue: available **Before Dialogue `623` has been seen**.

This replaces the current availability check against introductory dialogue `345`. Reading the relevant Gramados Island job branch and opening this shared hook—not merely beginning the general tutorial—is what should unlock the agency.

## Required Quest Maintenance

Quest `115` currently starts quest `116` automatically through `NextQuestId`. Remove that automatic link by setting the next quest of `115` to `-1`.

Without that change, completing the Gramados destination would start the Greenfield Hiring Agency quest before the player reads Greenfield's own GeoPres job branch.

Because the old two-step tour is being separated, its maintained quest data should also be cleaned up:

* Rename quest `115` from **Step 1: Gramados Hiring Agency** to **Gramados Hiring Agency**.
* Set `NextQuestId` to `-1` and clear `NextQuestTitle`.
