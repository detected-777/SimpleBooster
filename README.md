# Ultimate PC Optimizer

A free, local-first Windows desktop utility built with C# and WPF on .NET 8. The redesigned interface uses a dark theme and grouped navigation. It has no ads, subscriptions, telemetry, or third-party runtime packages.

## What works

- Dashboard: one-second system CPU history; physical RAM use and available memory; Windows drive used/free space; Windows version, processor identifier, and uptime; a clearly qualified resource-headroom indicator and live recommendations.
- PC Optimization: read-only process working-set list. It never stops processes. Recommendations direct users to review apps they recognize.
- Gaming: opens Windows Game Mode and Game Bar settings. CPU and memory readings link back to the dashboard.
- Cleaner: previews and removes accessible files in the current user's temporary folders. Cleanup requires confirmation; locked/inaccessible files are skipped. The Recycle Bin is only opened, not emptied. Browser caches are untouched.
- App Manager: reads installed desktop application names, publishers, and versions from uninstall registry entries; supports search; asks before opening Windows' Programs and Features. The app never uninstalls software itself.
- Startup Manager: opens Windows Startup apps settings; this app does not change startup entries.
- Security: asks Microsoft Defender's installed command-line engine to run quick, full, or selected-folder scans where available. Full scan requires confirmation. The app does not replace antivirus or disable protection. Follow results in Windows Security.
- Windows Tweaks: opens Windows settings for Game Mode, Game Bar, and background app permissions. Other system tweaks are identified as unavailable here.
- System Restore: opens Windows System Protection and Recovery. This build does not create restore points or apply system-level tweaks.
- Settings: shows app/system information and permission behavior. Dark theme is currently the only app theme.

GPU model/load, temperatures, FPS overlay, startup-entry editing, power plan/service/registry tweaks, Defender scan progress/results inside this app, browser cleanup, duplicate-file scanning, install dates, app size, per-folder storage analysis, and rollback journaling are not implemented. The UI marks unavailable data and actions directly; it does not substitute estimates or fake toggles.

## Build

Requirements: Windows 10 or 11 and the .NET 8 SDK.

dotnet build .\UltimatePcOptimizer\UltimatePcOptimizer.csproj -c Release

Publish a self-contained x64 executable:

dotnet publish .\UltimatePcOptimizer\UltimatePcOptimizer.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true

For ARM64, change the runtime identifier to win-arm64. No MSI/installer is included. The executable is unsigned.

## Dependencies

- .NET 8 Windows Desktop/WPF (bundled by self-contained publish).
- Windows APIs, registry, and shell.
- Optional Microsoft Defender MpCmdRun.exe supplied by Windows Defender.
- No NuGet packages.

## Safe manual checks

1. Open each sidebar section and confirm the title/description and controls match its function.
2. Watch Dashboard values update; compare memory and CPU with Task Manager. GPU, temperature, and FPS should remain visibly unavailable.
3. Use App Manager search and refresh; select an entry and open Windows' app list only if desired. Cancel the confirmation to verify no uninstaller launches.
4. In Cleaner, run Preview space. For a cleanup check, review the confirmation carefully; cleanup only targets the current user's temporary folders.
5. In Security, verify whether Defender is found. Quick/full/custom scans can trigger Windows Defender remediation under Windows' protection policy. Full scan asks for confirmation.
6. Open Game Mode, Startup apps, Background permissions, System Protection, and Recovery settings and confirm Windows owns their controls.
7. Resize the window down to its minimum size and maximize it; content should remain scrollable and the metric cards reflow.
