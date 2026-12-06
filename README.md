# scoop-ytune

[Scoop](https://scoop.sh) bucket for [YTune](https://github.com/NetoTTT/YTune) (unofficial YouTube Music clients).

```powershell
scoop bucket add ytune https://github.com/NetoTTT/scoop-ytune
scoop install ytune/ytune-tui   # terminal client; commands: ytune-tui, ytune, yt
scoop install ytune/ytune       # desktop app (portable, Start menu shortcut "YTune")
```

Update with `scoop update; scoop update ytune-tui ytune`.

| Manifest | Source release |
|---|---|
| `ytune-tui` | `tui-v*` → `ytune-tui_<ver>_windows_x64.zip` |
| `ytune` | `lite-v*` → `ytune-lite_<ver>_x64-setup.exe`, unpacked with 7-Zip (no installer runs, no registry entries) |

Manifests are bumped automatically by the daily [Excavator](.github/workflows/excavator.yml) workflow (Scoop `checkver -u`, reading the GitHub releases API filtered by tag prefix `tui-v` / `lite-v`).

The desktop app needs the Microsoft Edge WebView2 Runtime (already present on Windows 10/11).
