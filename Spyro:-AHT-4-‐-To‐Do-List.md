# Future Updates
As of the writing of this paragraph, the 2.0.0 update has been out for a few days after 6 weeks of work. I'm still quite addicted to thinking about and working on AHT AP, but I do intend for updates to be slower from this point onwards now that the big update is out. That said, my to-do list is *far* from empty - I simply finished 2.0.0 where I did because it was getting to be overwhelmingly big of an update and it needs time to get feedback before I do more

# To-Do List
*This list is not exhaustive and may not contain some things I am considering doing. It may be outdated depending on how often I think about updating it. Any labels (such as if one thing is labelled as part of the 2.1 update) are not final and the contents of each update may change depending on other circumstances. This is purely a place for me to list all the ideas I feel are worth noting here, for my own organization purposes as well as for people to weigh in each idea. I am always open to new ideas being added here!*

## 2.1 Update
Implemented in Dev Branch:
- Fixed DFCove -> DFSteepCanyon missing a Glide requirement.
- Added "automatic" setting to `boss_lair_forcing` which forces all goal bosses (if any are part of goal) to have collectively the highest cost(s).
- Expanded location groups to include per-level and per-realm groups for Dark Gems, Dragon Eggs, Light Gems, Fireworks, and Locked Chests. Some other misc. groups added as well (such a "Starter Checks").
- Tweaked `movement_randomization` to allow for individual toggling of each instead of it being all or nothing.
- Renamed `starting_breath` -> `starting_breaths` and redesigned it to allow for starting with multiple breaths, none, or a random one if list is empty.
- `starting_realms` was made to match the above behavior i.e. random starting breath if list is empty. Neither requires `auto_corrections` to be set to `fix`.

To Be Done:
- Improve "Generics" filler selection process to pick one of each before duplicating. Would ensure more variety in the humorous names each seed.

## Whenever
- `starting_realms` and `starting_breaths` should allow for entering "Random" like goal so that random choice doesn't require auto_corrections to be set to 'fix'.
- Make updated logic spreadsheet or equivalent.
- Add support for tricks. Would not include huge game-wide things like infinite jumps - would be limited to smaller things.
- Investigate if caching logic rules is worth doing.
- Add project-level unit testing. Will likely require a refactoring of the entire project.
- Explore ways to communicate world logic better. For example, custom rule explanations and a command to do so, and/or a command that details what regions are accessible.
- Research what things in the game require only glide as opposed to DJ + glide to possibly loosen requirements in those spots. 
- Consider redoing location IDs to reflect the new region design and goals (such as numbering Dark Gems together).
- Consider allowing direct control over how many randomized shop items there are, separate to key_rings.
- Add ability to exclude a full level from gem logic if that level's location group is in exclude_locations.
- Consider removing vanilla_minigame_rewards because the functionality can be plando'd.
- Research ideas for traps and whether they're doable and worth the effort. Humorous examples include a "capitalism trap" which forces open the shop dialog when received. Could also repurpose "Spam Call from Moneybags" to be a trap which plays Moneybags audio.
- Investigate why the client prevents collectibles from being added if it'd put them over the game's vanilla maximum count. Not sure why it's in place and if it's needed.
- Add a "sent <item> to <player>" notification to the client similar to the one for receiving items or hints.
- Investigate if the mission menu text can be modified to reflect costs for Light Gem doors and other cost things.
- Figure out how to properly exit out of the connection attempt if there's a game ID or game mod version issue.
- Possibly refactor major chunks of the project, ranging from the item creation process to the whole client. Would go hand-in-hand with adding unit testing, likely.
- Investigate options creator. Does it work for AHT?
- Figure out how to get Git automatic testing to succeed (probably requires webhost and doc stuff being tweaked?)