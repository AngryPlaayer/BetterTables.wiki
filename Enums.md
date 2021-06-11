# Events
Used for the `BetterTable.on` function
***
### dataRemoved
enum that represents the event where data is removed from the BetterTable array using the `BetterTable.remove` function
```lua
BetterTable.on(BetterTableModule.enum.events.dataRemoved, function()) --So on
```
### dataAdded
enum that represents the event where data is added from the BetterTable array using the `BetterTable.add` function
```lua
BetterTable.on(BetterTablesModule.enum.events.dataAdded, function()) --So on
```
# Adding
Used for functions that add data to the table
***
### overwrite
enum that specifies whether old BetterTable data should be overwritten when merging
```lua
local mergedTable = BetterTable.merge(BetterTable2,BetterTablesModule.enum.adding.overwrite)
```
# Sorting
Used for the `BetterTable.sort` function
***
### leastGreatest
enum that specifies the BetterTable array will be sorted least to greatest
```lua
BetterTable.sort(BetterTablesModule.enum.sorting.leastGreatest)
```
### greatestLeast
enum that specifies the BetterTable array will be sorted greatest to least
```lua
BetterTable.sort(BetterTablesModule.enum.sorting.greatestLeast)
```
### random
enum that specifies the BetterTable array will be sorted randomly
```lua
BetterTable.sort(BetterTablesModule.enum.sorting.random)
```
### equalTo
enum that specifies the BetterTable array will be sorted by value's equality
```lua
BetterTable.sort(BetterTablesModule.enum.sorting.equalTo)
```
# Misc
Used for many functions and other uses
***
### is
the enum for specifying whether an object is a BetterTable
```lua
if randomThing.is == BetterTablesModule.enum.misc.is then
   print("This is a BetterTable object")
end
```