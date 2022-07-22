### Out-of-the-box support (incomplete list)

 - Your Desktop
 - File Explorer windows
 - *Open-* and *Save-File*-dialogs (requires QuickLook MSI/ZIP version, **not** Store version)
 - Everything (requires Everything to be installed as a service and not be run as admin)
 - Directory Opus
 - [Files](https://www.microsoft.com/store/apps/9NGHP3DX8HDX)
 - [RX Explorer](https://www.microsoft.com/store/productId/9N88QBQKF2RS) (since RX Explorer v4.6.0)
 - QTTabBar<sup>[1](#f1)</sup>
 - [One Commander](https://onecommander.com)

### File managers that need a bit of configuration

**Note:** Due to the limitation of Windows Sandbox, these managers need an additional tool to work with the Store version of QuickLook. Click [here](Develop,-build-and-integrate#integrating-with-file-managers) for details.

 - [fman](https://fman.io/) (Just specify the path to `QuickLook.exe` on first use of <kbd>F3</kbd>)<sup>[2](#f2)</sup>.
 - FreeCommander (setup explained [here](https://github.com/QL-Win/QuickLook/issues/652#issuecomment-630342777))
 - XYplorer<sup>[3](#f3)</sup>
 - Total Commander (setup explained [here](Total-Commander))

***

<sup><a name="f1">1</a></sup> You may notice that the selected file will change when pressing <kbd>space</kbd>. The solution is to turn off *Enhanced incremental search in view* feature in QTTabBar. See [#726](https://github.com/QL-Win/QuickLook/issues/726) for details.

<sup><a name="f2">2</a></sup> fman uses <kbd>space</kbd> for selecting items, so QuickLook does not override it. However, it is possible to set the <kbd>F3</kbd> preview application to QuickLook. Notes [here](Develop,-build-and-integrate#integrating-with-file-managers).

<sup><a name="f3">3</a></sup> XYplorer treats <kbd>space</kbd> as a part of search keywords, so QuickLook does not override it. However, it is possible to set a custom hotkey to invoke QuickLook. Notes [here](Develop,-build-and-integrate#integrating-with-file-managers).

To do that go in the 'User > Manage Commands...' menu. Select 'Open With', then click 'New...'. Set the caption of your choice, then set the path to QuickLook.exe, surrounded by double quotes and followed by `<curitem>`. You can assign a hotkey by clicking on the "Assign Keyboard Shortcut" button : 

![image](https://user-images.githubusercontent.com/11772429/180444273-b9b151cb-d551-4176-942e-da8b07469233.png)

