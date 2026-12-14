## Developing a plugin

The previewing ability (a.k.a. supported file formats) can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/IViewer.cs), [context object](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.

## Integrating with File Managers

QuickLook has been proven to work with [these](File-Managers) File Managers out of the box.
Other file managers might be configured to use QuickLook.

### Recommended: QuickLook SDK (protocol 2)

For application authors, use the official [[SDK]] (C / C++ / C# / Rust). It drives the preview window over [interop protocol 2](Interop-Protocol), with automatic fallback to older QuickLook builds.

Typical wiring:

| In your application | Call |
| --- | --- |
| Space on the focused item | toggle |
| Selection changed | switch |
| Esc while a preview is open | close |

See [[SDK]] for language samples and smoke examples, and [[Interop Protocol]] for the wire format (including PowerShell / Python snippets).

### Hotkey / helper (no code)

- MSI and ZIP versions:
  * Assign a custom hotkey that fires `QuickLook.exe "c:\a\path\here"`
- MSI, ZIP and Windows Store versions:
  * Download the helper: [Bridge.zip](https://github.com/QL-Win/QuickLook/files/3929358/Bridge.zip) (compiled EXE & source code).
  * Assign a custom hotkey that calls `Bridge.exe "c:\a\path\here"`.

Legacy notes and older samples: https://github.com/QL-Win/QuickLook/issues/557

## Build the code yourself

1. Install Git, VS2022 and [Windows SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-sdk/).
2. Install WiX and VS2022 extension: https://github.com/wixtoolset/wix3/releases.
2. Clone this repo, do remember to clone submodules (for QuickLook.Common).
3. Set PowerShell execution policy to `unrestricted` ([how-to](https://www.mssqltips.com/sqlservertip/2702/setting-the-powershell-execution-policy/)). 
4. Double-click on *QuickLook.sln*, select build profile `Release`, and build the solution.
5. Find a MSI packages under `Build/`.
6. If you want a ZIP package, run the script at `Scripts/pack-zip.ps1`.

### How to use the latest winmd?

Example:

```xml
<ItemGroup>
    <Reference Include="windows">
        <HintPath>$(SystemRoot)\..\Program Files (x86)\Windows Kits\10\UnionMetadata\10.0.26100.0\Facade\windows.winmd</HintPath>
    </Reference>
    <Reference Include="Windows.Foundation.FoundationContract">
        <HintPath>$(SystemRoot)\..\Program Files (x86)\Windows Kits\10\References\10.0.26100.0\Windows.Foundation.FoundationContract\4.0.0.0\Windows.Foundation.FoundationContract.winmd</HintPath>
    </Reference>
    <Reference Include="Windows.Foundation.UniversalApiContract">
        <HintPath>$(SystemRoot)\..\Program Files (x86)\Windows Kits\10\References\10.0.26100.0\Windows.Foundation.UniversalApiContract\19.0.0.0\Windows.Foundation.UniversalApiContract.winmd</HintPath>
    </Reference>
</ItemGroup>
```
### How to build a exe type installer?

We use the [MicaSetup](https://github.com/lemutec/MicaSetup) to build a exe type installer. The config file is [micasetup.json](https://github.com/QL-Win/QuickLook/blob/master/Build/micasetup.json) and the build script is [micasetup.cmd](https://github.com/QL-Win/QuickLook/blob/master/Build/micasetup.cmd).

