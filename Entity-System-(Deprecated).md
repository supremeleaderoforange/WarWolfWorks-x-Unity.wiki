(The following content has been removed and is no longer available in the WarWolfWorks library)
***
An Entity System is used for most video games, however it takes a lot of boilerplate and effort in general to set one up.

In this page, we will cover how WarWolfWorks' Entity System works, as well as how to use it as optimally as possible.

(From this point on Entity System will be called ES)

The ES is under the WarWolfWorks.EntitiesSystem namespace, so to use it make sure to include the
```cs
using WarWolfWorks.EntitiesSystem;
```
line at the top of your script to work with it.

## Entity class
The core class of the ES is simply called [`Entity`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Entity), which is an [abstract class](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract) that removes most [Unity MonoBehaviour methods](https://docs.unity3d.com/Manual/ExecutionOrder.html) and replaces them with an [overridable class](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override).
It is important to note that using any normal Unity method that has an overridable alternative can cause serious errors and execution order problems, so avoid using those at all costs.

## Entity Manager
Entities are managed by the `EntityManager` [static class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members), this includes instantiation, destruction, handling, etc...
After the first scene is loaded, an EntityManager Game Object will appear as a persistent object inside your scene, which handles the update and fixed update methods of all entities; Make sure this object is never destroyed.

## Entity Components
All entity components derive from the `EntityComponent` [abstract class](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract); Similarly to the [`Entity`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Entity) class, the same [Unity MonoBehaviour methods](https://docs.unity3d.com/Manual/ExecutionOrder.html) are replaced with an overridable alternative.
Entity Components can be drawn from an entity by using the `Entity.GetEntityComponent<T>` method, which is a more optimal version of Unity's `GetComponent<T>`.
The EntityComponent class comes with Pointer values like EntityComponent.Position, as well as EntityComponent.EntityMain, which points to the parent [`Entity`](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Entity) script that doesn't require any specific execution order to be used. (meaning it can be used even inside `EntityComponent.OnAwake()`).

## Statistics System
The ES implements an advanced stats system, which is used to add/remove stat-like numbers from your entity, which can range anywhere from movement speed and gravity to attack speed and damage (this can get very specific, imagination is the limit); Statistics are accessed inside the `Stats` class, created automatically inside an `Entity` as `Entity.Stats`.

For more info, see the [Wiki page on statistics (WIP)](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/).

## Instantiation
To instantiate an entity, you can do it in two different ways:
* Prefabbed
* From Scratch

To instantiate a prefabbed entity, take a reference to an existing entity from your prefabs and call `EntityManager.New(Entity, Vector3, Quaternion)`

Example:
```cs
using UnityEngine;
using WarWolfWorks.EntitiesSystem;

namespace AwesomeJoJoGame.EntitiesSystem
{
    public sealed class PlayerSetter : MonoBehaviour
    {
        [SerializeField]
        private Entity PlayerPrefab;

        public static Entity CurrentPlayer { get; private set; }

        private void Awake()
        {
           CurrentPlayer = EntityManager.New(PlayerPrefab, Vector3.zero, Quaternion.identity);
        }
    }
}
```

The second way to instantiate an entity is to instantiate it from a specified type, with all types of components given as arguments, using the `EntityManager.New<T>(Vector3, Quaternion, string, Type[], Type[])` method. (There are two Type arrays, with the first one being any EntityComponent type, and the second one being any non-EntityComponent MonoBehaviour type)

Example:
```cs
using UnityEngine;
using WarWolfWorks.EntitiesSystem;

namespace AwesomeJoJoGame.EntitiesSystem
{
    public sealed class PlayerSetter : MonoBehaviour
    {
        public static Player Player { get; private set; }

        private void Awake()
        {
            Player = EntityManager.New<Player>(Vector3.zero, Quaternion.identity, "Player",
                new Type[] { typeof(PlayerMovement), typeof(EntityHealth), typeof(EntityRotation) },
                new Type[] { typeof(SpriteRenderer), typeof(PlayerRotation), typeof(BoxCollider2D) });
        }
    }
}
```

## Existing/Premade Entity Components
The ES also contains pre-existing EntityComponents to further cut your development time using the entity system; Currently, all available pre-made scripts are:
* [EntityHealth](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(sealed)](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
* [EntityAttack](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(sealed)](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
* [EntityRotation](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(sealed)](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
* [EntityMovement](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(abstract)](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/abstract)
* [EntityMovement2D](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(inheritable)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/inheritance)
* [EntityMovement3D](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(inheritable)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/inheritance)
* [EntityStatusApplier](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(sealed)](https://docs.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/sealed)
* [Inventory](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(inheritable)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/inheritance)
* [FlexibleInventory](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/) [(inheritable)](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/inheritance)