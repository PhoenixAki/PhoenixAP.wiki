# Automatic YAML Fixes
AHT AP offers the `auto_corrections` option, which has 3 settings.
1) `halt`: generation will be halted if your YAML choices have incompatibilities in any way.
2) `chaos`: generation will continue, even if a problem is identified. In nearly all problematic cases, this guarantees generation will fail. But because some issues that get auto-fixed don't *always* fail to generate, this option was introduced so that people can spam generate until a successful one, in such situations, if they want.
3) `fix_minor`: only minor YAML issues will be fixed. "Minor" is subjective, but in this context refers to fixes that can be reasonably deduced, or otherwise don't have a major impact on the seed.
4) `fix_major`: All known YAML issues will be fixed, even if it results in a major impact on the seed. This currently only impacts a small number of issues, since most issues aren't that big a deal to fix.

These options work in a hierarchy. In other words, if you have `fix_minor` selected, only fixes labelled as `minor` will happen. If you select `fix_major`, fixes labelled as `minor` will still happen, but `major` ones will as well. If a specific scenario has multiple fixes available, it will choose the one that matches your setting.

# Fixes (and what options are relevant for each)
## goals
### If none of your goal options are enabled:
  - `major`: Mecha-Red will be added to `boss_goals` and become your only goal.
## `enabled_tricks`, `movement_randomization`, `starting_breaths`, `starting_realms`, `disguise_shop_items`, `easy_bosses`, `filler_items`, `trap_items`, `elders_goal`, and `boss_goal`
### If "Random" is entered, but all options are already selected (meaning nothing to be randomly chosen):
  - `minor`: Random choices will be skipped.
## `auto_hinting`, `time_savers`, and `minigame_checks`
### If a key is omitted from the YAML (for example, deleting the "Sgt. Byrd" entry for `minigame_checks`):
  - `minor`: It will be assumed that key should be set to 0 (off).
## `time_savers` and `open_world_mode`
### If `Teleport Across Realms` in `time_savers` is disabled while `open_world_mode` is set to anything besides `vanilla`:
  - `minor`: `Teleport Across Realms` will be turned on, because it is required to ensure no potential softlock situations when using `open_world_mode`.
## `shop_randomization`, `movement_randomization`, and `starting_realms`
### If your only starting realm is Icy Wilderness but you have `shop_randomization` off and no movement abilities randomized:
  - `major`: Your starting realm will be changed to Dragon Kingdom, to avoid an impossible start to the seed.
## `minigames_goal` and `minigame_checks`
### If a minigame type is omitted from the YAML (for example, deleting the "Blink" entry):
  - `minor`: It will be assumed that minigame type's goal should be set to 0 (meaning no goal requirement).
### If a minigame type is partially or fully disabled while having its goal value set too high (for example, having a Blink goal value of 6 but having his Light Gem challenges disabled):
  - `minor`: The goal value will be lowered to the highest acceptable value. In the Blink example, it'd be lowered to 4.
## `firework_checks` and `fireworks_goal`
### If `fireworks_goal` is nonzero but `firework_checks` is disabled:
  - `minor`: `firework_checks` will be enabled, as this is required for `fireworks_goal` to be used.
## `shop_items_goal` and `shop_item_checks`
### If `shop_items_goal` is nonzero but `shop_randomization` is disabled:
  - `minor`: `shop_items_goal` will be lowered to 0.
  - `major`: `shop_randomization` will be enabled, which fundamentally changes the makeup of the seed.
### If `shop_items_goal` is set too high for how many shop items there are:
  - `minor`: `shop_items_goal` will be lowered to match `shop_item_count`.
## `item_bundles`
### If an item bundle size is set too high:
  - `minor`: That item bundle size will be lowered to the highest acceptable value. For example, setting Dark Gem bundle size to 60 will result in it being lowered to 40, as there are only 40 Dark Gems.
## `light_gems_goal`, `dragon_eggs_goal`, `exclude_chest_items`, and `minigame_checks`
### If `exclude_chest_items` is enabled but `light_gems_goal` or `dragon_eggs_goal` is set too high:
  - `minor`: `light_gems_goal` will be lowered by 15 if Light Gems from chests are excluded. `dragon_eggs_goal` will be lowered by 16 if Dragon Eggs from chests are excluded.
### If `minigame_checks` has a minigame type partially or fully excluded and `light_gems_goal` or `dragon_eggs_goal` is set too high:
  - `minor`: `light_gems_goal` will be lowered by 4 if the minigame type is partially or fully disabled. `dragon_eggs_goal` will be lowered by 4 if the minigame type is fully disabled.
## `random_costs`
### If one of the `min` random range values is larger than its associated `max` random range value:
  - `minor`: The values will be swapped so that `min` < `max`.
### If `Boss Lair Max` is set above 40 (too high):
  - `minor`: `Boss Lair Max` will be capped to 40. 
### If Light Gem or Gadget costs exceed 90 but `open_world_mode` is disabled:
  - `minor`: The cost(s) will be lowered to 90, because costs above 90 lead to a notably higher frequency of seeds failing to generate.