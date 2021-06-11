
***
### BetterTablesModule.enum -> shows all the enums for the BetterTableModule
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
returns all BetterTables that were created in that server
```lua
local BetterTables = BetterTablesModule:getBetterTables()
for i,v in pairs(BetterTables) do --So on
```
**returns** `table`