[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)'s `Enumeration` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around enumeration, lists and arrays.

## Public Methods
### `T[] ArrayMerger<T>(T[], T[])`
Merges two arrays together.
### `bool EnumerableContains<T>(IEnumerable<T>, IEnumerable<T>)`
Checks if the first IEnumerable given contains any element of the second.
### `T Find<T>(T[], Predicate<T>)`
Simplified version of [Array.Find](https://docs.microsoft.com/en-us/dotnet/api/system.array.find?view=netframework-4.8).
### `int FindIndex<T>(T[], Predicate<T>)`
Simplified version of [Array.FindIndex](https://docs.microsoft.com/en-us/dotnet/api/system.array.findindex?view=netframework-4.8).
### `void ForEach<T>(T[], Action<T>)`
Itterates through each element in an array and performs an action on it.
### `IEnumerable<T> InstantiateList<T>(IEnumerable<T>) where T : UnityEngine.Object`
Returns a list of object that were passed through UnityObject.Instantiate.
