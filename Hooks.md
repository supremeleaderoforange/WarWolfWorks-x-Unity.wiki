`Hooks`, also known as Utilities, also known as what we need but do not deserve, is a class with hundreds of utility methods ranging from rendering, to raycasting, enumeration, physics, streaming, encrypting, mathematics, etc... With all methods being separated into nested classes for readability.

To use `Hooks`, make sure to include
```cs
using WarWolfWorks.Utility;
```
At the top of your script.

## Nested Classes
* [Ciphers](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Ciphers): Contains methods to help you with string encryption by cyphers.
* [Colors](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Colors): Contains utility methods for colors.
* [Cursor](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Cursor): Contains utility methods for the cursor/pointer.
* [Disappointment](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Disappointment): Contains...I don't think you can call them "Utility" methods, can you?
* [Enumeration](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Enumeration): Utility class based around lists, arrays, IEnumerators and other collections.
* [LocalEncryption](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.LocalEncryption): Encrypts string based on local machine encryption.
* [Random](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Random): Randomness personified!
* [Rendering](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Rendering): Utility based around rendering and cameras.
* [RijndaelEcryption](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.RijndaelEncryption): Encrypts a string based on the Rijndael algorithm. (Used primarily for obfuscation)
* [RPhysics](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.RPhysics): Utility class based around raycasting and physics.
* [Streaming](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Streaming): Utility class which contains various utilities for Streaming, as well as a full-fledged Save system.
* [Text](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Text): Utility class for string manipulation.
* [Vectors](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.Vectors): Utility class for positions and [Unity Vectors](https://docs.unity3d.com/Manual/UnderstandingVectorArithmetic.html).
* [WWWMath](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks.WWWMath): Mathematics! Yay!

## Public Methods
**_These do not include Extention methods that point to nested class methods_**
### `void AddEventTriggerListener(EventTrigger, EventTriggerType, Action<BaseEventData>)`
Adds a Unity event to an [`EventTrigger`](https://docs.unity3d.com/Manual/script-EventTrigger.html).
### `T[] ArrayMerger<T>(T[], T[])`
Merges two arrays into one.
### `void CallMethod(object, string, object[])`
Attempts to call the method of a given object through reflection.
### `void CallMethod(object, string, object[], BindingFlags)`
Attempts to call the method of a given object through reflection with custom flags.
### `void CallStaticMethod(Type, string, object[], BindingFlags)`
Attempts to call a static method through reflection.
### `void CheckForMainThread()`
Looks of the current thread is the main thread; If not, it will throw a [WWWException](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/WWWException).
### `T ConvertEnum<T>(int) where T : struct,`[`IConvertible`](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible?view=netframework-4.8)
Converts an int value into the given generic T type of enum.
### `void CopyMemory(IntPtr, IntPtr, uint)`
Extern method pointer to [kernel32.dll's CopyMemory function](https://docs.microsoft.com/en-us/previous-versions/windows/desktop/legacy/aa366535(v=vs.85)).
### `void DestroyObject<T>(T) where T : UnityEngine.Object`
Destroys a [UnityObject](https://docs.unity3d.com/ScriptReference/Object.html).
### `float EnumerableConcat(IEnumerable<float>)`
Merges all float values into one.
### `float  EnumerableConcat(float, IEnumerable<float>)`
Merges all float values into one with an origin point.
### `int EnumerableConcat(IEnumerable<int>)`
Merges all int values into one.
### `int EnumerableConcat(int, IEnumerable<int>)`
Merges all int values into one with an origin point.
### `string EnumerableConcat(IEnumerable<string>)`
Merges all string values into one.
### `string EnumerableConcat(string, IEnumerable<string>)`
Merges all string values into one with an origin point.
### `bool EnumerableContains<T>(IEnumerable<T>, IEnumerable<T>)`
Returns true if the second [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=netframework-4.8) contains any element of the first.
### `bool EnumerableContains<T>(IEnumerable<T>, T)`
Returns true if the [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=netframework-4.8) given contains object T.
### `string[] EnumerableToString<T>(IEnumerable<T>)`
Calls [`ToString()`](https://docs.microsoft.com/en-us/dotnet/api/system.object.tostring?view=netframework-4.8) method of all items and returns them as an array.
### `float[] Get2DRotationsAroundPoint(float, int,`[`[float = 360]`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments#optional-arguments)`)`
Returns a list of rotations based around the amount given; amount 2 would return 0 and 180, 3 would return 0, 120 and 240, 4 would return 0, 80, 160 and 240, etc...
### `TValue GetAttributeValue<TAttribute, TValue>(Type, Func<TAttribute, TValue>) where TAttribute :`[`Attribute`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/attributes/)
Returns an attribute value based on type and func given.
### `KeyCode GetKeyStroke(int)`
Returns the first key pressed in the same frame as this method is called; int determines the type of press:

0: Held

1: Pressed

2: Released
### `Transform GetOldestParent(Transform)`
Returns the oldest parent of a child transform.
### `Transform GetParent(Transform)`
Returns the parent of a transform. (If null, returns the transform itself)
### `Sprite GetSpriteFromSpriteSheet(string, string)`
Gets the sprite of a multi-sprite spritesheet. (Spritesheet must be inside a resources folder)
### `bool HasMethod(object, string)`
Returns true if through reflection a method under given name was found inside the given object.
### `bool Implements(Type, Type)`
Returns true if the first type implements the second.
### `bool ImplementsGeneric(Type, Type)`
Returns true if the first type implements the second. (second type must be a generic type)
### `bool IsEmpty<T>(IEnumerable<T>)`
Returns true if the [`IEnumerable`](https://docs.microsoft.com/en-us/dotnet/api/system.collections.ienumerable?view=netframework-4.8) or all of it's elements are null.
### `bool IsSubclassOf(Type, Type)`
Returns true if the first type is of subtype given.
### `int LayerNameToIndex(string)`
Converts given layermask name into it's layer.
### `bool ListContainsType<T>(List<T>, Type)`
Returns true if the given list contains a specified type.
### `int MaskGetter(int[])`
Returns the LayerMask int value of all layers.
### `int MaskToLayer(int)`
Converts given bitmask to it's layer number.
### `GameObject ObjectParent(GameObject)`
Returns the parent GameObject of a given child GameObject.
### `T Parse<T>(string) where T : System.Enum`
Parses a string value to an Enum value.
### `T? ParseNullable<T>(string) where T : struct`
Attempts to parse a string value into an Enum value; If unsuccessful, returns null.
### `Type ParseType(string)`
Tries to parse a type with System.Type.GetType(System.String); if it fails, it then tries to itterate through every Assembly inside [`System.AppDomain.CurrentDomain`](https://docs.microsoft.com/en-us/dotnet/api/system.appdomain.currentdomain?view=netframework-4.8) to parse the given typeName.
### `List<Type> ParseTypes(IEnumerable<string>)`
Itterates through each string and uses Hooks.ParseType(string).
### `Result PushAnsiStringToClipboard(string)`
Pushes an ANSII string to clipboard. (Ctrl+C basically)
### `Result PushStringToClipboard(string)`
Pushes a standard string to clipboard.
### `Result PushUnicodeStringToClipboard(string)`
Pushes a Unicode string to clipboard.
### `string RemoveArrayFromString(string, IEnumerable<string>)`
Removes all entries inside the given IEnumerable<string> from string.
### `RemoveElement(ref List<int>, int)`
Removes element at given index from a referenced list.
### `List<T> RemoveNull<T>(this List<T>)`
Returns a list with all null elements removed (if any).
### `T ReturnFromEnumerable<T>(IEnumerable<T>, T)`
Returns an item from the given collection.
### `Quaternion RotateTo(Vector3, Vector3, bool)`
Creates a rotation from original position to destination.
### `Quaternion RotateToNormalized(Vector3, Vector3)`
Equivalent to UnityEngine.Quaternion.LookRotation(Vector3) with both vectors being normalized before calculation.
### `Quaternion RotateTowards2D(Vector2, Vector2, bool, float)`
Creates a rotation from a center position to a destination using Atan2.
### `ICollection<T> SetCollectionSizeIfNull<T>(ICollection<T>, int)`
Returns a new System.Collections.Generic.ICollection`1 of given size if collection passed was null.
### `void StartCoroutine(MonoBehaviour, IEnumerator, ref bool)`
Starts a singleton pattern coroutine.
### `void StopCoroutine(MonoBehaviour, IEnumerator, ref bool)`
Stops a singleton pattern coroutine.
### `byte[] ToByteArray(string)`
Equivalent to ASCII System.Text.Encoding.GetBytes(System.Char[]).
### `Queue<T> ToQueueSized<T>(IEnumerable<T>, int, bool)`
Takes a specified amount of elements of the given collection and puts them as a generic Queue.
### `Stack<T> ToStackSized<T>(IEnumerable<T>, int, bool)`
Takes a specified amount of elements of the given collection and puts them as a generic Stack.
### `string ToStringFromBytes(this byte[])`
Equivalent to ASCII System.Text.Encoding.GetString(System.Byte[]).
### `GameObject TrueParent(GameObject)`
Returns the oldest parent in the hierarchy of the given child object.

## Public Properties/Fields
### `const string TAG_PLAYER`
Returns the Player default tag.
### `float FixedFullSecond (get-only)`
Returns Time.fixedDeltaTime * 60.
### `IEnumerable<MethodInfo> HooksMethods`
[MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netframework-4.8) of all methods inside Hooks (excluding nested classes).
### `IEnumerable<MethodInfo> FullMethods (get-only)`
[MethodInfo](https://docs.microsoft.com/en-us/dotnet/api/system.reflection.methodinfo?view=netframework-4.8) of all methods inside Hooks (including nested classes).