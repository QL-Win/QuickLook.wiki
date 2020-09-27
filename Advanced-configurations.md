#### Hide the tray icon (since v3.6.10)

1. Quit QuickLook if it is running.
2. Navigate to the [data location](https://github.com/QL-Win/QuickLook/wiki/Differences-Between-Distributions#user-data-location).
3. Open `QuickLook.config` with a text editor. If this file does not exist then run and quit QuickLook once.
4. Find a line that writes `<ShowTrayIcon>True</ShowTrayIcon>` or insert a new line if it does not exist. Modify the part `True` to `False` and save the change.
5. Run QuickLook. Now there is no tray icon.
