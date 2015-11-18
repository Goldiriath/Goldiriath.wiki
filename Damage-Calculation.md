All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:
* The item's material
* The item's level, if present
* The item's tier, if present

If an item level is not present, it defaults to `0`. If an item tier is not present, it defaults to `NORMAL`.

_The formula for calculating an item's base damage is yet to be defined._

`b = [formula to be defined]`


###### Attack Damage ######
When a player or mob attacks another player, the player deals _attack damage_. The attack damage is calculated as follows:

`e = b * m`

Where `m` is an attack's modifier. The modifier may change each attack depending on different scenarios:

* Any passive or active skills the player may be using
* 






