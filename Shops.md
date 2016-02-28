Work in progress..

**shops/shop_generalstore.yml**
```yaml
# Multiplier which defines how much lower this shop will buy items for.
exchange: 0.8
type: BOTH # Can be "BUY", "SELL" or "BOTH"
products:
- LOG 5
# This shop will only buy planks from players (and never sell them).
# Note: The value of planks is 200, but the actual buying price is 0.8 * 200 = 160!
- WOOD 200 buy
- STONE 2
- DIRT 1
- SAND 2
- GLOWSTONE 10
# This shop will only sell diamonds to players (and never buy them).
- DIAMOND 20 sell
```