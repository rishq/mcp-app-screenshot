# Portable MCP screenshots

Return metadata and a decodable image for each successful capture. Keep all
seven Windows tools, PNG by default and existing window access checks.

## Approaches

Windows-only tuning leaves other desktops unable to start. The selected
approach shares MSS screen and region capture across Windows, macOS and
Linux X11, with Win32 features registered only on Windows. Native Wayland
and per-window APIs for other desktops are outside this change.

Use faster lossless PNG compression, accepting larger messages. Measure
encoding separately from MCP latency. Desktop permissions still apply.
