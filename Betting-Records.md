[Records](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Tables/Records.sql) is a smaller table cluster to record the outcome of bets placed

`Records` depends on the `RaceCard` table for schedule information
#

- **RaceCard**
  - Records
***

`Records`  also has dependants
#

- **Records**
  - bid
  - system
  - outcome
  - marketType

***

`dbo.Records` Joins `dbo.RaceCard` > [Records-Join](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Views/Records-Join.sql)
#
