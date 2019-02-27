QuickLook works with [these](File-Managers) File Managers out-of-box.

It also can be used together with other File Managers via a custom hotkey that fires event `QuickLook.exe "C:\path\to\your\file.txt"`. **This trick does not apply on Windows Store version of QuickLook.**

The previewing ability can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook/blob/master/QuickLook/Plugin/IViewer.cs), [context object](https://github.com/xupefei/QuickLook/blob/master/QuickLook/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.