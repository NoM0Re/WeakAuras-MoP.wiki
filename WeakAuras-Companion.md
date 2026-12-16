[WeakAuras Companion](https://weakauras.wtf/) checks [Wago.io](https://wago.io/) for updates to your auras. You review and apply each update in WeakAuras.

## Before you start

Exit the game and back up your `WTF` folder, including `Config.wtf` and your account’s `SavedVariables`. Keep the backup outside the game folder.

The original 5.4.8 client keeps `Interface` and `WTF` directly in the game directory. If Companion expects a modern folder layout, use one of the methods below. Both give Companion the same view of the files.

```text
World of Warcraft/
├── Data/
│   └── file.txt
└── _retail_/
    ├── Wow.exe
    ├── Interface/
    │   └── AddOns/
    └── WTF/
```

Use a **new, separate folder** for this setup. Leave existing Blizzard installations and the client’s own `Data` folder alone.

## Method 1 — Link your existing installation

A directory link lets Companion and the game use the same addon files and saved settings. Replace the example paths with your own. The link target is the folder containing `Wow.exe`.

### Windows

Open Command Prompt as administrator. The following example uses `C:\MoP Companion\World of Warcraft` for Companion and `D:\Games\WoW 5.4.8` for the game.

```cmd
mkdir "C:\MoP Companion\World of Warcraft\Data"
type nul > "C:\MoP Companion\World of Warcraft\Data\file.txt"
mklink /D "C:\MoP Companion\World of Warcraft\_retail_" "D:\Games\WoW 5.4.8"
```

### macOS or Linux

In a terminal, replace the first path in `ln -s` with the absolute path to your game folder.

```sh
mkdir -p "$HOME/MoP Companion/World of Warcraft/Data"
touch "$HOME/MoP Companion/World of Warcraft/Data/file.txt"
ln -s "/path/to/WoW 5.4.8" "$HOME/MoP Companion/World of Warcraft/_retail_"
```

## Method 2 — Copy the installation

1. Create a separate `World of Warcraft` folder with two subfolders, `Data` and `_retail_`.
2. Place an empty `file.txt` in `Data`.
3. Copy the contents of your MoP game folder into `_retail_` so that `_retail_/Wow.exe` exists.
4. Launch the copied client from now on. The original installation has its own separate addons and saved settings.

## Check for updates

1. Open Companion, choose the new `World of Warcraft` folder and select the account you play on.
2. Click **Fetch Updates**. On the first run, restart the game so it can discover the `WeakAurasCompanion` addon.
3. Open `/wa` and look for the update icon next to an aura you imported from Wago. For later updates, a `/reload` usually suffices.
4. Check that the update supports the original 5.4.8 client before applying it. The `_retail_` folder name is only for detection. Auras written for a different client can call APIs that 5.4.8 lacks.

For general setup instructions, see the [Companion project guide](https://github.com/WeakAuras/WeakAuras-Companion#how-to-use).
