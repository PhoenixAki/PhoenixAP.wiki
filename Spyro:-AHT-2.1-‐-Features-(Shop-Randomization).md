# AHT's Shop
If you choose not to randomize AHT's shop, the shop will work like it does in the vanilla game. You'll be able to buy things for the same price as the vanilla game and each item will behave the same as it does then.

If you decide to opt in to shop randomization, you have a series of new features that become relevant that chain off of it. It's a lot to take in at first, but it was all created to enhance the experience for those who like to maximize how much of their randomizer games...well, randomize things 😅

## Shop Randomization
If you enable shop randomization, shop items will be replaced with items placed by AP, either from AHT (if doing a solo random seed) or also items from other people's games, if playing a multiworld seed. This has a few effects:
- Double Gems becomes permanent once received, instead of temporary. The same goes with the Butterfly Jar, which replenishes itself on death if depleted.
- There is no upper limit on how many lockpicks (if using them instead of key rings) or breath bombs you can hold at once. Breath bombs will only be given if you have them enabled as a type of filler you can get.
- Moneybags will not upcharge you for shop items at remote shop pads, because shop prices are determined in a logical manner which depends on the prices being consistent everywhere. Sorry to have to cut into his profits...he can afford it 😂

Next, you have the choice of whether to enable a feature called "gem logic". It is one of the more complex features to understand, but in my admittedly biased opinion (as the one who came up with the idea), I feel it's worth reading up on :)
## Gem Logic
Regardless of whether you enable gem logic, the price of your randomized shop items will be determined by a formula which factors in 4 other randomizer options: blink_gems, non_blink_enemies, other_gems, and key_rings. Your first shop item is always free, because it prevents the randomizer from having too few spaces to place items in the early parts of your playthrough.

The actual formula for shop prices is included at the bottom of the page, but at a conceptual level, here is how it works.
### Formula Summary
`blink_gems`, `non_blink_enemies`, and `other_gems` determine how much of the game's gems you want to be expected to collect. They are categorized separately so that you can be as specific as saying "I want to collect 20% of the gems from Blink's minigames, 50% of gems from enemies in the game, and 75% of the rest of the game's gems" if you wanted to be. The formula takes a summation of the game's gems modified by you choice for those, and then divides that total up across how many shop items you have (determined by `key_rings`). That number serves as your "base shop price".
### Disabling Gem Logic
If you don't enable gem logic, the "base shop price" will be what each shop item costs. Because the randomizer won't have any way of knowing when you'll be able to afford each item, it is forced to assume that they will all be bought at the very start of the seed. This is almost never going to be possible, but this is a common problem in randomizers with shop systems and it is far better than the alternative, which would be to make the player wait until they have enough gems to buy everything before expecting items to be bought (as that takes the whole playthrough). Some people may still prefer this option as it allows them to keep a choice in which items they buy and in which order.
### Enabling Gem Logic
If you enable gem logic, your shop items will cost `base shop price * 1`, `base shop price * 2`, etc. in an increasing fashion. Items will be locked for purchase until you have the required amount for each, at which point the item will be free to buy. This approach, based on the total amount of gems you've collected so far, combined with a long list of rules determining how many gems you can access in the game at all times, allows the randomizer to improve its shop logic. You will not be expected to buy any shop items until you can actually access enough gems in-game to do so. This prevents situations where you're expected to have 50,000 gems before you can even get 1,000, but does have the downside of losing the ability to choose the order you buy things.
#### Note on Double Gems
Double Gems can be disabled, if preferred, to ensure your gem income is more consistent. If left enabled, Double Gems will result in getting gems 2x faster than the randomizer expects, which some people may be OK with.

## Shop Price Formula (for the math nerds 🤓)
If you prefer not to do this math, keep in mind you can always do some test generations of the randomizer until you're happy with what your shop prices look like. But if you're a nerd like me (said lovingly), here's the formula:
```
blink_gems_total = 20,028 * blink_gems%
non_blink_enemies_total = 16,353 * non_blink_enemies%
other_gems_total = 106,443 * other_gems%
gem_total = blink_gems_total + non_blink_enemies_total + other_gems_total
base_shop_price = gem_total / (number of shop items - 1)
*When applying the base shop price, prices are rounded down.*
```
### Formula Example Case
If you have key rings enabled (meaning 18 shop items) and you set `blink_gems`, `non_blink_enemies`, and `other_gems` to 25%, 30%, and 35% respectively, you would get the following from the formula:
```
blink_gems_total = 5,007
non_blink_enemies_total = 4,905.9
other_gems_total = 37,255.05
gem_total = 47,167.95
base_shop_price = 2,774.585
```
If you did this with gem logic disabled, your shop items would all be priced at 2,774. If you did this with gem logic enabled, the prices would be 2,774 -> 5,549 -> 8,323 -> 11,098 -> etc. -> 47,167 for the last item.