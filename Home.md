# Welcome to the WarWolfWorks-x-Unity wiki! 
In here, we will cover all parts of the library with detailed explanations and examples. This project was made entirely by WhiteWarriorWolf, the owner of WarWolfWorks over the course of around 5 months.

## First things first, What is the WarWolfWorks library?
The WarWolfWorks library is a Unity extension/plugin which is used to drastically reduce the boilerplate usually met when creating a new project, as well as provide general utility to help you throughout your development cycle.

Currently, the WarWolfWorks library's key points are:
* [Full-Fledged Entity system](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Entity-System): An Entity system to [make your game's code as reusable and reliable as possible](https://en.wikipedia.org/wiki/Composition_over_inheritance), with pre-made systems like EntityMovement2D/3D, EntityAttack, EntityHealth, etc...
* [Customizable input system](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Default-Keys): Named under the [static class](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/static-classes-and-static-class-members) `DefaultKeys`, it is a Input-detection system which works exactly like Unity's [Input](https://docs.unity3d.com/ScriptReference/Input.html) class, with the difference being that input is drawn from a string value, where the string value is assigned with a keycode. All string entries are customizable through the Unity Editor by going into the WarWolfWorks>Default Keys Customizer menu, or through code.
* [AdvancedDebug](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/AdvancedDebug-(WIP)): AdvancedDebug (as it's name suggests) is an advanced version of the [Debug](https://docs.unity3d.com/ScriptReference/Debug.html) class, which is customizable through the Unity Editor in the WarWolfWorks>Settings menu. It includes layer-based debugging, colored messages (for log, logwarning and logerror), as well as utility methods like `AdvancedDebug.LogException(Exception e)`.
* [Hooks](https://github.com/WhiteWarriorWolf/WarWolfWorks-x-Unity/wiki/Hooks): Hooks is a static class with over 350 methods and properties for utility, with most of them being segregated into nested classes. (All classes are: Random, Streaming, RijndaelEncryption, LocalEncryption, Ciphers, Cursor, Enumeration, Vectors, RPhysics, WWWMath, Disappointment, Rendering, Text and Colors)

## Getting Started
First, you need to clone the depository, copy the "Plugins" folder, and paste it inside your project's Assets folder; Once you have done that, Unity will start compiling for up to a minute.
After Unity finishes compiling, you will see a new menu bar at the top called WarWolfWorks; Click on the WarWolfWorks>Settings options.

![](https://puu.sh/F8XcC.png)

You will be greeted with the library's options menu

![](https://puu.sh/F8Xk1.png)

Here, you need to set-up the Utility Canvas, so that the given canvas is detected when the game is launched. If you're unsure of how you would want to set it up, simply choose the INSTANTIATE_NEW option, then click apply.

That's it! You can now use the WarWolfWorks library as you see fit!
