
**shops/shop_generalstore.yml**
```yaml
# Name, displayed on the menu.
name: General store

# Multiplier which defines how much lower this shop will buy items for.
exchange: 0.8

# Can be "BUY", "SELL" or "BOTH"
type: BOTH

products:
- WOOD 5
# Players can only sell STONE to this shop.
# Note: The value of STONE is 200, but the actual selling price is 0.8 * 200 = 160!
- STONE 200 sell
- DIRT 1
- SAND 2
- GLOWSTONE 10
# Players can only buy diamonds from the shop.
- DIAMOND 20 buy
```

**dialogs/shop_shopkeeper.yml**
```yml
# Citizens ID
id: 0

# NPC name
name: '&bShopkeeper'

# When the citizen is clicked, the following dialogs will be checked from top
# to bottom until a dialog can be triggered. If none can, nothing happens.
click:
- greeting

options:
    doing:
        good:
            display: '&2I''m doing great'
            dialog: good_to_hear
        no:
            display: '&4I''m terrible!'
            dialog: good_to_hear
    shop:
        yes:
            display: '&2Show me what you got!?'
            dialog: open_shop
        no:
            display: '&4Nah'
            dialog: bye

# Dialogs
dialogs:
    greeting:
        script:
        - 0 out Hey, how are you doing?
        - 20 option doing

    good_to_hear:
        script:
        - 0 out Great to hear!
        - 20 out $warez Want to see my warez?
        - 20 option shop
        
    bye:
        script:
        - 0 out Okay, then

    open_shop:
        script:
        - 0 out Alright!
        - 20 shop generalstore after_shop

    after_shop:
        script:
        -  0 out Pleasure doing business with you!
```
