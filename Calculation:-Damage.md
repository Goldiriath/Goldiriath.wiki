
##### Base Damage #####
All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:
* The item's level, if present
* The item's tier, if present

If an item level is not present, it defaults to `0`. If an item tier is not present, it defaults to `NORMAL`.

* 10 hits
* Base damage +- 10

_The formula for calculating an item's base damage is yet to be defined._

`b = 10 + T * 1.1^l`

* Where `b` is the base damage of a weapon.
* Where `T` it the tier multiplier
* Where `l` is the level of the item

#### Tier Multiplier ####
the Tier Multiplier is different for each tier:
Battered: `0.65`
Normal: `1`
Crafted: `1.1`
Rare: `1.21`
Legendary: `1.33`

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
* `1.05` in friendly grounds (captured fortress, village, etc).
* `1.0` in daylight.
* `0.9` at night. 
* `0.7` in snowy conditions.
* `0.6` in mountain areas.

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

Each armor piece has a _base defense_. For most items, this will be a value between 0 and 400. A player's _total base defense_ is calculated as followed:

`t = w + x + y + z`
* Where `t` is the total base defense.
* Where `w` is the base defense for the equipped helmet.
* Where `x` is the base defense for the equipped chestplate.
* Where `y` is the base defense for the equipped leggings.
* Where `z` is the base defense for the equipped boots.

The armor modifier can then be calculated as followed:

`d = 1 - (t / (t + 2000))`
* Where `d` is the armor modifier.
* Where `t` is the calculated total base defense.

###### Inventory Modifier ######
The effective damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.