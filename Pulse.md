[Pulse.QuickLook](https://github.com/emako/Pulse.QuickLook) lets you press <kbd>Space</kbd> in [Pulse](https://github.com/jimmgreen/pulse) to preview a file or folder with QuickLook. Install the extension in **Pulse**. It connects to QuickLook directly, including the Microsoft Store version.

### Install the extension

These steps cover Pulse 1.0.64 on Windows x64 and Pulse.QuickLook 1.0.0.

1. Start QuickLook and leave it running in the background.
2. Download [Pulse.QuickLook.pulse-ext](https://github.com/emako/Pulse.QuickLook/releases/latest/download/Pulse.QuickLook.pulse-ext) from the [extension releases](https://github.com/emako/Pulse.QuickLook/releases). Version 1.0.0 is an unsigned native extension that runs inside Pulse. Install it only if you trust the source.
3. In Pulse, open **Settings → Extension store → Installed**. Choose **Install from file…** and select the `.pulse-ext` file.
4. Check that the extension ID is `emako.quicklook`, review the permissions, then install and enable **Pulse.QuickLook**.
5. Quit Pulse completely and restart it.

If Pulse blocks unsigned packages, **Installed → Developer → Developer mode** allows unsigned extensions after a restart. This setting applies to all extensions. Enable it only if you accept that change, then retry the installation.

### Preview files

Select one file or folder in a regular Pulse folder and press <kbd>Space</kbd>. With the file list focused, use the arrow keys or click another item to update the open preview. Press <kbd>Space</kbd> again to close it.

You can also press <kbd>Ctrl</kbd> + <kbd>Alt</kbd> + <kbd>Q</kbd> or right-click an item and choose **Preview with QuickLook**.

### Troubleshooting

- **Pulse opens its built-in preview.** In **Settings → Keyboard shortcuts → Files → Quick Look**, remove the built-in <kbd>Space</kbd> shortcut. Leave <kbd>F24</kbd> assigned to Pulse.QuickLook. The extension uses it internally to handle Space.
- **No preview appears.** Check that QuickLook is running and the extension is enabled. Finish renaming or typing in the address or filter bar, then select a single file in a regular folder. Some search results and virtual views do not expose the selection to extensions.
- **Pulse also handles Space in File Explorer or on the desktop.** See the [Pulse.QuickLook shortcut settings](https://github.com/emako/Pulse.QuickLook#space-key-conflicts) for how to turn off Pulse’s global Space shortcut.

To restore Pulse’s built-in preview, disable or uninstall Pulse.QuickLook under **Installed**, restart Pulse, and reassign <kbd>Space</kbd> to **Quick Look**.
