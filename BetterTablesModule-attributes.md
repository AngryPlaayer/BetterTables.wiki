
***
# BetterTablesModule.enum
shows all BetterTable [enums](https://github.com/AngryPlaayer/BetterTables/wiki/Enums)
***
# BetterTablesModule.Info
returns info about BetterTablesModule, such as the version and changelog
***

# BetterTablesModule:new(table)
returns a BetterTable object with the table given

```lua
local myTable = {'a','b','c'}
local myBetterTable = BetterTableModule:new(myTable)
```
**returns** [BetterTable](https://github.com/AngryPlaayer/BetterTables/wiki/BetterTable)
***
# BetterTablesModule:getBetterTables()
returns all BetterTables that were created in that server inside of a BetterTable
```lua
local BetterTables = BetterTablesModule:getBetterTables()
for i,v in pairs(BetterTables) do --So on
```
**returns** [BetterTable](https://github.com/AngryPlaayer/BetterTables/wiki/BetterTable)