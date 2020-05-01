The Save System, named CTS, is WarWolfWorks' save/load system which stores information in a sudo-ini file way:

How an ini file looks like:
```properties
[BaseSection]
SomeVariable=1337
SomeOtherVariable=42

[AnotherSection]
SomeVariable=333
SomeOtherVariable=34
```
How a Catalog Save looks like:
```properties
[BaseCategory]
SomeVariable IS 1337
SomeOtherVariable IS 42
[/BaseCategory]
[AnotherCategory]
SomeVariable IS 333
SomeOtherVariable IS 34
[/AnotherCategory]
```

While they are similar, they do have distinct differences:
* to distinguish variable groups, INI uses a header while Catalog Save uses a wrapper.
* Variable groups are called Sections in INI, while in Catalog Save they are called Categories.
* Name to value pointer is '=' in INI while being ' IS ' in Catalog Save.

All Catalog Save functionality is located under [`WarWolfWorks.IO.CTS`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Streaming) under a **separate .dll file**.

## Getting Started
The core class to use is `Catalog`, which is assigned to a single wrapper in a file (covered at the beginning of this page); You initiate it by simply doing the following:
```cs
public static readonly Catalog CTS_MyCatalog = new Catalog("C:\Program Files (x86)\MyFolder\MyCTSFile.cts", "MyCategoryName");
```
You can also initiate it with an encryption password, which encrypts all variables before writing them:
```cs
public static readonly Catalog CTS_MyEncryptedCatalog = new Catalog("C:\Program Files (x86)\MyFolder\MyEncryptedCTSFile.cts", "MyCategoryName", "MyPassword");
```

The first value passed into the constructor is the path towards the file which the Catalog will use to save/load variables.

The second value passed is the name of the category; In the example at the beginning of the page, the category name is "BaseCategory" and "AnotherCategory".

The third value passed is an optional value for the password that is used to encrypt/decrypt a wrapper's contents.

The encryption is a standard Rijndael algorithm encryption; Here's an example of how a save file looks like with and without encryption:
### Without Encryption
```properties
[Main]
Difficulty IS Theme_For_Pshychopath_Justice
[/Main]
```
### With Encryption
```properties
[Main]
mQriEMYqD+jJexAb04movg6h2XcJIA7wOLgc0ozTH+IYE9T+M5MGygLm0AbLv9cvaSF8h+RoAjLwQIvXNlycySR4WICCV1El0mmOxHxUI5BLNmx6utM7rq+f2i0yr7Oyc3BRdre9KX0zhcpi2XUQPYLfyh4AyBMbnVyfjCrGU8Y=
[/Main]
```

## Saving and Loading
The way you save and/or load variables from a catalog is by using it's [indexer](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/) with a string value for the variable's name.
### Saving
Let's say you want to save a variable named "Coins" and assign "20" to it, you would the the following:
```cs
//Assuming you already declared a catalog using the first example of the Getting Started section
CTS_MyCatalog["Coins"] = "20";
```
The catalog will try to find if a "Coins" variable already exists, if it does, it's value is overwritten, otherwise it creates a new variable.

Keep in mind that all changes made to a catalog **are not saved to it's file until it's `.Apply()` method is called**.

It is perfectly acceptable to call `.Apply()` as soon as you save a variable as long as it's not called frequently:
```cs
CTS_MyCatalog["DefeatedFinalBoss"] = "True";
CTS_MyCatalog["BossesDefeated"] = GetDefeatedBossesCount().ToString();
CTS_MyCatalog.Apply();
```
### Loading
Similarly to how you save a variable, to load a variable you need to use a declared catalog's [indexer](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/indexers/) and assign it to another variable:
```cs
private string CharacterName;

void Start()
{
    CharacterName = CTS_MyCatalog["Character"];
    Debug.Log(CharacterName);
}
```
Important Note: Accessing a variable that does not exist in a catalog **does not create a new variable and returns an empty string**.

You can also assign a default value in case a catalog does not contain a specified variable if you do not want to handle empty strings (using the same example):
```cs
private string CharacterName;

void Start()
{
    CharacterName = CTS_MyCatalog.GetSafe("Character", "DefaultCharacter");
    Debug.Log(CharacterName); //It will now output "DefaultCharacter" if "Character" was not found.
}
```