# LayerSlim

LayerSlim is a lightweight Windows desktop tool for batch-slimming Adobe Photoshop PSD/PSB files by reducing layer count.

This repository is the **public download page** for LayerSlim. The source code is not included here.

## Download

Download the latest Windows executable from the Releases page:

[Download LayerSlim v0.1.0 MVP / Public Beta](https://github.com/revetahw233/LayerSlim-Download/releases/tag/v0.1.0)

## Public Beta Notice

LayerSlim is currently an MVP / public beta tool. Use it only on files that have already been backed up.

- LayerSlim runs locally and does not upload PSD/PSB files to any server.
- LayerSlim overwrites the source PSD/PSB files during processing.
- Layer structure, editability, text layers, smart objects, adjustment layers, clipping structures, and visual appearance may change.
- The Windows executable is currently unsigned, so Windows SmartScreen may show an unknown publisher warning.

## Requirements

- Windows
- Adobe Photoshop 2021 or later
- Photoshop must be able to launch through Windows automation / COM
- Supports `.psd` and `.psb` files

## What It Does

- Batch scan PSD/PSB files and folders
- Show before/after layer counts
- Remove hidden layers and empty structures
- Merge compatible layers through Photoshop automation
- Rasterize text layers, smart objects, and layer styles when needed by the selected strategy
- Optionally save partial results even when the target layer count is not reached
- Provide live logs and per-file status

## How To Use

1. Download `LayerSlim-v0.1.0-x64.exe` from Releases.
2. Start LayerSlim on Windows.
3. Drag a folder or PSD/PSB files into the main drop area.
4. Choose the processing strategy and options.
5. Confirm the risk warning.
6. Click **Start Processing**.
7. Check the file list and log after processing finishes.

## Important Risks

- LayerSlim overwrites original PSD/PSB files.
- LayerSlim does not create recoverable backups.
- Complex PSD/PSB files may have slight visual differences after processing.
- Layer names, groups, editability, and original structure may not be preserved.
- Files already open in Photoshop will be skipped.

## Version

Current public release: **v0.1.0 MVP / Public Beta**
