# Gramados Island GeoPres - Jobs and Opportunities

> Maintained local jobs presentation for Gramados Island. It separates Starter Jobs handled by the Gramados Hiring Agency from property-based professions unlocked through Farms, Garages, and Dealerships.

# Structure

| Component | Page | Purpose |
|---|---|---|
| Local jobs selection | `GIJ.0` | Separates Starter Jobs from property-based professions |
| Starter Jobs selection | `GIJ.S0` | Presents work available through the Gramados Hiring Agency |
| Royal Lumberjack | `GIJ.S1` | Introduces the island's forestry job |
| Concrete Factory Worker | `GIJ.S2` | Introduces concrete production |
| Terracotta Factory Worker | `GIJ.S3` | Introduces terracotta production |
| Property-based professions selection | `GIJ.P0` | Presents professions obtained through workplace ownership |
| Gramados Citrus Farmer | `GIJ.P1` | Introduces farming and the Farm requirement |
| Gramados Mechanic | `GIJ.P2` | Introduces garages, junkyards, repairs, and part orders |
| Dealership Owner | `GIJ.P3` | Introduces the larger automobile-business investment |
| Shared application hook | **Gramados Hiring Agency Hook** | Starts the travel quest and unlocks the Hiring Agency for Starter Jobs |

`GIJ.0` can be reached from the reusable Gramados Island guide, from the island topics page, and from the general Jobs and Professions tutorial. Job and profession pages may return to the reusable island guide, but never to a settlement-specific Town Hall welcome.

---

# Local Jobs Selection

## GIJ.0 - Jobs and Opportunities on Gramados Island

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Gramados Island/123.json -->
**Dialogue ID:** `123`
**Source group:** `GeoPres - Gramados Island`

**NPC Text**

Work on Gramados Island follows two broad paths. Starter Jobs let newcomers begin with little investment and are handled by the island's Hiring Agency.

Property-based professions require you to purchase a suitable workplace, but they provide access to broader business opportunities. I can introduce you to either path.

**Player Input Options**

* Which Starter Jobs are available?
  → **GIJ.S0 - Starter Jobs on Gramados Island** (`732`)
* Tell me about property-based professions.
  → **GIJ.P0 - Property-Based Professions** (**Unassigned dialogue ID**)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

# Starter Jobs

## GIJ.S0 - Starter Jobs on Gramados Island

<!-- Current source: world/customnpcs/dialogs/GeoPres - Jobs/732.json -->
**Dialogue ID:** `732`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Gramados Island offers three Starter Jobs for people who want to earn their first income without purchasing a workplace: Royal Lumberjack, Concrete Factory Worker, and Terracotta Factory Worker.

These jobs are handled by the Gramados Hiring Agency. Which one would you like to hear about?

**Player Input Options**

* Tell me about the Royal Lumberjack job.
  → **GIJ.S1 - Gramados Royal Lumberjack** (`110`)
* Tell me about concrete work.
  → **GIJ.S2 - Concrete Factory Worker** (`130`)
* Tell me about terracotta work.
  → **GIJ.S3 - Terracotta Factory Worker** (`132`)
* How do I apply for one of these jobs?
  → **Gramados Hiring Agency Hook** (`623`)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* That is all I needed, thank you.
  → **Closes the dialogue**

---

## GIJ.S1 - Gramados Royal Lumberjack

<!-- Rewrites: world/customnpcs/dialogs/GeoPres - Jobs/110.json -->
**Dialogue ID:** `110`
**Source group:** `GeoPres - Jobs`

**NPC Text**

The Gramados Royal Lumberjack works from the Royal Sawmill in Pinoros Forest. Lumberjacks harvest trees from the designated worksite and deliver their logs into the island's timber market.

Different species carry different values, and varied deliveries are generally worth more than relying on a single kind of wood. The job requires little equipment, making it well suited to newcomers.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

## GIJ.S2 - Concrete Factory Worker

<!-- Rewrites and consolidates: world/customnpcs/dialogs/GeoPres - Jobs/130.json and retired page 131 -->
**Dialogue ID:** `130`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Concrete Factory Workers produce construction materials at the Gramados Concrete Factory in Gramados City. Workers obtain sand, gravel, and clay, operate the factory's production machinery, then deliver the finished concrete through its export market.

The factory provides the costly industrial equipment, though workers must still manage their supply of raw materials and choose production according to demand.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

## GIJ.S3 - Terracotta Factory Worker

<!-- Rewrites and consolidates: world/customnpcs/dialogs/GeoPres - Jobs/132.json and retired page 133 -->
**Dialogue ID:** `132`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Terracotta Factory Workers continue one of Gramados City's older industries. They obtain clay, fuel, and mortar, then use the factory to produce bricks, pots, and other terracotta goods for export.

The work offers several possible products rather than one fixed output, allowing workers to adapt their production to available materials and changing demand.

**Player Input Options**

* How do I apply for this job?
  → **Gramados Hiring Agency Hook** (`623`)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I know what to expect now.
  → **Closes the dialogue**

---

# Property-Based Professions

## GIJ.P0 - Property-Based Professions

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Jobs`

**NPC Text**

Some professions begin with property ownership rather than an application. Purchasing a suitable Farm, Garage, or Dealership grants access to the work associated with that business.

These professions require a greater investment than Starter Jobs, but offer more equipment, activities, and control over the operation. Which one interests you?

**Player Input Options**

* Tell me about citrus farming.
  → **GIJ.P1 - Gramados Citrus Farmer** (`124`)
* What does a Mechanic do?
  → **GIJ.P2 - Gramados Mechanic** (**Unassigned dialogue ID**)
* What does a Dealership Owner do?
  → **GIJ.P3 - Dealership Owner** (**Unassigned dialogue ID**)
* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* That is enough for now, thank you.
  → **Closes the dialogue**

---

## GIJ.P1 - Gramados Citrus Farmer

<!-- Reuses and rewrites: world/customnpcs/dialogs/GeoPres - Jobs/124.json -->
**Dialogue ID:** `124`
**Source group:** `GeoPres - Jobs`

**NPC Text**

Citrus farming is an established profession tied to Gramados Island's orchards and its historic fruit economy. Rather than applying at the Hiring Agency, a farmer must own an eligible Farm, cultivate citrus produce, and supply the Gramados farming market.

Use `!region lookFor Farm` to see Farms currently available for purchase and their prices.

**Player Input Options**

* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I will look for a suitable Farm.
  → **Closes the dialogue**

---

## GIJ.P2 - Gramados Mechanic

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Jobs`

**NPC Text**

Mechanics on Gramados Island operate from a Garage they own. This grants access to junkyards and vehicle-part shops, where they can recover components and repair junker vehicles.

A Mechanic can also purchase an order board for the Garage, receive requests for particular parts, then obtain and send those parts for payment. Use `!region lookFor Garage` to see Garages currently for sale and their prices.

**Player Input Options**

* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I will look for a Garage.
  → **Closes the dialogue**

---

## GIJ.P3 - Dealership Owner

**Dialogue ID:** **Unassigned**
**Source group:** `GeoPres - Jobs`

**NPC Text**

Dealership ownership is an evolution of the Mechanic profession and requires a much larger investment. Alongside a working Garage, the owner gains an entire showroom and the ability to sell vehicles.

It turns vehicle work into a full automobile business rather than a repair workshop alone. Use `!region lookFor Dealership` to see Dealerships currently for sale and their prices.

**Player Input Options**

* What else can you tell me about Gramados Island?
  → **GI.H0 - Gramados Island Guide** (`115`)
* Thank you. I will look for a Dealership.
  → **Closes the dialogue**

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| `GI.H0 - Gramados Island Guide` — **Jobs and opportunities** | `GIJ.0 - Jobs and Opportunities on Gramados Island` (`123`) |
| `GI.T0 - Exploring Gramados Island` — **Jobs and opportunities** | `GIJ.0 - Jobs and Opportunities on Gramados Island` (`123`) |
| General Jobs and Professions tutorial — local opportunities | `GIJ.0 - Jobs and Opportunities on Gramados Island` (`123`) |

Town Hall welcome pages now lead to `GI.H0` instead of linking directly to the jobs dialogue. Dialogue `732` remains the Starter Jobs selector as `GIJ.S0`.

## Starter Job Wiring

Every **How do I apply?** option in the Starter Jobs pages targets **Gramados Hiring Agency Hook** (`623`), maintained in:

`dialogues/Hiring Agency/HIRE AGENCY - Gramados Hook.md`

Opening the hook must:

* start the **Gramados Hiring Agency** quest;
* unlock the main Gramados Island Hiring Agency dialogue;
* close without returning to `GIJ.0` or `GIJ.S0`.

Property-based professions must never target the Hiring Agency hook.

## Property Profession Wiring

| Page | Implementation |
|---|---|
| `GIJ.P0 - Property-Based Professions` | Create a new dialogue in `GeoPres - Jobs`; assign its final ID to the `GIJ.0` option |
| `GIJ.P1 - Gramados Citrus Farmer` | Remove the `ZEPRECATED` prefix from dialogue `124` and replace its old Staff-assisted text |
| `GIJ.P2 - Gramados Mechanic` | Create a new dialogue in `GeoPres - Jobs`; assign its final ID to the `GIJ.P0` option |
| `GIJ.P3 - Dealership Owner` | Create a new dialogue in `GeoPres - Jobs`; assign its final ID to the `GIJ.P0` option |

The qualifying property is the acquisition route:

| Profession | Search command | Resulting access |
|---|---|---|
| Gramados Citrus Farmer | `!region lookFor Farm` | Eligible Farm and Gramados farming market |
| Gramados Mechanic | `!region lookFor Garage` | Mechanic systems, including junkyards, part shops, junker repairs, and the purchasable order board |
| Dealership Owner | `!region lookFor Dealership` | Mechanic activities plus the Dealership showroom and vehicle sales |

When a new Gramados Garage, Farm, or Dealership is configured, its region must also be attached to the corresponding profession in the job configuration. The dialogue search command alone does not grant the profession.

## Reused and Retired Pages

| Dialogue ID | Treatment |
|---|---|
| `123` | Rewrite as `GIJ.0 - Jobs and Opportunities on Gramados Island` |
| `732` | Keep as the Starter Jobs selector and rename `GIJ.S0` |
| `110` | Rename `GIJ.S1` and retain the Royal Lumberjack presentation |
| `130` | Rename `GIJ.S2` and retain the consolidated Concrete Factory Worker presentation |
| `132` | Rename `GIJ.S3` and retain the consolidated Terracotta Factory Worker presentation |
| `124` | Restore as `GIJ.P1 - Gramados Citrus Farmer` and replace the obsolete Staff-assisted application instructions |
| `114` | Keep **ZEPRECATED - Farmer** retired; it is still referenced by the old Greenfield Island presentation and must not be reused here |
| `131` | Keep the retired Concrete Factory continuation removed from the maintained flow |
| `133` | Keep the retired Terracotta Factory continuation removed from the maintained flow |

`ZEPRECATED` is the intentional maintenance prefix used to sort retired pages at the end of the CustomNPCs dialogue list.

## Content Boundaries

* The Hiring Agency handles Starter Jobs only.
* Property-based professions are obtained through qualifying workplace ownership rather than an agency application.
* Every maintained jobs page offers a route to `GI.H0 - Gramados Island Guide`; the Hiring Agency hook is the sole exception because it starts a destination quest and closes.
* Citrus Farmer is documented for the planned restoration of the profession. Do not expose it in the live selector until at least one eligible Gramados Farm is configured and the profession can be acquired correctly.
* Dealership Owner is presented as an evolution of the Mechanic profession. Its qualifying Dealership must grant the Gramados Mechanic access used by shared mechanic systems.
* Exact wages, property prices, stock values, production recipes, order delays, and job limits are intentionally omitted.
* Player-facing text does not use backend structural terminology.
