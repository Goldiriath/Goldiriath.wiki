##### Armor Modifier #####
The effective damage includes a modifier for all equipped armor pieces. Because a player has multiple armor 
pieces, the armor modifier needs to be computed as described below.

###### Base defense ######
Each armor piece has a _base defense_. For most items, this will be a value between 0 and 1000. A armor piece's base defense is calculated as such:

`b = 1 + 10 * 1.08306^(l-1) * t * h`
* Where `b` is an armor piece's defense.
* Where `l` is an armor piece's level.
* Where `t` is an armor piece's tier modifier.
* Where `h` is an armor piece's heaviness modifier.

When the player has equipped armor, the total base defense can be calculated by summing the armor values of each individual armor piece.

###### Heaviness Modifier ######
* LIGHT: `0.5`
* HEAVY: `1.0`

###### Tier Modifier ######
* BATTERED: `0.7`
* NORMAL: `1.0`
* CRAFTED: `1.3`
* RARE: `1.6`
* LEGENDARY `2.0`

##### Armor Modifier #####
The armor modifier can then be calculated as follows:

`d = 1 - (b / (b + 2000))`
* Where `d` is the armor modifier.
* Where `b` is the calculated total base defense.