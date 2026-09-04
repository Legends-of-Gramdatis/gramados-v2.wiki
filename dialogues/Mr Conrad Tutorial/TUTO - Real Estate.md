## p0 - Real Estate and Housing

**NPC Text**

Property ownership is an important part of life in Gramados. Homes, businesses, farms, workshops, and many other places across the islands are divided into regions that players can purchase.

Some properties simply give you a place to live or build your business, while others can unlock entire professions.

What would you like to know?

**Player Input Options**

* How do I buy a property?
* How are properties valued?
* How can I see the properties I own?
* Can properties unlock jobs?
* How do I sell a property?
* Back to Tutorial Overview

---

## p1 - Buying a Property

**NPC Text**

If you're standing inside a region that has been prepared for sale, you can usually purchase it using:

`!region buy`

The command will tell you whether the region is available and guide you through the purchase.

There are properties all across Gramados, from houses and offices to farms, garages, dealerships, fishing huts, domains, and much larger estates.

If you don't already know what you're looking for, you can also search for properties currently on the market.

**Player Input Options**

* How can I find properties for sale?
* What if the property I want isn't available for purchase?
* What if I can't afford the property?
* Back to Real Estate Overview

---

## p1.1 - Finding Properties for Sale

**NPC Text**

You don't have to travel across the entire map looking for available properties.

You can use:

`!region lookFor <type>`

This lists regions of the selected type that are currently available for purchase, along with their prices.

For example:

`!region lookFor Garage`

The currently available property types include:

* `Domain`
* `Farm`
* `Garage`
* `Dealership`
* `Office`
* `FishingHut`

More property types may become available as Gramados expands.

Once you find something that interests you, you can travel to the property and use `!region buy` while standing inside its region.

**Player Input Options**

* What if I find a property that isn't listed?
* Back to Buying a Property
* Back to Real Estate Overview

---

## p1.2 - Requesting a Region

**NPC Text**

If you've found a building or piece of land you'd like to purchase but it isn't available through `!region buy` or listed among the properties for sale, don't assume it can never be owned.

Gramados is enormous, and not every property has been valued and configured yet.

You can use:

`!region request`

This creates a request for Staff, letting them know that you're interested in the property. They can then inspect the region, determine its value, and prepare it for purchase if appropriate.

So if you find somewhere you really like, don't be afraid to ask!

**Player Input Options**

* How can I find properties already for sale?
* Back to Buying a Property
* Back to Real Estate Overview

---

## p1.3 - Financing a Property

**NPC Text**

Property can be a significant investment, especially when you're moving into farms, businesses, or other professional properties.

If you don't have enough money available immediately, Gramados' banking system also offers loans.

Loans are managed separately from the real estate system, so I'll point you toward the Economy and Banking section if you'd like to learn how they work.

**Player Input Options**

* Tell me about Loans.
  → **Economy and Banking / Loans**
* Back to Buying a Property
* Back to Real Estate Overview

---

## p2 - Property Values

**NPC Text**

Properties in Gramados don't all have the same value. Their price can depend on many factors, such as location, size, available land, the building itself, local development, and what the property can be used for.

The system used to calculate property values may also evolve as Gramados develops.

Because of that, an old valuation isn't necessarily permanent.

**Player Input Options**

* Can I ask for my property to be revalued?
* Back to Real Estate Overview

---

## p2.1 - Requesting a Revaluation

**NPC Text**

Yes. If you believe the value of one of your regions is outdated, you can request a new appraisal using:

`!region request revalue`

This creates a request for Staff to review the property and recalculate its value using the current valuation rules.

This can be useful when an area has changed significantly or when Gramados' property-value calculations have been updated.

Keep in mind that a revaluation can reflect the property's current situation - its value may not necessarily move in the direction you expect.

**Player Input Options**

* Back to Property Values
* Back to Real Estate Overview

---

## p3 - My Properties

**NPC Text**

You can see the regions you currently own using:

`!myregions`

This gives you a list of your properties and is useful once you begin owning several homes, businesses, or pieces of land around the islands.

As your activities expand across Gramados, keeping track of your regions becomes increasingly useful.

**Player Input Options**

* Back to Real Estate Overview
* Thank you!

---

## p4 - Properties and Professions

**NPC Text**

Some properties do more than simply give you ownership of a building.

Certain professions require you to own the appropriate workplace before you can access the job. Owning the correct property can therefore unlock new economic opportunities that aren't available through ordinary Starter Jobs.

**Player Input Options**

* Which properties unlock professions?
* How can I find these properties for sale?
* Tell me more about Jobs and Professions.
  → **Jobs and Professions**
* Back to Real Estate Overview

---

## p4.1 - Profession Properties

**NPC Text**

Different workplaces are tied to different professions:

- Farms for farming professions
- Garages for mechanics
- Dealerships for automobile businesses
- Fishing Huts for fishermen
- Domains for some higher-level professions and activities

If you're interested in one of these careers, make sure you understand its property requirements before making your investment.

**Player Input Options**

* How can I find these properties for sale?
* Tell me more about Jobs and Professions.
  → **Jobs and Professions**
* Back to Properties and Professions
* Back to Real Estate Overview

---

## p4.2 - Finding a Workplace

**NPC Text**

You can search for available profession properties using:

`!region lookFor <type>`

For example:

`!region lookFor Farm`

or:

`!region lookFor Garage`

The command lists matching properties currently for sale and their prices.

**Player Input Options**

* Which properties unlock professions?
* How does property search work?
  → **Real Estate / Finding Properties for Sale**
* Back to Properties and Professions
* Back to Real Estate Overview

---

## p5 - Selling a Property

**NPC Text**

You aren't permanently tied to a property after buying it.

If you decide to move, change businesses, or simply recover your investment, you can put one of your regions up for sale so another player can purchase it.

This allows properties to circulate between players rather than remaining permanently attached to their first owner.

**Player Input Options**

* What if I need to sell it quickly?
* Back to Real Estate Overview

---

## p5.1 - Selling Quickly

**NPC Text**

Finding another player interested in your property can sometimes take time.

If you need to sell quickly, you can ask a Staff member about purchasing the property from you instead.

This gives you a way to exit a property without waiting indefinitely for another player to buy it. The property can then remain available until a new owner eventually takes it.

Naturally, finding another player willing to buy directly may still be preferable if you aren't in a hurry.

**Player Input Options**

* Back to Selling a Property
* Back to Real Estate Overview

---

---

<!-- BEGIN GENERATED LIVE SOURCE MAP -->
## Live Source Mapping

> Live CustomNPCs revision: `8b58c03`. The existing prose above is preserved as maintained wiki content.

| Dialogue ID | Live page title | Source |
|---:|---|---|
| `667` | p0 - Real Estate and Housing | `world/customnpcs/dialogs/TUTO - Real Estate/667.json` |
| `668` | p1 - Buying a Property | `world/customnpcs/dialogs/TUTO - Real Estate/668.json` |
| `669` | p1.2 - Requesting a Region | `world/customnpcs/dialogs/TUTO - Real Estate/669.json` |
| `670` | p2 - Property Values | `world/customnpcs/dialogs/TUTO - Real Estate/670.json` |
| `671` | p2.1 - Requesting a Revaluation | `world/customnpcs/dialogs/TUTO - Real Estate/671.json` |
| `672` | p3 - My Properties | `world/customnpcs/dialogs/TUTO - Real Estate/672.json` |
| `673` | p4 - Properties and Professions | `world/customnpcs/dialogs/TUTO - Real Estate/673.json` |
| `674` | p5 - Selling a Property | `world/customnpcs/dialogs/TUTO - Real Estate/674.json` |
| `675` | p5.1 - Selling Quickly | `world/customnpcs/dialogs/TUTO - Real Estate/675.json` |
| `676` | p1.1 - Finding Properties for Sale | `world/customnpcs/dialogs/TUTO - Real Estate/676.json` |
| `677` | p1.3 - Financing a Property | `world/customnpcs/dialogs/TUTO - Real Estate/677.json` |
<!-- END GENERATED LIVE SOURCE MAP -->
