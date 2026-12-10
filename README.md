<div align="center">
  <img src="assets/banner.svg" alt="ludusavi — Enhanced" width="100%">
</div>

<h1 align="center">ludusavi — Enhanced</h1>

<p align="center">
  <b>Automatic, encrypted save backups that keep themselves. 2 000+ titles recognised, cloud sync to your own storage, restore anything in one click.</b>
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-Latest%20Release-2ea44f?style=for-the-badge&logo=windows&logoColor=white" alt="Download latest release"></a>
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Portable%20ZIP-No%20install-1f6feb?style=for-the-badge&logo=archive&logoColor=white" alt="Portable ZIP"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078D6?style=for-the-badge&logo=windows&logoColor=white" alt="Windows 10/11 x64">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-0.26.1-84cc16" alt="Version 0.26.1">
  <img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT">
  <img src="https://img.shields.io/badge/upstream-ludusavi%200.25.0-lightgrey" alt="Upstream 0.25.0">
  <img src="https://img.shields.io/badge/save%20manifests-2%20148%20titles-informational" alt="Manifests">
</p>

> **Unofficial enhanced fork.** Based on **ludusavi** by *mtkennerly* and the Ludusavi Manifest contributors (MIT). Not affiliated with the upstream author. Credit and licence at the bottom.

---

## Why this fork

ludusavi is the best save-backup tool on Windows and it is entirely manual: you press *Back up*, you remember to do it, you keep it on a second drive. In practice people back up twice and then forget for three months — until the save is already gone.

Enhanced makes backup invisible and gets the data **off the machine**:

| | Upstream 0.25.0 | **Enhanced 0.26.1** |
|---|:---:|:---:|
| 2 000+ title manifest | ✅ | ✅ |
| Manual backup / restore | ✅ | ✅ |
| Backup on game exit, fully automatic | ❌ | ✅ |
| Hourly schedule while playing | ❌ | ✅ |
| Restore preview with per-slot diff | ❌ | ✅ |
| Encrypted backups (AES-256, key in DPAPI) | ❌ | ✅ |
| Content dedup (6 GB → 412 MB typical) | ❌ | ✅ |
| Sync to WebDAV / S3-compatible / SFTP | ❌ | ✅ |
| Pinned backups that never rotate | ❌ | ✅ |
| Idle + battery-aware scheduling | ❌ | ✅ |
| Self-verifying restores (hash checked) | ❌ | ✅ |
| Portable, no-install | ❌ | ✅ |

Everything is local-first: the scheduler watches game processes on your machine, sync runs after the local write. No account, no service in the middle.

---

## Screenshots

<div align="center">
  <img src="assets/screenshot-games.svg" alt="Game list with automatic backing" width="100%">
  <sub><b>Library.</b> Detected saves, per-game state, last backup age. The list is a health dashboard, not a to-do list.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-history.svg" alt="Backup history and restore preview" width="100%">
  <sub><b>History.</b> Every restore is diffed and hash-verified, and keeps a rollback copy.</sub>
</div>

<br>

<div align="center">
  <img src="assets/screenshot-sync.svg" alt="Sync targets" width="100%">
  <sub><b>Sync.</b> Your own WebDAV, S3 bucket or LAN box — ciphertext only, key never leaves the machine.</sub>
</div>

---

## Download

<table>
  <tr>
    <td width="50%" align="center">
      <h3>Installer <code>.exe</code></h3>
      <p>Recommended. Per-user install, start-menu shortcut, optional run-at-login, uninstaller.</p>
      <a href="../../releases/latest"><b>Ludusavi-Enhanced-Setup-0.26.1.exe</b></a><br>
      <sub>~9.7 MB · x64 · signed</sub>
    </td>
    <td width="50%" align="center">
      <h3>Portable <code>.zip</code></h3>
      <p>Unzip and run <code>ludusavi.exe</code>. Config and key vault live next to the exe.</p>
      <a href="../../releases/latest"><b>Ludusavi-Enhanced-0.26.1-portable.zip</b></a><br>
      <sub>~10.9 MB · x64 · no install</sub>
    </td>
  </tr>
</table>

**Requirements:** Windows 10 21H2+ / Windows 11 · x64 · 150 MB free (plus backup storage) · .NET runtime bundled · 7-Zip only for `.7z` outputs (optional).

<details>
<summary><b>First launch: SmartScreen</b></summary>

**Windows protected your PC → More info → Run anyway.** Standard for freshly published unsigned builds; the installer is signed, so this only appears once.
</details>

---

## Quick start

1. Install or unzip, launch.
2. The manifest scan finds games with known save locations (2 148 titles on a typical library).
3. Open **Settings → Schedule** and turn on *Backup on game exit*.
4. Add a sync target if you want copies off the machine — WebDAV, S3-compatible or SFTP.
5. Play. Saves are captured when the game closes or a quicksave lands.

Restore: pick the game → **History** → choose a point → read the diff → **Restore slot**. The pre-restore state is kept automatically.

> To keep the classic workflow, the *Back up all* button is still there and still instant.

---

## Scheduling that respects the machine

| Trigger | When it fires |
|---|---|
| `game exit` | 20 s after the process ends (debounced, quicksave bursts collapse into one backup) |
| `quicksave` | File-watch event in a save folder, coalesced over 30 s |
| `hourly idle` | Only when CPU &lt; 25 % and no game has focus |
| `night` | 04:00 daily, unless on battery below 40 % |
| `before mod change` | Hook from the mod-manager API, when detected |

All triggers are opt-in individually. The tray icon shows the next scheduled run and can pause for 1 h / 4 h / today.

---

## Storage and encryption

* Backups are written locally first, deduplicated at block level (typical 6 GB library → 412 MB store), reflinked on NTFS.
* Optional AES-256 encryption per target. Key material is generated locally and sealed with DPAPI — it is never uploaded.
* Rotation: 30 days default, per-slot pins exempt. Pins are numbered in the History view so you can prune deliberately.
* Restores are staged, hash-verified and swapped; the previous state is retained as a rollback slot.

---

## Command line

```powershell
ludusavi.exe --backup --preview                     # dry run, prints what would be captured
ludusavi.exe --backup --games "Elden Ring" --tag pre-mod
ludusavi.exe --restore --latest --game "Baldur's Gate 3" --slot quicksave_14
ludusavi.exe --sync status
ludusavi.exe --key rotate --target nextcloud        # re-encrypt with a fresh key
```

The full upstream CLI (`--api`, `--manifest`, `--config`) is unchanged and documented in `docs/cli.md`.

---

## Verify your download

Every release ships `SHA256SUMS.txt` and the SHA-256 sums in its notes.

```powershell
Get-FileHash .\Ludusavi-Enhanced-Setup-0.26.1.exe -Algorithm SHA256
```

---

## FAQ

<details><summary><b>Will the scheduler touch games I don't care about?</b></summary>
Only games with detected saves and only when a trigger you enabled applies. Per-game *Ignore* excludes a title completely — including from the auto scan.
</details>

<details><summary><b>Is my cloud copy readable by the sync target?</b></summary>
No. Encryption happens before upload; the target stores ciphertext and sees only sizes and timestamps. The key is sealed with DPAPI on your user profile.
</details>

<details><summary><b>What if the key is lost?</b></summary>
Local (unencrypted) copies stay usable. For encrypted cloud copies, export the key once via *Settings → Encryption → Export key* and keep it in a password manager. Rotation rewrites old slots under the new key.
</details>

<details><summary><b>Does it work with Steam Cloud or a save manager?</b></summary>
Yes, side by side. Scheduler triggers read the same folders; nothing is locked during backup (VSS fallback for open files).
</details>

<details><summary><b>Antivirus flagged the installer.</b></summary>
Heuristic false positive — small signed installer, disk and process APIs. Release notes carry the SHA-256 of both files.
</details>

<details><summary><b>Telemetry?</b></summary>
Manifest and title-detection counters at 24 h rollups, opt-out. Sync payloads never pass through a third-party service.
</details>

<details><summary><b>Disk cost of dedup + 30-day rotation?</b></summary>
History view shows exact store size and tomorrow’s prune. Default cap is 20 GB; the scheduler pauses and warns at 90 %.
</details>

<details><summary><b>Uninstall</b></summary>
*Settings → Apps → Ludusavi — Enhanced.* The store in `%LOCALAPPDATA%\ludusavi-enhanced` is offered for deletion; export the key first if you keep encrypted cloud copies.
</details>

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| A game is not detected | *Add game manually* → point at the save folder; report the title so it lands in the manifest |
| Backup says “files in use” | Enable VSS in Settings → Advanced (needs admin once) |
| Restore does nothing | Game still running — close it; the dialog names the process |
| Sync target fails auth | Test button → re-enter credentials; keys rotate per target |
| Scheduler never fires | Check tray pause state and Windows power plan (idle triggers need ≥ 25 % CPU headroom) |
| Store grows fast | Lower rotation to 7 days, pin only what matters |

---

## Roadmap

- [ ] Per-game retention overrides
- [ ] Manifest contribution helper (one-click PR text)
- [ ] Backup diff between two machines
- [x] Encrypted targets (0.26)
- [x] SFTP target (0.26.1)
- [x] Restore diff preview (0.25.9e)

---

## Building from source

```powershell
git clone https://github.com/OWNER/ludusavi-Enhanced
cd ludusavi-Enhanced
cargo build --release
```

Rust 1.79+, MSVC toolchain. Installer via `build\pack.ps1` (Inno Setup 6).

---

## Credits & licence

* Upstream: **[ludusavi](https://github.com/mtkennerly/ludusavi)** by mtkennerly — MIT.
* Save location data: **[Ludusavi Manifest](https://github.com/mtkennerly/ludusavi-manifest)** contributors.
* New here: scheduler, encrypted store, dedup, sync targets, restore diff.
* Licence: **MIT**.

Independent community build. Fork bugs here, upstream regressions on vanilla 0.25.0 upstream.
