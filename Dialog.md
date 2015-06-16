
Example dialog:

**dialogs.yml**
```yaml
farmer_joe:
    id: 25 # Citizens ID
    timeout: 600 # Timeout before a dialog is rendered ended
    delay: 100 # Timeout before another dialog can be started
    name: Farmer Joe # Mob name
    options:
        helpme:
            yes:
                display: '&2Yes, of course!'
                actions:
                - quest start farmer_1
            no:
                display: '&2No, I''m busy'
                actions:
                - zap busy
    dialog:
        # When the citizen is clicked, dialogs will be checked from top to bottom until a dialog can be triggered. If none can, nothing happens.
        # Dialogs are triggerable if all of the following is true:
        # a) They're set to 'once: false' or haven't been started yet
        # b) Their requirements are met
        # c) They're set to 'trigger: true'
        ask_quest:
            once: false
            trigger: true # Dialog can be triggered by clicking
            requirements:
            - playtime 2d
            - -quest started joe_quest
            dialog:
            - '5 out joe_hello Hello, I''m the farmer!'
            - '15 out joe_helpme Do you want to help me bake a cake?'
            - '25 option helpme'
            options:
                 helpme:
                     yes:
                         display: '&2Yes, of course!'
                         actions:
                         - quest start joe_quest
                         - dialog start start_quest
                     no:
                         display: '&2No, I''m busy'
                         actions:
                         - dialog start busy_quest
        busy_quest:
            once: false
            trigger: false # Dialog can not be triggered by clicking
            dialog:
            - '5 out joe_no That''s quite alright'
        start_quest: # This dialog is only triggered once, once the quest is started
            once: true # true/false really doesn't matter here, this dialog can't be click-triggered and we only start this dialog once, above.
            trigger: false
            dialog:
            - '5 out joe_great Great! Thanks so much for helping'
            - '10 note You just started a quest!'
            - '15 zap list_items_quest'
        list_items_quest: # This dialog is constantly triggered while joe_quest is in progress.
            once: false
            trigger: true
            requirements:
            - quest progress joe_quest
            dialog:
            - '5 out joe_get Get me two buckets of milk, an egg and some wheat'
            - '10 out joe_get2 If you could do that, I''d be really greatful!'
        get_items_quest: # This dialog could be triggered by a quest, once all items are obtained
            once: false
            trigger: false
            dialog:
            - '5 joe_thank Thank you so much, now I can finally bake my cake!'
        post_quest_passive:
            once: false
            trigger: true
            requirements:
            - quest finished joe_quest
            dialog:
            - '5 out joe_thank2 Thank you for helping me out!'
        default_quest_passive:
            once: false
            trigger: true
            dialog:
            - '5 out joe_hello Hello, I''m the farmer!'

```