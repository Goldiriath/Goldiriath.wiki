
Example dialog:

**dialogs.yml**
```yaml

# Citizens Mob ID
12:
    timeout: 600
    name: Farmer Joe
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
        entry:
            once: false
            dialog:
            - '5 out joe_hello Hello, I''m the farmer!'
            - '15 out joe_helpme Do you want to help me?'
            - '25 option helpme'
            options:
                 helpme:
                     yes:
                         display: '&2Yes, of course!'
                         actions:
                         - zap start
                     no:
                         display: '&2No, I''m busy'
                         actions:
                         - zap busy
        busy:
            once: false
            trigger: false # Dialog can not be triggered by click
            dialog:
            - '5 out joe_no That''s quite alright'
            - '10 end'
        start:
            once: true
```