## BetterTable object
(Can be created by doing `BetterTablesModule:new(table)`)

`*` = Optional
***
### .find(function)
Finds an item in the array that satisfies the function.
```lua
local Coins,Index = BetterTable.find(function(Value,Index)
   return Index == "Coins"
end)
print(Coins) --> The value of the coins
```
**returns** `anything`
***
### .findAll(function)
Finds all the items in the array that satisfy the function.
```lua
local PlayersOlderThanAMonth = BetterTable.find(function(Value,Index)
   return Value.AccountAge > 30
end)
print(PlayersOlderThanAMonth) --> Table of players who's accounts are older than 30 days
```
**returns** `table`
***
### .add(value,index*,overwrite*)
Adds the value to the table, with or without an index (defaults to the length of the array minus 1). Overwrite function is either the [overwrite enum](https://github.com/AngryPlaayer/BetterTables/wiki/Enums#overwrite) or nil (defaults to not overwrite).
```lua
BetterTable.add({"red","green","blue"},"Data")
```
**returns** `table`
***
### .remove(function)
Removes any item from the array that satisfies the function.
```lua
BetterTable.remove(function(Value,Index)
   return Index == "garbage"
end)
```
**returns** `table`
***
### .print()
Prints the current array in a string form, to print in table form do `print(BetterTable.toArray())`.
```lua
BetterTable.print()
```
**returns** `nil`
***
### .concat()
Returns the concaterated array.
```lua
print(BetterTable.concat())
```
**returns** `string`
***
### .sort(index)
Sorts the table according to a [sorting enum](https://github.com/AngryPlaayer/BetterTables/wiki/Enums#sorting) preset, or a custom function. Returns nil on error.
```lua
BetterTable.sort(BetterTablesModule.enum.sorting.leastGreatest)
```
**returns** `table` or `nil`
***
### .getRandom()
Gets a random value and index from the array.
```lua
local Value,Index = BetterTable.getRandom()
```
**returns** (`anything`) and (`number` or `string`)
***
### .foreach(function)
Calls the `table.foreach` function on the array in a pcall.
```lua
BetterTable.foreach(function(a)
   a += 1
end)
```
**returns** `table`
***
### .toArray()
Returns the BetterTable table
```lua
local OriginalTable = BetterTable.toArray()
```
**returns** `table`
***
### .call(index,arguments...*)
If the index in the table is a function, it will call the function and pass the rest of the parameters as arguments. Returns the value returned by the function.
```lua
BetterTable.call("myFunction",Arg1,Arg2)
```
**returns** `anything` or `nil`
***
### .get(index)
Returns data assigned to the index in the table.
```lua
local gottenData = BetterTable.get(5)
local otherGottenData = BetterTable.get("myData")
```
**returns** `anything`
***
### .cloneArray()
Replicates the array and returns it.
```lua
local clonedArray = BetterTable.cloneArray()
```
**returns** `table`
***
### .on(index,callback)
Takes one of the [events enums](https://github.com/AngryPlaayer/BetterTables/wiki/Enums#events) and runs the function whenever needed. More info here (WIP)
```lua
BetterTable.on(BetterTablesModule.enum.events.dataAdded,function(Value,Index,Array)
   print(Value,Index,Array)
end)
```
**returns** `nil`
***
### .merge(BetterTable,overwrite*)
Takes another BetterTable object and merges each other's arrays. Takes an [overwrite enum](https://github.com/AngryPlaayer/BetterTables/wiki/Enums#overwrite) to determine if data will be overwritten (defaults to not overwrite).
```lua
local MergedBetterTable = BetterTable.merge(BetterTable2,BetterTablesModule.enum.adding.overwrite)
MergedBetterTable.print()
```
**returns** [BetterTable](https://github.com/AngryPlaayer/BetterTables/wiki/BetterTable)
***
### .help()
Prints and returns a string of BetterTable functions
```lua
TextLabel.Text = BetterTable.help()
```
**returns** `string`
***
## That's it for now!