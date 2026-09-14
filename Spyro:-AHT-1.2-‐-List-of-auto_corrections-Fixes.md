# Automatic YAML Fixes
AHT AP offers the `auto_corrections` option, which as of the v2.2 update (which is not released yet as of the time of typing this) has 3 settings.
1) `halt`: generation will be halted if your YAML choices have incompatibilities in any way. This is the "player wants to have 100% complete control over settings" setting.
2) `fix_minor`: minor YAML issues will be fixed. "Minor" is subjective, but my philosophy focuses on if there is a reasonably deducible solution that doesn't have a major impact on the seed. This is the "player is OK with small fixes, but not everything" setting.
3) `fix_major`: All YAML issues will be fixed, even if it results in a major impact on the seed or saves a seed from a deadly combination of options. This is the "player just wants the generation to succeed no matter what" setting.

These options work in a hierarchy. In other words, if you have `fix_minor` selected, only fixes labelled as `minor` will happen. If you select `fix_major`, fixes labelled as `minor` will still happen, but `major` ones will as well. If a specific scenario has multiple fixes available, it will choose the one that matches your setting.

This page is linked to within the YAML, so hello if you are coming from there! The remainder of this page is dedicated to listing all of the known issues that can arise from YAML options in AHT AP, and how the `auto_corrections` feature reacts to them. It is all listed here because to list it in the YAML directly takes up a lot of space and distracts from the features themselves, when most of the time, players will not run into the YAML issues that necessitate this information, so it is best off going here instead.

# Fixes Per-Option
## boss_goals
### If none of your goal options are enabled:
  - `major`: Mecha-Red will be added to `boss_goals` and become your only goal. This saves the seed from failure because there has to be *some* goal.
### If you enter all 4 bosses as well as "Random"
  - `minor`: "Random" will be removed from the list, as all 4 bosses are chosen already.
## light_gems_goal
### If `light_gems_goal` > 85 and `exclude_chest_items` has light gems excluded
  - `minor`: `light_gems_goal` will be lowered by 15 to represent the 15 light gems checks that are now excluded.
## dragon_eggs_goal
### If `dragon_eggs_goal` > 64 and `exclude_chest_items` has dragon eggs excluded
  - `minor`: `dragon_eggs_goal` will be lowered by 16 to represent the 16 dragon egg checks that are now excluded.
## fireworks_goal
### If you enable `fireworks_goal` but have `firework_checks` disabled:
  - `minor`: `firework_checks` will be enabled.
## shop_items_goal
### If `shop_items_goal > shop_item_count`:
  - `minor`: `shop_items_goal` will be lowered to match `shop_item_count`.
### If `shop_items_goal > 0` but `shop_randomization` is disabled:
  - `minor`: `shop_items_goal` will be disabled, to minimize impact on the seed.
  - `major` `shop_randomization` will be enabled, having a large impact on the seed because this results in all other `shop_randomization`-related options becoming active as well.
## elders_goal
### If you enter all 4 elder NPCs as well as "Random"
  - `minor`: "Random" will be removed from the list, as all 4 elders are chosen already.
## minigames_goal
### If you enter all 4 minigame NPCs as well as "Random"
  - `minor`: "Random" will be removed from the list, as all 4 minigames are chosen already.
## filler_items
### If `trap_percentage` is < 100 but `filler_items` is empty:
  - `minor`: `Shinies` will be added to the filler list as your only filler item.
## trap_items
### If `trap_percentage` is > 0 but `trap_items` is empty:
  - `minor`: `Spam Call` will be added to the trap list as your only trap item.
## starting_breaths
### If the list contains both "None" and at least one breath:
  - `minor`: The "None" will be discarded.
## starting_realms
### If you start with only Icy Wilderness access and have `shop_randomization` disabled and no movement abilities randomized:
  - `major`: Your starting realm will be changed to Dragon Kingdom. This saves the seed from high likelihood of failure due to restrictive starts with these settings.
## boss_lair_door_cost_min, boss_lair_door_cost_max, light_gem_door_cost_min, light_gem_door_cost_max, gadget_cost_min, and gadget_cost_max
### If the value of each pair's `min` is > than the `max`:
  - `minor`: The `min` and `max` values will be swapped.
## teleport_across_realms
### If left disabled while using any form of `open_world_mode`:
  - `minor`: `teleport_across_realms` will be enabled as a preventative measure for potential softlocks from using open world mode without guaranteeing the ability to teleport to shops unlocked in other realms directly.