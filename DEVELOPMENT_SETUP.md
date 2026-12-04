# LeafIQ Development Environment Setup

Documentation for Jira task **LIQ-2: Validate Development Environment and Toolchain Compatibility**.

## Verified Environment Details

| Component | Verified Value / Status |
| --- | --- |
| Operating system | Windows |
| IDE | Google Antigravity |
| Git | 2.56.1 |
| Python | 3.11.9 |
| pip | 26.3 |
| Node.js | 26.13.1 |
| npm | 11.20.0 |
| Java JDK | 27.0.1.1 |
| Android SDK Platform | android-37.0 |
| Android Build Tools | 36.0.0 |
| ADB | 37.0.3 |
| `ANDROID_HOME` | Configured |
| Version control | GitHub |
| Project management | Jira |

## Environment Setup Notes

### Python & `pip` (Windows Application Control)
- On this Windows environment, **Windows Application Control blocks `pip.exe`**.
- Always invoke `pip` as a Python module using `python -m pip` instead of calling `pip` or `pip.exe` directly:
  ```powershell
  python -m pip --version
  ```

### Android SDK & `ANDROID_HOME`
- `ANDROID_HOME` is configured and points to the local Android SDK directory.
- Ensure the following Android SDK subdirectories are present under `$env:ANDROID_HOME`:
  - `platforms\android-37.0` (Android SDK Platform `android-37.0`)
  - `build-tools\36.0.0` (Android Build Tools `36.0.0`)
  - `platform-tools` (`adb` `37.0.3`)
- Ensure `%ANDROID_HOME%\platform-tools` is available on `PATH` so `adb` can be run from any terminal.

### Version Control & Project Management
- Source code is hosted on **GitHub**.
- Issue tracking and sprint workflows are managed in **Jira** (task **LIQ-2**).
- Development is performed in **Google Antigravity**.

## Verification Commands

Run the following commands in PowerShell to verify the active branch and local toolchain before starting feature work:

### Git & Branch Verification
```powershell
git branch --show-current
git --version
git remote -v
```

### Python & `pip`
```powershell
python --version
python -m pip --version
```

### Node.js & npm
```powershell
node --version
npm --version
```

### Java JDK
```powershell
java -version
javac -version
```

### Android SDK & ADB
```powershell
$env:ANDROID_HOME
adb version
Get-ChildItem "$env:ANDROID_HOME\platforms"
Get-ChildItem "$env:ANDROID_HOME\build-tools"
```

If Android SDK Command-line Tools (`sdkmanager`) are on `PATH`, you can also inspect installed packages with:
```powershell
sdkmanager --list_installed
```

## Pending Compatibility Checks

- **Dependency compatibility pending:** Node.js (`26.13.1`), Java (`27.0.1.1`), and Android SDK (`android-37.0` / Build Tools `36.0.0`) compatibility with the selected project dependencies is currently **pending** and must be verified once project dependencies and build configurations are introduced.
