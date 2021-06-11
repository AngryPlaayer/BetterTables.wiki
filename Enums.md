# Events
Used for the `BetterTable.on` function
***
### dataRemoved
enum that represents the event where data is removed from the BetterTable array using the `BetterTable.remove` function
```lua
BetterTable.on(BetterTableModule.enums.events.dataRemoved, function()) --So on
```
### dataAdded
enum that represents the event where data is added from the BetterTable array using the `BetterTable.add` function
```lua
BetterTable.on(BetterTablesModule.enums.events.dataAdded, function()) --So on
```
# Merging
Used for the `BetterTable.merge` function
***
### overwrite
enum that specifies whether old BetterTable data should be overwritten when merging
```lua
local mergedTable = BetterTable.merge(BetterTable2,BetterTablesModule.enums.merging.overwrite)
```
# Sorting
Used for the `BetterTable.sort` function
***
### leastGreatest
enum that specifies the BetterTable array will be sorted least to greatest
```lua
BetterTable.sort(BetterTablesModule.enums.sorting.leastGreatest)
```
### greatestLeast
enum that specifies the BetterTable array will be sorted greatest to least
```lua
BetterTable.sort(BetterTablesModule.enums.sorting.greatestLeast)
```
### random
enum that specifies the BetterTable array will be sorted randomly
```lua
BetterTable.sort(BetterTablesModule.enums.sorting.random)
```
### equalTo
enum that specifies the BetterTable array will be sorted by value's equality
```lua
BetterTable.sort(BetterTablesModule.enums.sorting.equalTo)
```
# Misc
Used for many functions and other uses
***
### is
the enum for specifying whether an object is a BetterTable
```lua
if randomThing.is == BetterTablesModule.enums.misc.is then
   print("This is a BetterTable object")
end
```