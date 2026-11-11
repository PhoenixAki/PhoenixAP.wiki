# Overview of Features
In addition to the base game being randomized in many ways, AHT AP also provides a handful of other features, some of which are unique to AHT, and some are common among randomizers. This page contains brief explanations of the most notable features - it is not an exhaustive list. It mostly focuses on features which deserve additional highlighting that isn't already self-explanatory by their YAML description.

Note: 3 features (`open_world_mode`, `shop_randomization`, and `enabled_tricks`) have their own standalone pages on the wiki due to being significantly more complex.

# Notable Features
## DeathLink
A feature common to many randomizers that makes it so that if you die, any friends in the same seed who have DeathLink enabled will also die. The same goes in reverse :) You can also choose how many AHT deaths are required before a DeathLink death is sent out to the multiworld, using `death_link_amnesty`. If you have any buyer's remorse (as in, you regret enabling DeathLink for a seed), you can turn it off temporarily using the `/toggle_deathlink` client command.
## Logging and Automatic Fixing of Issues
AHT AP has a logging system which you can customize to get additional information back while generating seeds. It also supports the ability to automatically fix the vast majority of issues that can arise while generating, or you can opt-out of that and have any error result in generation error'ing out.
## Goals
Every AP randomizer needs to have a goal or set of goals to determine when you are finished. AHT supports the following as goals:
- Defeating 4 bosses (Gnasty Gnorc, Ineptune, Red, and Mecha-Red).
- Breaking Dark Gems, collecting Dragon Eggs & Light Gems, flaming fireworks, buying randomized shop items, and opening locked chests.
- Talking to the 4 Elder dragons.
- Completing minigames.
Each goal is able to be customized separately so you can choose exactly how much you need to do in order to goal.
## Tricks
AHT AP supports a series of 31 (as of v2.3) tricks which serve as alternative ways you can access parts of the game from the default logic expectations. See [this page](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-3.1-%E2%80%90-List-of-Tricks) for a full list of all currently supported tricks, and more details on this feature.
## Open World Mode
`open_world_mode` is a feature entirely unique to AHT AP, and is a uniquely new way to experience AHT. See [this page](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-2.2-%E2%80%90-Features-(Open-World-Mode)) for more details on how it works. In short: it allows you to unlock the ability to teleport to remote shop pads in a non-vanilla order, allowing you to do portions of the game backwards and in a disjointed fashion.
## Minigame Customization
`minigame_checks` lets you customize how much of each type of minigame (Blink, Cannon, Sgt. Byrd, and Sparx) you will have available to do. You can set each minigame type to be enabled fully, partially disabled (removing the Light Gem challenges), or fully disabled.
## Starting Abilities + Location
`starting_breaths` lets you choose which elemental breaths to start the game with. You can also choose to start with no breath, if you want to suffer a bit. You can also customize which of the 3 base movement abilities (`Glide`, `Swim`, and `Charge`) to start with. Similarly, you can also choose which of the starting realms you have access to initially.
## Shop Randomization
`shop_randomization` is too complex to explain here: it has its own dedicated wiki page [here](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-2.1-%E2%80%90-Features-(Shop-Randomization)).
## Chest Keys
You can choose from 4 different ways of opening locked chests. Each choice results in different ways that chests will come into logic in your playthrough. Regardless of which type of key you choose, they will be placed randomly into the world if `shop_randomization` is enabled, and chests will come into logic based on the rules below. If `shop_randomization` is instead disabled, your keys will all be placed into the shop, and chests will come into logic as soon as you have access to them, because gem logic is not accounted for (to pace the purchases) when `shop_randomization` is disabled.

`global_lockpicks` is equivalent to vanilla AHT's lockpicks. Each lockpick can open one chest anywhere in the game, your choice. However, chests will not be expected to be opened logically until you have all 52 lockpicks, as this ensures it's impossible to open them in the wrong order and get logically softlocked.
`level_lockpicks` gives you a series of items like "Dragon Village Lockpick", "Sunken Ruins Lockpicks", etc. with each one exclusively opening 1 chest of your choice in that level. This is a logical improvement over `global_lockpicks` because chests will come into logic once you have all lockpicks for that level, as opposed to needing to wait until you have all 52 lockpicks.
`level_key_rings`: Each of these opens all chests in a given level. Chests in each level will come into logic once you get that level's key ring.
`realm_key_rings`: Each of these opens all chests in 1 of the 4 realms. Chests in each realm's levels will come into logic once you get that realm's key ring.
## Cost Randomization
You can choose to modify the costs of accessing boss lairs, light gem doors, and the 3 gadgets. For each, you can choose to leave the costs vanilla, shuffle them with each other, or have them generate in a customizable random range. You can also force a subset of boss lairs to have the highest cost of the 4, which can be combined with selecting that boss as your goal to ensure that your goal boss(es) are the last one you do. For an example of how these combine, you could have gadgets keep their vanilla Light Gem costs (8, 24, and 40), have Light Gem doors have their costs shuffled (to something like 70, 45, 95, 20 instead), and you could have Boss Lair costs be randomly chosen in the range of 1-20 and force Gnasty Gnorc to have the highest cost after that randomization is done.
## Pause Menu Patches
You have the choice between 2 quality-of-life patches that can be applied to the pause menu. `teleport_to_hub` lets you press and hold Y to teleport to the hub level of the realm you are currently in. `open_shop` lets you open the shop from the pause menu, skipping needing to be at a shop pad.
## Easy Bosses
You can choose to make any, or all, of the bosses take 3x damage so that you only have to hit them once per round. This speeds up the fights significantly.
## Skipping Cutscenes and Elevators
The game can be patched to allow you to skip cutscenes with the Y button. You can also have it replace the long waits for elevators in Cloudy Domain, Sunken Ruins, and Magma Falls with a fade-to-black screen load.