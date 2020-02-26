[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Cursor` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around [streaming](https://docs.microsoft.com/en-us/dotnet/api/system.io.stream?view=netframework-4.8); It also contains a full-fledged save system called Catalog Saving. (This is in a [separate page](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Save-System-(Catalog-Saving)), including all of it's methods/properties)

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
### `void EncryptFile(string, string)`
Encrypts the contents of a given file using the rijndael encryption algorithm.
### `void DecryptFile(string, string)`
Decrypts the contents of a given file that was previously saved using EncryptFile.
### `string[] GetAllFilesInFolder(string, string, bool)`
Returns all files inside a given folder path. If bool value is true, it will include the path, not only the name of the file.
Note: To use the file extension argument, you need to include a '*.' before the extension to indicate a regular expression, so instead of doing:
```
string[] files = GetAllFilesInFolder("C:\Program Files (x86)\My Awesome Folder", "ini", false);
```
You would do:
```
string[] files = GetAllFilesInFolder("C:\Program Files (x86)\My Awesome Folder", "*.ini", false);
```
### `string GetAssetsFilePath(string)`
Returns a merged path between WarWolfWorks.Utility.Hooks.Streaming.AssetsPath and the file name given.
### `string GetStreamingAssetsFilePath(string)`
Returns a merged path between WarWolfWorks.Utility.Hooks.Streaming.StreamingAssetsPath and the file name given.
### `void LineChanger(string, int, string)`
Changes the line of a file at the specified index to a new text.
## Public Fields/Properties/Constants
### `string StreamingAssetsPath (get-only)`
Returns the full path towards a project's StreamingAssets folder.
### `string AssetsPath (get-only)`
Returns the full path towards a project's Assets folder.