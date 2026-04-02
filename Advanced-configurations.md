### Adding advanced configurations
1. Quit QuickLook if it is running.
2. Navigate to the [data location](https://github.com/QL-Win/QuickLook/wiki/Differences-Between-Distributions#user-data-location).
3. Open `QuickLook.config` with a text editor. If this file does not exist then run and quit QuickLook once.
    * If the file contains only one line, copy and paste the following to overwrite the content:
      ```
      <?xml version="1.0" encoding="utf-8"?>
      <Settings>
      </Settings>
      ```
4. Add your desired config and save the file.
    * The final config should look like this (`ShowTrayIcon` and `UseTransparency` are just for example):
      ```
      <?xml version="1.0" encoding="utf-8"?>
      <Settings>
        <ShowTrayIcon>True</ShowTrayIcon>
        <UseTransparency>True</UseTransparency>
      </Settings>
      ```
5. Run QuickLook again.

#### Show/hide the tray icon (since v3.6.10)

Default is `True` (show the icon).

* To hide the icon, write: `<ShowTrayIcon>False</ShowTrayIcon>`.
* To show the icon, write: `<ShowTrayIcon>True</ShowTrayIcon>` or delete the existing line.

#### Enable/disable window transparency (since v3.6.11-23)

Default is `True` (enable transparency).

* To disable transparency, write: `<UseTransparency>False</UseTransparency>`.
* To enable transparency, write: `<UseTransparency>True</UseTransparency>` or delete the existing line.

#### Enable/disable monitor color profile conversion (since v3.1.7-6)

Default is `False` (disable color profile conversion). Note that enabling this feature will slow down image previewing, especially on large images.

Open `QuickLook.Plugin.ImageViewer.config` with a text editor.

* To disable conversion, write: `<UseColorProfile>False</UseColorProfile>` or delete the existing line.
* To enable conversion, write: `<UseColorProfile>True</UseColorProfile>`.

#### Enable/disable modern messagebox (since v3.8.0 until v4.2.0, deprecated)

Default is `True` (enable modern messagebox).

* To disable the modern messagebox, write: `<ModernMessageBox>False</ModernMessageBox>`.
* To enable the modern messagebox, write: `<ModernMessageBox>True</ModernMessageBox>` or delete the existing line.

#### Enable/disable dark theme in the Text editor (since v3.7.3)

Default is `False` (do not use the dark theme for the text viewer). Note that enabling this feature will invalidate all syntax highlighting themes, i.e., no syntax highlighting is available in the dark theme.

Open `QuickLook.Plugin.TextViewer.config` with a text editor.

* To disable the dark theme, write: `<AllowDarkTheme>False</AllowDarkTheme>` or delete the existing line.
* To enable the dark theme, write: `<AllowDarkTheme>True</AllowDarkTheme>`.

#### Show in/hide from the taskbar (since v4.3.0)

Default is `False` (do not show in the taskbar). When enabled, it displays a window icon in the taskbar, which indicates whether a preview window is open especially when pinned.

-   To show in the taskbar, write: `<ShowInTaskbar>True</ShowInTaskbar>`.
-   To hide from the taskbar, write: `<ShowInTaskbar>False</ShowInTaskbar>` or delete the existing line.

#### Enable/disable automatic update check at startup (since v4.3.0)

Default is `False` (enable automatic update check).

-   To disable the check, write: `<DisableAutoUpdateCheck>True</DisableAutoUpdateCheck>`.
-   To enable the check, write: `<DisableAutoUpdateCheck>False</DisableAutoUpdateCheck>` or delete the existing line.

#### Show in/hide from the taskbar (since v4.4.0)

Default is `True` (show the icon).

-   To show in the taskbar, write: `<HideWindowsTaskbarIcon>False</HideWindowsTaskbarIcon>` or delete the existing line.
-   To hide from the taskbar, write: `<HideWindowsTaskbarIcon>True</HideWindowsTaskbarIcon>`

