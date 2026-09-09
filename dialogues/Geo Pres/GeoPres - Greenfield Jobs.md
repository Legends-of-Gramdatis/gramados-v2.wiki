# Greenfield Island GeoPres - Jobs and Opportunities

> Maintained local jobs presentation for Greenfield Island. It separates the Starter Job handled by the Greenfield Hiring Agency from property-based professions unlocked through Farms and Garages.

# Structure

| Component | Page | Purpose |
|---|---|---|
| Local jobs selection | `GFJ.0` | Separates Starter Jobs from property-based professions |
| Starter Jobs selection | `GFJ.S0` | Presents work available through the Greenfield Hiring Agency |
| Greenfield Lumberjack | `GFJ.S1` | Introduces the island's forestry job |
| Property-based professions selection | `GFJ.P0` | Presents professions obtained through workplace ownership |
| Greenfield Organic Farmer | `GFJ.P1` | Introduces farming and the Farm requirement |
| Greenfield Mechanic | `GFJ.P2` | Introduces garages, junkyards, repairs, and part orders |
| Shared application hook | **Greenfield Hiring Agency Hook** | Starts the travel quest and unlocks the Hiring Agency for Starter Jobs |

`GFJ.0` can be reached from the reusable Greenfield Island guide, from the island topics page, and from the general Jobs and Professions tutorial. Job and profession pages may return to the reusable island guide, but never to a settlement-specific Town Hall welcome.

---

# Local Jobs Selection

## GFJ.0 - Jobs and Opportunities on Greenfield Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/111.json -->
**Dialogue ID:** `111`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Work on Greenfield Island follows two broad paths. Its Starter Job lets newcomers begin with little investment and is handled by the island's Hiring Agency.

Property-based professions require you to purchase a suitable workplace, but they provide access to broader agricultural or vehicle businesses. I can introduce you to either path.

**Player Input Options**

* Which Starter Jobs are available?
  → **GFJ.S0 - Starter Jobs on Greenfield Island** (`107`)
* Tell me about property-based professions.
  → **GFJ.P0 - Property-Based Professions** (`112`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Starter Jobs

## GFJ.S0 - Starter Jobs on Greenfield Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Lumberjack/107.json -->
**Dialogue ID:** `107`
**Source group:** `GeoPres - Lumberjack`

**NPC Text**

Greenfield Island currently offers one Starter Job: Greenfield Lumberjack. It lets newcomers earn money through the island's timber trade without purchasing a workplace.

The job is handled by the Greenfield Hiring Agency. I can explain the work here, or direct you to the agency when you are ready to apply.

**Player Input Options**

* Tell me about the Greenfield Lumberjack job.
  → **GFJ.S1 - Greenfield Lumberjack** (`109`)
* How do I apply for the Starter Job?
  → **Greenfield Hiring Agency Hook** (`710`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

## GFJ.S1 - Greenfield Lumberjack

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Lumberjack/109.json -->
**Dialogue ID:** `109`
**Source group:** `GeoPres - Lumberjack`

**NPC Text**

Greenfield Lumberjacks work through Timber Creek Sawmill near Springfield. They harvest and replant trees at the designated worksite, then pack logs into crates and deliver them to the warehouse across the road.

Different tree species carry different values, and varied deliveries are generally worth more than relying on a single kind of wood. Tools and saplings are available through the sawmill office.

**Player Input Options**

* How do I apply for this job?
  → **Greenfield Hiring Agency Hook** (`710`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

# Property-Based Professions

## GFJ.P0 - Property-Based Professions

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Greenfield island/112.json -->
**Dialogue ID:** `112`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Some professions begin with property ownership rather than an application. Purchasing an eligible Farm or Garage grants access to the work associated with that property.

These professions require a greater investment than the Lumberjack Starter Job, but offer more control over the operation. Which one interests you?

**Player Input Options**

* Tell me about organic farming.
  → **GFJ.P1 - Greenfield Organic Farmer** (`113`)
* What does a Greenfield Mechanic do?
  → **GFJ.P2 - Greenfield Mechanic** (**Unassigned dialogue ID**)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* That is enough for now, thank you.
  → **Closes the dialogue**

---

## GFJ.P1 - Greenfield Organic Farmer

<!-- Rewrites and consolidates: world/customnpcs/dialogs/GeoPres - Greenfield island/113.json and retired dialogue 114 -->
**Dialogue ID:** `113`
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Organic Farmer is acquired by owning an eligible Farm, not through the Hiring Agency. Farmers cultivate crops, fruit, vegetables, and other approved produce for Greenfield's agricultural markets.

Some properties include additional fields, greenhouses, tanks, or cellars, creating opportunities for larger harvests and small-scale brewing. Use `!region lookFor Farm` to see Farms currently for sale and their prices.

**Player Input Options**

* Tell me about another property-based profession.
  → **GFJ.P0 - Property-Based Professions** (`112`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. I will look for a suitable Farm.
  → **Closes the dialogue**

---

## GFJ.P2 - Greenfield Mechanic

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Greenfield island`

**NPC Text**

Greenfield Mechanics operate from an eligible Garage they own. This grants access to junkyards and vehicle-part shops, where they can recover components and repair junker vehicles.

A Mechanic can also purchase an order board for the Garage, receive requests for particular parts, then obtain and send those parts for payment. Use `!region lookFor Garage` to see Garages currently for sale and their prices.

**Player Input Options**

* Tell me about another property-based profession.
  → **GFJ.P0 - Property-Based Professions** (`112`)
* What else can you tell me about Greenfield Island?
  → **GF.H0 - Greenfield Island Guide** (`99`)
* Thank you. I will look for a Garage.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| `GF.H0 - Greenfield Island Guide` — **Jobs and opportunities** | `GFJ.0 - Jobs and Opportunities on Greenfield Island` (`111`) |
| `GF.T0 - Exploring Greenfield Island` — **Jobs and opportunities** | `GFJ.0 - Jobs and Opportunities on Greenfield Island` (`111`) |
| General Jobs and Professions tutorial — Greenfield opportunities | `GFJ.0 - Jobs and Opportunities on Greenfield Island` (`111`) |

Town Hall welcome pages lead to `GF.H0` instead of linking directly to a local jobs page.

## Starter Job Wiring

Every **How do I apply?** option in the Starter Jobs pages targets **Greenfield Hiring Agency Hook** (`710`), maintained in:

`dialogues/Hiring Agency/HIRE AGENCY - Greenfield Hook.md`

Opening the hook must:

* start the **Greenfield Hiring Agency** quest (`116`);
* unlock the main Greenfield Island Hiring Agency dialogue;
* close without returning to `GFJ.0` or `GFJ.S0`.

Property-based professions must never target the Hiring Agency hook.

## Property Profession Wiring

| Profession | Search command | Resulting access |
|---|---|---|
| Greenfield Organic Farmer | `!region lookFor Farm` | Eligible Farm and Greenfield farming and brewing markets |
| Greenfield Mechanic | `!region lookFor Garage` | Mechanic systems, including junkyards, part shops, junker repairs, and the purchasable order board |

When a new Greenfield Farm or Garage is configured, its region must also be attached to the corresponding profession in the job configuration. The dialogue search command alone does not grant the profession.

## Reused and Retired Pages

| Dialogue ID | Treatment |
|---|---|
| `111` | Rewrite as `GFJ.0 - Jobs and Opportunities on Greenfield Island` |
| `107` | Rewrite as `GFJ.S0 - Starter Jobs on Greenfield Island` |
| `109` | Rewrite as `GFJ.S1 - Greenfield Lumberjack` |
| `112` | Rewrite as `GFJ.P0 - Property-Based Professions` |
| `113` | Rewrite and consolidate as `GFJ.P1 - Greenfield Organic Farmer` |
| `114` | Keep **ZEPRECATED - Farmer** retired and remove the obsolete inbound link from dialogue `113` |

`GFJ.P2 - Greenfield Mechanic` is new and requires a dialogue ID. Create it in `GeoPres - Greenfield island`, then replace its unassigned target in this document.

The wiki file `GeoPres - Lumberjack.md` is replaced by this broader `GeoPres - Greenfield Jobs.md`. The live source group `GeoPres - Lumberjack` remains in use for dialogues `107` and `109`; only the maintenance filename changes.

`ZEPRECATED` is the intentional maintenance prefix used to sort retired pages at the end of the CustomNPCs dialogue list.

## Content Boundaries

* The Greenfield Hiring Agency handles Starter Jobs only.
* Property-based professions are obtained through qualifying workplace ownership rather than an agency application.
* Every maintained jobs page offers a route to `GF.H0 - Greenfield Island Guide`; the Hiring Agency hook is the sole exception because it starts a destination quest and closes.
* No Dealership Owner page is included because the current Greenfield job configuration contains a Mechanic profession but no Greenfield Dealership profession.
* Exact wages, property prices, stock values, production recipes, order delays, and job limits are intentionally omitted.
* Player-facing text does not use backend structural terminology.
