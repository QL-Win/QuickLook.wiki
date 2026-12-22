The [Sigma.QuickLook extension](https://github.com/emako/Sigma.QuickLook) lets you preview files and folders in QuickLook without leaving Sigma File Manager. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd> to open a preview, then use the arrow keys to browse. You can also [assign Space to QuickLook](#use-space-for-quicklook).

## Install the extension

The packaged extension is for **Windows x64**. Install [Sigma File Manager 2.3.0 or later](https://github.com/aleksey-hoffman/sigma-file-manager/releases/latest) and [QuickLook](https://github.com/QL-Win/QuickLook/releases/latest). If you use the Microsoft Store edition of QuickLook, start it before your first preview.

1. Download [**Sigma.QuickLook.zip**](https://github.com/emako/Sigma.QuickLook/releases/latest/download/Sigma.QuickLook.zip) from the [extension releases](https://github.com/emako/Sigma.QuickLook/releases). GitHub’s **Source code** archives omit the compiled helper.
2. Extract the ZIP into its own folder. Check that `package.json`, `index.js`, `quicklook-cli.exe` and the `locales` folder are together.
3. In **Sigma File Manager**, open **Extensions**, click **⋮** in the toolbar and choose **Install extension from folder**.
4. Select the folder that contains `package.json`. Under **Extensions → Installed**, check that **QuickLook** is enabled.

To update the extension, extract the new ZIP into a fresh folder and repeat the installation steps.

## Try your first preview

1. In Sigma, open a folder with two images and select one image.
2. Press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd>. QuickLook opens the selected image.
3. With the file list focused, use an arrow key to select the second image. The same preview window updates after you pause on the new selection.
4. Press the shortcut again with the second image selected to close the preview. Moving through the list now leaves the preview closed.

You can also right-click a single file or folder and choose **Preview with QuickLook**. To use the command palette, select one item, press <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>P</kbd> and search for **QuickLook**.

## Use Space for QuickLook

Sigma assigns <kbd>Space</kbd> to its built-in **Quick View** by default. Keep the default shortcuts to use both viewers, or follow these steps to give QuickLook the Space key inside Sigma.

1. Open **Settings → Shortcuts** and find **Local shortcuts (app scope)**.
2. Click the QuickLook command currently bound to <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>Q</kbd>.
3. Press <kbd>Space</kbd>. If the dialog lists **Quick View** as the conflicting command, choose **Replace**. If there is no conflict, choose **Save**.
4. Select a file and press <kbd>Space</kbd> to open the preview. Press it again to close the preview.

To restore the defaults, right-click the QuickLook row and choose **Reset shortcut**. Then do the same for **Open / close selected file in Quick View window**.

## Choose which copy of QuickLook to launch

The extension uses a running copy of QuickLook first. The **QuickLook executable** field under **Settings → Extensions → QuickLook** controls what happens when QuickLook is closed.

| Installation | What to do |
| --- | --- |
| Standard Windows installation | Leave the field blank. The extension checks the Windows registry and common installation folders. |
| Portable or custom installation | Enter the full path to `QuickLook.exe`, such as `D:\Portable Apps\QuickLook\QuickLook.exe`. Omit the quotation marks even when the path contains spaces. |
| Microsoft Store | Leave the field blank and start QuickLook from the Start menu before previewing files. |

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| Sigma cannot install the extension | Check that the selected folder contains both `package.json` and `quicklook-cli.exe`. If you only see a single subfolder, open it and select that folder. |
| The shortcut does nothing | Select exactly one file or folder and try **Preview with QuickLook** from the context menu. If that works, check the binding in **Settings → Shortcuts**. |
| Sigma asks you to start QuickLook | Start QuickLook manually and retry. If that works, check the [executable setting](#choose-which-copy-of-quicklook-to-launch). Point it to the main app, `QuickLook.exe`. |
| You see “Could not open the preview” | Check that Sigma can run the bundled `quicklook-cli.exe`. If you set a custom path, remove any surrounding quotes and make sure the path ends in `QuickLook.exe`. |
| The preview stops following the selection | Focus Sigma’s file list, select one item and run the preview command again. Changing the selection alone cannot launch QuickLook. |
| Only one file type fails | Try the same file in QuickLook from File Explorer. Check [supported file types](Supported-File-Types) and [available plugins](Available-Plugins). |

<details>
<summary>How the extension communicates with QuickLook</summary>

Sigma supplies the selected path directly through its extension API. The extension uses the `shell` permission to run the bundled `quicklook-cli.exe` helper from the [QuickLook SDK](SDK). Your clipboard stays untouched.

An explicit preview command sends `toggle` with `--launch`. While a preview is active, the extension waits 120 ms after the last selection change and sends `switch` with the previous path in `--from`. This skips intermediate items when you hold down an arrow key.

With [interop protocol 2](Interop-Protocol), the helper checks that the previous item is still visible before switching. If another app is previewing a different item, the extension leaves that preview alone. Older versions using protocol 1 only confirm delivery, so the helper cannot check which item is visible.

</details>

For help with the integration, [report an extension issue](https://github.com/emako/Sigma.QuickLook/issues) with your Sigma and QuickLook versions, how you installed QuickLook and whether the context menu works.
