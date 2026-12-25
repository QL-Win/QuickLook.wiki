### Out-of-the-box support (incomplete list)

 - Your Desktop
 - File Explorer windows
 - *Open-* and *Save-File*-dialogs (requires QuickLook MSI/ZIP version, **not** Store version)
 - Everything (requires Everything to be installed as a service and not be run as admin)
 - Directory Opus
 - [Q-Dir](Q-Dir) — Select one file in the active pane and press <kbd>Space</kbd> to preview it. QuickLook reads the selection without using the clipboard.
 - [DeskBox](DeskBox) (since QuickLook 4.6.0) — Select a file in a box and press <kbd>Space</kbd> to preview it.
 - [Filezo](https://www.conceptworld.com/Filezo)
 - [Files](https://www.microsoft.com/store/apps/9NGHP3DX8HDX)
 - [RX Explorer](https://www.microsoft.com/store/productId/9N88QBQKF2RS) (since RX Explorer v4.6.0)
 - QTTabBar<sup>[1](#f1)</sup>
 - [One Commander](https://onecommander.com) - appears to only work with the Microsoft Store version of Quicklook
 - [Ritt](https://ritt.app)
 - [IDM(Internet Download Manager)](https://www.internetdownloadmanager.com/)

### File managers that need a bit of configuration

If you use the Microsoft Store version of QuickLook and your file manager asks for a path to `QuickLook.exe`, see [how to set up the helper](Develop,-build-and-integrate#hotkey--helper-no-code). Arke connects directly to QuickLook.

 - [yazi](https://github.com/sxyazi/yazi) ( Just install the [plugin](https://github.com/pu-007/quicklook.yazi) )
 - [fman](https://fman.io/) (Just specify the path to `QuickLook.exe` on first use of <kbd>F3</kbd>)<sup>[2](#f2)</sup>.
 - FreeCommander (setup explained [here](https://github.com/QL-Win/QuickLook/issues/652#issuecomment-630342777))
 - Total Commander (setup explained [here](Total-Commander))
 - XYplorer (setup explained [here](XYplorer))
 - Double Commander (setup explained [here](Double-Commander))
 - [Sigma File Manager](Sigma-File-Manager) (install the Sigma.QuickLook extension)
 - [Tablacus](https://tablacus.github.io/explorer_en.html) (simply install the QuickLook addon)
 - [Arke](Arke) — Configure Arke to open QuickLook with <kbd>Space</kbd> and follow your selection.
 - [Pulse](Pulse) — Install Pulse.QuickLook in Pulse to preview files with <kbd>Space</kbd> and browse them with the arrow keys.

***

<sup><a name="f1">1</a></sup> You may notice that the selected file will change when pressing <kbd>space</kbd>. The solution is to turn off *Enhanced incremental search in view* feature in QTTabBar. See [#726](https://github.com/QL-Win/QuickLook/issues/726) for details.

<sup><a name="f2">2</a></sup> fman uses <kbd>space</kbd> for selecting items, so QuickLook does not override it. However, it is possible to set the <kbd>F3</kbd> preview application to QuickLook. Notes [here](Develop,-build-and-integrate#integrating-with-file-managers).
