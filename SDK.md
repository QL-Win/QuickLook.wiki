# QuickLook SDK

Let your file manager, launcher, or search tool open the QuickLook preview window. The official SDKs implement [interop protocol 2](Interop-Protocol) and fall back to the older named pipe used by QuickLook versions that predate it.

Source code lives under [`SDK/`](https://github.com/QL-Win/QuickLook/tree/master/SDK) in the main repository. Everything there is licensed under [0BSD](https://github.com/QL-Win/QuickLook/blob/master/SDK/LICENSE), independently of QuickLook itself.

| Language | Location | Form | Requirements |
| --- | --- | --- | --- |
| C | [`c/include/quicklook.h`](https://github.com/QL-Win/QuickLook/blob/master/SDK/c/include/quicklook.h) | Single header; static library or `QuickLookSDK.dll` via CMake | C99, Windows Vista or later |
| C++ | [`cpp/include/quicklook.hpp`](https://github.com/QL-Win/QuickLook/blob/master/SDK/cpp/include/quicklook.hpp) | Header-only wrapper of the C library | C++17 |
| C# | [`dotnet/QuickLook.Sdk`](https://github.com/QL-Win/QuickLook/tree/master/SDK/dotnet/QuickLook.Sdk) | NuGet package `QuickLook.Sdk`, no dependencies, AOT compatible | .NET Standard 2.0 or .NET 8 |
| Rust | [`rust`](https://github.com/QL-Win/QuickLook/tree/master/SDK/rust) | Crate `quicklook-win`, no dependencies | Rust 1.70 |

Other languages can load `QuickLookSDK.dll`, or talk to the pipe directly: it is line-delimited JSON over a named pipe. The [protocol appendix](Interop-Protocol#appendix-examples) has PowerShell and Python examples.

Related issues: [#557](https://github.com/QL-Win/QuickLook/issues/557), [#1899](https://github.com/QL-Win/QuickLook/issues/1899).

## Wiring it into a file manager

| In your application | Call |
| --- | --- |
| Space on the focused item | toggle |
| Selection changed | switch (ignored unless a preview is open) |
| Esc while a preview is open | close |

All SDKs behave the same way:

- QuickLook does not have to be running when you create a client. It connects on the first call and reconnects after QuickLook restarts.
- While QuickLook is not running, switch, close, reload, fullscreen and pin succeed with the result `ignored`, so you can send switch on every selection change without handling errors. Toggle and open report `not_running`.
- With a QuickLook version older than protocol 2, requests still work but report the result `sent`, and state and events are unavailable.
- Events (`connected`, `disconnected`, `preview closed`) arrive on an SDK thread. Post them to your UI thread.
- If QuickLook supports your file manager natively (Explorer, Everything, Directory Opus, Multi Commander, File Pilot, DeskBox), enable *keyboard host* so that QuickLook stops handling Space in your windows. Otherwise both would react to one key press. See [protocol section 8](Interop-Protocol#8-keyboard-handling).
- Starting QuickLook is never automatic. Call launch only when the user asks for it.

## C

```c
#define QUICKLOOK_IMPLEMENTATION /* in exactly one source file */
#include "quicklook.h"

ql_client_options options = { sizeof options, "MyFileManager", "1.0", 0, 0 };
ql_client* client;
ql_result result;

ql_client_open(&options, &client);
ql_preview_toggle_w(client, L"C:\\Photos\\cat.jpg", 0, &result);               /* Space */
ql_preview_switch_w(client, L"C:\\Photos\\dog.jpg", QL_PREVIEW_NO_WAIT, NULL); /* selection changed */
ql_client_close(client);
```

Every call returns a `ql_status`; `ql_client_last_error` has QuickLook's message for the last error. Events go to a callback (`ql_set_event_callback`) or to a queue that you can wait for with `ql_event_handle` and read with `ql_poll_event`.

## C++

```cpp
#include <quicklook.hpp>

ql::ClientOptions options;
options.appName = "MyFileManager";
ql::Client client(options);

client.onEvent([](const ql::Event& event) { /* SDK thread: post to your UI thread */ });

if (auto result = client.toggle(L"C:\\Photos\\cat.jpg"); !result)
    log(ql::toString(result.status()), client.lastError());

ql::PreviewOptions noWait;
noWait.noWait = true;
client.switchTo(L"C:\\Photos\\dog.jpg", noWait);
```

## C#

```csharp
using QuickLook.Sdk;

using var quickLook = new QuickLookClient(new QuickLookClientOptions { AppName = "MyFileManager" });
quickLook.PreviewClosed += (_, e) => dispatcherQueue.TryEnqueue(UpdatePreviewButton);

await quickLook.ToggleAsync(@"C:\Photos\cat.jpg"); // Space
await quickLook.SwitchAsync(@"C:\Photos\dog.jpg"); // selection changed
```

Failures throw `QuickLookException`, whose `Error` property holds the shared error code.

## Rust

```rust
use quicklook_win::{Client, ClientOptions, Request};

let client = Client::new(ClientOptions::new("MyFileManager"));
client.toggle(r"C:\Photos\cat.jpg")?;                                  // Space
client.send(&Request::switch(r"C:\Photos\dog.jpg").no_wait())?;        // selection changed

for event in client.events() {
    // Receiver on any thread
}
```

On platforms other than Windows the crate compiles, and every call returns `ErrorKind::Unsupported`, so cross-platform file managers can depend on it unconditionally.

## Building and the smoke examples

Each SDK has a smoke example that runs the same scenario against a running QuickLook and prints the same lines, which makes the SDKs easy to compare.

| SDK | Build | Run |
| --- | --- | --- |
| C and C++ | `cmake -S SDK -B SDK/out -G Ninja` then `cmake --build SDK/out`, in a Visual Studio developer prompt | `SDK/out/quicklook_smoke_c.exe`, `SDK/out/quicklook_smoke_cpp.exe` |
| C# | `dotnet build SDK/dotnet/examples/Smoke` | `dotnet run --project SDK/dotnet/examples/Smoke` |
| Rust | `cargo build --manifest-path SDK/rust/Cargo.toml --examples` | `cargo run --manifest-path SDK/rust/Cargo.toml --example smoke` |

`cargo test` runs the Rust unit tests. `SDK/rust/examples/keyboard_host.rs` shows a keyboard host that registers as soon as QuickLook starts.

## See also

- [[Interop Protocol]] — full wire protocol (named pipe, handshake, operations, events, v1 fallback)
- [[Develop, build and integrate]] — plugins, builds, and legacy Bridge helper
- [[Command Line]] — invoke QuickLook from the shell
- [[File Managers]] — out-of-the-box and configured file manager support
