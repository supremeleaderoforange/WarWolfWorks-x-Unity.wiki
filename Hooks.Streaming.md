[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Cursor` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around [streaming](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=netframework-4.8); It also contains a full-fledged save system called Catalog Saving. (This is in a separate page, including all of it's methods/properties)

## Public Methods
### `bool CreateFolder(string)`
Attempts to create a folder; If successful, returns true. (Returns false if a folder under the given path already exists).

Note: This method will automatically convert your path into a folder path, so if the argument you give is:
```
C:\Program Files (x86)\My Awesome Folder\MyAwesomeGame.exe
```

It will automatically convert into:
```
C:\Program Files (x86)\My Awesome Folder
```
### `void LineChanger(string, int, string)`
Changes the line of a file at the specified index to a new text.