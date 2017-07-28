##### Item material ######
For weapons: Unless a `type` value is present, material type defaults, defaults to calculated type (see [[Damage Math]]).

All usable materials can be found [here](https://github.com/Bukkit/Bukkit/blob/master/src/main/java/org/bukkit/Material.java).

##### Item tiers #####
There are currently 5 item tiers available for use:
* BATTERED
* NORMAL
* CRAFTED
* RARE
* LEGENDARY

##### Item damage #####
Unless a `damage` value is present, the item's _base damage_ is calculated using the standard damage calculation method (see [[Damage Math]]).

---
##### Example tier configuration ######

**items.yml**
```yaml
evagarna:
    name: '&cEvagarna' # optional
    type: IRON_SWORD # optional for weapons
    data: 2 # optional, defaults to 0
    damage: 20 # optional for weapons. Defines the item's base damage.
    level: 8 # optional for non-weapons, defaults to 0
    tier: CRAFTED # optional for non-weapons, defaults to not-visible
    lore: # optional
    - '&2The <name> is a very rare sword that deals massive amounts of damage.'
    - '&2There are many who fear its existence, for good reason.'

goliath:
    name: '&4G&co&4l&ci&4a&ct&4h'
    type: DIAMOND_SWORD
    data: 2
    level: 16
    tier: LEGENDARY
    enchantments:
        FIRE_ASPECT: 1
        KNOCKBACK: 1
        DURABILITY: 2
    lore:
    - '&4There''s no sword quite like it, it''s just amazingly good at what it does:'
    - '&4Killing people'
```
