This is a proposal for the next version of the table.

# Minimal example of one state of a given table

```json
{
  "header" : {
    "spacial": { "row" : 1, "col": 1, "latitude": 42.360357, "longitude": -71.087264, "cellSize": 10},
    "block": ["x", "y", "rotation", "type", "height", "mask"],
    "mapping": {"type":{"0":"RL", "1":"RM", "2":"RS", "3":"OL", "4":"OM", "5":"OS", "6":"ROAD"} }
  },
  "grid" : [
    [0, 0, 90, 0, 30, 1]
  ],
  "objects" : {
    "sliders":[0.2, 0.3, 0.4], "totalPopulation": 50
  }
}
```
