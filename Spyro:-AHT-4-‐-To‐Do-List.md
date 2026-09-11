# Future Updates
As of the writing of this paragraph, the 2.0.0 update has been out for a few days after 6 weeks of work. I'm still quite addicted to thinking about and working on AHT AP, but I do intend for updates to be slower from this point onwards now that the big update is out. That said, my to-do list is *far* from empty - I simply finished 2.0.0 where I did because it was getting to be overwhelmingly big of an update and it needs time to get feedback before I do more.

# To-Do List
*This list is not exhaustive and may not contain some things I am considering doing. It may be outdated depending on how often I think about updating it. Any labels (such as if one thing is labelled as part of a specific upcoming update) are not final and the contents of each update may change depending on other circumstances. This is purely a place for me to list all the ideas I feel are worth noting here, for my own organization purposes as well as for people to weigh in each idea. I am always open to new ideas being added here!*

## 2.2 Update
### Done in AHTDev Branch
- Added `/costs` command which lists just boss lair, light gem door, and gadget costs as a companion to `/list_options` which also has the info inside it.
- Added some extra error checking to client commands to ensure they don't try to access slot info if the client is not connected to a slot.
- Added 270 gems to gem logic which were missed in my research (9 horn diveable barrels & crates in Stormy Beach).
- Redesigned and overhauled logging system, which now lets people choose one level of detail for the log.
- Slight wording adjustment to `auto_corrections` to make explaining error situations a bit more cleanly.
- `hint_boss_rewards` now hints both the "Defeat" boss checks as well as breath reward checks.
- Almost all locations have been renamed to be shorter and less verbose. They became that way in v2.0.0 because of adding a custom sorting method for locations in UT, which I've now partially rolled back so that the names don't need to be formatted that way anymore.
- Added location groups for Light Gem doors (each one individually + "Light Gem Doors") and gadgets (each one individually + "All Gadgets")
- The randomized shop system has been moderately redesigned to more fully integrate the gem logic system. The shop now uses gem logic either way to space out shop item purchases logically, meaning no more risk of difficult/impossible seeds due to them all being in sphere 1 on some seeds. To go with this, `gem_logic` is now called `shop_logic`.
  - Secondarily, the number of shop items is now decoupled from `key_rings` and moved into its own option `shop_item_count`. Same maximum of 56, and with that, it is not possible to have too many items compared to locations, so there is no risk.
- All locations have had their IDs remapped to better fit the above changes and the goal system redesign.

### To Be Done
- Decide on how to adjust goaling system, if at all (see message in thread asking for player feedback).
- Allow for toggling deathlink mid-run?
- Add ability to exclude a full level from gem logic if that level's location group is in exclude_locations.
- Add support for a few traps (spam call, gem tax, reverse controls, maybe damaging Sparx?)
- Add a "sent <item> to <player>" notification to the client similar to the one for receiving items or hints.
- Redesign the item creation process. Far easier to maintain going forward if things are made manually instead of in the big loop.

## Whenever
- Per-level lockpicks? This would be an in-between of lockpicks (generalized) and key rings. For example, the item pool would have 3 "Dragon Village Lockpick" and once all 3 are gotten, the 3 chests come into logic. Is an in-between because the item pool would have 52 lockpicks still (ideal if someone wants to maximize the item count) but without the drawback of needing all 52 for chests to enter logic.
- Consider flipping `starting_breaths` so that you enter "Random" to get a random breath and leave list empty for none. Currently it's backwards (enter "None" to get none, leave empty to get random).
- Make updated logic spreadsheet or equivalent.
- Investigate if caching logic rules is worth doing.
- Add project-level unit testing. Will likely require a refactoring of the entire project.
- Explore ways to communicate world logic better. For example, custom rule explanations and a command to do so, and/or a command that details what regions are accessible.
- Research what things in the game require only glide as opposed to DJ + glide to possibly loosen requirements in those spots.
- Investigate why the client prevents collectibles from being added if it'd put them over the game's vanilla maximum count. Not sure why it's in place and if it's needed.
- Investigate if the mission menu text can be modified to reflect costs for Light Gem doors and other cost things.
- Figure out how to properly exit out of the connection attempt if there's a game ID or game mod version issue.
- Possibly refactor major chunks of the project, ranging from the item creation process to the whole client. Would go hand-in-hand with adding unit testing, likely.
- Add support for tricks. Would not include huge game-wide things like infinite jumps - would be limited to smaller things.
- Figure out how to get Git automatic testing to succeed (probably requires webhost and doc stuff being tweaked?)