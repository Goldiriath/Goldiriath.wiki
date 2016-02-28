Work in progress..

**shops/shop_generalstore.yml**
```yaml
# Multiplier which defines how much lower this shop will buy items for.
exchange: 0.8
type: BOTH # Can be "BUY", "SELL" or "BOTH"
products:
- LOG 5
# Players can only sell WOOD to this shop.
# Note: The value of planks is 200, but the actual selling price is 0.8 * 200 = 160!
- WOOD 200 sell
- STONE 2
- DIRT 1
- SAND 2
- GLOWSTONE 10
# Players can only buy diamonds from the shop.
- DIAMOND 20 buy
```