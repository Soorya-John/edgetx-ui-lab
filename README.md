# EdgeUI

An alpha interface study for EdgeTX radios with a 128 × 64 monochrome screen. The first target is the RadioMaster Pocket. It runs as an EdgeTX Tools Lua script and reads the active model, link signal and firmware details.

## Try it

Copy `SCRIPTS/TOOLS/EdgeUI.lua` to the same path on an EdgeTX SD card. Safely eject the card, then open **Radio Settings → Tools → EdgeUI**. Use the roller to choose a page, **ENT** to open it and **RTN** to return. Exit from the page list with **RTN**.

Use a simulator model with RF modules off when exploring the interface. The tool does not alter models, mixes, radio settings or files.

If EdgeUI is missing from the Tools menu, check that the file is at `SCRIPTS/TOOLS/EdgeUI.lua` relative to the SD card root. When copying from a GitHub source ZIP, open the extracted repository folder and copy the Lua file itself. On Windows, enable file extensions in Explorer to catch a filename ending in `.lua.txt`.

## Alpha scope

The four pages are Home, Model, Telemetry and Radio. Home and Model show the active model name. Telemetry shows the RSSI value exposed by EdgeTX or a no-signal state. Radio shows the EdgeTX version and radio identifier.

This is a foundation for discussing hierarchy, typography and navigation. It does not replace the EdgeTX firmware interface.

## Run the smoke test

From the repository root, run the following with Lua 5.2 installed.

```sh
lua tests/smoke.lua
```

The test uses mocked EdgeTX APIs to check menu navigation, missing model data and the no-signal display.
