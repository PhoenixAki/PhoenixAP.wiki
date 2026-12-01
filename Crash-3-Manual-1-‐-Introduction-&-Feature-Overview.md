# Welcome
This is the main wiki page for my Crash 3 Manual randomizer. I will refer to it as C3APM throughout for simplicity (the M indicating it as a manual). Unlike the Spyro: A Hero's Tail wiki pages that are also on this sidebar, I will *not* ramble for like, nearly a dozen pages for Crash 3 😂 It's a lot simpler overall so it doesn't need all that. The distinction between what a "manual" randomizer is vs. a non-manual is defined below.

## Wiki Table of Contents
- Page 1: you're here!
- Page 2: [Setup Guide & FAQ](https://github.com/PhoenixAki/PhoenixAP/wiki/Crash-3-Manual-2-%E2%80%90-Setup-Guide-&-FAQ)

# C3APM Overview & Terminology 101
C3APM supports randomizing all major facets of Crash 3. For those new to Archipelago, "randomizing" in this context means changing the reward for various in-game things to be not what it normally would be. For example, if you collect a Crystal while playing C3APM, you may get a Crystal back, but you could instead get a colored gem, the ability to Double Jump, or if you're randomizing multiple games together, you could get an item for a different game. Archipelago uses the term "location" to refer to things you can do in-game that result in an item being rewarded. A list of definitions for other common AP terms can be found [here](https://archipelago.gg/glossary/en/).

C3APM supports the following as locations:
- All 25 Crystals from the main levels.
- All 39 of the Clear Gems from the main levels + warp room 6.
  - There is *not* a location for the final, 40th gem you get from Coco for completing the rest of the game.
- All 5 of the Colored Gems from the main levels.
- All 30 of the Sapphire, Gold, and Platinum relics from the main levels + warp room 6.
- All 5 boss fights.
- A variety of choices for goals, ranging from collecting a specified number of items, completing a set number of checks, defeating any of the 5 bosses, or "pick and mix" which lets you enable multiple goals together.

C3APM supports the following as randomizable items:
- Crystals
- Colored gems
- Sapphire Relics
  - Gold and Platinum Relics are not supported, as they do not serve any function for progressing the game logically (besides the 40th Clear Gem, which as noted above is not a location anyways).
- The 5 unlockable abilities
- "Warp Room Unlock" items e.g. "Warp Room 1 Unlock" which unlock the ability to enter a warp room.
- "Level Unlock" items e.g. "Toad Village Unlock" which unlock the ability to enter a level.

# Manual Client
Each Archipelago randomizer has a program that acts as a middleman between the Archipelago servers and the game, called its "client". The C3APM client is not of my own creation: it is a more general "Manual Client" which is developed [here](https://github.com/ManualForArchipelago/Manual), and its data is filled in by developers like myself who implement a specific game as a manual randomizer. The manual client is a program that allows you to click on the name of each location that you complete in Crash 3 as you do them, and doing so tells the Archipelago web server that you did that thing and it will send an item to yourself as reward, or potentially to someone else if you are randomizing with other people.

# What's Different About a Manual Randomizer?
You could maybe guess it from context above, but a manual randomizer is called that because you have to manually click off the things you have done in the game, instead of having the client automatically detect it from reading the game's memory in real time. This also means the client does not have any ability to modify Crash 3 directly. Manual randomizers are easier to create because of not requiring any game modding to be done in order to still randomize your playthrough. The idea is that you need to play C3APM using an "honor system" of sorts. For example, even if you beat Dingodile and thus have the ability to Double Jump, you should not actually use Double Jump in game until you are sent the Archipelago item "Double Jump", as that moment in time is when the randomized playthrough expects you to have the ability to Double Jump.

All this being said, there *is* some emulator setup you need to do if you want to take advantage of some of the features of C3APM. They are small setup steps that are not complicated, but are a tiny bit tedious. I think it's worth it :) That is detailed on the setup guide page.