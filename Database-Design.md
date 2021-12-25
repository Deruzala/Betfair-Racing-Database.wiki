The database is comprised of a single reference table for schedule information 
#
- [**RaceCard**](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/RaceCard.sql)
  - course
  - horse
#
Schedule information inserted to the `RaceCard` table may be assigned and recorded as an `ID` value instead of its `Name`. Storing recurring data this way increases query speed, strengthens data integrity whilst reducing storage capacity and redundancy across the dataset. The assigned `ID` is indexed against a `Name` within a dependant table.

[dbo.distance](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/distance.sql) insert procedure converts the race distance string to meters and furlongs

[Scalar-valued-Functions](https://github.com/Deruzala/Betfair-Racing-Database/wiki/Scripts-and-Functions) support unit conversions and price statistics

RaceCard joins dependant tables >  [Join_RaceCard](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Views/Join_RaceCard.sql)
***
`RaceCard` is depended on by other tables for schedule information
#
- **RaceCard**
  - PlacePrice
  - OtherPlace
  - Records
#
[dbo.PlacePrice](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/PlacePrice.sql) and [dbo.OtherPlace](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/OtherPlace.sql) record price information by respective market

[dbo.Records](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/Records.sql) records bet outcomes

These are dependant on `dbo.RaceCard` for schedule information

RaceCard joins PlacePrice >  [Join_PlacePrice](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Views/Join_PlacePrice.sql)

RaceCard joins Records >  [Join_Records](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Views/Join_Records.sql)

See [Betting Records](https://github.com/Deruzala/Betfair-Racing-Database/wiki/Betting-Records)