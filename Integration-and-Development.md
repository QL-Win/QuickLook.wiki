QuickLook works with [these](File-Managers) File Managers out-of-box.

The previewing ability can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/IViewer.cs), [context object](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.

## Integrating with File Managers

### From the command line

*Note: does not work for Windows Store version of QuickLook*

Assign a custom hotkey that fires event `QuickLook.exe "C:\path\to\your\file.txt"`.


### Via Named Pipe

Code sample here: https://github.com/QL-Win/QuickLook/issues/557