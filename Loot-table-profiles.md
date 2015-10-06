Here is an example loot table profile config.

**loottable.yml**
```yaml

groups:
    junk:
    - dirt 5
    elite_good:
    - diamond_sword
    - _goliath
    - golden_shovel 2
    elite_bad:
    - diamond_sword 4
    - golden_shovel 5

tables:
    boss:
        '1':
            weight:
            - 50 1
            items:
            - 1 group elite_good
    some_id:
        '10':
            weight:
            - 1 20
            - 2 40
            - 3 10
            items:
            - 20 wooden_sword 1
            - 5 dirt 64
            - 1 diamond_sword 1
        '54':
            weight:
            - 1 20
            - 2 40
            - 3 10
            items:
            - 70 group junk
            - 15 group elite_good
            - 15 group elite_bad
```
