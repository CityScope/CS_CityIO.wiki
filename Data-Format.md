This is the existing version of the table
```json
{"grid":[{"type":-2,"x":13,"y":0,"rot":180}],
 "objects":{"toggle4":0,"density":[1,1,12,19,19,3],"IDMax":15,"pop_young":0,"dockID":-1,"slider1":0.95,"dockRotation":0,"pop_old":0,"pop_mid":0,"toggle1":5,"toggle2":0,"toggle3":0},"id":"-Kj4L11NdrdbhHCcGGPo","timestamp":1493664538794}


```



This is a proposal for the next version of the table.

# Introduction

## Minimal Example of 1 x 1 grid
before the specification of this format, the following shows a minimal example. Note that this format is the minimal standard. Each table is ok to have additional information.

```json
{
  "header" : {
    "spatial": { 
      "name" : "hello_table",
      "row" : 1,
      "col": 1, 
      "latitude":42.360357,
      "longitude": -71.087264,
      "rotation": 0.1,
      "cellSize": 10
    },
    "block": ["x", "y", "rotation", "type", "height"],
    "mapping": {
      "type":{"0":"RL", "1":"RM", "2":"RS", "3":"OL", "4":"OM", "5":"OS", "6":"ROAD"} // example, not requried
    }
  },
  "meta" : {
    "apiv": "v2.0",
    "timestamp": 1517076690,
    "id": "eWRhpRV"
  },
  "grid" : [
    [0, 0, 90, 0, 30.0]
  ],
  "objects" : {
  }
}
```

## criteria

They are lots of tradeoffs and ways to format data. Even performance has its own tradeoffs, you might want to minimise the size for network load and transfer speed, but redundancy sometimes works for reducing the number of loops in clients. Our focus was to have an efficient way for explaining it to people, in other words, lowering the transaction cost for describing the table to a new lab member, while compact enough that we wouldn't worry about polluting the network.

# Data Format

## ```header``` (dictionary)

Contains global data that explains the rest of the data. The header data should be defined for each table, and it is unlikely to change through different states.

### ```name``` (string)

### ```spatial``` (dictionary)

Contains spacial data that indicates the size, location and the physical resolution of the table data. 

- ```row``` (unsigned short): the number of rows for the table
- ```column``` (unsigned short): the number of columns for the table
- ``` latitude ``` (double): latitude value in decimals (not in degrees) starts north west corner of the physical table?
- ``` longitude ``` (double): longitude value in decimals
- ``` physical_latitude ```
- ``` physical_longitude ```
- ``` rotation ``` (double): the clockwise rotation of the whole table? rotation of the x axis relative to the ```latitude``` and ```longitude```
- ``` cellSize ``` (float): the physical size in **meters** of one cell's edge

### ```block``` (array)
each table is different
-> example height, rot, type 
An array of strings to indicate the representation of elements in ```grid```. Note it is an array, which is takes account on the order of the information. A Typical ```block``` element will start with ```"x", "y", "rot", "type"```.


### ```mapping``` (dictionary)
each table is different
A breakdown containing the necessary mapping of data inside each block. This can be taken as the enumerator field, that you can have a verbose explanation of data types. By default, the "type" has a mapping of what each block indicates.
Note that you can have multiple mappings, for things like ```mask```.
```
"type": {"0": "RL", "1": "RM", "2": "RS"}
```

## ```meta```
meta data reserved for server script.
server will take care of this.
- ```id``` (GUID): a unique id for each table state
- ```timestamp``` (int): timestamp indicating when the table was recieved
- ```apiv``` (string): api's version 

## ```grid```(2D list)

The meat part of the data. The direction of the data is illustrated below. The order of each single block is defined according to the ```header/block``` section.
```
|  0 |  1 |  2 |  3 |
|  4 |  5 |  6 |  7 |
|  8 |  9 | 10 | 11 |
| 12 | 13 | 14 | 15 |
```
## ```objects```

Flexible area that you can put whatever field you want. This is a place you want for global variables could potentially change.

# Definition of data types

| type | description |
| --- | --- |
| array | series of ordered data with the same type |
| list | series of ordered data having different data types |
| dictionary | key-value data |




