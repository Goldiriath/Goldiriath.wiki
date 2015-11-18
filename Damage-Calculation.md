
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

Where `a` is a weapon's attack damage.
Where `s` is an attack's skill modifier.
Where `i is an attack's inventory modifier.
Where `e` is an attack's environmental modifier.

###### Skill Modifier #######
The attack damage includes a modifier for the currently activated (passive) skills. Each activated skill may have a defined modifier regarding a specific or nonspecific weapon's damage. If multiple damage altering skills are active, these modifiers are multiplied.

###### Inventory Modifier ######
The attack damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equiped, these modifiers are multiplied.

###### Environmental Modifer #######
The attack damage includes a modifier regarding the environment a player is in. This modifier is:
* `1.05` in friendly grounds (captured fortress, village, etc).
* `1.0` in daylight.
* `0.9` at night. 
* `0.6` in snowy conditions.
* `0.5` in mountain areas



