Ores are `OverlayFloor`s that drop items when being mined with a drill with the appropriate tier.

* Examples
  * Exampledustry's [Harcite](https://github.com/game-stuff-official/exampledustry/blob/master/content/blocks/enviornment/ores/ore-explodium.hjson)
  * Exampledustry's [Explodium](https://github.com/game-stuff-official/exampledustry/blob/master/content/blocks/enviornment/ores/ore-harcite.hjson)

![drills-mining-ores](https://github.com/user-attachments/assets/8f870d1e-1f77-45c7-9603-7b33690d19f6)

Notice how Harcite is being mined way slower than Explodium. This is because Harcite's hardness is higher than Explodium's.

# File Location
Ores go in specific folders in your content folder. They don't nesicarily have to go in those folders, but it would cause lag because the Mindustry JSON parser would have to iterate over large parts of your content to find your file. The same is with sprites.

Put ores in `content/blocks/environment/ore-[item-name].hjson`

The `ore-[item-name]` is a naming convention used in large by the modding community and Anuken himself. You would be wise to do the same.

# Unfinished Article. Do something about if if you don't like this message.