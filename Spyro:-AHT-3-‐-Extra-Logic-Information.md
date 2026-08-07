# Extra Information
This page is only necessary if you want to know more about the internal logic used by the randomizer when generating seeds. This is very lengthy (as if the other pages aren't already long enough, I know...) for the sake of thoroughness, mostly so that I can refer back to this to remind myself of the logic used before too much time passes and it all leaves my brain 😂

The 2.0 update introduced 2 different complete, game-wide redesigns of the logical regions used by the randomizer to split up both item locations and "gem events", which are internal locations (the player does not normally see them) that inform the randomizer how many gems are accessible to the player. I tried to use a mentality of "only expect the player to do what an average player would consider doing" but it's very hard to judge that, as someone who has played *way* too much AHT in recent history.

# Logical Regions
## Dragon Kingdom
### Dragon Village
- DVEntry: the shop, Ember's area, and the Elder's cave.
- DVGnastyCave: Gnasty's cave.
- DVByrdLower, DVByrdUpper, and DVLabSecret: the areas accessible via double jump (and charge, later) in the shop area.
- DVHunterPreGlide, DVHunterPostGlide, and DVOutsideBallGadget: the areas acessible via double jump in the Elder's cave.
## Crocovile Swamp
asdf
## Dragonfly Falls
asdf