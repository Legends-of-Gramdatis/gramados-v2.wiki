# Shared Dialogue - Greenfield Hiring Agency Hook

> This is the shared destination used by Greenfield Island Starter Job presentations when the player asks how to apply.

## Greenfield Hiring Agency Hook

**Dialogue ID:** `710`
**Source group:** `HIRE AGENCY - hooks`

**Page Behavior**

* Shared by Starter Job presentations in the Greenfield Island presentation.
* Starts **Greenfield Hiring Agency** (`116`) when opened.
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
| Travel quest started by this page | **Greenfield Hiring Agency** (`116`) |
| Quest destination | `Greenfield Hiring Agency` |
| Quest completer | `Hiring Manager` |
| Agency dialogue unlocked | `Dialogue - HIRE AGENCY GREENFIELD.md` |

## Availability Contract

The Greenfield Island Hiring Agency must use dialogue `710` as its unlock condition:

* Main agency dialogue: available **After dialogue `710` has been seen**.
* Local unavailable/fallback dialogue: available **Before dialogue `710` has been seen**.

The Greenfield agency must not use the Gramados Hiring Agency Hook as its unlock condition. Each island's local jobs presentation unlocks only its own Hiring Agency.

Property-based Greenfield professions do not use this hook. They are acquired through ownership of an eligible Farm or Garage.

## Quest Independence

Quest `116` remains the confirmed Greenfield travel quest, but it should be started by this page rather than automatically by quest `115`. Quest `115` must therefore have no `NextQuestId` link to `116`.

Quest `116` is maintained as **Greenfield Hiring Agency**, since it is no longer the second step of a cross-island tour.
