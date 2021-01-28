### Out-of-box support

 - Your Desktop
 - File Explorer windows
 - Open and Save File dialogues (requires QuickLook MSI/ZIP versions, not Store version)
 - Everything (requires Everything being installed as a service)
 - Directory Opus
 - fman (Just choose the path to it on first f3 click)
 - [Files UWP](https://www.microsoft.com/store/apps/9NGHP3DX8HDX)
 - [RX Explorer](https://www.microsoft.com/store/productId/9N88QBQKF2RS) (since RX Explorer v4.6.0)

### Total Commander
Manual: [Integrating QuickLook with Total commander](https://github.com/QL-Win/QuickLook/wiki/File-Managers:-Total-Commander)

Thanks to flexible Total Commander settings, three integration options are possible:
- Preview by pressing <kbd>space</kbd> (or any other button). For selecting items <kbd>insert</kbd> works instead of Space key 
- Adding QuickLook button to button bar
- Viewing as external Viewer by pressing <kbd>ALT</kbd>+<kbd>F3</kbd>

### Notes
 - Because of the limitation of Windows Sandbox, the following two notes are not applicable to the Store version of QuickLook. In this case, you have to use a small tool to invoke QuickLook. Click [here](https://github.com/QL-Win/QuickLook/wiki/Integration-and-Development#from-the-command-line-msi-zip-and-windows-store-versions) for details.
 - **Fman** employ the <key>Spacebar</key> for selecting items, so QuickLook does not override it. However, it is possible to set the <key>F3</key> preview application to QuickLook. Notes [here](https://github.com/xupefei/QuickLook/wiki/Integration-and-Development).
 - **XYplorer** treats the <key>Spacebar</key> as a part of search keywords, so QuickLook does not override it. However, it is possible to set a custom hotkey to invoke QuickLook. Notes [here](https://github.com/xupefei/QuickLook/wiki/Integration-and-Development).
 - **QTTabBar** users may notice that the selected file will change when pressing the Spacebar. The solution is to turn off “Enhanced incremental search in view” feature in QTTabBar. See [#726](https://github.com/QL-Win/QuickLook/issues/726) for details.