
##### Base Damage #####
All in-game items have a _base damage_. Unless an item's base damage value is predefined (see [[Custom Items]]), this value is calculated from the following item properties:
* The item's material
* The item's level, if present
* The item's tier, if present

If an item level is not present, it defaults to `0`. If an item tier is not present, it defaults to `NORMAL`.

_The formula for calculating an item's base damage is yet to be defined._

`b = [formula to be defined]`


##### Attack Damage #####
When a player or mob attacks another player, the player deals _attack damage_. The attack damage is calculated as follows:

`a = b * s * e`

Where `s` is an attack's modifier. The modifier may change each attack depending on different scenarios:  
Where `e` is an attack's environmental modifier.


* Any passive or active skills the player may be using
* Any AoE bufs or debufs that a player might be enduring.


###### Environmental Modifer #######
The attack damage includes a modifier regarding the environment a player is in. This modifier is:
* `1.1` in friendly grounds (captured fortress, village, etc).
* `1.0` in daylight.
* `0.9` at night. 
* `0.6` in snowy conditions.
* `0.5` in mountain areas



