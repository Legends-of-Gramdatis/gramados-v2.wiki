# Dialogue Migration Audit

> Audit of all live CustomNPCs dialogue data at main-repository revision `8b58c03`.
> These findings describe the live source and preserved wiki state; they are not migration errors.

## Broken References

| Source dialogue | Source file | Broken reference |
|---|---|---|
| **concrete factory worker** (`50`) | `world/customnpcs/dialogs/Gravel Quarry/50.json` | Availability condition targets missing dialogue ID `27`. |
| **Ms. Sophia Rodriguez 2** (`180`) | `world/customnpcs/dialogs/PERMIT - PDP - victims/180.json` | Player option targets missing dialogue ID `181`. |

## Empty Dialogue Text

| Dialogue | Source file |
|---|---|
| **rd_favors_alldone** (`82`) | `world/customnpcs/dialogs/IVLabs/82.json` |
| **TESTING - Chapter 1** (`235`) | `world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/235.json` |
| **TESTING - Chapter 2** (`250`) | `world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/250.json` |
| **TESTING - Chapter 3** (`282`) | `world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/282.json` |
| **TESTING - Chapter 4** (`296`) | `world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/296.json` |
| **TESTING - Chapter 6** (`304`) | `world/customnpcs/dialogs/PERMIT - ML - Marcus Eldridge/304.json` |
| **Lumberjack Questions 2** (`572`) | `world/customnpcs/dialogs/Job Tour - Gramados Lumberjack/572.json` |

## Preserved Wiki Documents

The following files were not overwritten because they contain hand-maintained or forward-looking material. A generated live-source mapping table was appended to each file:

* [Dialogue - Empire Block Remnant.md](Dialogue%20-%20Empire%20Block%20Remnant.md) ← `Empire Block (Skin Check)`
* [TUTO - Automobile.md](TUTO%20-%20Automobile.md) ← `TUTO - Automobile`
* [TUTO - Economy and Banking.md](TUTO%20-%20Economy%20and%20Banking.md) ← `TUTO - Economy and Banking`
* [TUTO - Getting Started.md](TUTO%20-%20Getting%20Started.md) ← `TUTO - Getting Started`
* [TUTO - Real Estate.md](TUTO%20-%20Real%20Estate.md) ← `TUTO - Real Estate`

`TUTO - Real Estate.md` contains two designed pages (`p4.1` and `p4.2`) that do not yet have separate dialogue IDs in the live source. They were intentionally retained.

## Coverage

* Questline-maintained pages: **414**
* Preserved standalone pages: **50**
* Newly generated standalone pages: **182**
* Live pages represented: **646/646**
* Pages with no player options: **185**. Most are valid terminal, trigger, role, or scripted pages rather than errors.
