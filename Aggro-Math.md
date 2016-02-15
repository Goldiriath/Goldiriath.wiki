##### Exposure ######

A player's exposure is calculated as such:

`f(x, m) = (15 / x) + min(0.5, (0.1 * m))`

* With `x` being the distance between the mob and the player.
* With `m` being the amount of mobs the player is assailing.
* With `f(...)` being the exposure value for the given player.

When the exposure modifier is greater or equal to `1.0`, the mob is able to attack the player.

##### Aggro #####

A mob-perceived aggro value for a player is calculated as such:

`g(d, h, x, s, m) = max(1, (d / h) + 1) * max(0.2, s) * (1 / x) * (2 - (min(4, m) / 4))`

* With `d` being the total _attack damage_ the player has inflicted on the mob.
* With `h` being the mob's maximum health.
* With `x` being the distance between the mob and the player.
* With `s` being the player's aggro skill modifier.
* With `m` being the amount of mobs the player is assailing.
* With `g(...)` being the perceived aggro value.


##### Mob Attacks #####
Each tick, aggro values for all nearby players are polled. When a player's aggro value is 1.0 or more, the mob will target the player. The mob will stall aggro value calculation for 5 seconds to ensure that mobs stay focused.