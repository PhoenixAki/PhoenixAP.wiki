# Welcome
This is the top-level homepage for Spyro: A Hero's Tail (AHT) Archipelago (AP). As a whole, I will refer to this as AHT AP frequently for simplicity. This wiki contains a ***lot*** of information, mostly because I'm someone who values transparency and thoroughness in contexts like this. It is **not** required to read all of it to be able to use and play AHT AP, to be absolutely clear. If you do, I appreciate you for putting some value into all these ramblings, but you can absolutely get away with figuring things out for yourself and through the descriptions in the YAML if you prefer that.

AHT AP is a result of many contributions on the .apworld side and game modding side.
- Game modding is done by [Ebbe](https://github.com/BrinchEbsen).
- .apworld development was initially done by [XuaThaGrate](https://github.com/XuaTheGrate), and has since switched hands to being primarily developed by me (as of v1.0.9).

## Wiki Table of Contents
- Page 0.5: you're here!
- Page 1: [Setup Guide & FAQ](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-1-%E2%80%90-Setup-Guide-&-FAQ)
- Page 1.1: [Reporting Bugs](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-1.1-%E2%80%90-Reporting-Bugs)
- Page 1.2: [List of auto_corrections Fixes](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-1.2-%E2%80%90-List-of-auto_corrections-Fixes)
- Page 2: [Features (Overview)](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-2-%E2%80%90-Features-(Overview))
- Page 2.1: [Features (Shop Randomization)](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-2.1-%E2%80%90-Features-(Shop-Randomization))
- Page 2.2: [Features (Open World Mode)](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-2.2-%E2%80%90-Features-(Open-World-Mode))
- Page 3.1: [List of Tricks](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-3.1-%E2%80%90-List-of-Tricks)
- Page 3.2: [Extra Gem Logic Information](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-3.2-%E2%80%90-Extra-Gem-Logic-Information)
- Page 4: [To-Do List](https://github.com/PhoenixAki/PhoenixAP/wiki/Spyro:-AHT-4-%E2%80%90-To%E2%80%90Do-List)

# Supported Game Versions
AHT AP supports only the **GameCube** version of AHT. As of v2.2, both the NTSC (ID G5SE7D) and PAL (ID G5SP7D) regions are supported. 

# AHT AP Overview & Terminology 101
AHT AP supports randomizing every major aspect of AHT. For those new to Archipelago, "randomizing" in this context means changing the reward for various in-game things to be not what it normally would be. For example, if you break a Dark Gem while playing AHT AP, you may get a Dark Gem back, but you could instead get a Light Gem, you could unlock the ability to glide, or if you're randomizing multiple games together, you could get an item for a different game. Archipelago uses the term "location" to refer to things you can do in-game that result in an item being rewarded. A list of definitions for other common AP terms can be found [here](https://archipelago.gg/glossary/en/).

AHT AP supports the following as locations:
- The 3 major collectibles (Dark Gems, Dragon Eggs, and Light Gems, including those from minigames)
- Bosses
- Locked chests
- Buying shop items, if you opt in to randomizing the shop
- Flaming fireworks, if you opt in to enabling them

AHT AP supports the following as randomizable items:
- The 4 Elder abilities (Double Jump, Pole Spin, Wing Shield, and Wall Kick)
- Dark Gems & Light Gems
- The 4 breaths (Fire, Electric, Water, and Ice)
- The 3 base movement abilities (Swim, Glide, and Charge)
- Multiple ways to open locked chests, ranging from vanilla styled lockpicks to "key rings" which each unlock all chests in a given part of the game.
- Butterfly Jar, Double Gems, +1 Sparx health, and Shockwave, if the shop is randomized.
- Access Cards, which each grant access to one of the 4 realms.
- Items which unlock the ability to teleport to a specific remote shop pad.
- An item which unlocks the ability to use cannons.
- A variety of options for "junk" which are items that don't help with overall game progression. This comes in 2 forms:
  - "Filler" items (neutral-to-positive effects): Dragon Eggs, Fire/Electric/Water/Ice bombs, Gem Packs (gain random amount of gems), and "Shinies" which do nothing but have humorous names.
  - "Trap" items (neutral-to-negative effects): Spam Call (temporarily forces Moneybags dialogue + music over the game), Reverse Controls (reverses X and Y axis of control sticks), Gem Tax (lose random amount of gems), Damage Sparx (take 1 hit of damage), and Bounce (the character model bounces).

The above lists are not necessarily exhaustive, and some locations/items are only randomized when certain settings are enabled.

# Client Features
Each Archipelago randomizer has a program that acts as a middleman between the Archipelago servers and the game, called its "client". The AHT client waits for things to happen in-game and reports that to Archipelago, so that as locations are completed, Archipelago knows about it. Similarly, when Archipelago says "the AHT player was sent a lockpick", the client is what tells the AHT game to give the player +1 lockpick.

The AHT client has a few additional features bundled with it.
## Universal Tracker Support
[Universal Tracker (UT)](https://github.com/FarisTheAncient/Archipelago/releases/latest) is a **very** popular tool that lets you see which locations are currently completable with the items you have (called being "in logic"). The AHT client directly integrates UT, meaning you don't need to open UT in a separate window to get the benefits of its tracker page tab. However, you do need UT installed for this to work - the AHT client will load up without tracker features if you don't have UT installed.

Beyond the tracker page, the UT integration is also used for 2 in-game features:
### Map Icons
If UT is installed, in-game maps will have small square icons on them that visualize where each location is, and their status. Locations you can not complete yet are red, locations that you can complete but haven't yet are yellow, and locations that are already done are green with a checkmark.
### Pause Menu Gem Data
If UT is installed, and you have the shop randomized, the pause menu will include information about how many gems are available to you currently, and how many you need to be on pace with your settings.
## Custom Client Commands
### `/add_item item_name amount`
Adds `amount` of `item_name` to your game state. `item_name` can be `dark_gem`, `light_gem`, `global_lockpick`, or `gems`. This command is mostly useful if recovering a lost save file. The first 3 things should resync automatically, but `gems` will always need to be manually re-added.
### `/check_goal`
Details current progress towards all enabled goal(s).
### `/console_testing`
**Intended only for developer testing use.** Toggles whether console-sent items should be re-synced to the game state like normal items.
### `/costs`
Displays all costs for boss lairs, light gem doors, and gadgets.
### `/list_options`
Lists all settings for this seed, based on the data you provided when generating it.
### `/toggle_notifications type`
Notifications as a whole can be turned off/on in the pause menu. This command gives more control over displaying specific types of notifications. `type` can be either `hints` (for hint notifications) or `self_sent` (for items you send to yourself i.e. a solo seed). This command does not remove any already-queued notifications.
### `/toggle_deathlink type`
If DeathLink is enabled for this seed via YAML, this command can be used to temporarily turn it off (or back on again after). Many players have buyer's remorse with DeathLink, so this exists to help with that :) `type` can be `incoming` (toggles killing Spyro when another player sends a DeathLink) or `outgoing` (toggles whether to send DeathLinks when you die in AHT).