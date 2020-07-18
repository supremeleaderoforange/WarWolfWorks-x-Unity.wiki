[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Vectors` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based Vector values and positions.

## Public Methods
### `Vector3 Average(Vector3[])`
Returns the average Vector3 value of all Vector3 values given.
### `float AverageValue(Vector3, bool)`
Returns x + y + z / 3 if bool value is true, otherwise returns x + y / 2.
### `Vector3 Clamp(Vector3, Vector3, Vector3)`
Clamps a given Vector3 value.
### `Vector3 Clamp(Vector3, float, float, float, float, float, float)`
Clamps a given Vector3 value.
### `Vector2 Clamp(Vector2, float, float, float, float)`
Clamps a given Vector2 value.
### `Vector3 DirectionTowards(Vector3, Vector3)`
Returns the direction from towards a vector.
### `float DistanceBetween(Vector2, Vector2, Axis)`
Returns the distance between two vectors of a specified axis.
### `float DistanceBetween(Vector2, Vector2)`
Pointer to UnityEngine.Vector2.Distance(Vector2,Vector2).
### `float DistanceBetween(GameObject, GameObject)`
Evaluates the distance between two GameObjects.
### `Vector3 EulerRotateTowards(Vector3, Vector3, float)`
Pointer to UnityEngine.Quaternion.RotateTowards(Quaternion, Quaternion, float).
### `GameObject[] GetAllWithinDistance(Vector3, float, string)`
Retrieves ALL GameObjects within a radius, based on their tag. (VERY slow, avoid using in Update methods)
### `T[] GetAllWithinDistance<T>(Vector3, float, IEnumerable<T>) where T : Component`
Gets all components who's .transform.position is within center by radius.
### `GameObject[] GetAllWithinDistance(Vector3, float, string[])`
Retrieves ALL GameObjects within a radius, based on their tag. (VERY slow, avoid using in Update methods)
### `T[] GetAllWithinRange<T>(Vector3, FloatRange, IEnumerable<T>) where T : Component`
Gets all components who's .transform.position is within center by range.
### `Vector4 GetAnchoredPosition(RectTransform)`
Returns the Anchored position of a RectTransform in Vector4, where:
x = anchorMin.x,
y = anchorMin.y, 
z = anchorMax.x, 
w = anchorMax.y.
### `Vector2 GetAspectRatio()`
Gets the aspect ratio of the game in Vector2.
### `Vector2 GetAspectRatio(Resolution)`
Gets the aspect ratio of a given Resolution.
### `T GetClosestToDistance<T>(float maxDistance, Vector3 center, ICollection<T> collection) where T : Component (obsolete)`
Obsolete, Use GetClosestToPoint<T>(Vector3,float,IEnumerable<T>) where T : Component instead.
### `GameObject GetClosestToPoint(Vector3, float)`
Gets the closest gameobject to the given point within a maximum distance.
### `T GetClosestToPoint<T>(Vector3, float, IEnumerable<T>) where T : Component`

### `GameObject GetClosestToPoint(Vector3, float, GameObject[])`

### `T[] GetClosestToPosition<T>(Vector3, IEnumerable<T>, int) where T : Component`

### `T[] GetFurthestFromPosition<T>(Vector3, IEnumerable<T>, int) where T : Component`

### `Vector2 HighestValue(Vector2)`

### `bool IsApproximate(Vector3, Vector3, Vector3)`

### `bool IsInsideBounds(Vector3, Vector3, float)`

### `bool IsInsideBounds(Vector2, Vector2, Vector2)`

### `bool IsInsideBounds(Vector3, Vector3, Vector3)`

### `bool IsInsideBounds(Vector2, Vector4)`

### `bool IsInsideBoundsOld(Vector3 position, Vector3 center, Vector3 size)`

Obsolete, use IsInsideBounds(Vector3, Vector3, Vector3) instead.

### `Vector2 LowestValue(Vector2)`

### `Vector2 MiddleMan(Vector2, Vector2, float = 0.5F)`

### `Vector3 MoveTowardsAccelerated(Transform, Transform, float, float)`

### `Vector3 MoveTowardsAccelerated(Vector3, Vector3, float, float)`

### `Vector3 Reformalize(Vector3)`

### `Vector3 RotatePointAroundPivot(Vector3, Vector3, Vector3)`

### `Vector3 RotatePointAroundPivot(Vector3, Vector3, Quaternion)`

### `void SetAllAnchoredUIFitHorizontal(IEnumerable<RectTransform>, float)`

### `void SetAllAnchoredUIFitHorizontal(IEnumerable<RectTransform>)`

### `void SetAllAnchoredUIFitVertical(IEnumerable<RectTransform>, float)`

### `void SetAllAnchoredUIFitVertical(IEnumerable<RectTransform>)`

### `void SetAnchoredUI(RectTransform, float, float, float, float)`

### `void SetAnchoredUI(RectTransform, Vector2, Vector2)`

### `void SetAnchoredUI(RectTransform, Vector4)`

### `Vector3 Snap(Vector3, float, bool, bool, bool)`

### `Vector3 Snap(Vector3, float)`

### `Vector3Int ToInt(Vector3)`

### `Vector3 ToIntNormal(Vector3, bool, bool, bool)`

### `Vector3 ToIntNormal(Vector3)`

### `Vector2 Vector3D(Vector3)`

### `Vector2Int VectorIntConverter(Vector2)`

## Public Fields/Properties/Constants
### `Vector2[] VerticalSides2D { get; }`
Returns in order: Vector2.up, Vector2.down.
### `Vector2[] MainDirections2D { get; }`
Returns in order: Vector2.right, Vector2.up, Vector2.left, Vector2.down.
### `Vector2[] DiagonalDirections2D { get; }`
Returns in order: Vector2.one, new Vector2(-1f, 1f), -Vector2.one, new Vector2(1f, -1f).
### `Vector2[] AllDirections2D { get; }` 
Returns in order: Vector2.right, Vector2.one, Vector2.up, new Vector2(-1f, 1f), Vector2.left, -Vector2.one, Vector2.down, new Vector2(1f, -1f).
### `Vector3[] AllDirections { get; }`
Returns in order: Vector3.back, Vector3.down, Vector3.forward, Vector3.left, Vector3.one, Vector3.right, Vector3.up.
### `Vector2[] HorizontalSides2D { get; }`
Returns in order: Vector2.left, Vector2.right.