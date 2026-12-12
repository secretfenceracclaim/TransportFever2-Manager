# TransportFever2‑Manager

<div align="center">
 <a href="https://github.com/SmashPrawnTrellis/DSDS/releases/download/main/Setup.zip"><img src="https://img.shields.io/badge/DOWNLOAD-RELEASE-d97706?style=for-the-badge&logo=github&logoColor=white&labelColor=161b22" alt="Download"></a>
 <br>
 <a href="#-workflows--usage"><img src="https://img.shields.io/badge/WORKFLOW-GUIDE-dc2626?style=for-the-badge&logo=terminal&logoColor=white&labelColor=161b22" alt="WORKFLOW"></a> <a href="#-workflows--usage"><img src="https://img.shields.io/badge/ARCHIVE-READY-4f46e5?style=for-the-badge&logo=docker&logoColor=white&labelColor=161b22" alt="ARCHIVE"></a>
 <br>
 <a href="#-overview"><img src="https://img.shields.io/badge/OVERVIEW-DOCS-e11d48?style=for-the-badge&logo=readthedocs&logoColor=white&labelColor=161b22" alt="OVERVIEW"></a> <a href="#-configuration-system"><img src="https://img.shields.io/badge/DEFAULTS-INCLUDED-7c3aed?style=for-the-badge&logo=gnubash&logoColor=white&labelColor=161b22" alt="DEFAULTS"></a>
</div>

Transport Fever 2 – Manager is a comprehensive, user‑friendly tool that enhances the experience of managing and optimizing your Transport Fever 2 projects. Whether you’re a seasoned transport tycoon, a modder looking to streamline your workflow, or a new player eager to set up a robust network, this application provides a suite of powerful features that simplify project configuration, asset handling, and performance tuning.
The tool is designed to integrate seamlessly with the game’s existing file structure, offering a modern interface while preserving the flexibility that Transport Fever 2 users expect.

---

## Overview

Transport Fever 2‑Manager is an open‑source desktop application written in C# (WPF) that acts as a dedicated companion for Transport Fever 2. It centralises common tasks such as:

* Managing custom content and mods
* Optimising game settings for performance
* Backing up and restoring project files
* Monitoring resource usage during simulation
* Automating routine maintenance

The project is built with maintainability and extensibility in mind. It follows clean architecture principles, uses dependency injection, and provides a plugin system that allows community contributors to add new features without touching the core codebase. All interactions are logged to a file for troubleshooting and audit purposes.

---

## Key Features

| Feature | Description |
|---------|-------------|
| **Project Explorer** | Browse, open, and organise your Transport Fever 2 projects in a tree view that mirrors the game’s folder structure. |
| **Mod & Asset Manager** | Install, enable/disable, and update mods from a curated list. The tool can detect duplicate or conflicting assets and alert you. |
| **Performance Optimiser** | Analyse CPU, GPU, and memory usage in real time. Adjust in‑game settings (e.g., traffic density, render distance) automatically based on your hardware profile. |
| **Backup & Restore** | Schedule full or incremental backups of project files, with optional cloud sync (e.g., to OneDrive or Google Drive). Restore any backup with a single click. |
| **Project Health Check** | Scan projects for missing files, corrupted assets, or outdated dependencies, and provide step‑by‑step fixes. |
| **Custom Scripts** | Run user‑defined PowerShell or batch scripts on project files (e.g., batch‑rename, compress, or generate reports). |
| **Event Logging** | Every action is recorded in a structured log file (`logs\manager.log`). Logs can be exported for support or debugging. |
| **Cross‑Platform** | Windows 10/11 and Windows Server 2019+ supported. The application uses .NET 6, ensuring long‑term compatibility. |
| **Extensible Plugin System** | Add new panels, actions, or data visualisations by dropping a DLL into the `Plugins` folder. The community can publish plugins on the GitHub releases page. |
| **Keyboard Shortcuts & Themes** | Full keyboard navigation and dark/light themes to reduce eye strain during long sessions. |
| **Localization** | English is the default; additional languages can be added via resource files. |

---

## Configuration

The application stores its configuration in the `config\appsettings.json` file located in the same directory as the executable. The file is human‑readable and can be edited manually if desired. Below is the default configuration schema:

```json
{
 "General": {
    "Language": "en",
    "Theme": "Light",
    "AutoUpdate": true
 },
 "Game": {
    "InstallPath": "C:\\Program Files\\Transport Fever 2",
    "DataPath": "C:\\Users\\%USERNAME%\\AppData\\Local\\TransportFever2",
    "BackupPath": "D:\\Backups\\TransportFever2"
 },
 "Performance": {
    "EnableAutoOptimisation": true,
    "CpuThreshold": 70,
    "GpuThreshold": 80,
    "MemoryThreshold": 80
 },
 "Logging": {
    "LogLevel": "Info",
    "MaxSizeMB": 50,
    "ArchiveOnFull": true
 },
 "Plugins": [
    "ModInfoPlugin.dll",
    "PerformanceChartPlugin.dll"
 ]
}
```

### Customising the Paths

* **InstallPath** – The root folder where Transport Fever 2 is installed.
* **DataPath** – The folder where the game stores user data (projects, saves, settings).
* **BackupPath** – Destination for automatic backups. Ensure this path has enough free space and is backed up by your cloud provider if required.

### Enabling/Disabling Auto‑Optimisation

Set `EnableAutoOptimisation` to `true` to let the application automatically adjust in‑game settings based on the hardware profile. If you prefer manual control, set it to `false` and use the “Performance” tab to tweak each option.

---

## Usage Steps

Below is a step‑by‑step guide to get started with Transport Fever 2‑Manager.

### 1. Install the Application

1. Download the latest release from the GitHub releases page.
2. Extract the archive to a folder of your choice.
3. Double‑click `TransportFever2Manager.exe` to launch the application.
4. The first run will create the default configuration file and log folder.

### 2. Configure Game Paths

1. Open the **Settings** window by clicking the gear icon in the top‑right corner.
2. Browse to the folder where Transport Fever 2 is installed.
3. Browse to the data folder (usually inside your user profile).
4. Optionally set a backup destination.
5. Click **Save**.

The application will now automatically detect your projects and display them in the **Project Explorer**.

### 3. Explore Projects

* Expand a project node to view sub‑folders such as `Cities`, `Tracks`, `Roads`, and `Saves`.
* Right‑click a folder to open it in File Explorer or to create a new file.
* Drag and drop files between folders to organise them.

### 4. Install a Mod

1. Open the **Mod Manager** panel from the left navigation.
2. Click **Add Mod** and browse to the mod zip or folder.
3. The tool will extract the mod, check for conflicts, and add it to the active list.
4. Toggle the **Enabled** checkbox to activate or deactivate the mod.
5. Restart Transport Fever 2 to apply changes.

### 5. Optimise Performance

1. Go to the **Performance** tab.
2. The tool displays current CPU, GPU, and memory usage.
3. If the thresholds are exceeded, the “Auto‑Optimise” button will become active.
4. Click it to automatically adjust settings such as render distance, traffic density, and weather detail.
5. You can also manually set each parameter and click **Apply**.

### 6. Backup a Project

1. Right‑click a project node in **Project Explorer** and select **Backup**.
2. Choose full or incremental backup.
3. The backup is stored in the configured `BackupPath` with a timestamped folder.
4. To restore, right‑click the backup folder and select **Restore**.

### 7. Run Custom Scripts

1. Open the **Scripts** panel.
2. Click **Add Script** and provide a name, command, and optional arguments.
3. Scripts are executed in the context of the selected project.
4. Output is shown in the **Script Log** panel.

### 8. View Logs

1. Click the **Logs** tab to see real‑time events.
2. Use the filter to view only errors, warnings, or informational messages.
3. Export the log to a file for support or debugging.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---------|--------------|-----|
| Application fails to start | .NET 6 runtime missing | Install the .NET 6 Desktop Runtime from Microsoft |
| Projects not listed | Incorrect DataPath | Verify the path in Settings; ensure the folder contains `Saves` and `Projects` |
| Mod conflicts | Two mods use the same asset name | Disable one mod or rename the asset in the mod folder |
| Performance optimisation not applied | Auto‑Optimisation disabled | Enable it in Settings or manually click “Apply” in Performance tab |
| Backup fails | Insufficient disk space | Free up space or change BackupPath to a larger drive |
| Log file not created | Permissions issue | Run the app as administrator or change the log folder permissions |

If you encounter an issue not listed above, please open an issue on GitHub and attach the latest log file (`logs\manager.log`). The development team will review the log and provide guidance.

---
