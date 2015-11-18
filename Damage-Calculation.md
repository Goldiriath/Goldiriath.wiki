
##### Base Damage #####
All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:
* The item's material
* The item's level, if present
* The item's tier, if present

If an item level is not present, it defaults to `0`. If an item tier is not present, it defaults to `NORMAL`.

_The formula for calculating an item's base damage is yet to be defined._

`b = [formula to be defined]`

Where `b` is the base damage of a weapon.

##### Attack Damage #####
When a player or mob attacks another player, the player deals _attack damage_. The attack damage is calculated as follows:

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
* `0.6` in mountain areas

##### Effective Damage ######
The _effective damage_ is the damage that a mob or player receives during an attack. This damage is calculated as such.

`f = max((a - d), 0) * r * o`
* Where `f` is the effective damage of the attack.
* Where `d` is the combined base defense of all equipped armor pieces.
* Where `r` is a defense's effective armor modifier.
* Where `o` is a defense's inventory modifier.
* Where `max(a,b)` is the [maximum function](http://www.fon.hum.uva.nl/praat/manual/Formulas_4__Mathematical_functions.html).

###### Base Defense ######
Each armor piece has a _base defense_. For most low to mid level armor pieces, this will be 0. When a mob or player receives damage, this damage is first subtracted before any other modifiers are multiplied. When multiple armor pieces with a non-zero base defense are equipped. They are all subtracted.

###### Armor Modifier #######
The effective damage includes a modifier for all equipped armor pieces. Because a player has multiple armor pieces, the armor modifier is calculated as follows.

`r = Σ(p * (p/m)) / c`
* Where `r` is the effective armor modifier.
* Where `p` is the armor modifier for each armor piece of all equipped armor pieces.
* Where `c` is the number of equipped armor pieces.
* Where `m` is the highest armor modifier of all equipped armor pieces.

###### Inventory Modifier ######
The effective damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.