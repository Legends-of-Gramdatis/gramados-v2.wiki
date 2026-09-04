# Dialogues

This directory indexes every CustomNPCs dialogue page in the main Gramados repository, including pages maintained alongside questlines.

**Imported source revision:** [`8b58c03`](https://github.com/Legends-of-Gramdatis/gramados-v2/commit/8b58c03d7a8f4d8a0fb264d85013984bcb652c65)

See [Dialogue Migration Audit](Migration%20Audit.md) for broken references, empty pages, and preservation notes.

## Maintenance Rules

* Standalone systems use one Markdown file per live source dialogue folder in `dialogues/`.
* Questline-owned dialogue folders remain in the relevant `questlines/<name>/Dialogue.md` file so the quest and conversation can be reviewed together.
* Existing hand-maintained tutorial documents are preserved; generated live-source mapping tables connect them to their JSON IDs.
* The JSON files remain the live source of truth. Keep dialogue IDs and source paths when updating wiki pages.

## Additional Wiki Documents

These useful documents are retained even though they are supplemental or duplicate a canonical live-source location:

* [Dialogue - HIRE AGENCY GRAMADOS.md](Dialogue%20-%20HIRE%20AGENCY%20GRAMADOS.md) — Hand-maintained overview; canonical live pages are maintained with Starter Jobs Tour.
* [Dialogue - HIRE AGENCY GREENFIELD.md](Dialogue%20-%20HIRE%20AGENCY%20GREENFIELD.md) — Hand-maintained overview; canonical live pages are maintained with Timber Creek Sawmill Tour.
* [TUTO - Jobs and Professions.md](TUTO%20-%20Jobs%20and%20Professions.md) — Hand-maintained tutorial copy; canonical live pages are maintained with Hiring Agencies Tour.
* [TUTO - Lore and History - Architecture.md](TUTO%20-%20Lore%20and%20History%20-%20Architecture.md) — Wiki-only dialogue architecture draft; no matching live source folder currently exists.

## Coverage

* Live dialogue source folders: **96**
* Live dialogue pages: **646**
* Maintained with questlines: **414**
* Represented by preserved standalone documents: **50**
* Added as generated standalone maintenance pages: **182**
* Total live dialogue coverage: **646/646**
