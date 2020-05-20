(The following content has been removed and is no longer available in the WarWolfWorks library)
***
The `EntityManager` class is a core class to the entities system; As it's name suggests, it manages all entities, but it also gives you entity based utilities that allow you to manage/find them with ease.

To use `EntityManager`, make sure to include
```cs
using WarWolfWorks.EntitiesSystem;
```
at the top of your script.

## Important Notes
When you first launch your game, a "EntityManager" game object will be created as a persistent object; This object is in charge of calling all Entity.OnUpdate and Entity.OnFixed methods. Make absolutely sure that if this object is NEVER deleted, otherwise Entity.OnUpdate and Entity.OnFixed will no longer be called on any entity until you restart your game.

## Public Methods
