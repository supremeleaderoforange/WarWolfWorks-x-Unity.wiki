The DefaultKeys [static class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) is a utility class used to assign a multitude of string values with a [`KeyCode`](https://docs.unity3d.com/ScriptReference/KeyCode.html) value, then use the string value to read the input instead of a raw [`KeyCode`](https://docs.unity3d.com/ScriptReference/KeyCode.html) value.

## Setup
To set-up your keys, go to WarWolfWorks>Default Keys Customizer:

![](https://puu.sh/F8ZmQ.png)

You will be greeted with the Default Keys Customizer menu, which at first should look like this:

![](https://puu.sh/F8ZmV.png)

In here, you can add/remove entries, as well as modify them.
Let's add four entries, and name them "Up", "Down", "Left" and "Right"; Then, let's assign them with the [`KeyCode`](https://docs.unity3d.com/ScriptReference/KeyCode.html) value of W, S, A and D respectively.
At the end, your customizer should look like this:

![](https://puu.sh/F8ZoR.png)

Now let's make a simple movement script:
```cs
using UnityEngine;
using WarWolfWorks.Utility;

namespace AwesomeJoJoGame.SomeSubCategoryOfZaWorudo
{
    [RequireComponent(typeof(Rigidbody2D))]
    public class Movement : MonoBehaviour
    {
        private Rigidbody2D Rigidbody;

        [SerializeField]
        private float Speed;

        private void Awake()
        {
            Rigidbody = GetComponent<Rigidbody2D>();
        }

        private void Update()
        {
            Rigidbody.velocity = Vector2.zero;
            Vector2 toMove = Vector2.zero;

            if (DefaultKeys.GetKey("Up"))
                toMove = new Vector2(toMove.x, toMove.y + Speed);
            if (DefaultKeys.GetKey("Down"))
                toMove = new Vector2(toMove.x, toMove.y - Speed);
            if (DefaultKeys.GetKey("Left"))
                toMove = new Vector2(toMove.x - Speed, toMove.y);
            if (DefaultKeys.GetKey("Right"))
                toMove = new Vector2(toMove.x + Speed, toMove.y);

            Rigidbody.velocity = toMove;
        }
    }
}
```

The object on which you place this script will now move when you press WASD!
Now you can go back to the Default Keys Customizer, change all the entries to different key codes, and pressing those new keys will make the object move without requiring you to change the code in any way.

## Optimization System
When you launch your game, the Default Keys Customizer will no longer allow you to modify the keys for as long as the game is running; The reason for that is because your keys are saved inside _StreamingAssets/DefaultKeys.kfidk_, when you modify those keys, you are modifying them by directly writing into that file (`DefaultKeys` is using `Hooks.Streaming` to save/load keys), which isn't too bad if you're adding/removing them when nothing happens, however reading keys off a file every single in-game frame would be extremely un-optimal, so when your game launches, default keys stores every single entry in a list, which then gets called instead of reading the file directly.

The optimization system can be manually enabled/disabled by calling `DefaultKeys.Optimize()`/`DefaultKeys.Unoptimize()`, however I would strongly suggest you not touch those, especially if you don't know what you're doing.

## Public Methods
### `void Optimize()`
Manually enables the Optimization System.

### `void Unoptimize()`
Manually disables the Optimization System.

### `void Reoptimize()`
Restarts the optimization system.

### `KeyCode GetDatabaseKey(string)`
Returns a database's keycode value by it's name.

### `List<KeyCode> GetDatabaseKey(params string[])`
Returns a list of KeyCodes through a given params of string values, similar to `DefaultKeys.GetDatabaseKey(string)`.

### `bool GetKey(string)`
Returns true if an entry with the given name is pressed.

### `bool GetKey(bool, params string[])`
Returns true if all keys given are pressed (if bool value passed was false) or if any given key is pressed (if bool value passed was true) 

### `bool GetKeyUp(string)`
Returns true if an entry with the given name is lifted.

### `bool GetKeyUp(bool, params string[])`
Returns true if all keys given are lifted (if bool value passed was false) or if any given key is lifted (if bool value passed was true) (Note: passing false requires all keys to be lifted in the same frame, making it almost impossible to make this method return true)

### `bool GetKeyDown(string)`
Returns true if an entry with the given name is first pressed.

### `bool GetKeyDown(bool, params string[])
Returns true if all keys given are first pressed (if bool value passed was false) or if any given key is first pressed (if bool value passed was true)

### `List<WKey> GetAllKeys()`
Returns all entries; WKey is a small struct which contains the value and the name.

### `bool KeyExists(string)`
Returns true if the passed key name exists in the database.

### `void AddKey(WKey)`
Adds a key to the database. (Does not work while Optimization is active)

### `void AddKey(string, KeyCode)`
Adds a key to the database. (Does not work while Optimization is active)

### `void ForceAddKey(string, KeyCode)`
Adds a key to the database. (Works while Optimization is active, it is less optimal however)

### `bool ChangeKeyName(string, string)`
Changes the name of an entry. (Does not work while Optimization is active)

### `void RemoveKey(string)`
Removes a key from the database.(Does not work while Optimization is active)

### `void ForceRemoveKey(string)`
Removes a key from the database.(Works while Optimization is active, it is less optimal however)

## Public Properties
### `bool IsOptimized`
Returns true if Optimization system is enabled.