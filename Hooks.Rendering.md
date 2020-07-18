[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Rendering` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based on rendering and layers.

## Public Methods
### `bool IsFullyVisible(RectTransform)`
Returns true if the given RectTransform is fully visible in anchored position bounds.
### `bool IsVisible(RectTransform)`
Returns true if the given RectTransform is visible.
### `IsVisibleFrom(Renderer, Camera)`
Returns true if the Renderer is visible to the Camera.
### `string[] LayerIdsToNames(int[])`
Returns an array of layer string taken from their indexes.
### `int LayerNameToIndex(string)`
Returns the layer index of a named layer.
### `int MaskGetter(int[])`
Returns the layermask of all given layers.
### `int MaskToLayer(int)`
Returns the layermask of a bitmask.
### `void Shake(MonoBehaviour, Vector3, Vector3, float, float, float, Hooks.Rendering.RotationShakeType)`
Shakes a [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) and a [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) to simulate shaking. [Vector3](https://docs.unity3d.com/ScriptReference/Vector3.html) and [Quaternion](https://docs.unity3d.com/ScriptReference/Quaternion.html) given must be [properties](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/properties) or this method will not work.