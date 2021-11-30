### Out-of-the-box support (incomplete list)

 - Your Desktop
 - File Explorer windows
 - *Open-* and *Save-File*-dialogs (requires QuickLook MSI/ZIP version, **not** Store version)
 - Everything (requires Everything to be installed as a service and not be run as admin)
 - Directory Opus
 - [Files](https://www.microsoft.com/store/apps/9NGHP3DX8HDX)
 - [RX Explorer](https://www.microsoft.com/store/productId/9N88QBQKF2RS) (since RX Explorer v4.6.0)

### File managers that need a bit of configuration

 - QTTabBar<sup>[1](#f1)</sup>
 - [fman](https://fman.io/) (Just specify the path to `QuickLook.exe` on first use of <kbd>F3</kbd>)<sup>[2](#f2)</sup>.
 - FreeCommander (setup explained [here](https://github.com/QL-Win/QuickLook/issues/652#issuecomment-630342777))
 - XYplorer<sup>[3](#f3)</sup>
 - Total Commander (details below)

*Note:* Due to the limitation of Windows Sandbox, the managers above need an additional tool to work with the Store version of QuickLook. Click [here](../Develop,-build-and-integrate#from-the-command-line-msi-zip-and-windows-store-versions) for details.

### Total Commander

Thanks to flexible Total Commander settings, three integration options are possible:
- Preview by pressing <kbd>space</kbd> (or any other button). For selecting items <kbd>insert</kbd> works instead of <kbd>space</kbd>
- Add QuickLook button to button bar
- Use QuickLook as external viewer by pressing <kbd>ALT</kbd>+<kbd>F3</kbd>

The manual can be found [here](../Total-Commander).


<a name="f1">1</a>: You may notice that the selected file will change when pressing <kbd>space</kbd>. The solution is to turn off *Enhanced incremental search in view* feature in QTTabBar. See [#726](https://github.com/QL-Win/QuickLook/issues/726) for details.

<b name="f2">2</b>: fman uses <kbd>space</kbd> for selecting items, so QuickLook does not override it. However, it is possible to set the <kbd>F3</kbd> preview application to QuickLook. Notes [here](../Develop,-build-and-integrate).

<b id="f3">3</b>: XYplorer treats <kbd>space</kbd> as a part of search keywords, so QuickLook does not override it. However, it is possible to set a custom hotkey to invoke QuickLook. Notes [here](../Develop,-build-and-integrate).