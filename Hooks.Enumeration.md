[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)'s `Enumeration` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around enumeration, lists and arrays.

## Public Methods
### `T[] ArrayMerger<T>(T[], T[])`
Merges two arrays together.
### `bool EnumerableContains<T>(IEnumerable<T>, IEnumerable<T>)`
Checks if the first IEnumerable given contains any element of the second.
### T Find<T>(T[], Predicate<T>)
Simplified version of [Array.Find](https://docs.microsoft.com/en-us/dotnet/api/system.array.find?view=netframework-4.8).