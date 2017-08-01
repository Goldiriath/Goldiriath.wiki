Scripting is a feature of Goldiriath that aids in the creation of dynamic and intractable systems. Scripts are used in the creation of both quests and dialogs. Scripts are designed to be generic and universal so they can be reused. Below follows an overview of the scripting system Goldiriath provides. Some examples are provided to aid with script creation.

**Scripts**  
A script is at the most fundamental level a list of actions to execute. These actions are usually dubbed _script items_ and several types of these script items exist and each type serves a single purpose. For example, there exist a script item to add XP to a player, a script item to start a quest and a script item to manage money. Each script line starts with an integer which defines the script item's delay. This delay is provided in the form of a non-negative integer representing the in-game ticks before the script is executed.

Script          | Usage                              | Description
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



**Examples**
```yaml
somequeststage:
- '10 note You are now starting a quest!'
- '10 note quest bakesomecake start'
- '0 item give _firestonering 1'
- '0 skillpoint 1'
- '5 flag quest
- '0 say <name> has started the quest!'
- '5 note You have been given a firestone ring to deliver to <insert name here>.'
- '4000 note You have been busy for quite a while, here's some XP and money!'
- '0 xp add 50'
- '0 money add 100'
- '5000 zap otherstage'
```







