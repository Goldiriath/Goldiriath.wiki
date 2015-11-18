All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:
* The item's material
* The item's level, if present
* The item's tier, if present

If an item level is not present, it defaults to `0`. If an item tier is not present, it defaults to `NORMAL`.

_The formula for calculating an item's base damage is yet to be defined._

`b = [formula to be defined]`


###### Effective Damage ######
When a player or mob attacks another player, the player deals _effective damage_. The effective damage is calculated as follows:

`e = b * m`

Where `m` is an attack's modifier.






