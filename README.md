# DarkGrittyDrivingVI

https://github.com/user-attachments/assets/c0326337-268c-41d1-9dfe-74215769c8cd

GTA 4's car physics and spoken GPS in GTA 6.

## You need

- This was tested on Vodka but should work on anything LARP based, with VISE 1.0.0 or newer
- Tested on GTA 6 build 1.0.2.1

## Install

1. Close the game.
2. Copy the folders `plugins`, `scripts` and `DarkGrittyDrivingVI` into the game folder, say  `vodka.exe` as an example. Say yes to merging folders.
3. If you had it under an older name, take these out: `Gta4Pack.asi`, `Gta4CarPhysics.asi` and `VoiceGps.asi` from `plugins`, and `gta4-car-physics.luau` from `scripts`.
4. Start the game.

## Settings

Pause menu > VISE Plugins > DarkGrittyDrivingVI

| Setting | Choices |
|---|---|
| Car physics | On or Off |
| Voice GPS | Default, Male, Squeaky or Off (Off also silences the chime) |
| Voice volume | 0 to 150 % |
| Corner chime | On or Off |
| Chime volume | 0 to 100 % |

The page works with controller, keyboard and mouse. Changing a volume plays a sample. Settings are saved by themselves.

## What it does

**Car physics:** cars lean in corners, dip when braking and slide more, each by its own weight and size.

**GPS:** set a waypoint and drive. As in GTA 4, each turn is spoken once, and a short chime plays just before the corner. About one chime in 21 is the default voice saying "bing bong" instead. Distances are GTA 4's own steps, so "200 yards" can mean anything from about 160 to 310 metres.

## If something is wrong

| Problem | What to do |
|---|---|
| No GPS voice | Look in `DarkGrittyDrivingVI\DarkGrittyDrivingVI.log`. It says whether the voices were found. The game's master volume counts too. |
| No menu entry | Check that VISE is 1.0.0 or newer. |
| "Script not running" | `scripts\DarkGrittyDrivingVI.luau` is missing. |
| You want more detail in the log | Put `debug=1` in `DarkGrittyDrivingVI\DarkGrittyDrivingVI.ini`. |
