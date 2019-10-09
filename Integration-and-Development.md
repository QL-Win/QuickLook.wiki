QuickLook works with [these](File-Managers) File Managers out-of-box.

The previewing ability can be extended by new plugins.
* Read the [plugin interface](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/IViewer.cs), [context object](https://github.com/QL-Win/QuickLook.Common/blob/master/Plugin/ContextObject.cs) for more information.
* [Out-of-box plugins](https://github.com/QL-Win/QuickLook/tree/master/QuickLook.Plugin) contain more detailed implementation.
* A [“Hello World” plugin](https://github.com/QL-Win/QuickLook.Plugin.HelloWorld) is available for a starting point.

Note that any plugin must be under the `QuickLook.Plugin` namespace and has the filename similar to `QuickLook.Plugin.YourPlugin.dll`.

## Integrating with File Managers

### From command line

*Note: does not work for Windows Store version of QuickLook*

Assign a custom hotkey that fires event `QuickLook.exe "C:\path\to\your\file.txt"`.


### Via Named Pipe

It is possible to send a message to the QuickLook's named pipe. Use the following method:

```C#
string PipeName = "QuickLook.App.Pipe." + WindowsIdentity.GetCurrent().User?.Value;
string Toggle = "QuickLook.App.PipeMessages.Toggle";

public static void SendMessage(string pipeMessage, string path = null)
{
    if (path == null)
        path = "";

    try
    {
        using (var client = new NamedPipeClientStream(".", PipeName, PipeDirection.Out))
        {
            client.Connect();

            using (var writer = new StreamWriter(client))
            {
                writer.WriteLine($"{pipeMessage}|{path}");
                writer.Flush();
            }
        }
    }
    catch (Exception e)
    {
        Debug.WriteLine(e.ToString());
    }
}
```

The code above can be used like this:
```C#
SendMessage(PipeMessages.Toggle, "C:\path\to\your\file.txt");
```
The preview window will be closed when the same message is sent for the second time.

If the second message contains a different path, QuickLook will switch to preview the new path.
