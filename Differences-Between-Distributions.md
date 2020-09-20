* **The `.msi` installer** version is most recommended. It contains the full features of QuickLook, including previewing selected files in the Open- and Save-File Dialogs.

* **The `.zip` package** is for those who want a clean and simple experience. However, one needs to [unlock the `.zip` file manually](https://github.com/xupefei/QuickLook/issues/1) before extraction, otherwise, QuickLook crashes.

* **Windows Store package** is for those who do not want to be bothered by manual upgrades. However, this version is being upgraded slower than other two (1 to 3 working days) and **does not preview selected files in the Open- and Save-File Dialogs**.

* **The nightly builds** ([link](https://ci.appveyor.com/project/xupefei/quicklook/build/artifacts)) contains the latest features, enhancements and bugfixes. **These builds are not stable** (but in most cases, they are). It usually takes several weeks before a nightly build is being published to other channels.

#### User data location

* MSI version: `%APPDATA%\pooi.moe\QuickLook\`.
* Portable version: `%APPDATA%\pooi.moe\QuickLook\` (up to v3.6.9) or `UserData` sub-folder in the QuickLook application folder (from v3.6.10).
* Store version: `%LOCALAPPDATA%\Packages\21090PaddyXu.QuickLook_egxr34yet59cg\LocalCache\Roaming\pooi.moe\QuickLook\`.