# Gramados Island GeoPres - Gramados City

> Maintained Town Hall entry and city-wide presentation for Gramados City. Each district presentation is maintained as a separate linear dialogue.

# Structure

| Component | Pages | Purpose |
|---|---|---|
| Gramados City Town Hall entry | `GCE.0` | Welcomes the player after the newcomer arrival process |
| Reusable subject choice | `GI.H0` | Shared island, settlements, and jobs selection maintained in `GeoPres - Gramados Island.md` |
| Gramados City presentation | `GC.0 → GC.1 → GC.2 → GC.3 → GC.4` | Gives a concise city-wide introduction without replacing the district presentations |
| District selection | `GC.D0` | Lets the player choose one of the city's five established district presentations or return to the island's settlements |

The Town Hall entry acknowledges that newcomers first pass through the Immigration Office and State Hotels, then hands off to the reusable island guide. Gramados City's presentation is selected separately from the Gramados Island settlements page. It is always read linearly and leads to the district selection only after the city-wide presentation is complete.

---

# Gramados City Town Hall Entry

## GCE.0 - Welcome to Gramados City Town Hall

**Dialogue ID:** `730`
**Source group:** `GeoPres - Gramados City`

**NPC Text**

Welcome to Gramados City Town Hall. The Immigration Office and State Hotels now handle a newcomer's first arrival, but Town Hall remains one of the first civic places most people encounter once their onboarding is complete.

From here, I can help you understand the capital and the island around it.

**Player Input Options**

* What can you help me discover?
  → **GI.H0 - Gramados Island Guide** (`115`)

---

# Gramados City Presentation

## GC.0 - The Capital

**Dialogue ID:** `724`
**Source group:** `GeoPres - Gramados City`

**NPC Text**

Gramados City is the largest city on Gramados Island and the capital of the country of Gramados. Although the Immigration Office and State Hotels receive newcomers first, Town Hall is often one of the next landmarks they encounter.

The city itself stretches far beyond this civic center. It is a layered metropolis shaped by trade, industry, migration, and generations of rebuilding.

**Player Input Options**

* How did the city begin?
  → **GC.1 - A City Rooted in Citrus** (`725`)

---

## GC.1 - A City Rooted in Citrus

**Dialogue ID:** `725`

**NPC Text**

Gramados City began as a trading settlement closely tied to the island's citrus groves. Fruit passed through its warehouses and markets before leaving through the nearby port, drawing merchants, workers, and new residents.

That early trade shaped the city's northern coast and identity, even after citrus ceased to dominate its economy.

**Player Input Options**

* What replaced the citrus economy?
  → **GC.2 - Industry and Expansion** (`726`)

---

## GC.2 - Industry and Expansion

**Dialogue ID:** `726`

**NPC Text**

Industry transformed both the scale and rhythm of Gramados City. Factories, workshops, worker housing, commercial buildings, and public institutions spread across what had once been a much smaller settlement.

The city did not grow according to one plan. Each generation built for different needs, creating neighbourhoods with sharply different forms and ways of life.

**Player Input Options**

* Did that growth continue smoothly?
  → **GC.3 - Loss and Reinvention** (`727`)

---

## GC.3 - Loss and Reinvention

**Dialogue ID:** `727`

**NPC Text**

No. The decline of citrus trade and the tragedy remembered as the Citrus Fall ended one chapter of the city's history. Later industrial changes and major transport projects reshaped other neighbourhoods, sometimes through demolition or abandonment.

Some places recovered through reinvention, while others still carry the scars of lost industries, displaced communities, and unfinished renewal.

**Player Input Options**

* What kind of city emerged from all of that?
  → **GC.4 - A City of Contrasts** (`728`)

---

## GC.4 - A City of Contrasts

**Dialogue ID:** `728`

**NPC Text**

Modern Gramados City is a major center of administration, commerce, services, industry, and transport. Civic towers, factories, workshops, dense housing, coastal destinations, and hillside estates all belong to the same city.

Its brick, wood, iron, and glass architecture is often called Gramadosian, but no single style defines it. The contrast between its districts is the clearest expression of its character.

**Player Input Options**

* Could you introduce me to those districts?
  → **GC.D0 - Districts of Gramados City** (`729`)

---

# District Selection

## GC.D0 - Districts of Gramados City

**Dialogue ID:** `729`

**NPC Text**

Each district preserves a different part of Gramados City's development. You can begin with its civic heart, follow the legacy of citrus trade, visit neighbourhoods shaped by industry and mass housing, or discover the estates above the city.

Which district would you like to hear about?

**Player Input Options**

* Tell me about Town Hall and City Center.
  → **GC-DISTRICT-CENTER - Reserved district presentation**
* Tell me about Citrus Alley.
  → **GC-DISTRICT-CITRUS - Reserved district presentation**
* Tell me about Drabus Strip.
  → **GC-DISTRICT-DRABUS - Reserved district presentation**
* Tell me about Minchaly Block.
  → **GC-DISTRICT-MINCHALY - Reserved district presentation**
* Tell me about Billionaire's Mount.
  → **GC-DISTRICT-BILLIONAIRES - Reserved district presentation**
* Tell me about another settlement instead.
  → **GI.S0 - Settlements of Gramados Island** (`122`)

---

# Backend Integration Notes

These notes are not player-facing dialogue.

## Entry Wiring

| Origin | Target |
|---|---|
| Gramados City Town Hall NPC | `GCE.0 - Welcome to Gramados City Town Hall` (`730`) |
| Mr Conrad tutorial hand-off | `GCE.0 - Welcome to Gramados City Town Hall` (`730`) |
| `GCE.0` completion | `GI.H0 - Gramados Island Guide` (`115`) |
| `GI.S0 - Settlements of Gramados Island` option **Gramados City** | `GC.0 - The Capital` (`724`) |
| `GC.4 - A City of Contrasts` | `GC.D0 - Districts of Gramados City` (`729`) |
| `GC.D0` option **another settlement** | `GI.S0 - Settlements of Gramados Island` (`122`) |

Dialogue `731`, formerly `GCE.1 - What Can I Present?`, is replaced by the shared `GI.H0` selector. Rename it **ZEPRECATED - GCE.1 - What Can I Present?** and remove all inbound links.

## District Wiring

| District option | Reserved target |
|---|---|
| Town Hall and City Center | `GC-DISTRICT-CENTER` |
| Citrus Alley | `GC-DISTRICT-CITRUS` |
| Drabus Strip | `GC-DISTRICT-DRABUS` |
| Minchaly Block | `GC-DISTRICT-MINCHALY` |
| Billionaire's Mount | `GC-DISTRICT-BILLIONAIRES` |

The five targets remain reserved until their dedicated district presentations are rewritten. Each district presentation must offer a route to `GI.S0 - Settlements of Gramados Island` and, where the choice limit permits, to `GI.H0 - Gramados Island Guide` and a natural closing option. It must not return to the Gramados City Town Hall welcome.

## Content Boundaries

* The city-wide presentation establishes Gramados City's identity, broad development, present role, and architectural character.
* The Town Hall is presented as an early post-arrival civic destination, not as the newcomer's first arrival point.
* The Immigration Office and State Hotels are acknowledged without reproducing the onboarding dialogue or their procedures.
* Detailed district histories, landmarks, streets, services, businesses, local warnings, and named redevelopment projects belong to the relevant district presentations.
* Jobs and their mechanics remain in the Gramados Island Jobs presentation.
* The Citrus Fall is acknowledged as a city-defining event, but its date, victims, locations, and reconstruction belong to the Citrus Alley presentation.
* Airport-related redevelopment is referenced only as a major transport project; its local consequences belong to Drabus Strip.
* `Industrial West` appears as a work location in gameplay documentation but is not added to the district selection because it is not part of the five established district presentations.
* The city presentation contains no exact dates, prices, or claims that would require routine updates.
* `GC.0` through `GC.4` form one uninterrupted linear presentation. There are no shortcuts within it.
* `GC.D0` has six choices: five district presentations and one route back to the island's settlements selection.
