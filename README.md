# AssetRipperCLI

A simple command-line interface for AssetRipper that replicates the common web UI workflow:

1. Open/Load a file (or folder)
2. Export Unity Project to a (newly created) subdirectory

## Usage

```
AssetRipperCLI <input-file-or-folder> <output-directory>
```

- `<input-file-or-folder>`: Path to a Unity asset bundle, APK, IPA, game directory, .unitypackage, etc.
- `<output-directory>`: Target directory for the exported Unity project. The project will be written directly here.

If `<output-directory>` exists and is not empty, its contents are deleted first (to ensure a clean export).

## Example

```bash
AssetRipperCLI MyGame.apk /tmp/ripped
# The Unity project will be directly in /tmp/ripped/
# (with ExportedProject/, AuxiliaryFiles/, etc.)
```

## Build

You need to first checkout(clone) code from github AssetRipper/AssetRipper to local.

```bash
dotnet build -c Release
# or for a self-contained binary:
dotnet publish -c Release -r linux-x64
# eg.
dotnet publish -c Release -r linux-x64 -o /tmp/AssetRipperCLI
```

The resulting executable will be in `bin/Release/net10.0/.../AssetRipperCLI` (or `publish/`).

## Notes

- Reuses the core `ExportHandler.LoadProcessAndExport` from AssetRipper.
- Always creates a sub-directory (matching the "Create subfolder" option in the web UI).
- Uses the same export logic as "Export Unity Project" from the web interface.
- Console logging is enabled by default.
- For very large games, export can take significant time and disk space.

This project lives alongside the main AssetRipper source at `/opt/github/AssetRipper/AssetRipper`.

## AI 

This project is totally write by AI(grok build) , I even not write a line of code nor readme.

