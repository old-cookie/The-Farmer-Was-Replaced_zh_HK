# The Farmer Was Replaced Traditional Chinese (Hong Kong) Localization

## Description

This repository contains the Traditional Chinese (Hong Kong) localization files for The Farmer Was Replaced Traditional.

## Prerequisites

- The Farmer Was Replaced Traditional (Steam version recommended)
- Game version 1.0 or compatible

## Installation Instructions

### Step 1: Download and Extract Files

1. Download the latest release from the [Releases](../../releases) page
2. Extract the downloaded archive to a temporary location
3. Ensure the extracted files include:
   - `docs/` folder with all documentation files
   - `Strings/` folder with all localization files

### Step 2: Locate Game Directory

Navigate to your The Farmer Was Replaced installation directory:

```text
[GAME_INSTALL_LOCATION]\The Farmer Was Replaced\TheFarmerWasReplaced_Data\StreamingAssets\Languages
```

### Step 3: Backup Original ZH Folder (Important!)

**⚠️ Warning:** Installing this localization will overwrite the original Simplified Chinese (ZH) language files.

Before proceeding, create a backup of the original ZH folder:

1. Navigate to: `[GAME_INSTALL_LOCATION]\The Farmer Was Replaced\TheFarmerWasReplaced_Data\StreamingAssets\Languages\ZH`
2. Copy the entire `ZH` folder
3. Rename the copy to `ZH_Backup` or move it to a safe location
4. This allows you to restore the Simplified Chinese version if needed

### Step 4: Install Localization Files

Place the downloaded files in the Locale directory following this structure:

```text
The Farmer Was Replaced/
└── TheFarmerWasReplaced_Data/
    └── StreamingAssets/
        └── Languages/
            └── ZH/
                ├── docs/
                │   ├── backup.md
                │   ├── credits.md
                │   ├── external_editor.md
                │   ├── first_program.md
                │   ├── getting_started.md
                │   ├── home.md
                │   ├── output.md
                │   ├── patchnotes.md
                │   ├── stats.md
                │   ├── scripting/
                │   │   ├── break.md
                │   │   ├── comments.md
                │   │   ├── continue.md
                │   │   ├── debug.md
                │   │   ├── dicts.md
                │   │   ├── for.md
                │   │   ├── functions.md
                │   │   ├── if.md
                │   │   ├── import.md
                │   │   ├── lists.md
                │   │   ├── operators.md
                │   │   ├── scopes.md
                │   │   ├── sets.md
                │   │   ├── tuples.md
                │   │   ├── variables.md
                │   │   └── while.md
                │   └── unlocks/
                │       ├── auto_unlock.md
                │       ├── cactus.md
                │       ├── carrots.md
                │       ├── costs.md
                │       ├── debug2.md
                │       ├── dinosaurs.md
                │       ├── expand_1.md
                │       ├── expand_2.md
                │       ├── fertilizer.md
                │       ├── hats.md
                │       ├── leaderboard.md
                │       ├── mazes.md
                │       ├── megafarm.md
                │       ├── plant.md
                │       ├── polyculture.md
                │       ├── pumpkins.md
                │       ├── senses.md
                │       ├── simulation.md
                │       ├── speed.md
                │       ├── sunflowers.md
                │       ├── timing.md
                │       ├── trees.md
                │       └── watering.md
                └── Strings/
                    ├── button_tooltips.txt
                    ├── buttons.txt
                    ├── code_tooltips.txt
                    ├── execute_errors.txt
                    ├── hat_tooltips.txt
                    ├── item_tooltips.txt
                    ├── languages.txt
                    ├── leaderboard_tooltips.txt
                    ├── object_tooltips.txt
                    ├── options.txt
                    ├── other.txt
                    ├── parse_errors.txt
                    ├── popup_warnings.txt
                    ├── unlock_tooltips.txt
                    └── warnings.txt
```

## Configuration

1. Launch The Farmer Was Replaced
2. Navigate to **Options** → **General** → **Language**
3. Select **繁體中文（香港）**
