# To-Do List
*This list is not exhaustive and may not contain everything I am considering doing. It may be outdated depending on how often I think about updating it. Any labels (such as if one thing is labelled as part of a specific upcoming update) are not final and the contents of each update may change depending on other circumstances. This is purely a place for me to list all the ideas I feel are worth noting here, for my own organization purposes as well as for people to weigh in each idea. I am always open to new ideas being added here!*

## v2.3
### Done in AHTDev Branch
- Implemented game mod's minigame config into the client
- Bugfix for passworded rooms
- hide_shop_item_names -> disguise_shop_items
- Dark Gem, Light Gem, and Lockpick bundling
- Refactoring (item data & client item handling)
- Breath bombs in the randomized shop now use their vanilla models (before, only the full breaths did)
- Client-side toggling of DeathLink (only if it's enabled for that seed)
- Improvements to "what if I need a new save file":
  - Updated client map icon logic to forcibly update checked locations icons. This is a safety measure to ensure that, in the event of a new save file mid-seed, those icons still get updated and shown as checked
  - Shop items that were already bought from previous save files on this seed will start as already bought in new files
- Vanilla level order has Sunken Ruins -> Cloudy Domain, but parts of AHT AP had it backwards. Now fixed, shouldn't be particularly noticeable outside of the tracker page now listing SR before CD, and maybe 1 or 2 other misc. things
- Added logical connection from MFt shop area -> MFt Ball Gadget area via jumping up to the chest and then over to ball gadget area.
  - Previously, logic would only have you go from the shop area to ball gadget area via traversing through the lower center of the room, which requires (water or ice). This new method only requires Double Jump.

### To Be Done or Researched
- Trick support:
  - Would not include huge game-wide things like infinite jumps - would be limited to smaller things.
  - Would include presets if there's enough variety in tricks to justify it as opposed to a single list entry for them all.
- Lockpick and key ring expansions:
  - Per-level lockpicks i.e. having 3 "Dragon Village Lockpick" in the pool, 8 "Sunken Ruin Lockpick", etc. so that chests can come into logic before needing all 52 lockpicks (instead it'd be once all for a given level are had)
    - Could then probably also do per-realm lockpicks? In practice, probably not as much of a help logically since there's 8, 14, 13, and 17 lockpicks respectively, but if per-level is supported, then it'd be basically free to also include this, so why not?
  - Per-realm key rings e.g. "Dragon Kingdom key ring" to unlock all 8 chests there at once
- Lock cannon access:
  - Would require brief bit of research to see how many cannons there are and where, to determine if individual cannon unlocks would be best, or full levels at a time.
  - If possible in game mod, could lock gems and some items behind cannon unlock items.
- AP items that individually unlock boss lairs, light gem doors, and gadgets?
  - Would probably only be of interest to those who like extreme minimalism of the item pool, as Dark Gems and Light Gems would no longer have any value.
- Look into why the client generates a blank Spyro file in the logs folder.
- Figure out how to properly exit out of the connection attempt if there's a game ID or game mod version issue.
- Figure out how to run AP unit tests locally, possibly define project-level custom tests, and look into GitHub automatic tests.

## Whenever
- Investigate if the mission menu text can be modified to reflect costs for Light Gem doors and other cost things.