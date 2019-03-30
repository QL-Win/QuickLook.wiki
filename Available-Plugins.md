## List of plugins
Plugin | DL | Description
------ | :----------: | -----------
**[EpubViewer] v1** | [Download][1] | View `.epub` ebooks
**[OfficeViewer] v2** | [Download][2] | View Office formats **without installing MS Office**
**[OfficeViewer-Native] v1** | [Download][5] | View Office formats **when you have MS Office/WPS Office installed**
**[HelixViewer]** | [Download][3] | A plugin for viewing 3D models
**[FontViewer]** | [Download][4] | A plugin for viewing font files, supports .OTF & .TTF

[EpubViewer]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer
[1]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer/releases
[OfficeViewer]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer
[2]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer/releases
[HelixViewer]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer
[3]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer/releases
[FontViewer]:https://github.com/jeremyhart/QuickLook.Plugin.FontViewer
[4]: https://github.com/jeremyhart/QuickLook.Plugin.FontViewer/releases
[OfficeViewer-Native]:https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer-Native
[5]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer-Native/releases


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

See [Integration and Development](Integration-and-Development)