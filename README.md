# Darkest Dungeon SaveManager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-ea580c?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-key-capabilities"><img src="https://img.shields.io/badge/FEATURES-MODULES-65a30d?style=for-the-badge&logo=sparkles&logoColor=white&labelColor=161b22" alt="FEATURES"></a> <a href="#-architecture--modules"><img src="https://img.shields.io/badge/RUNTIME-SPECS-dc2626?style=for-the-badge&logo=code&logoColor=white&labelColor=161b22" alt="RUNTIME"></a>
 <br>
 <a href="#-configuration-system"><img src="https://img.shields.io/badge/PROFILES-ISOLATED-b45309?style=for-the-badge&logo=git&logoColor=white&labelColor=161b22" alt="PROFILES"></a> <a href="#-frequently-asked-questions"><img src="https://img.shields.io/badge/FAQ-ANSWERS-0f766e?style=for-the-badge&logo=book&logoColor=white&labelColor=161b22" alt="FAQ"></a>
</div>

*Version 1.2.0*

---

## Overview

**Darkest Dungeon SaveManager** is an open‑source, cross‑platform utility designed to simplify the management of save files for *Darkest Dungeon* and its various expansions. The tool provides a clean graphical interface as well as a powerful command‑line mode, allowing players to back up, restore, rename, and organise their save data with confidence. By abstracting the underlying file‑system details, the SaveManager eliminates the risk of accidental overwrites and makes it trivial to maintain multiple play‑throughs, experiment with different difficulty settings, or share a particular game state with friends.

The project is written in Python 3.10+ and leverages the **Tkinter** library for the desktop UI and the **Click** package for the CLI. All operations are performed atomically, and a comprehensive logging system records each action for auditability. The repository follows a conventional layout, includes thorough documentation, and is ready for contribution from both developers and end‑users who wish to extend its capabilities.

---

## Key Features

- **Cross‑Platform Compatibility**
 - Works on Windows, macOS, and Linux without modification.
 - Automatic detection of the default save directory for each supported OS.

- **Graphical User Interface (GUI)**
 - Intuitive drag‑and‑drop support for moving saves between slots.
 - Real‑time preview of save metadata (character roster, progress level, last played date).
 - Colour‑coded status indicators for corrupted or incomplete saves.

- **Command‑Line Interface (CLI)**
 - Scriptable commands for batch processing (e.g., `darkest-save-manager backup all`).
 - JSON output mode for integration with external tools or CI pipelines.

- **Versioned Backups**
 - Unlimited snapshot history with automatic pruning based on user‑defined retention policies.
 - Timestamped folders that preserve the exact state of the save directory at the moment of backup.

- **Integrity Verification**
 - SHA‑256 checksum generation for each saved file.
 - Optional validation step that warns the user when a file fails the checksum test.

- **Portable Profiles**
 - Export and import of entire profile bundles (including all saves, configuration, and logs) as a single `.zip` archive.
 - Ideal for moving a complete game state between computers.

- **Customisable Settings**
 - Configurable default backup location (local drive, network share, or cloud‑mounted folder).
 - Adjustable UI themes (light, dark, system) and language localisation (English, French, German, Spanish).

- **Extensive Logging & Reporting**
 - Rotating log files with configurable verbosity levels (ERROR, WARN, INFO, DEBUG).
 - Automatic generation of an HTML report summarising the most recent operations.

- **Safety‑First Design**
 - All file‑system writes are performed via temporary staging files and atomic renames to prevent data loss.
 - A “dry‑run” mode lets users preview the outcome of a command before committing any changes.

---

## Configuration

The SaveManager stores its configuration in a JSON file located at:

- **Windows:** `%APPDATA%\DarkestDungeonSaveManager\config.json`
- **macOS:** `~/Library/Application Support/DarkestDungeonSaveManager/config.json`
- **Linux:** `~/.config/DarkestDungeonSaveManager/config.json`

A sample configuration file is provided in the repository under `example/config.sample.json`. Below is an annotated excerpt that illustrates the most common options:

```json
{
 "save_directory": "", // Auto‑detect if left empty, otherwise absolute path.
 "backup_directory": "C:/DarkestBackups", // Destination for all backup snapshots.
 "retention_policy": {
    "max_snapshots": 30,                    // Keep the most recent 30 snapshots per slot.
    "max_age_days": 90                      // Delete snapshots older than 90 days.
 },
 "ui": {
    "theme": "system",                      // Options: "light", "dark", "system".
    "language": "en"                        // ISO‑639‑1 code; additional translations are in /locales.
 },
 "logging": {
    "level": "INFO",                        // DEBUG, INFO, WARN, ERROR.
    "log_file": "darkest_save_manager.log",
    "max_file_size_mb": 5,
    "backup_count": 3
 },
 "integrity_check": true, // Enable SHA‑256 verification on every load.
 "dry_run_default": false // If true, the CLI will default to dry‑run mode.
}
```

### Editing the Configuration

1. **Manual Edit** – Open the file in any plain‑text editor, modify the desired fields, and save. The application reloads the configuration on next start.
2. **In‑App Settings** – The GUI includes a **Preferences** dialog (⚙️) that mirrors the JSON structure. Changes made here are written back to the file automatically.
3. **CLI Override** – Most commands accept a `--config <path>` flag that points to an alternative JSON file, enabling per‑run customisation without touching the default file.

---

## Usage

### Graphical Mode

1. **Launch** – Run `python -m darkest_save_manager` or double‑click the provided `DarkestSaveManager.exe` (Windows) / `DarkestSaveManager.app` (macOS).
2. **Select Profile** – The left pane lists all detected save slots. Click a slot to view its details.
3. **Backup** – Press the **Backup** button or right‑click a slot and choose *Create Snapshot*.
4. **Restore** – Choose a snapshot from the history list, then click **Restore**. A confirmation dialog will appear.
5. **Export/Import** – Use the **File → Export Profile** menu to generate a portable archive, or **File → Import Profile** to load one.

### Command‑Line Mode

All CLI commands share a common root entry point:

```bash
darkest-save-manager <command> [options]
```

#### Common Commands

| Command | Description | Example |
|---------|-------------|---------|
| `list` | Show all detected save slots with basic metadata. | `darkest-save-manager list` |
| `backup` | Create a snapshot of one or more slots. | `darkest-save-manager backup slot1 slot3` |
| `restore` | Restore a specific snapshot to a slot. | `darkest-save-manager restore slot2 --snapshot 2024-11-05T14-30-00` |
| `purge` | Delete old snapshots according to the retention policy. | `darkest-save-manager purge --dry-run` |
| `export` | Produce a portable `.zip` containing all saves and config. | `darkest-save-manager export --output my_profile.zip` |
| `import` | Load a previously exported bundle. | `darkest-save-manager import my_profile.zip` |
| `verify` | Run SHA‑256 checks on all saves and report anomalies. | `darkest-save-manager verify --verbose` |
| `report` | Generate an HTML summary of recent operations. | `darkest-save-manager report --output report.html` |

#### Flags & Options

- `--config <path>` – Use a custom configuration file.
- `--dry-run` – Simulate the command without making changes.
- `--verbose` – Increase output detail (useful for debugging).
- `--log-level <LEVEL>` – Temporarily override the logging level (e.g., DEBUG).

#### Example Workflow (CLI)

```bash
# 1. List current slots
darkest-save-manager list

# 2. Create a backup of every slot
darkest-save-manager backup all --dry-run # Preview first
darkest-save-manager backup all # Execute

# 3. Verify integrity after backup
darkest-save-manager verify --verbose

# 4. Export the whole profile for sharing
darkest-save-manager export --output my_dungeon_profile.zip

# 5. Clean up old snapshots (real run)
darkest-save-manager purge
```

---
