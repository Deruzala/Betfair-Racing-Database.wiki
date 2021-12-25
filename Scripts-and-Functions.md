
# Scripts

[Table-Data-Deployment](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/Scripts/TableData.PostDeployment.sql) populates dependant tables
#
[dbo.distance](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/distance.sql) insert and update triggers convert the Betfair distance string to meters and furlongs

***
# Scalar-valued-functions

Converts Distance string to meters

[fn_ConvertStringWinningDistanceToMeters](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/functions/fn_ConvertStringWinningDistanceToMeters.sql)
#
Calculates the average tick drop between BFSP & IPmin prices

[fn_TickDropAvg](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/functions/fn_TickDropAvg.sql)
#

Converts Weight string to KGs

[fn_ConvertStringStonesAndPoundsToKGs](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/functions/fn_ConvertStringStonesAndPoundsToKGs.sql)
#
Converts winningDistanceLengths string to meters

[fn_WinningDistanceStringToMeters](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/functions/fn_ConvertStringWinningDistanceToMeters.sql)
#
