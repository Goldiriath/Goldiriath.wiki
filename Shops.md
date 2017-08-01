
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
# Players can only sell WOOD to this shop.
# Note: The value of planks is 200, but the actual selling price is 0.8 * 200 = 160!
- PLANK 200 sell
- STONE 2
- DIRT 1
- SAND 2
- GLOWSTONE 10
# Players can only buy diamonds from the shop.
- DIAMOND 20 buy
```