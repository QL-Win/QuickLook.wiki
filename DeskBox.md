QuickLook 4.6.0 and later support [DeskBox](https://github.com/Tianyu199509/DeskBox) without any extra setup. Select a file in a box and press <kbd>Space</kbd> to preview it. Press <kbd>Space</kbd> again to close the preview.

### Troubleshooting

- **No preview appears.** Check that `%USERPROFILE%\DeskBox` exists. QuickLook uses the box title to find a matching folder or folder shortcut there. If it cannot find one, it looks in the DeskBox folder itself.
- **The wrong file opens in the preview.** QuickLook matches names without checking the extension. If a folder contains both `Report.pdf` and `Report.docx`, either selection can show the same file. To preview a specific file, select it in File Explorer and press <kbd>Space</kbd>.
