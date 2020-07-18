[Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks)' `Text` [nested class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/nested-types) contains all utility methods based around text and string values.

## Public Methods
### `string Cutout(string, string, string)`
Cuts out a string value from a given original string.
### `string Cutout(string, char, char)`
Cuts out a string value from a given original string.
### `bool IsHiragana(string)`
Returns true if the given string value has Hiragana characters.
### `bool IsJapanese(string)`
Returns true if the given string contains either hiragana, katakana, kanji or any mix of these.
### `bool IsKanji(string)`
Returns true if the given string value has Kanji characters.
### `bool IsKatakana(string)`
Returns true if the given string value has Katakana characters.
### `string StringWrapper(string, (char, char))`
Wraps a string between two characters.
### `string StringWrapper(string, char, char)`
Wraps a string between two characters.
### `string ToRainbow(string, int, Color[])`
Puts a string value into a rainbow color using Unity's Rich Text format.
Note: Before 6.0, this method required a string value to contain "(Color=Rainbow)" and "(/Color=Rainbow)"; Since 6.0, this will convert the entirety of the text given regardless of it's contents.
### `string ToRainbow(string, int, Color[], int)`
Puts a string value into a rainbow color using Unity's Rich Text format with a starting point offset for indexation.

## Public Fields/Properties/Constants
### `readonly Regex Is_InterfaceFile_Name`
A regex expression used to match a given string as an acceptable interface name. (Used for files, as .cs is also counted as true)
Expression: "^I[A-Z].+$"
### `readonly Regex Is_Interface_Name`
A regex expression used to see if a given string is an acceptable interface name. (Used for full names only, .cs and other extensions is counted as invalid)
Expression: "^I[A-Z][a-zA-Z]+$"
### `const string RainbowTextStarter (obsolete)`
Used for the ToRainbow method before 6.0; Since 6.0, this field is obsolete.
### `const string RainbowTextEnder (obsolete)`
Used for the ToRainbow method before 6.0; Since 6.0, this field is obsolete.