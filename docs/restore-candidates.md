# Restore items with no HP/MP Usage checkbox

Items in `restores.txt` that are in neither `HPRestoreItemList.CONFIGURES` nor `MPRestoreItemList.CONFIGURES`, so HP/MP recovery can't be set to use them. Food, booze and spleen items are left out (ancient pills, furry pill, magical sausage).

Checked against KoLmafia main at `b8fb39b2b8` (2026-12-09), treating Cloaca Cola Polar and creepy ginger ale as already added. Names are matched exactly, ignoring case. The Plumber mushrooms are also missing from `CONFIGURES`, but they're left out here because `PLUMBER_CONFIGURES` already covers them.

Ranges are from `restores.txt`. "Full" means it restores all of your HP or MP.

## MP restores (27)

| Item | MP | Also HP |
|---|---|---|
| sanctified cola | 400–500 | |
| Mer-kin fitbrine | 300–400 | 300–400 |
| Wolfman Nardz | 200–300 | |
| sacramental wine | 160–200 | |
| New Cloaca-Cola | 140–160 | |
| sparking robo-battery | 80–100 | |
| spirit beer | 80–100 | |
| banana spritzer | 40–100 | |
| holy spring water | 40–60 | |
| eternal car battery | 45–55 | |
| cup of hickory chicory | 30–50 | |
| myrrh-soaked, chocolate-covered bacon bath ball | 30–45 | |
| Texas tea | 30 | 30 |
| magnolia blossom | 15–30 | 15–30 |
| beer-scented teddy bear | 15–20 | |
| Mountain Stream Code Black Alert | 15–20 | |
| potion of healing | 14–16 | 14–16 |
| wasabi marble soda | 5–10 | |
| Wint-O-Fresh mint | 3–5 | |
| pixel orb | full | full |
| your own black heart | full | full |
| battery (AAA, AA, D, 9-Volt, lantern, car) | 30–80 by size; 0 in You, Robot | |

## HP restores (29)

| Item | HP | Also MP |
|---|---|---|
| sewing kit | 1000 | |
| sea gel | 500 | |
| Mer-kin fitbrine | 300–400 | 300–400 |
| sew-on bandage | 300 | |
| waterlogged scroll of healing | 250 | |
| silk bandages | 80–160 | |
| plaid bandage | 120–150 | |
| aspirin | 101 | |
| ancient turtle shell powder | 80–100 | |
| bubblegum heart | 80–100 | |
| cotton bandages | 40–80 | |
| heart of dark chocolate | 40–50 | |
| Doc Galaktik's Ailment Ointment | 35–45 | |
| bag of pygmy blood | 30–40 | |
| Texas tea | 30 | 30 |
| comfy pillow | 20–30 | |
| linen bandages | 20–40 | |
| magnolia blossom | 15–30 | 15–30 |
| potion of healing | 14–16 | 14–16 |
| tube of herbal ointment | 14–16 | |
| Doc Galaktik's Restorative Balm | 13–15 | |
| pixellated candy heart | 4–5 | |
| goodberry | full | |
| warm El Vibrato drone | full | |
| Yeg's Motel sewing kit | full | |
| pixel orb | full | full |
| your own black heart | full | full |
| whimpering willow bark | lesser of half missing HP or a quarter of max HP | |
| personal massager | 8–10, only while Beaten Up | |

## Notes

- Some of these are probably left out on purpose: path-only (batteries), conditional (personal massager), or too valuable to spend on recovery (sanctified cola).
- `potion of healing` has no `items.txt` entry under that exact name.
- `ultracoagulator` is in `restores.txt` with 0 HP and 0 MP.
- Not listed: April Shower (1000 MP) is a location, and six skills (Gulp Latte, Hibernate, Spirit Vacation, Devour Minions, Laugh It Off, Soul Food) aren't in the skill lists either.
