# MCP Application & IDE Screenshot Server

Capture monitors and screen regions through MCP on Windows, macOS and Linux (X11). Windows also supports application and IDE windows through `PrintWindow` and MSS.

| Desktop | Available tools | Requirements |
| --- | --- | --- |
| Windows | All seven | Interactive desktop; ShareX only for its workflow tool |
| macOS | `capture_screen`, `capture_region` | Grant the host application Screen Recording access and restart it |
| Linux | `capture_screen`, `capture_region` | Accessible X11 session with `DISPLAY` set. Native Wayland capture is unsupported. |

For low latency, keep the server running and request just the region you need with `format="jpeg", quality=80`. PNG remains the lossless default for text. Faster PNG and WebP encoding can increase response sizes.

## How screenshots work

| Capture | Backend | What you get |
| --- | --- | --- |
| Monitor or rectangle | [MSS](https://python-mss.readthedocs.io/) | Visible desktop pixels, including any overlapping windows |
| Windows application, `background` (default) | Win32 `PrintWindow` via pywin32 and ctypes | Asks the application to render its window, even if covered. Minimized windows may briefly be restored. |
| Windows application, `foreground` | Win32 activation followed by MSS | Brings the window forward and reads its screen rectangle |
| `trigger_sharex_workflow` | Optional ShareX CLI | Starts a configured workflow and returns a status message. ShareX settings may include uploads. |

Pillow resizes and encodes images. FastMCP sends metadata and image content to the client over standard input/output (stdio). Regular capture tools work without ShareX. No screenshot file is written unless you specify `save_path` for an application window.

## Quick start

Install [uv](https://docs.astral.sh/uv/getting-started/installation/) and Git. The project requires Python 3.10+; uv can install Python and resolves the dependencies from `uv.lock`, including MCP SDK 1.30+ and MSS 10.2+.

```sh
git clone --branch portable-capture https://github.com/rishq/mcp-app-screenshot.git
cd mcp-app-screenshot
uv sync --locked
uv run --locked mcp-app-screenshot
```

The last command waits for MCP messages. A quiet terminal is normal. Stop it with Ctrl+C before configuring your client; the client launches its own process. To try the tools interactively with the MCP Inspector, install Node.js with `npx` and run `uv run mcp dev server.py`.

## Client configuration

For clients that use `mcpServers`, replace the folder below with the absolute path to your checkout. On macOS or Linux use a path such as `/Users/me/mcp-app-screenshot` or `/home/me/mcp-app-screenshot`. If the client cannot find `uv`, use its absolute executable path.

```json
{
  "mcpServers": {
    "app-screenshot": {
      "command": "uv",
      "args": ["--directory", "C:\\projects\\mcp-app-screenshot", "run", "--locked", "mcp-app-screenshot"]
    }
  }
}
```

Restart the client and check the tool list. For a quick test, ask it to call `capture_region` with `{"left":0,"top":0,"width":320,"height":180}`. An image-capable client should show the top-left corner of the primary display.

## MCP tools

- `list_open_windows()` lists permitted, visible application windows.
- `capture_application_window(target="", mode="background", max_width=1568, max_height=1568, format="png", quality=80, save_path=None, allow_foreground_fallback=False, hwnd=None, pid=None, client_area_only=False, delay_ms=0)` captures a chosen window. `hwnd`, then `pid`, take priority over `target`.
- `capture_ide_and_app(ide_target="Code.exe", app_target="...", max_width=1568, max_height=1568, format="png", quality=80, allow_foreground_fallback=False)` captures both independently, retaining a successful capture when the other fails.
- `capture_screen(monitor=0, max_width=1568, max_height=1568, format="png", quality=80, delay_ms=0)` captures all monitors (`0`) or one monitor (`1..N`).
- `capture_region(left, top, width, height, max_width=1568, max_height=1568, format="png", quality=80, delay_ms=0)` captures an arbitrary desktop rectangle.
- `wait_for_window(target, timeout_s=10)` waits for an allowed visible window and returns its description.
- `trigger_sharex_workflow(workflow_name="ActiveWindow")` triggers one approved ShareX workflow.

Capture tools return a JSON metadata string followed by an MCP image. Metadata includes the window title, process, PID, HWND, original and final dimensions, and the mode used. Supported response formats are `png`, `jpeg`, and `webp`; `quality` applies to JPEG and WebP.

## Security and configuration

Window selection excludes known password managers by default. Process filters do not redact pixels in screen, region, foreground or ShareX captures. Only connect trusted clients. These environment variables apply to Windows tools:

| Variable | Default | Purpose |
| --- | --- | --- |
| `SHAREX_PATH` | `C:\Program Files\ShareX\ShareX.exe` | The trusted ShareX executable used by `trigger_sharex_workflow`. Only `ActiveWindow`, `FullScreen`, and `RectangleRegion` can be invoked. |
| `SCREENSHOT_DIR` | `./screenshots` | The only directory where `capture_application_window(save_path=...)` may write. Paths are resolved to reject traversal and symlink escapes. Saved files must use `.png`, `.jpg`, `.jpeg`, or `.webp`. |
| `ALLOWED_PROCESSES` | unset | Optional comma-separated process allowlist, matched case-insensitively. When set, only listed processes are visible or capturable. |
| `BLOCKED_PROCESSES` | `KeePass.exe,KeePassXC.exe,1Password.exe,Bitwarden.exe,LastPass.exe` | Comma-separated process blocklist, matched case-insensitively. It takes precedence over the allowlist. |

For example, to restrict window selection to VS Code and a development application:

```powershell
$env:ALLOWED_PROCESSES = "Code.exe,MyApp.exe"
$env:SCREENSHOT_DIR = "D:\mcp-screenshots"
```

For a client-launched server, put these variables in an `env` object alongside `command` and `args`. Setting `BLOCKED_PROCESSES` replaces the default blocklist.

## Examples

**Fast preview on any supported desktop** — call `capture_region` with these arguments. Coordinates are desktop pixels and can be negative on a monitor left of the primary display.

```json
{"left": 0, "top": 0, "width": 1280, "height": 720, "format": "jpeg", "quality": 80}
```

**Windows application** — call `list_open_windows` first, then pass the actual `hwnd` to `capture_application_window`. This avoids ambiguity when several windows have the same title.

```json
{"hwnd": 123456, "client_area_only": true, "format": "png", "save_path": "debug/app.png"}
```

`client_area_only` excludes the title bar and frame. The file extension controls the saved format independently of the response format. `max_width` and `max_height` preserve aspect ratio and never upscale. `quality` accepts 1–100. Use `delay_ms` for a short wait before capture, for example while a menu opens.

## Performance

Median time from a local MCP client call to receiving the response on one Windows desktop, using `capture_region` at 1280 × 720. Seven calls per format after one warm-up, excluding server startup and client image decoding.

| Format | Median latency |
| --- | ---: |
| JPEG, quality 80 | 29.1 ms |
| PNG, lossless | 44.3 ms |
| WebP, quality 80 | 75.6 ms |

Results vary with hardware, screen content and resolution. Windows was tested with real captures. Linux and macOS are included in the CI test matrix; automated tests use synthetic images and do not verify desktop permissions.

## Troubleshooting

- **Black or missing application image:** `PrintWindow` can miss GPU-rendered content and popup menus. Try `mode="foreground"` or opt into activation with `allow_foreground_fallback=true`. Overlapping content may appear. Use `capture_region` for menus outside the window bounds.
- **macOS only shows wallpaper:** check System Settings → Privacy & Security → Screen & System Audio Recording, then restart the host application.
- **Linux display error:** run the MCP client inside an accessible X11 desktop session. A headless shell or a native Wayland session may have no usable X11 display.
- **Only two tools appear:** this is expected outside Windows. If the client shows metadata without an image, check that it supports MCP image content.
- **Updating an existing checkout:** run `git pull --ff-only` on the tracking branch, then `uv sync --locked` and restart the MCP client.

## Development

```powershell
uv run --with pytest --with ruff pytest
uv run --with ruff ruff check .
```

## License

MIT
