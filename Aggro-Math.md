A player's exposure value is calculated as such:

`f(x, m) = (15 / x) + min(0.5, (0.1 * m)`

* With `x` being the distance between the mob and the player
* With `m` being the amount of mobs the player is assailing.
* With `f(x, m)` being the exposure value for the given player.

When the exposure modifier is greater or equal to `1.0`, the mob is able to attack the player.

A mob-perceived aggro value for a player is calculated as such:

`g(d, h, x, s, m) = max(1, (d / h) + 1) * max(0.2, s) * (1 / x) * (2 - (min(4/ m) / 4))`
