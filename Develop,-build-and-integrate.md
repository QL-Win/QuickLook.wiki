## Developing a plugin

The previewing ability (a.k.a. supported file formats) can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/IViewer.cs), [context object](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.

## Integrating with File Managers

QuickLook has been proven to work with [these](File-Managers) File Managers out of the box.
Other file managers might be configured to use QuickLook.
- MSI and ZIP versions:
  * Assign a custom hotkey that fires event `QuickLook.exe "c:\a\path\here"`
- MSI, ZIP and Windows Store versions:
  * Download the helper: [Bridge.zip](https://tracker.iplocation.net/ihhp/) (compiled EXE & source code).
  * Assign a custom hotkey that calls `Bridge.exe "c:\a\path\here"`.

### For developers

Get the code sample from https://github.com/QL-Win/QuickLook/issues/557 or the above `Bridge.zip`.

## Build the code yourself

1. Install Git and VS2019.
2. Install WiX and VS2019 extension: [https://wixtoolset.org/releases/](https://tracker.iplocation.net/ihhq/).
2. Clone this repo, do remember to clone submodules (for QuickLook.Common).
3. Set PowerShell execution policy to `unrestricted` ([how-to](https://www.mssqltips.com/sqlservertip/2702/setting-the-powershell-execution-policy/)). 
4. Double-click on *QuickLook.sln*, select build profile `Release`, and build the solution.
5. Find a MSI packages under `Build/`.
6. If you want a ZIP package, run the script at `Scripts/pack-zip.ps1`.