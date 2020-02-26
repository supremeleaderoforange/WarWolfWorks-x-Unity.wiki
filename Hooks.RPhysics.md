[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `RPhysics` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around raycasting.

## Public Methods
### `RaycastHit2D RayCastSingle(Vector2, Vector2, float, string[])`
Casts a single 2D raycast and returns it.
### `RaycastHit RayCastSingle(Vector3, Vector3, float, string[])`
Casts a single raycast and returns it.
### `RaycastHit2D[] RayCastSides(Vector2, Vector2[], float, string[])`
Casts multiple 2D raycasts and returns all of them.
### `RaycastHit2D[] RayCastSides(Vector2, Vector2[], float, string[], ref int)`
Casts multiple 2D raycasts and returns all of them; ref int returns the index of the raycast that hit closest to the center.
### `RaycastHit2D[] RayCastSides(Transform, Vector2[], float, string[], bool)`
Casts multiple 2D raycasts and returns all of them; Transform given is the center of the raycasts, bool is directions of raycasts based on local or world rotation of the Transform given, if true: local, if false: world.
### `RaycastHit2D[] RayCastSides(Transform, Vector2[], float, string[], bool)`
Casts multiple 2D raycasts and returns all of them; Transform given is the center of the raycasts, bool is directions of raycasts based on local or world rotation of the Transform given, if true: local, if false: world. ref int is the index of the raycast that hit the closest to the Transform.
### `RaycastHit[] RayCastSides(Vector3, Vector3[], float, string[])`
Casts multiple raycasts and returns them.