# Setup Steps
## Required Software
* A legally-obtained copy of Crash 3: Warped for the PlayStation.
* The [DuckStation emulator](https://duckstation.org/). In theory, this should work with virtually any PlayStation emulator, but my setup steps have all been done and designed with DuckStation in mind. At some point I'll expand this page to include others.
* The latest version of the [Archipelago launcher](https://github.com/ArchipelagoMW/Archipelago/releases/latest) At the time of writing this, that is version 0.6.8.
* The latest version of C3APM, which can be found on the releases page of this GitHub repo.
* [optional, but strongly recommended] The latest version of [Universal Tracker (UT)](https://github.com/FarisTheAncient/Archipelago/releases/latest). UT allows the manual client to keep track of the logic you are expected to be able to do at each stage, and prevents you from clicking to complete things you don't have logical access to yet.

## Generating an C3APM Seed
1) Install `manual_crash3.apworld` by either double clicking it, or opening the launcher and selecting "Install APWorld" and selecting `manual_crash3.apworld`. Do similar with `tracker.apworld` if you opted to get Universal Tracker. If neither appear in the launcher after installing, fully restart the launcher.

2) To prepare your YAML:
  * 2a) Click "Generate Template Options" in the launcher to create a `.YAML` file. YAML files are how you specify settings for a seed, and can be edited as if they are a text file. Alternatively, each GitHub release of C3APM includes a pre-generated YAML with the same default values.
  * 2b) Alternatively, you can use the Archipelago launcher's "Options Creator" tool to generate a YAML with your preferred settings. I'm not a fan of it for a number of reasons, so I don't lead with it as my primary recommendation, but it *should* work for C3APM.

3) Place the YAML file into the `Players` folder in your Archipelago installation directory. Using myself as an example, this is `C:\Program Data\Archipelago\players`, but it may vary depending on operating system and where you installed Archipelago.

4) Click "Generate" in the Archipelago launcher, and it will attempt to generate a seed using the YAML file. If you have any issues, such as wrong formatting of your YAML or a problematic combination of settings, you may experience a generation failure. I have done my best to communicate the cause of such errors as clearly as I can. If successful, you will have a `.zip` file in the `output` folder of your Archipelago installation directory which contains your generated seed.

## Hosting a C3APM Seed
In order to play an Archipelago seed, it must be hosted over a network so the manual client can connect to it. You have 2 options for this:
- A) Click "Host" in the Archipelago launcher and you will be prompted to select the `.zip` file of the seed you want to host. It will set up a local network connection and host the seed on it. This usually defaults to `localhost:38281` for me, but may vary depending on operating system or Archipelago settings. The hosting window should show what port it's listening on, regardless.
- B) Navigate to the [Archipelago website](https://archipelago.gg/uploads) and upload your random seed there. Archipelago will host the seed in an online room. This will take the form of `archipelago.gg:xxxxx` with `xxxxx` being 5 numbers that identify your specific seed's room.

## Steps to Set Up DuckStation
1) In DuckStation, right click on Crash 3 in your game list, and click `Properties`. Then, click on the `Cheats` tab.
2) On the `Cheats` tab, click the checkbox for `Load Database Cheats`, and a list of cheats should appear. The only one you need is `Enable All Powers`. Enable it in the list, and this will grant Crash all 5 abilities from the start of your save file. Currently, C3APM's logic always assumes you have the first 4 abilities. Running Shoes is only factored in if you have your relic settings set to `on_casual`. If so, don't use Running Shoes until you are actually sent the AP item for it. In any other situations, use the abilities however you like :)
  - 2a) If loading the database cheats didn't work, you can manually create the cheat yourself. Click the `+` button to create a new cheat, name it something like `Enable All Powers`, add the code `80069178 003F` to the bottom box, and leave all other settings default.
3) If you are using `warp_unlock_items`, you will need a second cheat set up. Click the `+` button to create a new cheat, name it something like `Disable Warp Gates`, add the code `80069153 0002` to the bottom box, and leave all other settings default. This is a leftover developer testing address that, when set to a value of 2, removes all warp room gates.

## Connecting to Your Seed
0) Complete all above steps to generate and host a seed, as well as prepare DuckStation.
1) Click "Manual Client" via the AP launcher, and start running Crash 3 in DuckStation. Order doesn't matter, since the client does not actually directly interact with the game at all.
2) Enter the server address in the text box at the top of the client. This will either be `archipelago.gg:xxxxx` or `localhost:xxxxx` most likely, depending on how you hosted the seed. After, click "connect".
3) Start playing!

# Frequently Asked Questions (FAQ)
## How is C3APM's Logic Designed?
A combination of in-game actions (locations being checked) and receiving AP items. This ensures that progression is both gated by items sent by other players (if in a multiworld) and that your game will allow you to do the things logic expects you to do. For example, completing the Red Gem path in Bone Yard requires not only having the Red Gem AP item sent to you, but also that you must have completed the Red Gem check in Deep Trouble, since that is what gives you the Red Gem in-game. Same goes for boss and warp room access via Crystals: you need Crystal AP items *and* Crystal checks done in-game. Thus, you could for example have 17 Crystal checks (and in turn have 12 Crystals in-game), but if you only have 6 Crystal AP items, you would only be logically expected to fight Tiny Tiger, as Dingodile and N. Tropy would require 10 and 15 Crystal AP items respectively.

Warp room 6 is similar, except all of its logic is done through Sapphire Relics (Gold and Platinum only exist as checks). You must have `sapphire_relics` on to enable warp room 6, at which point it follows the same type of logic as the above examples.

If ever in doubt, the manual client integrates Universal Tracker's `/explain` and similar commands which detail the required logic for each check.

## Are there item groups?
You can use `/item_groups` in the manual client to list all item groups. However, there will be a few listed that have names like "Enable <stuff>" which are a result of how the internal logic of C3APM categorizes things. Those are not intended to be used as item groups.

In other words, the following are intended to be used as item groups:
* Collectibles (Crystal, Sapphire Relic, and Running Shoes)
* Colored Gem Items
* Filler
* Level Unlock Items
* Warp Room Unlock Items

## How about location groups?
You can use `/location_groups` in the manual client to list all location groups. However, there will be a few listed that have names like "Enable <stuff>" which are a result of how the internal logic of C3APM categorizes things. Those are not intended to be used as location groups.

In other words, the following are intended to be used as location groups:
* "Warp Room 1 Checks", "Warp Room 2 Checks", etc. for all 6 warp rooms
* "Toad Village Checks", "Hang'em High Checks", etc. for all 30 levels
* "Crystal Checks", "Clear Gem Checks", "Colored Gem Checks", "Sapphire Relic Checks", "Gold Relic Checks", "Platinum Relic Checks", and "Boss Checks"

## Why Can't I Fight This Boss?
This question is expected for situations where, for example, you use `warp_unlock_items`, start in warp room 2 and get 5 Crystals, but can't fight Dingodile. The game unlocks boss levels based on number of Crystals in-game, regardless of which levels they're from. In other words, if you have 5 Crystals in-game, it doesn't matter which 5 levels you completed: Tiny Tiger is the boss that will unlock first. Then Dingodile at 10, and onwards for the others as usual. Remember the logic won't expect you to actually do those fights unless you have enough Crystal AP items as well.

## How Does the Game Handle Unlockable Abilities?
In the vanilla game, you are given abilities for beating each boss, but there is actually a backup check in the game's logic that forcibly gives you any abilities you should have, if you don't have them, upon stepping on a level's warp room button. For example, stepping on the button for level 11 (Dino Might!) will give Crash the ability to Super Body Slam and Double Jump, if he doesn't already have them. C3APM currently doesn't account for abilities in its logic (other than Running Shoes for relics sometimes), and the setup guide accordingly instructs you to start with all abilities enabled to avoid issues.

## Does This Project Use AI?
The Archipelago Discord server staff encourage randomizer developers to disclose any AI usage (or lack thereof) in their projects for the sake of transparency. My disclosure is simple: I dislike most things about modern AI, and refuse to let any of it get within a square mile of my coding projects :) I recognize there are some small use cases for it in my workflows, but I choose not to utilize it because I feel it takes the humanity out of projects like this. I'm totally fine with repetitive, tedious, boring typing for hours if it means I'm still in direct control over my own project, instead of outsourcing any of the thinking and doing to a tool.