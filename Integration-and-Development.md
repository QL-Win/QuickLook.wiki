QuickLook works with [these](File-Managers) File Managers out-of-box.

The previewing ability can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/IViewer.cs), [context object](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.

## Integrating with File Managers

### From the command line (MSI and ZIP versions)

Assign a custom hotkey that fires event `QuickLook.exe "c:\a\path\here"`.

### From the command line (MSI, ZIP, and Windows Store versions)

1. Download the helper: [Bridge.zip](https://github.com/QL-Win/QuickLook/files/3929358/Bridge.zip) (complied EXE & source code).
2. Assign a custom hotkey that calls `Bridge.exe "c:\a\path\here"`.


### For developers

Get the code sample from https://github.com/QL-Win/QuickLook/issues/557 or the above `Bridge.zip`.
