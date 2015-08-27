###### Note: Unfinished, may be updated over time! ######
Here's an example quest:

**global.yml** - Global settings and constants
```yaml
requirements:
    health_and_mana:
    - either 1 2 # Player must have 1 of 2 following requirements
    - health 80%
    - health 30
    - either 1 2
    - mana 100%
    - mana 50
script:
    yay_done:
    - '0 command /broadcast Just completed <quest>!'
```
**quest_tore_protecttown.yml** - Quest with ID _tore_protecttown_
```yaml
meta:
    name: Protect the town!
    description: |
        Ashenvale is being invaded by zombies!
        Save the town by killing zombies in the area.
    ask: true # If false, this quest will be auto-accepted if all requirements are met and one of the triggers is triggered

requirements:
- global health_and_mana # Apply all requirements from the global "health_and_mana"
- playtime 1h # Player must have played for an hour or more
- joindate 10d # Player must have joined 10 or more days ago
- quest complete tutorial
- quest started some_quest # Also succeeds if the quest has been completed
- quest progress some_quest_in_progress # Quest must be in progress
- -quest progress one_at_a_time # Inverted requirement - Quest "one_at_a_time" must not be in progress.
- -quest started neighbouring_village_quest # Player can never start this quest if "neighbouring_village_quest" has ever been started or completed. Very restrictive.
- item eye_of_ender:3 1 # 3 = damage value, 1 = amount
- item diamond_sword 1
- armor minimum crafted 2 # 2 pieces of crafted-tier armor or better
- armor helmet legendary # helmet must be legendary-tier
- armor boots bad # boots must be bad-tier
- money 50
- flag meet_ashenvale >= 3 # Player must have  at least 3 "meet_ashenvale" flags. Flags may silently be given to or removed from players automatically by quests or manually by commands.
- flag enemy_of_the_state == 0 # Flags can be used to define player-NPC relationships
- skill fire_storm > 2 # Player must have firestorm level 3 or higher

triggers: # Triggers are or-based, any of the following will trigger the quest
- location world:3324:65:804 5 # Center and radius
- all 2 # The player will need to collect 5 iron ore, and obtain a death_bringer.
- obtain IRON_ORE 5
- obtain _death_bringer 1 # Custom defined item.
- all 2 # Or, the player will need to collect 5 iron ore, and obtain a diamond sword with damage value 5.
- obtain IRON_ORE 5
- obtain diamond_sword:5 1 # Or this item (damage value 5)

stages:
    # Entry stage
    entry: # Predefined name, can not be modified
        script:
        - '10 note &dThanks for helping me!'
        - '20 note &dNow go kill some zombies and creepers!'

        triggers:
            go_collect: # Next stage name, multiple of these are possible
            # This trigger is triggered when either:
            # * 10 creepers and 2 zombies are killed
            # * 15 creepers are killed
            - all 2
            - kill creeper 10
            - kill zombie 2
            - kill creeper 15

     # Another stage
    go_collect:
        script:
        - '10 note &dGreat! Now collect some bear arses! (porkchops)'

        triggers:
            quest_done:
            - obtain raw_porkchop 10

    # Final stage
    quest_done:
        script:
        - '10 note &4YEAH! You completed the quest!'
        - '0 zap complete # zap complete/cancel completes cancels the quest. Zap can also switch stages'

    complete: # Predefined name for completion
        script:
        - '10 global yay_done'
        - '10 command /broadcast <player> just completed the quest <quest>!
        - '0 note &2Good job! :D'
        - '0 money add 150'
        - '0 xp add 2000'
        - '0 skillpoint 2'

    cancel: # Predefined name for cancellation
        script:
        - '0 command /broadcast <player> just cancelled the quest <quest>!'
```