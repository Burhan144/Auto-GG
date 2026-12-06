# AutoGG

A simple Minecraft Fabric mod that automatically sends `gg` when a victory message appears in chat.

## Features
- Sends `gg` automatically when it detects `Victory`.
- Works with any Minecraft username.
- No commands or keybinds needed.
- Lightweight and easy to use.

## Requirements
- Minecraft Java 1.21.11
- Fabric Loader
- Fabric API
- Java 21

## Installation
1. Install Fabric Loader.
2. Install Fabric API.
3. Download the AutoGG `.jar` file.
4. Put it in your Minecraft `mods` folder.
5. Launch Minecraft with Fabric.

## Testing
Tested on LifeAMC.fun.

## Build
To build the mod, open the project folder in a terminal and run:

```powershell
.\gradlew.bat build
```

The JAR file will be in `build/libs/`.

## Author
Cryvonn

## Version
1.0.0

## Note
AutoGG detects incoming game messages containing the word `Victory`. It may not work with custom victory screens or HUDs.
