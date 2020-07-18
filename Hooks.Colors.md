[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Colors` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based on color.

## Public Methods
### `string ColorToHex(Color)`
Returns the [Hexcode](https://en.wikipedia.org/wiki/Web_colors#HTML_color_names) of a color. (Pointer to [`UnityEngine.ColorUtility.ToHTMLStringRGB(Color)`](https://docs.unity3d.com/ScriptReference/ColorUtility.ToHtmlStringRGB.html))
### `Color MiddleMan(Color, Color)`
Returns the average of two colors.
### `Color MiddleMan(Color, Color,`[`[float = 0.5f]`](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/named-and-optional-arguments#optional-arguments)`)`
Returns a point between two colors in percent (0f-1f).
### `Color MiddleMan(IEnumerable<Color>)`
Returns the average color of all colors inside a collection.
### `Color Reverse(Color)`
Returns the inverse of a color.
### `Color ToAbsoluteNegative(Color)`
Returns the negative of a color. (If a value was already negative, it will be kept negative)
### `Color ToNegative(Color)`
Returns the negative of a color. (If a value was already negative, it will be turned into a positive value)

## Public Fields/Properties/Constants
### `Color[] PrimaryColors (readonly)`
Returns in order: Color.red, Color.yellow, Color.blue.
### `Color[] MainColors (readonly)`
Returns in order: Color.red, Color.yellow, Color.cyan, Color.blue, Color.magenta.
### `Color[] RainbowColors (readonly)`
Returns all colors of the rainbow in descending order.
### `Color Tangelo (readonly)`
Returns the [tangelo](https://www.colorhexa.com/f94d00) color.
### `Color Orange (readonly)`
Returns the [orange](https://www.colorhexa.com/ffa500) color.
### `Color Crimson (readonly)`
Returns the [crimson](https://www.colorhexa.com/dc143c) color.
### `Color Pink (readonly)`
Returns the [pink](https://www.colorhexa.com/ffc0cb) color.
### `Color MidnightBlue (readonly)`
Returns the [pink](https://www.colorhexa.com/191970) color.