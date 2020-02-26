The Save System, named Catalog Saving, is WarWolfWorks' save/load system which stores information in a sudo-ini file way:

How an ini file looks like:
```properties
[BaseSection]
SomeVariable=5
SomeOtherVariable=^\d{3}-\d{2}-\d{4}$

[AnotherSection]
SomeVariable=3
SomeOtherVariable=^[a-zA-Z]$
```
How a Catalog Save looks like:
```properties
[BaseCategory]
SomeVariable IS 5
SomeOtherVariable IS ^\d{3}-\d{2}-\d{4}$
[/BaseCategory]

[AnotherCategory]
SomeVariable IS 3
SomeOtherVariable IS ^[a-zA-Z]$
[/AnotherCategory]
```

While they are similar, they do have distinct differences:
* to distinguish variable groups, INI uses a header while Catalog Save uses a wrapper.
* Variable groups are called Sections in INI, while in Catalog Save they are called Categories.
* Name to value pointer is '=' in INI while being ' IS ' in Catalog Save.

All Catalog Save functionality is located under [`Hooks.Streaming`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Streaming).

## Catalogs
As it's name suggests, you save a value using catalogs, which is a class called `Catalog` located under [`Hooks.Streaming`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Streaming).
There are two types of catalogs: A save catalog used to save data, and a load catalog, which is used to load data.
Using a save catalog to load data or a load catalog to save data will result in a [StreamingException](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Streaming-Exception).

For more info on Catalogs, See the [Catalog page](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Catalog-(Catalog-Saving)).

## How It Works