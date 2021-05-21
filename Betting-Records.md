# Betting Records

[Records](https://github.com/Deruzala/HorseRacing/blob/master/Betfair-Racing-Database/dbo/Tables/Records.sql) is a smaller table cluster to record performance and outcome of bets placed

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

#


`dbo.Records` Joins `dbo.RaceCard` to display race information alongside bet records 

RaceCard and Records sample: [Records-Join](https://github.com/Deruzala/Betfair-Racing-Database/blob/main/HorseRacing/dbo/Views/Records-Join.sql)
