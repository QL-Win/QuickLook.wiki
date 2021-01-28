# Integrating QuickLook with Total Commander
### Video instruction
![TotalCmd-QuickLook](https://user-images.githubusercontent.com/44813357/106131942-5a0f8800-6174-11eb-997e-ad6989ab55c6.gif)

## Viewing by press Space key
Steps:
1. Extracting portable QuickLook-3.6.10.zip from
https://github.com/QL-Win/QuickLook/releases/download/3.6.10/QuickLook-3.6.10.zip
to installation folder of Total Commander
```
%COMMANDER_PATH%\plugins\exe\QuickLook\QuickLook.exe
```
If  you don't need portability better use msi version QuickLook
https://github.com/QL-Win/QuickLook/releases/download/3.6.10/QuickLook-3.6.10.msi

Then you can everywhere specify absolute paths like
```
c:\Program Files\QuickLook\QuickLook.exe
```
instead of relative paths like %COMMANDER_PATH%

2. In Total Commander - Options - Misc.
     1. Redefine hotkey **Space**
     2. Create and mapping new user command with name **em_QuickLook** and params:
```
Command: %COMMANDER_PATH%\plugins\exe\QuickLook\QuickLook.exe
Parameters: %P%N
```
Internal Total Commander parameters **%P** and **%N** pass to QuickLook the path and file name under the cursor on the active panel.

For selecting items **Insert** works instead of a Space key.

Done!

## Button in button bar
Optional: to adding QuickLook button in Total Commander button bar
Copy this text:
```
TOTALCMD#BAR#DATA
em_QuickLook

%COMMANDER_PATH%\plugins\exe\QuickLook\QuickLook.exe
Quick Look (Space key)


10000
```
and in Total Commander button bar context menu - Paste

##  Viewing by press Alt+F3
To add QuickLook as external (alternative) Viewer in Total Commander go to 
Options - Edit/View and add specify the path to QuickLook and parameter "%1"
```
%COMMANDER_PATH%\plugins\exe\QuickLook\QuickLook.exe "%1"
```
![Alt+F3 QuickLook](https://user-images.githubusercontent.com/44813357/106135274-bf657800-6178-11eb-9914-a680891a0a03.png)

