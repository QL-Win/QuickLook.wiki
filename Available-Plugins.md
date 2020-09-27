## List of plugins
Plugin | Last Update | DL | Description
------ | --------- | :----------: | -----------
[EpubViewer] v1 | 2018-09-02 | [Link][1] | View `.epub` ebooks
[OfficeViewer] v3 | 2019-04-04 | [Link][2] | View Office formats **without installing MS Office** (No support. Use at your own risk)
[OfficeViewer-Native] v1 | 2019-03-30 | [Link][3] | View Office formats **when you have MS Office/WPS Office installed (No support. Use at your own risk, see \*1 below)**
[HelixViewer] v1.0.1-beta | 2018-10-24 | [Link][4] | A plugin for viewing 3D models, supports `.stl`, `.obj`, `.3ds`, `.lwo` & `.ply`
[FontViewer] v1.0.0 | 2018-10-23 | [Link][5] | A plugin for viewing font files, supports `.otf` & `.ttf`
[ShapefileViewer] v1.0.1 | 2019-01-12 | [Link][6] | Preview ESRI `.shp` Shapefiles
[PostScriptViewer] v1 | 2020-05-10 | [Link][7] | Preview PostScript `.ps` and `.eps` files
[ApkViewer] v1 | 2020-06-03 | [Link][8] | Preview Android package `.apk`

[EpubViewer]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer
[1]: https://github.com/QL-Win/QuickLook.Plugin.EpubViewer/releases

[OfficeViewer]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer
[2]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer/releases

[OfficeViewer-Native]:https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer-Native
[3]: https://github.com/QL-Win/QuickLook.Plugin.OfficeViewer-Native/releases

[HelixViewer]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer
[4]: https://github.com/jeremyhart/QuickLook.Plugin.HelixViewer/releases

[FontViewer]:https://github.com/jeremyhart/QuickLook.Plugin.FontViewer
[5]: https://github.com/jeremyhart/QuickLook.Plugin.FontViewer/releases

[ShapefileViewer]:https://github.com/birderyu/QuickLook.Plugin.ShapefileViewer
[6]: https://github.com/birderyu/QuickLook.Plugin.ShapefileViewer/releases

[PostScriptViewer]:https://github.com/QL-Win/QuickLook.Plugin.PostScriptViewer
[7]: https://github.com/QL-Win/QuickLook.Plugin.PostScriptViewer/releases

[ApkViewer]:https://github.com/canheo136/QuickLook.Plugin.ApkViewer
[8]: https://github.com/canheo136/QuickLook.Plugin.ApkViewer/releases

\*1: Native installation only. Office 365 installed from Windows Store is not supported by this plugin. This plugin is not stable, meaning it may or may not work for you. We recommend using another Office plugin.

_If you have developed a new plugin, feel free to add it here._

## How to install or upgrade a plugin

1. Download the plugin in `.qlplugin` format.
2. Ensure QuickLook is currently running, select the file and press <kbd>Spacebar</kbd>.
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