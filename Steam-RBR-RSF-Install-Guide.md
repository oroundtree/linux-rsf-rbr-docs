# Installing RSF RBR on Linux via Steam

*A guide to getting Richard Burns Rally running through the RallySimFans launcher on Linux*

*December 2026*

## Prerequisites

| Requirement | Notes |
| - | - |
| **Steam** | All .exe files are added as non-steam games and linked to the same prefix |
| **winetricks** | Used to install runtime dependencies into the prefix |
| **Latest Proton GE** | This guide uses **GE-Proton11-17** |

> Throughout this guide, `<PATH_TO_RBR_PREFIX>` is a placeholder for the folder you create in Step 1.

## Installation Steps

### 1. Create the prefix folder

Create a new folder wherever you want your RBR Wine prefix to live.

```
mkdir -p ~/Games/rbr-prefix
```

### 2. Download the launcher

Download the new RSF launcher and extract it into its own folder somewhere on your system.

- **Download:** [https://www.rallysimfans.hu/rbr/download.php?download=launcher](https://www.rallysimfans.hu/rbr/download.php?download=launcher)

> This folder does **not** need to be inside the prefix folder.

### 3. Add the launcher to Steam

1. Add the launcher as a **non-Steam game**.

2. Set the **compatibility tool** to your Proton GE installation.

3. Set the following **launch options**:

```
STEAM_COMPAT_DATA_PATH=<PATH_TO_RBR_PREFIX> %command%
```

### 4. Generate the prefix and install dependencies

Run the launcher once, then close it to generate the prefix. Then install 7-Zip and .NET Desktop Runtime 10 into the prefix using winetricks:

```
WINEPREFIX=<PATH_TO_RBR_PREFIX> winetricks 7zip dotnetdesktop10
```

### 5. Run the installer

Launch the launcher again and follow the on-screen install instructions:

1. Select the features you want to download.

2. Start the download.

> **Optional: reusing a previous download** If you've already downloaded the `rsf_installer_files` before, you can point the launcher at them through the `Z:` drive in Wine, e.g. `Z:\home\USER\Downloads\rsf_installer_files`

### 6. Point Steam at the installed launcher

Once the launcher has finished installing, add the **installed** launcher as a non-Steam game:

```
<PATH_TO_RBR_PREFIX>/pfx/drive_c/Games/Richard Burns Rally/RSFLauncher.exe
```

Then configure it:

- **Compatibility tool:** your Proton GE installation

- **Launch options:**

```
WINEDLLOVERRIDES="mfc70,mfc71,msvci70,msvcp70,msvcp71,msvcr71,msvcp140=n,b" STEAM_COMPAT_DATA_PATH=<PATH_TO_RBR_PREFIX> %command%
```

### 7. Play

Run the launcher through Steam and enjoy the game.

## Known Issues

- **Dropdown boxes don't work and**menus only open for a split second when clicked.

- **"1 Issues" warning** - clicking the warning in the launcher does nothing.

- **Some buttons throw an error window**  e.g. *Controls → Steering Wheel → Details…*

  - **Fix:** ensure `dotnetdesktop10` is installed in the prefix.

- **Setups not auto-downloading**  affects all cars.
