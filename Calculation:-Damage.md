
##### Base Damage #####
All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:

If an item level is not present, it defaults to `0`.
If an item tier is not present, it defaults to `NORMAL`.

`b = 10 + t * (1.1)^l`
* Where `b` is the base damage of the weapon.
* Where `t` it the tier modifier, or `1` if not present.
* Where `l` is the level of the item, or `0` if not present.

###### Tier Multiplier ######
Base damage factors in a modifier for the item's tier. The modifier is predefined and differs per tier:
* Battered: `0.80`
* Normal: `1`
* Crafted: `1.1`
* Rare: `1.21`
* Legendary: `1.33`

##### Attack Damage #####
When a player or mob attacks another player, _attack damage_ is inflicted. The attack damage is calculated as follows:

`a = b * s * i * e`
* Where `a` is a weapon's attack damage.
* Where `s` is an attack's skill modifier.
* Where `i` is an attack's inventory modifier.
* Where `e` is an attack's environmental modifier.

###### Skill Modifier #######
The attack damage includes a modifier for the currently activated (passive) skills. Each activated skill may have a defined modifier regarding a specific or nonspecific weapon's damage. If multiple damage altering skills are active, these modifiers are multiplied.

###### Inventory Modifier ######
The attack damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.

###### Environmental Modifier #######
The attack damage includes a modifier regarding the environment a player is in. This modifier is:
* `0.9` at night
* `1.05` at daytime in friendly grounds (captured fortress, village, etc).
* `0.7` at any time in snowy conditions.
* `0.6` at any time in mountain areas.
* `1.0` in all other conditions.

##### Effective Damage ######
The _effective damage_ is the damage that a mob or player receives during an attack. This damage is `1` at minimum. The `effective damage` is calculated as such.

`f = max(d * r * o, 1)`
* Where `f` is the effective damage of the attack.
* Where `d` is a defense's armor modifier.
* Where `o` is a defense's inventory modifier.
* Where `max(a,b)` is the [maximum function](http://www.fon.hum.uva.nl/praat/manual/Formulas_4__Mathematical_functions.html).

###### Armor Modifier #######
The effective damage includes a modifier for all equipped armor pieces. Because a player has multiple armor 
pieces, the armor modifier needs to be computed as described below.

Each armor piece has a _base defense_. For most items, this will be a value between 0 and 1000. A armor piece's base defense is calculated as such:

`b = 1 + 10 * 1.08306^(l-1) * t * h`
* Where `b` is an armor piece's defense.
* Where `l` is an armor piece's level.
* Where `t` is an armor piece's tier modifier.
* Where `h` is an armor piece's heaviness modifier.

When the player has equipped armor, the total base defense can be calculated by summing the armor values of each individual armor piece.

The armor modifier can then be calculated as follows:

`d = 1 - (b / (b + 2000))`
* Where `d` is the armor modifier.
* Where `b` is the calculated total base defense.

###### Inventory Modifier ######
The effective damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.