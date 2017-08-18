Scripting is a feature of Goldiriath that aids in the creation of dynamic and intractable systems. Scripts are used in the creation of both quests and dialogs. Scripts are designed to be generic and universal so they can be reused. Below follows an overview of the scripting system Goldiriath provides. Some examples are provided to aid with script creation.

## Scripts
A script is at the most fundamental level a list of actions to execute. These actions are usually dubbed _script items_ and several types of these script items exist and each type serves a single purpose. For example, there exist a script item to add XP to a player, a script item to start a quest and a script item to manage money. Each script line starts with an integer which defines the script item's delay. This delay is provided in the form of a non-negative integer representing the in-game ticks before the script is executed.

Below you may find an overview of the available scrip items.

#### Overview of script items

Script          | Usage                                    | Description
--------------- | ---------------------------------------- | --------------------------------------------------
command         | `command <command>`                      | Executes the given command as the console.
dialog          | `dialog <id> <subid>`                    | Triggers the given dialog  
flag            | `flag <add / sub / set> <flag> <amount>` | Adds or subtracts the given amount of a flag for a player.
item            | `item <add / remove> <item> <amount>`    | Gives the player an item. Can also be used to give the player custom items.
money           | `money <add / sub> <amount>`             | Adds or subtract the given amount of money for a player.
note            | `note <message>`                         | Shows an informational message to a player.
option (dialog) | `option <option>`                        | Shows the given dialog option in the current dialog script.
skillpoint      | `skillpoint <amount>`                    | Gives a player the said amount of skillpoints.
out (dialog)    | `out [$sound] <message>`                 | Shows the given message as the current NPC in the current dialog. When sound is present, it is played as a sound ID to the player.
out (quest)     | `out [$sound] <dialog> <message>`        | Shows the given message as the NPC in the provided dialog. When sound is present, it is played as a sound ID to the player.
potion          | `potion <type> <duration> <amplifier> [ambient (true/false)]` | Gives the player a potion effect. Type can be any of [these](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/potion/PotionEffectType.html). Duration is in ticks. Amplifier is 1-5. Ambient determines whether or not the particles for this effect are more translucent. Ambient is optional and defaults to true.
quest           | `quest <quest> <stage>`                  | Triggers the given stage in for the given quest.
shop            | `shop <shop> [callbackdialog]`           | Opens the requested shop. If callback is present (only for dialog scripts), that dialog is opened when the shop is gracefully closed (i.e. not when ESC is pressed).
xp              | `xp <add / sub> <amount>`                | Adds or subtracts the given amount of XP for a player.
zap (quest)     | `zap <stage>`                            | Triggers the given stage in the current quest script.
zap (dialog)    | `zap <dialog>`                           | Triggers the given dialog in the current dialog script.


#### Flags
The flag system allows for the creation of dynamic content in Goldiriath. For example, NPC behavior might change depending on the choices you made with previous NPCs. Image that NPCs may consider a player either 'unfriendly' or 'dangerous' when they show disrespect or kill other NPCs respectively.

Each player has his own flag table which maintains the flags for a player. In its most basic form the flag table maps identifiers (strings) to values (positive integers). You can image the flag system looking like a two-column table as the one below. Note that flags values can never be zero or negative. Once a value becomes non-positive, it is removed automatically. Likewise, a flag is added if it does not exist already.

###### Example flag table
Identifier          | Value
------------------- | -----
nice_to_villagers   | 3
monster_kills       | 4
friendly            | 1

You can modify flags to players with the `flag` item script:
```yaml
start_quest_dialog:
- 5 flag add quests_started 1
```

Then you can restrict starting certain dialogs/quests when a until/unless/only if a player has a certain amount of flags:
```yaml
requirements:
- flag monster_kills > 5
```

#### Scripting example (in a quest)
```yaml
somequeststage:
- 10 note You are now starting a quest!
- 10 note quest bakesomecake start
- 0 item give _firestonering 1
- 0 skillpoint 1
- 5 flag add quests_started 1
- 0 say <name> has started the quest!
- 5 note You have been given a firestone ring to deliver to Joseph
- 4000 note You have been busy for quite a while, here's some XP and money!
- 0 xp add 50
- 0 money add 100
- 5000 zap otherstage
```







