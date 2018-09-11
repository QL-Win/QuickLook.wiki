## List of plugins
Plugin | Downloadlink | Description
------ | :----------: | -----------
**[EpubViewer]** | [Download][1] | View `.epub` ebooks
**[OfficeViewer]** | [Download][2] | View `Word`, `Excel`, and `PowerPoint` files without installing MS Office
**[HelixViewer]** | [Download][3] | A plugin for viewing 3D models **!Beta & different installation procedure!**

[EpubViewer]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer
[1]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer/releases
[OfficeViewer]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer
[2]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer/releases
[HelixViewer]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer
[3]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer/raw/master/Build/Release/QuickLook.Plugin.HelixViewer.zip

_If you have developed a new plugin, feel free to add it here._

## How to install or upgrade a plugin

1. Download the plugin in `.qlplugin` format.
2. Ensure QuickLook is currently running, select the file and press <key>Spacebar</key>.
3. Click on the `Install` button, then restart QuickLook.

_Note:_ Upgrading is the same procedure as installing

## How to remove a plugin

1. Quit QuickLook.
2. Navigate to
    * (For `.msi` and `.zip` version) `%APPDATA%\pooi.moe\QuickLook\QuickLook.Plugin` folder.
    * (For Windows Store version) `%LOCALAPPDATA%\Packages\21090PaddyXu.QuickLook_egxr34yet59cg\LocalCache\Roaming\pooi.moe\QuickLook\QuickLook.Plugin` folder.
3. You should find several folders. Remove the one you do not want to use.

## How to develop a new plugin

See https://github.com/QL-Win/QuickLook/wiki/Integration-and-Development.