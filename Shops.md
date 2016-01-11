Work in progress..

**shops/generalstore.yml**
```yaml
# Multiplier which defines how much lower items will sell for.
markdown: 0.8
items:
- 1 WOOD 5
- 5 WOOD 30
- 10 PLANK 200 buy
- 1 STONE 2
- 5 STONE 15
- 1 DIRT 1
- 5 DIRT 8
- 1 SAND 2
- 5 SAND 12
- 1 DIAMOND 20 sell
- 5 DIAMOND 110 sell
```

```yaml
town1_generalstore:
  profile: generalstore
  npc: 54 # Citizens ID
  type: both # also "buy" or "sell" for buy-only and sell-only
  ignores:
  - DIRT
```