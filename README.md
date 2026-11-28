
```text
      ██╗ █████╗  ██████╗██╗  ██╗████████╗██████╗ ██╗   ██╗
      ██║██╔══██╗██╔════╝╚██╗██╔╝╚══██╔══╝██╔══██╗╚██╗ ██╔╝
      ██║███████║██║      ╚███╔╝    ██║   ██████╔╝ ╚████╔╝ 
 ██   ██║██╔══██║██║      ██╔██╗    ██║   ██╔══██╗  ╚██╔╝  
 ╚█████╔╝██║  ██║╚██████╗██╔╝ ██╗   ██║   ██████╔╝   ██║   
  ╚════╝ ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝   ╚═╝   ╚═════╝    ╚═╝   
```

# Elden Ring Modding Setup Guide

Created by **Jacxtby** — Step-by-step installation and configuration guide for modded Elden Ring (Convergence + Seamless Co-op + Movesets & QoL mods).

---

## 1. Base Game Preparation

1. **Install** Game version **`1.17.2` (Regulation version `1.17.3`)** and all DLCs.
2. **Turn OFF** Automatic Updates:
   - Navigate to `C:\Program Files (x86)\Steam\steamapps\`
   - Right-click `appmanifest_1245620.acf` > **Properties** > Check **Read-only** > **Apply** > **OK**.
3. **Create** User data directory in `AppData\Roaming`:
   - Launch the game once, then exit to generate the default save folder.

---

## 2. Folder Structure & Backups

### 2.1 Create `BACKUP` Folder Structure
Create the following directory tree:
```text
BACKUP/
└── ELDEN RING BACKUP/
    ├── STEAM/
    ├── APP DATA ROAMING/
    └── MODS/
```

### 2.2 Backup Vanilla Files
- **Copy** your clean Game directory -> `BACKUP\ELDEN RING BACKUP\STEAM`
- **Copy** your User data directory (`AppData\Roaming\EldenRing`) -> `BACKUP\ELDEN RING BACKUP\APP DATA ROAMING`

### 2.3 Create `MODDING` Folder Structure
Create the following directory tree:
```text
MODDING/
└── ELDEN RING MODDING/
    ├── PREREQUISITES/
    └── MODS/
```

---

## 3. Download & Install Prerequisites

### 3.1 Mod Engine 2
- **Author:** katalash et al.
- **Link:** [GitHub Releases](https://github.com/soulsmods/ModEngine2/releases)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\PREREQUISITES`
  - **Copy** archive -> `ELDEN RING MODDING\PREREQUISITES`
- **Setup:**
  - Create a **Shortcut** of `launchmod_eldenring.bat` -> `ELDEN RING MODDING`
  - **Rename** the shortcut to `Elden Ring Modded`

### 3.2 Elden Mod Loader
- **Author:** TechieW
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/117)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\PREREQUISITES`
  - **Copy** archive -> `ELDEN RING MODDING\PREREQUISITES`
- **Installation:**
  - **Copy** `mods`, `dinput8.dll`, `mod_loader_config.ini` -> `<Game Directory>`

### 3.3 Anti-cheat Toggler and Offline Launcher
- **Author:** TechieW
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/90)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\PREREQUISITES`
  - **Copy** archive -> `ELDEN RING MODDING\PREREQUISITES`
- **Installation & Setup:**
  - **Copy** `steam_appid.txt`, `winhttp.dll`, `anti_cheat_toggler_config.ini`, `anti_cheat_toggler_mod_list.txt`, `start_game_in_offline_mode.exe`, `toggle_anti_cheat.exe` -> `<Game Directory>`
  - Create a **Shortcut** of `toggle_anti_cheat.exe` -> `ELDEN RING MODDING`
  - **Rename** the shortcut to `Toggle Anti-Cheat`

---

## 4. Download & Install Mods

### 4.1 The Convergence (`v3.0.4.1`)
- **Author:** AronTheBaron et al.
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/3419)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation & Setup:**
  - **Create** folder `Elden Ring Convergence Files` inside `MODDING\ELDEN RING MODDING`
  - **Install** and select `MODDING\ELDEN RING MODDING\Elden Ring Convergence Files` as the destination.
  - Create a **Shortcut** of `Start_Convergence.bat` -> `ELDEN RING MODDING`
  - **Rename** the shortcut to `Elden Ring Convergence`

---

### 4.2 Seamless Co-op (Elden Ring)
- **Author:** Yui
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/510)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Configuration:**
  - **Edit** `ersc_settings.ini`:
    ```ini
    ; Session password
    cooppassword = XYZ
    ```
- **Installation & Setup:**
  - **Copy** `ersc_launcher.exe`, `SeamlessCoop` -> `ELDEN RING\Game`
  - **Copy** `ersc_launcher.exe`, `SeamlessCoop` -> `ConvergenceER`
  - **Copy** `ersc_settings.ini` -> `<Game Directory>\mods`
  - Create a **Shortcut** of `ersc_launcher.exe` -> `ELDEN RING MODDING`
  - **Rename** the shortcut to `Elden Ring COOP`

---

### 4.3 Convergence X Clevers X Mckenyu x Gamma AND A LOT MORE
- **Author:** canalpa
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/10388)
- **Installer Options:**
  - Nightreign Movement by neiroxgod
  - Infinite Durations Regulation – Weapon Buffs Only
  - Infinite Arrows and Bolts
  - Seamless Co-op *(Password: `XYZ`)*
  - Deflect Me Not
  - Gamma's Magic Rescribed
  - Dragon Heart Rework
  - Draconic weapon changes
  - Wayward Tarnished
- **Required Sub-Mods (for installer):**
  - `V7.1.1 - Main Files (For installer use)` by canalpa
  - `Clever's Moveset Modpack` by Clever
  - `McKenyu's Moveset Modpack` by McKenyu
  - `Merge DMN Files-Deflect Me Not EXP37.1` by canalpa
  - `Nightreign Movement` by neiroxgod
  - `Gamma's Magic Rescribed` by GAMMANguyener
  - `Wayward Tarnished - Offline Invasions version 1.2.3` by imCioco
  - **Installer Flow:** `Search` > `Next` > `DONE` > Run `Canalpa Mod Configuration Manager.exe` > Change **ON** button to `F5`
- **Backup & Archive:**
  - **Copy** newly downloaded mods -> `ELDEN RING MODDING\MODS\7.3 MODS FOR 7.3 Convergence X Clevers X Mckenyu x Gamma AND A LOT MORE`
  - **Copy** newly downloaded mods -> `ELDEN RING BACKUP\MODS\7.3 MODS FOR 7.3 Convergence X Clevers X Mckenyu x Gamma AND A LOT MORE`
- **Configuration:**
  - **Edit** `SkillBindings.ini` in `ConvergenceER\mod\dll`:
    ```ini
    [Skills]
    Skill = MOUSE4
    Ultimate = MOUSE5
    ```
  - **Edit** `NightreignMovement.ini` in `ConvergenceER\mod\dll`:
    ```ini
    [Skills]
    HUD = 0

    [Movement]
    FallProtection=0
    ```
- **In-Game Activation:** Press `F5` *(changed from default `F10`)*

---

### 4.4 Pause the Game
- **Author:** TechieW & iArtorias
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/43)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `mods` -> `<Game Directory>`
- **In-Game Activation:** Press `P`

---

### 4.5 Unlock the Framerate
- **Author:** TechieW
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/216)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `mods` -> `<Game Directory>`

---

### 4.6 Faster Respawn
- **Author:** ImAxel0
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/501)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `FasterRespawn.dll` -> `<Game Directory>\mods`

---

### 4.7 Map for Goblins - DLL (`Convergence 3.x`)
- **Author:** VirusAlex
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/10062)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `MapForGoblins.dll`, `MapForGoblins.ini` -> `ConvergenceER\mod\dll`
- **Configuration:**
  - **Edit** `convergence.me3` and `convergence - seamless.me3` — add the following line:
    ```toml
    [[natives]]
    path = './../mod/dll/MapForGoblins.dll'
    ```
- **In-Game Activation:** Press `F10`

---

### 4.8 Spirit Multiplier
- **Author:** ALR2310
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/11168)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `SpiritMultiplier.dll`, `SpiritMultiplier.ini` -> `ConvergenceER\mod\dll`
- **Configuration:**
  - **Edit** `convergence.me3` and `convergence - seamless.me3` — add the following line:
    ```toml
    [[natives]]
    path = './../mod/dll/SpiritMultiplier.dll'
    ```

---

### 4.9 Immersion HUD (`Locked In No Health Bars V1.3`)
- **Author:** endorphinsarah
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/11434)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `menu` -> `ConvergenceER\mod`

---

### 4.10 Free Camera
- **Author:** Logersnamed
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/9420)
- **Backup & Archive:**
  - **Copy** archive -> `ELDEN RING BACKUP\MODS`
  - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
  - **Copy** `Freecam.dll`, `Freecam` -> `ConvergenceER\mod\dll`
- **Configuration:**
  - **Edit** `convergence.me3` and `convergence - seamless.me3` — add the following line:
    ```toml
    [[natives]]
    path = './../mod/dll/Freecam.dll'
    ```
- **In-Game Activation:** Press `F1`

---

### 4.11 Disable Rune Loss DLL
- **Author:** zibinha1
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/11237)
- **Backup & Archive:**
 - **Copy** archive -> `ELDEN RING BACKUP\MODS`
 - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
 - **Copy** `Zibinha_NoRuneLoss.dll`, `Zibinha_NoRuneLoss.ini` -> `ConvergenceER\mod\dll`
- **Configuration:**
 - **Edit** `convergence.me3` and `convergence - seamless.me3` — add the following line:
    ```toml
    [[natives]]
    path = './../mod/dll/Zibinha_NoRuneLoss.dll'
    
    ```

    ### 4.12 Boss Invazion Project
- **Author:** CardosoOriginal
- **Link:** [Nexus Mods](https://www.nexusmods.com/eldenring/mods/11389)
- **Backup & Archive:**
 - **Copy** archive -> `ELDEN RING BACKUP\MODS`
 - **Copy** archive -> `ELDEN RING MODDING\MODS`
- **Installation:**
 - **Copy** `Cardoso_Boss_Invazion.dll`, `Cardoso_Boss_Invazion_HYBRID_TEST.ini`, `Cardoso_Boss_Invazion_names.txt`, `Cardoso_Boss_Invazion_REWARDS_TEST.ini` -> `<Game Directory>\mods`
- **Configuration:**
 - **Edit** `convergence.me3` and `convergence - seamless.me3` — add the following line:
    ```toml
    [[natives]]
    path = './../mod/dll/Cardoso_Boss_Invazion.dll'
    ```
- **In-Game Activation:** Press `F7`
