# Questline Migration Audit

> Audit of the live CustomNPCs data at main-repository revision `962d385`.
> These are source-data findings, not mistakes introduced by the Markdown migration.

## Broken References

| Source | Record | Broken reference |
|---|---|---|
| `world/customnpcs/quests/PERMIT - PDP/29.json` | Quest **Step 8: Entrance into Duty** (`29`) | Next quest ID `30` does not exist. |
| `world/customnpcs/quests/PERMIT - PDP - Victims/44.json` | Quest **Gathering Intel** (`44`) | Objective dialogue ID `209` does not exist. |
| `world/customnpcs/dialogs/PERMIT - PDP - victims/180.json` | Dialogue **Ms. Sophia Rodriguez 2** (`180`) | Option targets dialogue ID `181`, which does not exist. |

## Stale Next-Quest Titles

The numeric link works, but the stored `NextQuestTitle` no longer matches the target quest's current title.

| Quest | Configured title | Current target title |
|---|---|---|
| **Step 1: A Step Towards Safety** (`19`) | Inquiring Minds | **Step 2: Inquiring Minds** (`20`) |
| **Step 4: The Path to Fitness** (`23`) | Embarking on Self-Defense | **Step 5: Embarking on Self-Defense** (`24`) |
| **Step 5: Embarking on Self-Defense** (`24`) | Dummy KO Training | **Step 6: Dummy KO Training** (`25`) |
| **Step 6: Dummy KO Training** (`25`) | Preparation for Action | **Step 7: Preparation for Action** (`28`) |
| **Step 3: Participate in the shooting tournament at Suncrest Estate** (`87`) | Step 4: Achieve a high score in the tournament | **Step 4: Achieve a high score and returning gun** (`88`) |
| **Step 1: Go to Fort Harbenshire** (`100`) | Step 2: Meet Captain Adrian Falkner Inside the Fort's Main Keep | **Step 2: Talk to Captain Adrian Falkner for instructions and gear** (`101`) |
| **Step 2: Talk to Captain Adrian Falkner for instructions and gear** (`101`) | Step 3: Practice at the Fort’s Shooting Range | **Step 3: Practice at the Shooting Range** (`102`) |
| **Step 3: Practice at the Shooting Range** (`102`) | Step 4: Return to Captain Falkner for Next Instructions | **Step 4: Talk to Captain Adrian Falkner for the next exam instructions** (`103`) |
| **Step 8: Return the weapons to Captain Adrian Falkner** (`107`) | Step 9: Go to the Post Office and Collect the Results | **Step 9: Debrief with Captain Adrian Falkner** (`108`) |
| **Back to the Source** (`146`) | Old Man’s Grin | **Old Man's Grin** (`147`) |

## Empty or Placeholder Quest Content

| Quest | Source | Missing content |
|---|---|---|
| **Pistol Token** (`8`) | `world/customnpcs/quests/gun tokens/8.json` | quest log |
| **Light-Rifle Token** (`9`) | `world/customnpcs/quests/gun tokens/9.json` | quest log |
| **Shotgun Token** (`10`) | `world/customnpcs/quests/gun tokens/10.json` | quest log |
| **Desert Eagles Delivery** (`12`) | `world/customnpcs/quests/Gun Delivery/12.json` | quest log |
| **New** (`162`) | `world/customnpcs/quests/ONBOARDING - phase 0/162.json` | quest log, completion text, manual objective |
| **New Test** (`171`) | `world/customnpcs/quests/Solidaritet Quests/171.json` | quest log, completion text |
| **Brot's to give** (`172`) | `world/customnpcs/quests/Petrolton Quests/172.json` | quest log |

## Known Outdated Place Names

The imported text is intentionally unchanged from the live files. These occurrences should be reviewed and updated in both the game data and wiki copy.

| Record | Source | Outdated name | Current name |
|---|---|---|---|
| Quest **Restore the Windows** (`2`) | `world/customnpcs/quests/Old Seagull Road Restorer/2.json` | Feldpard | Foréval |
| Quest **Step 5: Find the Taxidermist** (`82`) | `world/customnpcs/quests/PERMIT - ML - Chapter 3/82.json` | Feldpard | Foréval |
| Quest **Step 7: Deliver the Carcass** (`83`) | `world/customnpcs/quests/PERMIT - ML - Chapter 3/83.json` | Feldpard | Foréval |
| Quest **Step 8: Return to Marcus Eldridge** (`84`) | `world/customnpcs/quests/PERMIT - ML - Chapter 3/84.json` | Feldpard | Foréval |
| Quest **Across the Island** (`159`) | `world/customnpcs/quests/The Sand from Crystal Cove/159.json` | Feldpard | Foréval |
| Dialogue **p2.1 - Return** (`278`) | `world/customnpcs/dialogs/PERMIT - ML - Ranger Samuel/278.json` | Feldpard | Foréval |
| Dialogue **Question 1 - Island of Origin** (`506`) | `world/customnpcs/dialogs/Under Pressure Quizz/506.json` | Feldpard | Foréval |
| Dialogue **Back Again?** (`592`) | `world/customnpcs/dialogs/The Sand from Crystal Cove/592.json` | Feldpard | Foréval |
| Dialogue **p6.2.1 - Accept Glass Offer** (`613`) | `world/customnpcs/dialogs/Old Seagull Road Restorer/613.json` | Feldpard | Foréval |

## Coverage Notes

* All **152** live quest records are represented exactly once.
* **414** questline dialogue pages are represented exactly once.
* Standalone tutorials, generic job pages, geographic guides, hotel clerks, and other dialogue systems without an owned questline are intentionally outside this migration.
* **Solidaritet** currently has a quest record but no directly associated dialogue page in the live data.
