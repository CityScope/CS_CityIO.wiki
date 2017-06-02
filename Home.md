Welcome to the CityIOServer wiki!

# Data formats 

## Mapping of id's and blocks
The following is the mapping of ids and block representations. 

Data typeId is a signed int. 

| Id | Type (v0.1) |
| -- | ----------- |
| -2 | Mask of full site overflow |
| -1 | Mask of interactive area |
| 0  | RL, (**R**esidence, **L**arge) |
| 1  | RM, (**M**edium) |
| 2  | RS, (**S**mall) |
| 3  | OL, (**O**ffice) |
| 4  | OM |
| 5  | OS |
| 6  | Road |
| 7  | Amenities |
| 8  | Park |
| 9  | Parking |

Originally taken from [ChangingPlaces/Andorra/Grasshopper Repo](https://github.com/ChangingPlaces/Andorra/tree/master/Grasshopper)