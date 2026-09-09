# Applying the Greenfield Island GeoPres update

This bundle is arranged relative to the root of the Gramados wiki repository.

## Files replaced

* `dialogues/Geo Pres/GeoPres - Greenfield Island.md`
* `dialogues/Geo Pres/GeoPres - Springfield.md`
* `dialogues/Hiring Agency/HIRE AGENCY - Greenfield Hook.md`

## Files added

* `dialogues/Geo Pres/GeoPres - Blockingham.md`
* `dialogues/Geo Pres/GeoPres - Greenfield Jobs.md`

## File removed

* `dialogues/Geo Pres/GeoPres - Lumberjack.md`

Its maintained pages now live in `GeoPres - Greenfield Jobs.md`. The live CustomNPCs source group named `GeoPres - Lumberjack` is still used for dialogue IDs `107` and `109`; only the wiki maintenance file is removed.

## Suggested commands

Run these commands from the root of a clean wiki checkout after placing the ZIP there:

```bash
unzip -o Greenfield-Island-GeoPres-update.zip
git rm "dialogues/Geo Pres/GeoPres - Lumberjack.md"
git status --short
git diff --check
git diff -- "dialogues/Geo Pres" "dialogues/Hiring Agency/HIRE AGENCY - Greenfield Hook.md"
git add "dialogues/Geo Pres/GeoPres - Greenfield Island.md" \
        "dialogues/Geo Pres/GeoPres - Springfield.md" \
        "dialogues/Geo Pres/GeoPres - Blockingham.md" \
        "dialogues/Geo Pres/GeoPres - Greenfield Jobs.md" \
        "dialogues/Hiring Agency/HIRE AGENCY - Greenfield Hook.md"
git commit -m "docs: rework Greenfield Island GeoPres"
```

`APPLY.md` is a delivery guide and does not need to be committed.

## Backend follow-up

The Markdown deliberately keeps all newly required dialogue IDs marked **Unassigned**. The backend notes in each file specify the pages that reuse existing IDs, the pages requiring new IDs, and every link that must be wired after those IDs are created.
