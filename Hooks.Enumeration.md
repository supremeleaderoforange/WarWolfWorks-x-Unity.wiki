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
### `bool IsEmpty<T>(IEnumerable<T>)`
Returns true if all elements are null or if the IEnumerable itself is null.
### `bool ListContainsType<T>(List<T>, Type)`
Returns true if the list contains a type. (Useful to see if a list of base classes contains an inherited class)
### `void RemoveDefault<T>(IEnumerable<T>)`
Removes all default elements inside a collection.
### `void RemoveNull<T>(IEnumerable<T>)`
Removes all null elements inside a collection.
### `IEnumerable<T> ToGeneric<T>(IEnumerable)`
Converts an [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=netframework-4.8) into a generic [`IEnumerable<T>`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.ienumerable-1?view=netframework-4.8).
### `List<T> ToGenericList<T>(IList, bool)`
Converts a generic [IList](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ilist?view=netframework-4.8) into a [List<T>](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1?view=netframework-4.8).