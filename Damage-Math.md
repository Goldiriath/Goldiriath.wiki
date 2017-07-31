##### Base Damage #####
All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:

If an item level is not present, it defaults to `0`.
If an item tier is not present, it defaults to `NORMAL`.

`b(m, t, l) = 10 + m * t * (1.1)^l`
* Where `b(...)` is the base damage of the weapon.
* Where `m` is the weapon's material modifier.
* Where `t` it the tier modifier, or `1` if not present.
* Where `l` is the level of the item, or `0` if not present.

###### Material Modifier ######
* BOW: `1.1`
* SHEARS (knife): `0.8`
* EMERALD (wand): `1.025`
* All other: `1.0`

###### Tier Multiplier ######
Base damage factors in a modifier for the item's tier. The modifier is predefined and differs per tier:
* BATTERED: `0.80`
* NORMAL: `1`
* CRAFTED: `1.1`
* RARE: `1.21`
* LEGENDARY: `1.33`

##### Attack Damage #####
When a player or mob attacks another player, _attack damage_ is inflicted. The attack damage is calculated as follows:

`a(b, s, i, e) = b * s * i * e`
* Where `a(...)` is a weapon's attack damage.
* Where `b` is the base attack of the weapon.
* Where `s` is an attack's skill modifier.
* Where `i` is an attack's inventory modifier.
* Where `e` is an attack's environmental modifier.

###### Skill Modifier #######
The attack damage includes a modifier for the currently activated (passive) skills. Each activated skill may have a defined modifier regarding a specific or nonspecific weapon's damage. If multiple damage altering skills are active, these modifiers are multiplied.

###### Inventory Modifier ######
The attack damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.

###### Environmental Modifier #######
The attack damage includes a modifier regarding the environment a player is in. This modifier is:
* `0.6` at any time in mountain areas.
* `0.7` at any time in snowy conditions.
* `0.9` at night
* `1.05` at daytime in friendly grounds (captured fortress, village, etc).
* `1.0` in all other conditions.

##### Effective Damage ######
The _effective damage_ is the damage that a mob or player receives during an attack. This damage is `1` at minimum. The `effective damage` is calculated as such.

`e(a, d, i) = max(a * d * i, 1)`
* Where `e(...)` is the effective damage of the attack.
* Where `a` is the attack damage.
* Where `d` is a defense's armor modifier. See [[Armor Math]]
* Where `i` is a defense's inventory modifier.
* Where `max(a,b)` is the [maximum function](http://www.fon.hum.uva.nl/praat/manual/Formulas_4__Mathematical_functions.html).

###### Inventory Modifier ######
The effective damage includes a modifier for the currently equipped and applicable items in a player's inventory. These may include rings specialized armor and staffs. If multiple damage altering items are equipped, these modifiers are multiplied.