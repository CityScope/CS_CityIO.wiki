Mapping of id's and type representations for blocks

The following is the mapping of ids and block representations. 

different tables may have different mappings.

Data typeId is a signed int. 

the [mapping is also provided as a JSON format](https://cityio.media.mit.edu/table/cityio_meta)

| Id | Type (v0.1) |
| -- | ----------- |
| -2 | MASK_TABLE_BOUNDS |
| -1 | MASK_INTERACTIVE |
| 0  | RL |
| 1  | RM |
| 2  | RS |
| 3  | OL |
| 4  | OM |
| 5  | OS |
| 6  | ROAD |
| 7  | AMENITIES |
| 8  | PARK |
| 9  | PARKING |

## Enum for types
| type | description |
| --- | --- |
| MASK_TABLE_BOUNDS | 
| MASK_INTERACTIVE  |
| RL | Residence Large|
| RM | Residence Medium|
| RS | Residence Small |
| OL | Office Large |
| OM | Office Medium |
| OS | Office Small|
| ROAD | |
| AMENITIES | |
| PARK | |
| PARKING | |


## Density Number
Right now we are using this value for the Volpe Project (it might change according to the city studied)

| type | density |
| --- | --- |
| RL | 89 sqm/ppl|
| RM | 55 sqm/ppl|
| RS | 15 sqm/ppl |
| OL | 30 sqm/ppl |
| OM | 18 sqm/ppl |
| OS | 5 sqm/ppl|



Originally taken from [ChangingPlaces/Andorra/Grasshopper Repo](https://github.com/ChangingPlaces/Andorra/tree/master/Grasshopper)