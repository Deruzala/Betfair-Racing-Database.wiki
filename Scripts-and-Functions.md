***
### Scripts



The script [Table-Data-Deployment](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/Scripts/TableData.PostDeployment.sql) populates dependant tables

Triggers in [dbo.distance](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/distance.sql) table convert the Betfair distance string to meters and furlongs

***
### Scalar-valued-functions

- Converts Distance string to meters

[fn_ConvertDistanceStringToMeters](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/fn_ConvertDistanceStringToMeters.sql)

- Calculates the average tick drop between BFSP & IPmin prices

[fn_GetAvgTickDrop](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/fn_GetAvgTickDrop.sql)

- Converts Weight string to KGs

[fn_ConvertStonesAndPoundsStringToKgs](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/fn_ConvertStonesAndPoundsStringToKgs.sql)

- Converts winningDistanceLengths string to meters

[fn_WinningDistanceStringToMeters](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/fn_WinningDistanceStringToMeters.sql)
***

