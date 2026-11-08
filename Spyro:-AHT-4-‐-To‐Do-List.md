# To-Do List
*This list is not exhaustive and may not contain everything I am considering doing. It may be outdated depending on how often I think about updating it. Any labels (such as if one thing is labelled as part of a specific upcoming update) are not final and the contents of each update may change depending on other circumstances. This is purely a place for me to list all the ideas I feel are worth noting here, for my own organization purposes as well as for people to weigh in each idea. I am always open to new ideas being added here!*

## v2.3
### Done in AHTDev Branch
- Trick support! [See the wiki page here](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-3.1-%E2%80%90-List-of-Tricks). 31 tricks are supported right out of the gate here, was not at all expecting that many to come up but woo!
  - This includes support for glitched logic on the tracker page. Things that are possible to do, but only through the usage of a trick you do not have enabled, will display as "glitched".
- The 6 YAML options that decided the min and max of the random cost ranges have now been condensed into a single option called `random_costs` to save a ton of space and repetition in the YAML. Only downside is that this type of option always sorts the settings alphabetically, so max appears before min for each, out of my control.
- Fixed a very longstanding client bug in which items sent via the cheat/admin console (e.g. a host using `/send` or `/send_multiple`) would only have the first copy of an item processed by the client, preventing sending multiple of the same item. Now, items sent this way are treated identically to how normal items received from locations are, including being resynced to the game state in the event of a new save file being needed.
  - The functionality about console-sent items resyncing to game state can be toggled using new client command `/console_testing`, but this is only meant for developer usage and has to be used very specifically with save states to have any sort of useful benefit.
- Fixed a "it should be impossible but I'm preemptively fixing it anyways" issue where seeds generated from a webhost would break the client due to having a W prepended to the seed name. AHT is not officially supported on any webhosts, so this will only come up with someone is using a 3rd party unsupported one which has AHT on it.
- `minigame_checks` has replaced `vanilla_minigame_rewards` and allows for customizing each type of minigame to either normal, easy only, or disabled.
- Fixed a client memory access error that would occur if connecting to an AP room that is password protected.
- `disguise_shop_items` has replaced `hide_shop_item_names` and allows for more disguising of shop items. Can now individually hide the item name, the receiving player's name, and force all items to use the same 3D model (lockpick).
- `item_bundles` allows for bundling Dark Gems, Light Gems, and Lockpicks so you get multiple at a time from AP items. Can set them to a maximum of 40, 100, and 52 respectively.
- TON of code refactoring. Initially this was focused on client-side handling of of items and goals, but the item creation process was impacted a bit. Client logging was then updated (and fixed, it was not outputting it to a .txt file). Also, `/list_options` got a complete overhaul in its code, cutting out 150 lines of garbage code.
- You can now choose to lock the ability to use cannons behind an item "Cannon Unlock". This has logical ramifications - nothing too major, but I'm always in favor of adding more logical blockers wherever possible.
  - Coinciding with this, all occurrences of "turret" being used have been renamed to "cannon" for consistency. Only non-minigame cannons are included in this cannon locking, so minigames are always doable.
- Small tweak to UT's sorting method for locations on the tracker page to ensure shop items are shown in correct numerical order. It was going 1 -> 10 -> 11 -> ... 19 -> 2 -> 20 -> etc. instead of 1 -> 2 -> 3 -> ... -> 9 -> 10 -> 11 -> etc.
- Breath bombs in the randomized shop now use their vanilla models. Before, they used the lockpick model.
- DeathLink can now be toggled in the client, but only if it's enabled for that seed, using `/toggle_deathlink incoming` or `/toggle_deathlink outgoing`. In other words, if DeathLink was off in the YAML, it can't be turned on using this command, but if it was on in the YAML, it can be toggled off and on however many times as wanted for that seed.
- In the event that a new save file is needed mid-seed, map icons on the new file will correctly reflect the status of that seed (i.e. previously checked icons will appear checked). Similarly, shop items that were already bought on the previous file will appear as bought on new files.
- A few parts of the generator and client had Cloudy Domain appear before Sunken Ruins, even though the vanilla game refers to Sunken Ruins as the 2nd level in Lost Cities, before Cloudy Domain. This is now fixed, and makes extremely little practical impact.
  - The only notable one I can think of is that the tracker page in the client will now list Sunken Ruins locations before Cloudy Domain locations.
- Logic now supports going directly from the MFt shop to the MFt Ball Gadget area without needing water or ice breath via Double Jumping up to the chest and then down to the Ball Gadget area.
- `chest_keys` has replaced `key_rings`. It is a slightly generalized form which now allows for per-realm key rings too (e.g. "Dragon Kingdom Key Ring") which function equivalently to getting all key rings for that realm. It also allowed for per-level lockpicks (e.g. "Dragon Village Lockpick") to make chests come into logic quicker while still being a lockpick-based system instead of key rings. OG lockpicks are renamed to "global lockpick" to differentiate now.
- Fixed an extremely niche issue where, in the event no goals are enabled and auto_corrections forces Mecha-Red as goal, the client would not get the memo about it correctly. It should now work.
- Fixed a few client memory errors that stemmed from not checking if the game is hooked onto before doing some startup and shutdown tasks.
- Fixed a small logic issue in Red's Lab. The first southeast room only required Charge even though (ice or electric) is also needed to kill the armored middle gnorc outside it.
- Expanded "Breath Bombs" filler category into 4 individual items that can be toggled (the 4 types).
- Removed some code that forced a diverse selection process for Shinies, because the code doing it was refactored and it wasn't a justifiable edge case to carve out in the new code.
- Fixed a longstanding client shortcoming where game ID or mod version mismatches would not prevent the client from continuing to try to patch the game anyways. It should now properly prevent continuing until the client is disconnected and reconnected.

### To Be Done or Researched
- Lock cannon access:
  - Would require brief bit of research to see how many cannons there are and where, to determine if individual cannon unlocks would be best, or full levels at a time. Could then lock gems and some items behind cannon unlocks.
  - Mod requirements to make this a reality: ability to prevent Spyro from using cannons (on an individual basis, ideally) until the client allows it.
- AP items that individually unlock boss lairs, light gem doors, and gadgets? Most likely a small minority of people would want this, but I don't see that as a reason not to do something, if it's not too much trouble. Would allow for extreme minimalism of the item pool, which people sometimes want.
  - Mod requirements to make this a reality: ability to unlock boss lairs, light gem doors, and gadgets on an individual basis as opposed to them being tied to collectible amounts.

- YAML presets?
- Figure out how to run AP unit tests locally, possibly define project-level custom tests, and look into GitHub automatic tests.

## Some Point in the Future
***Empty***