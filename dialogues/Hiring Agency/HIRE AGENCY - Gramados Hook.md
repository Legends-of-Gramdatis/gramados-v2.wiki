# Shared Dialogue - Gramados Hiring Agency Hook

> This replaces the previous generic **Unavailable** page. It is the shared destination used by the Gramados Island Starter Jobs presentation when the player asks how to apply.

## Gramados Hiring Agency Hook

**Dialogue ID:** `623` *(reused from the replaced generic page)*  
**Source group:** `HIRE AGENCY - hooks`

**Page Behavior**

* Shared by all three Starter Job pages and the direct application option in the Gramados Island presentation.
* Starts **Gramados Hiring Agency** (`115`) when opened.
* Seeing this page unlocks the main dialogue at the Gramados Island Hiring Agency.
* This is a terminal shared page; it does not return to a job branch or to the island presentation.

**NPC Text**

If one of these Starter Jobs interests you, your next stop is the Gramados Island Hiring Agency.

The Hiring Manager there can explain the three positions, arrange a tour of their worksites, and register you once you meet the necessary requirements. I have marked the agency as your next destination, so you can follow the location shown on your map.

**Player Input Options**

* I'll go and speak with the Hiring Manager.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Source Links

| Purpose | Target |
|---|---|
| Travel quest started by this page | **Gramados Hiring Agency** (`115`) |
| Quest destination | `Gramados Hiring Agency` |
| Quest completer | `Hiring Manager` |
| Agency dialogue unlocked | `Dialogue - HIRE AGENCY GRAMADOS.md` |

## Availability Contract

The Gramados Island Hiring Agency must use this page as its unlock condition:

* Main agency dialogue: available **After Dialogue `623` has been seen**.
* Local unavailable/fallback dialogue: available **Before Dialogue `623` has been seen**.

This replaces the former availability check against introductory dialogue `345`. Reading the Gramados Island Starter Jobs presentation and opening this shared hook—not merely beginning the general tutorial—is what unlocks the agency.

## Quest Maintenance Applied in the Wiki Bundle

Quest `115` is maintained as a standalone Gramados destination. Its title is **Gramados Hiring Agency**, its `NextQuestId` is `-1`, and `NextQuestTitle` is empty.

Without that change, completing the Gramados destination would start the Greenfield Hiring Agency quest before the player reads Greenfield's own GeoPres job branch.

The Greenfield destination remains quest `116`, but it must begin only from Greenfield's own shared hook.
