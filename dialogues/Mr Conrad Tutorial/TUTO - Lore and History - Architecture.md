# TUTO - Lore and History - General Dialogue Architecture

This document defines the structure of Mr Conrad's general **Lore and History** tutorial branch. It intentionally contains no NPC dialogue text and does not define the island-wide local presentation for Gramados Island.

## Scope

This branch provides national-level orientation. It explains what the word **Gramados** refers to, what the **Gramados Era** is, how the archipelago and country relate to one another, how the country is governed, and the broad historical development of the modern world.

Detailed local presentations belong to guides in Town Halls. The existing `GeoPres` name is backend terminology only and must never appear in player-facing text.

| Layer | Meaning | Maintained here? |
|---|---|---|
| **Gramados Era** | The historical and gameplay setting in which modern Gramados exists | Yes |
| **Gramados Archipelago** | The geographical group of islands | Yes, at overview level only |
| **Country of Gramados** | The country extending across the Gramados Archipelago, with government institutions spread across most of it | Yes |
| **Gramados Island** | The main island of the archipelago and country | General definition and one hand-off to its separate island-wide presentation |
| **Gramados City** | The main city of Gramados Island and capital of the country | General definition only; local details belong to the Gramados Island presentation |
| **Gramados Royal Island** | The island south of Gramados Island where the royal family resides | Yes, at overview level only |

## Division of Responsibilities

| General Lore and History tutorial | Local Town Hall presentations | Exploration and quests |
|---|---|---|
| Era terminology and calendar | Local geography and regions | Hidden or disputed history |
| Country, archipelago, island, and city distinction | Settlements and districts | Personal stories |
| National political structure | Local transport and services | Quest-sensitive discoveries |
| Broad archipelago-wide history | Local jobs and industries | Secret sites and records |
| How local guides and entry points work | Landmarks, traditions, and public local history | Spoiler-sensitive lore |

The general tutorial must never reproduce an island directory, a district guide, or the detailed history of an individual region. Its role is to give the player the framework needed to understand those local presentations.

Local presentations are organized **per island**, not per town. Every Town Hall begins with a welcome appropriate to its settlement, then joins the same reusable island-wide subject selection. The player can return to that shared selection without replaying a special Town Hall welcome.

## Structural Rules

- Every page has no more than six player choices.
- The main **Lore and History** hub uses all six choices and therefore has no **Back to Tutorial Overview** option.
- Every secondary hub provides a route back to **Lore and History**.
- Every leaf provides a route back to its local hub.
- Those return-route rules apply only inside this tutorial branch, not after the hand-off to an island presentation.
- Related cross-links may replace duplicate explanations.
- Mr Conrad provides general orientation rather than reproducing wiki articles.
- The Gramados Era calendar is used by default.
- No dialogue states a hardcoded current year.
- **Year 0 GE corresponds to old-calendar year 1300**, but date conversion is not a major tutorial subject.
- The tutorial does not focus on calendar differences found on old plaques or records.
- Detailed regional conflicts, traditions, personalities, settlements, and landmarks belong to the relevant local presentation or discovery content.
- Spoiler-sensitive information remains attached to quests, discoveries, or conditional dialogues.
- **Gramthanix, the Sunstorm, rifts, and other future knowledge are not part of this public general branch.**
- The Gramados Island presentation is stored outside the `Mr Conrad Tutorial` folder.
- The tutorial has only one outbound hand-off to that presentation.
- That hand-off uses the **Gramados City entry point**, because the tutorial is delivered by Mr Conrad in Gramados City Town Hall.
- The hand-off is one-way. The island-wide presentation never links back to this tutorial.
- An island-wide presentation may have a reusable subject selection that is independent from every Town Hall welcome. Local branches return to that shared page, never to a settlement-specific entry point.
- Completed settlement presentations should offer a route to the island's settlement selection so the player can choose another place.

---

# Main Hub

## p0 - Lore and History

| Player choice | Target |
|---|---|
| What does “Gramados” refer to? | p1 |
| What is the Gramados Era? | p2 |
| How is Gramados organized geographically? | p3 |
| How is the country governed? | p4 |
| How did modern Gramados develop? | p5 |
| Where can I learn about local lore? | p6 |

There is deliberately no route from this page back to the Tutorial Overview.

---

# Branch 1 - Understanding the Name Gramados

## p1 - What Does “Gramados” Mean?

### Purpose

- Resolve the ambiguity between the era, archipelago, country, island, and city.
- Establish that these uses describe different layers of the same setting.
- Give the player a compact orientation before directing them to the relevant branch.

### Concepts to establish

- **Gramados Era** is the modern historical setting.
- **Gramados Archipelago** is the geographical group of islands.
- **Country of Gramados** extends across the archipelago.
- **Gramados Island** is the main island.
- **Gramados City** is the main city of Gramados Island and the national capital.

### Navigation

| Player choice | Target |
|---|---|
| Tell me about the Gramados Era. | p2 |
| Explain the geography. | p3 |
| Tell me about the country and its government. | p4 |
| Where can I learn about individual places? | p6 |
| Back to Lore and History | p0 |
| Thank you! | Close dialogue |

---

# Branch 2 - The Gramados Era

## p2 - The Gramados Era

| Player choice | Target |
|---|---|
| What defines the Gramados Era? | p2.1 |
| What existed before this era? | p2.2 |
| How did the Gramados Era begin? | p2.3 |
| How does the Gramados Era calendar work? | p2.4 |
| What are the broad periods of Gramados history? | p5 |
| Back to Lore and History | p0 |

## p2.1 - A Modern Rebuilt World

### Purpose

- Define Gramados as the modern era of the setting.
- Introduce its broad identity: rebuilt civilization, cities, industry, trade, roads, automobiles, institutions, science, and modern daily life.
- Explain that the islands developed differently while participating in the same modern world.
- Avoid listing regional industries, towns, jobs, or landmarks.

### Navigation

- How did this world develop? → p5
- How can one country contain so many different regions? → p3.5
- Back to the Gramados Era → p2
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p2.2 - Before the Gramados Era

### Purpose

- Introduce the Gramdamus Era as the era preceding Gramados.
- Establish that its world, civilizations, and conditions were fundamentally different.
- Explain only the broad transition needed to understand the start of Gramados history.
- Avoid detailed Gramdamus lore and undiscovered ancient knowledge.

### Navigation

- What was the Sundering? → p2.3
- What happened after it? → p5.1
- Back to the Gramados Era → p2
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p2.3 - The Sundering and Year 0

### Purpose

- Present the Sundering as the dividing point between Gramdamus and Gramados.
- Establish Year 0 GE as the beginning of the Gramados Era calendar.
- Explain at public-history level that the old world was broken apart and surviving societies had to rebuild across islands.
- Lead into the broad historical reconstruction branch without revealing hidden causes or future consequences.

### Navigation

- What happened after the Sundering? → p5.1
- How does the calendar work? → p2.4
- What existed before the Sundering? → p2.2
- Back to the Gramados Era → p2
- Back to Lore and History → p0

## p2.4 - The Gramados Era Calendar

### Purpose

- Establish **GE** as the default calendar notation used by Mr Conrad.
- Establish the Sundering as Year 0 GE.
- State that Gramados years advance alongside real-world years without ever naming the current year.
- Prefer ranges such as **the 600s GE** when describing broad historical periods.
- Keep the old-calendar correspondence of Year 0 GE to year 1300 as a maintenance reference, not as a focus of the player-facing explanation.

### Navigation

- What happened at Year 0? → p2.3
- What are the broad periods of Gramados history? → p5
- Back to the Gramados Era → p2
- Back to Lore and History → p0
- Thank you! → Close dialogue

---

# Branch 3 - General Geography

## p3 - Geography of Gramados

| Player choice | Target |
|---|---|
| How do the archipelago and country relate? | p3.1 |
| What is Gramados Island? | p3.2 |
| What is Gramados City? | p3.3 |
| What is Gramados Royal Island? | p3.4 |
| How do the islands retain their own identities? | p3.5 |
| Back to Lore and History | p0 |

## p3.1 - One Country Across an Archipelago

### Purpose

- Distinguish physical geography from political territory.
- Establish that the Gramados Archipelago is the geographical setting.
- Establish that the country of Gramados extends across the archipelago.
- Explain that the national government maintains institutions across most of the archipelago.
- Explain that the islands form parts of one country while retaining distinct landscapes, economies, histories, and cultures.
- Avoid giving an island-by-island directory.

### Navigation

- Why are the islands so different? → p3.5
- How is the country governed? → p4
- Where can I learn about individual islands? → p6
- Back to General Geography → p3
- Back to Lore and History → p0

## p3.2 - Gramados Island

### Purpose

- Identify Gramados Island as the main island of the archipelago and country.
- Establish that it contains Gramados City and plays a central national role.
- Avoid presenting its terrain, settlements, transport, jobs, landmarks, districts, or local history.

### Navigation

- How can I learn more about Gramados Island? → p6.5
- What is Gramados City? → p3.3
- What is Gramados Royal Island? → p3.4
- Back to General Geography → p3
- Back to Lore and History → p0

## p3.3 - Gramados City

### Purpose

- Identify Gramados City as the main city of Gramados Island.
- Establish that it is also the capital of the entire country of Gramados.
- Distinguish the city from both Gramados Island and the country.
- Clarify that being the capital does not mean every ministry or national institution is located there.
- Distinguish the capital from the royal family's residence on Gramados Royal Island.
- Avoid presenting districts, services, jobs, landmarks, or city history.

### Navigation

- How can I learn more about Gramados City? → p6.5
- Where is the rest of the government located? → p4.3
- Tell me about Gramados Royal Island. → p3.4
- Back to General Geography → p3
- Back to Lore and History → p0

## p3.4 - Gramados Royal Island

### Purpose

- Identify Gramados Royal Island as a separate island south of Gramados Island.
- Establish it as the residence of the royal family.
- Explain its royal and ceremonial importance at a general level.
- Clarify that Gramados City remains the national capital.
- Leave its buildings, landmarks, and detailed history to future local or royal-family lore.

### Navigation

- What role does the royal family play? → p4.2
- What is Gramados Island? → p3.2
- Back to General Geography → p3
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p3.5 - Regional Identity Within Gramados

### Purpose

- Explain that one national identity does not erase island and local identities.
- Introduce differences in geography, settlement, economy, culture, and historical experience without enumerating them.
- Explain that local Town Hall guides are the correct source for those differences.

### Navigation

- Where can I find a local guide? → p6
- How does local government work? → p4.5
- Back to General Geography → p3
- Back to Lore and History → p0
- Thank you! → Close dialogue

---

# Branch 4 - Country and Politics

## p4 - Government of Gramados

| Player choice | Target |
|---|---|
| What kind of country is Gramados? | p4.1 |
| What is the role of the royal family? | p4.2 |
| Where is the government located? | p4.3 |
| Why are many ministries on Verdanite? | p4.4 |
| How do local governments and Town Halls work? | p4.5 |
| Back to Lore and History | p0 |

## p4.1 - The Country of Gramados

### Purpose

- Establish the country of Gramados as the political state extending across the archipelago.
- Introduce its monarchy and national government at a general level.
- Explain that government institutions are distributed across most of the archipelago.
- Distinguish the country from Gramados Island and Gramados City.

### Navigation

- What is the role of the royal family? → p4.2
- Where is the government located? → p4.3
- How does local government work? → p4.5
- Back to Government of Gramados → p4
- Back to Lore and History → p0

## p4.2 - The Royal Family

### Purpose

- Introduce the royal family as part of Gramados's political structure.
- Establish that the royal family resides on Gramados Royal Island, south of Gramados Island.
- Distinguish the Crown from government ministries and administrative institutions.
- Distinguish the royal residence from the national capital in Gramados City.
- Avoid inventing constitutional powers, offices, or succession rules that have not been confirmed.

### Navigation

- What is Gramados Royal Island? → p3.4
- Where is the government located? → p4.3
- Back to Government of Gramados → p4
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p4.3 - Government Across the Archipelago

### Purpose

- Establish Gramados City as the national capital without implying that the entire government is physically concentrated there.
- Explain that ministries, departments, and national institutions operate across most of the archipelago.
- Explain that different islands can host institutions connected to their roles and specializations.
- Introduce Verdanite as an especially important administrative centre.

### Navigation

- Why are many ministries on Verdanite? → p4.4
- How does local administration work? → p4.5
- What role does Gramados City play? → p3.3
- Back to Government of Gramados → p4
- Back to Lore and History → p0

## p4.4 - Verdanite and the Ministries

### Purpose

- Establish Verdanite Island as a major administrative centre of the country.
- Explain that many national ministries are located there.
- Clarify that this does not make Verdanite the national capital.
- Keep Verdanite's detailed institutions, settlements, architecture, and history in its local presentation.

### Navigation

- Where is the government located? → p4.3
- Where can I learn about Verdanite? → p6.1
- Back to Government of Gramados → p4
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p4.5 - Local Government and Town Halls

### Purpose

- Explain the relationship between national government and local administration.
- Establish Town Halls as civic and administrative centres without turning this page into a services guide.
- Introduce local autonomy only to the degree confirmed by current canon.
- Connect the political role of Town Halls with their gameplay role as local information centres.

### Navigation

- How can Town Halls teach me about local places? → p6.1
- Tell me about regional identity. → p3.5
- Back to Government of Gramados → p4
- Back to Lore and History → p0
- Thank you! → Close dialogue

---

# Branch 5 - Broad History of Modern Gramados

## p5 - Development of Modern Gramados

| Player choice | Target |
|---|---|
| Tell me about the Sundering and Year 0. | p2.3 |
| How did society rebuild and reconnect? | p5.1 |
| How did regional powers develop? | p5.2 |
| How did industrialization transform the islands? | p5.3 |
| How did the modern country emerge? | p5.4 |
| Back to Lore and History | p0 |

This branch provides a shared historical spine only. Named regional wars, revolutions, noble houses, disasters, industries, and personalities remain in their local presentations or discovery content.

## p5.1 - Rebuilding and Reconnection

### Purpose

- Explain the recovery of communities after the Sundering.
- Introduce the gradual return of settlement, navigation, trade, and contact between islands.
- Establish why different regions developed independently before reconnecting.
- Avoid assigning detailed events to specific islands.

### Navigation

- What came next? → p5.2
- What happened at Year 0? → p2.3
- Back to Development of Modern Gramados → p5
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p5.2 - Regional Powers and Societies

### Purpose

- Introduce the broad period in which kingdoms, noble houses, regional governments, beliefs, and island identities developed.
- Explain that political development was uneven across the archipelago.
- Keep named rulers, houses, conflicts, and local traditions within the appropriate local presentation.

### Navigation

- How did industry change this world? → p5.3
- Where can I learn the history of a particular island? → p6
- Back to Development of Modern Gramados → p5
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p5.3 - Industrial Transformation

### Purpose

- Explain the archipelago-wide transition toward mechanization, industry, large-scale trade, modern transport, and urban growth.
- Establish that industrialization affected different islands in different ways.
- Introduce its broad social and environmental consequences without recounting local examples.

### Navigation

- How did the modern country emerge? → p5.4
- What defines the Gramados Era today? → p2.1
- Where can I learn about local industries? → p6
- Back to Development of Modern Gramados → p5
- Back to Lore and History → p0

## p5.4 - The Modern Country

### Purpose

- Explain the consolidation of modern institutions, infrastructure, national trade, and political connections across the archipelago.
- Establish the growing central role of Gramados Island and Gramados City.
- Explain that modernization did not eliminate regional identity or unequal development.
- Connect historical development to the present political and geographical structure.

### Navigation

- How is the country governed today? → p4
- How is Gramados organized geographically? → p3
- Where can I learn about regional history? → p6
- Back to Development of Modern Gramados → p5
- Back to Lore and History → p0

---

# Branch 6 - Discovering Local Lore

## p6 - Learning About Local Places

| Player choice | Target |
|---|---|
| How do local Town Hall guides work? | p6.1 |
| What can a local guide explain? | p6.2 |
| Why does the starting point change between Town Halls? | p6.3 |
| How else can I discover lore? | p6.4 |
| Can you introduce me to Gramados Island? | p6.5 |
| Back to Lore and History | p0 |

Mr Conrad is both the general tutorial guide and one of the local guides for Gramados Island. The tutorial remains separate from the island-wide local dialogue even though he presents both.

## p6.1 - Local Guides in Town Halls

### Purpose

- Explain that Town Halls contain someone able to present the island and its settlements.
- Establish local guides as the primary entry point for regional public lore.
- Tell players to visit a Town Hall on the island they want to understand.
- Explain that every Town Hall on an island uses the same island-wide body of information.
- Establish that Mr Conrad fulfils this role in Gramados City for Gramados Island.
- Avoid creating a remote island directory inside the general tutorial.

### Navigation

- What do local guides explain? → p6.2
- Why does their starting point change? → p6.3
- Can you introduce me to Gramados Island? → p6.5
- Back to Learning About Local Places → p6
- Back to Lore and History → p0

## p6.2 - What Island Presentations Cover

### Purpose

- Explain that local guides may cover island identity, geography, settlements, districts, transport, public services, jobs, industries, landmarks, traditions, and public history.
- Clarify that the available subjects depend on the island and on how much established lore it currently has.
- Keep detailed gameplay instructions in the appropriate Mr Conrad tutorial branches.
- Keep hidden or quest-sensitive information outside the public local presentation.

### Navigation

- Who provides these presentations? → p6.1
- Why does the starting point change? → p6.3
- How else can I discover lore? → p6.4
- Back to Learning About Local Places → p6
- Back to Lore and History → p0

## p6.3 - Different Town Halls, Different Starting Points

### Purpose

- Explain that the local presentation begins with the settlement where the player meets the guide.
- Explain that this is only an entry point into a shared island-wide dialogue, not a separate town-only presentation.
- Explain that every local welcome leads to the same reusable island-wide subject selection.
- Establish that the player can return to that shared selection without replaying the local welcome.
- Avoid exposing backend terminology or implementation details.

### Navigation

- What does an island presentation cover? → p6.2
- Can you introduce me to Gramados Island? → p6.5
- Back to Learning About Local Places → p6
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p6.4 - Lore Beyond Town Halls

### Purpose

- Point players toward plaques, monuments, books, archives, inhabitants, historic buildings, working industries, abandoned sites, and quests.
- Explain that local testimony may express a perspective rather than objective truth.
- Explain that discoveries and completed quests may reveal information absent from public presentations.

### Navigation

- What do Town Hall presentations cover? → p6.2
- Where can I find a local guide? → p6.1
- Back to Learning About Local Places → p6
- Back to Lore and History → p0
- Thank you! → Close dialogue

## p6.5 - Gramados Island Hand-off

### Purpose

- Establish that Mr Conrad can also provide the local presentation for Gramados Island.
- Explain that this presentation includes Gramados City and the island's other settlements.
- Explain that it will begin at the Gramados City entry point because that is where the player is speaking to him.
- Explain that the Gramados City welcome then leads to the reusable Gramados Island subject selection used by every Town Hall on the island.
- Keep all actual island and town information outside the tutorial.

### Navigation

- Introduce me to Gramados Island. → **GRAMADOS-ISLAND-GP-CITY-ENTRY**
- How would this work in another Town Hall? → p6.3
- What will the presentation cover? → p6.2
- Back to Learning About Local Places → p6
- Thank you! → Close dialogue

---

# Gramados Island Presentation Integration

The target below is defined only so the general branch can be wired correctly. The island-wide architecture and dialogue text will be designed separately. In the game data it may still use `GeoPres` as a backend source-group name, but the term must not be displayed to players.

| Reserved target | Future responsibility | Entry context | Presenter |
|---|---|---|---|
| **GRAMADOS-ISLAND-GP-CITY-ENTRY** | Gramados Island and all of its settlements | Gramados City Town Hall | Mr Conrad |

Only p6.5 links directly to this target. Pages p3.2 and p3.3 lead to p6.5 so the boundary between general and local material is explicit.

The `GeoPres - Gramados Island` file defines the reusable `GI.H0 - Gramados Island Guide`. The Gramados City entry is one settlement-specific welcome leading to it; other Town Halls use their own welcomes and then open the same page. Local pages never link back to p6.5, p6, p0, or another tutorial page.

---

# Material Removed from the Previous Architecture

The following subjects are deliberately no longer branches of the general Lore and History tutorial:

- The two-page island directory
- Individual island history trees
- Gramados City district pages
- Named local wars, rebellions, rulers, and noble houses
- Individual industries and companies
- Island-specific beliefs, ceremonies, pilgrimages, and traditions
- Landmark and settlement directories
- Suggested exploration routes for every island
- Gramthanix, the Sunstorm, rifts, and future-history revelations

These subjects belong to local presentation dialogues, local NPCs, plaques, records, quests, or conditional discovery pages.

---

# Canonical Facts to Confirm Before Writing Dialogue Text

The architecture can be implemented now, but these details should be verified before the corresponding NPC text is finalized:

1. The official description of the monarchy and the exact role of the Crown.
2. The degree and terminology of island-level and municipal autonomy.
3. Which ministries and national institutions on Verdanite and elsewhere are public enough to use as general examples.
4. The approved broad GE ranges for reconstruction, regional powers, industrialization, and modern consolidation.
5. How much information about the cause of the Sundering is considered ordinary public knowledge.
6. Whether **GE** should replace the older **GC** abbreviation everywhere in player-facing material.

No unconfirmed detail should be invented merely to fill one of these pages.

---

# Recommended Implementation Order

1. Implement p0 and p1 to establish terminology.
2. Implement the Gramados Era and calendar branch.
3. Implement general geography and the country hierarchy.
4. Confirm political canon, then implement the government branch.
5. Implement the broad historical spine using only archipelago-wide developments.
6. Implement the local-lore guidance pages and the single tutorial hand-off.
7. Build the complete Gramados Island presentation, including Gramados City and every other settlement, in the separate `Geo Pres` folder.
8. Give each Town Hall its own entry point into that shared island-wide dialogue.
9. Verify that the tutorial hand-off reaches the Gramados City entry, that every Town Hall welcome reaches the reusable island guide, and that no branch loops back through a special entry point.
10. Perform a final pass for page length, duplicate information, hardcoded years, local-history leakage, and missing or incorrect routes.
