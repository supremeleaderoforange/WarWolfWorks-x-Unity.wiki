`AdvancedDebug` is a more advanced [`Debug`](https://docs.unity3d.com/ScriptReference/Debug.html) class; It's core focus is to provide more utility, as well as giving you a "selective debugging", by choosing on which layer you would want to debug your information, then enable/disable that layer.

To use `AdvancedDebug`, include
```cs
using WarWolfWorks;
```
At the top of your script.

## Setup
To set up your `AdvancedDebug`, go into the WarWolfWorks>Settings menu:

![](https://puu.sh/F8XcC.png)

The focus here is the **Advanced Debug Settings** section:

![](https://puu.sh/F9i1j.png) 

In here, you have 3 core options:

### Layers
In here, you have 33 possible layers on which you can debug your information, with layer 0 and 1's name being unchangeable, and layer 0 being always active. You can change the active state and name of all other layers.

### Debug Style
The debug style determines where AdvancedDebug pushes all messages:
* `DebugStyle.EDITOR_GAME_DEBUG`: Debugs both in the unity editor console and WarWolfWorks' in-game console.
* `DebugStyle.EDITOR_DEBUG_ONLY`: Debugs in the unity editor console only.
* `DebugStyle.IN_GAME_DEBUG_ONLY`: Debugs in the WarWolfWorks' in-game console only.
* `DebugStyle.DISABLED`: Disables all debugging.

For more info on the in-game console, check the wiki page on the [WarWolfWorks Console](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/In-Game-Console).

### Colors
_Self explanatory_

![](https://puu.sh/F9rD9.png)

## Use
You can use `AdvancedDebug` in the exact same way as you would `Debug`, with the only difference being the addition of the layer (either through index or name) at the end of all log methods:

**Debug:**
```cs
Debug.Log("This is a log message!");
```

**AdvancedDebug:**
```cs
AdvancedDebug.Log("This is a log message!", "Spam Layer");
```
_or_
```cs
AdvancedDebug.Log("This is a log message!", 3);
```

## Public Methods
### `void Log(object, int)`
Logs a message with the layer specified through index.
### `void Log(object, string)`
Logs a message with the layer specified through name.
### `void LogFormat(string, int, params object[])`
Logs a format message with the layer specified through index.
### `void LogFormat(string, string, params object[])`
Logs a format message with the layer specified through name.
### `void LogWarning(object, int)`
Logs a warning message with the layer specified through index.
### `void LogWarning(object, string)`
Logs a warning message with the layer specified through name.
### `void LogWarningFormat(string, int, params object[])`
Logs a format warning message with the layer specified through index.
### `void LogWarningFormat(string, string, params object[])`
Logs a format warning message with the layer specified through name.
### `void LogError(object, int)`
Logs an error message with the layer specified through index.
### `void LogError(object, string)`
Logs an error message with the layer specified through name.
### `void LogErrorFormat(string, int, params object[])`
Logs a format error message with the layer specified through index.
### `void LogErrorFormat(string, string, params object[])`
Logs a format error message with the layer specified through name.
### `void LogException(Exception)`
Logs an exception.
### `void LogIEnumerable<T>(IEnumerable<T>, int)`
Logs all elements inside an IEnumerable with the layer specified through index.
### `void LogIEnumerable<T>(IEnumerable<T>, string)`
Logs all elements inside an IEnumerable with the layer specified through name.
### `void LogDelegate(Delegate)`
Logs all method names inside a delegate.
### `bool LayerIsActive(int)`
Checks if layer under given index is active.
### `bool LayerIsActive(string)`
Checks if layer under given name is active.
### `void RefreshDebugger()`
Refreshes `AdvancedDebug` to be up-to-date with saved variables. Use in case `AdvancedDebug` behaves abnormally.

## Public Properties
### `DebugStyle DebugStyle (get-only)`
Current `DebugStyle` of `AdvancedDebug`.
### `Color InfoColor (get-only)`
Current Log color.
### `Color WarningColor (get-only)`
Current Warning color.
### `Color ErrorColor (get-only)`
Current Error color.

## Public Const Fields
### `int DEBUG_LAYER_EXCEPTIONS_INDEX`
Debug layer of exceptions.
### `string DEBUG_LAYER_EXCEPTIONS_NAME`
Debug name of exceptions.
### `int DEBUG_LAYER_WWW_INDEX`
Debug layer index reserved by the WarWolfWorks library.
### `string DEBUG_LAYER_WWW_NAME`
Debug layer name reserved by the WarWolfWorks library.