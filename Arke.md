[Arke](https://github.com/Koimsurai/Arke) on Windows can send the selected file’s path directly to QuickLook through a named pipe. No plugin or helper is required.

### Set up QuickLook

1. Start QuickLook and leave it running in the background.
2. In Arke, open **Settings → Integration → Other programs**.
3. Paste this line into **Preview program for Quick Look**.

   ```text
   pipe:\\.\pipe\QuickLook.App.Pipe.{sid} QuickLook.App.PipeMessages.Toggle|{file}
   ```

4. To make the preview follow your selection, paste this line into **Message on selection change**. Leave the field empty to turn off this behavior.

   ```text
   QuickLook.App.PipeMessages.Switch|{file}
   ```

Keep `{sid}` and `{file}` exactly as shown. Arke fills in both values automatically.

### Preview a file

Select a local file in Arke and press <kbd>Space</kbd>. If you enabled selection tracking, use the arrow keys to preview other files. Press <kbd>Space</kbd> again to close the preview.

If Arke opens its built-in preview, check that QuickLook is running. Arke also uses its built-in preview for files inside archives and on SFTP or WebDAV servers.

To restore Arke’s built-in preview for all files, clear both fields.
