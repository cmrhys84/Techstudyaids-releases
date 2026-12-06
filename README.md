# Pharos CertPrep: downloads

This repository contains only the **installers and update files** for Pharos CertPrep, a desktop study app for IT certification exams. Pharos CertPrep includes practice exams, interactive performance-based questions, a study path, a study planner with calendar export, and in-app lectures played through your own licensed access. The source code is not published here.

**Certifications included:** CompTIA A+ Core 1 (220-1201), A+ Core 2 (220-1202), Network+ (N10-009) and Security+ (SY0-701). Pick one when the app starts; each runs as its own study instance.

The app checks this repository's **latest release** for updates, so it can update itself.

## Download

Open the [latest release](https://github.com/cmrhys84/Techstudyaids-releases/releases/latest) and pick the file for your computer:

| Your computer | File | How to install |
| --- | --- | --- |
| Windows | `Pharos-CertPrep-Setup-<version>.exe` | Run it. If SmartScreen shows "Windows protected your PC", click **More info → Run anyway** (the installer is not code-signed). |
| Windows (no install) | `Pharos-CertPrep-Portable-<version>.exe` | Run it from any folder. |
| Mac with Apple silicon (M1–M4) | `Pharos-CertPrep-<version>-mac-arm64.pkg` | Right-click the .pkg, choose **Open**, then **Open** again. It installs into Applications. |
| Mac with Intel | `Pharos-CertPrep-<version>-mac-x64.pkg` | Same as above. |
| Linux (any distro) | `Pharos-CertPrep-<version>-linux-x86_64.AppImage` | `chmod +x` the file, then run it. The AppImage updates itself. |
| Debian / Ubuntu | `certprep_<version>_amd64.deb` | `sudo apt install ./certprep_<version>_amd64.deb` |

The Mac `.zip` files hold the same app. The app also uses them for in-app updates. `SHA256SUMS.txt` lists a checksum for every file. `latest*.yml` are update metadata.

**Not sure which Mac you have?** Click the Apple menu, then **About This Mac**. If it says "Chip: Apple M…", use **arm64**. If it says "Processor: Intel", use **x64**.

**Mac says the app "is damaged" or "can't be opened"?** The app is not notarized by Apple. Open Terminal and run `xattr -cr "/Applications/Pharos CertPrep.app"`, then open the app again.

## Updates

Pharos CertPrep checks for updates when it starts (you can turn this off in **Settings → Updates**). You can also click **Check for updates** in Settings or in the tray / menu-bar icon. When a newer version is available, click **Update now**: the app downloads and verifies the update, installs it, and restarts.

| Install type | How it updates |
| --- | --- |
| Windows installer | Installs automatically (checksum verified), then restarts. |
| Windows portable | The new portable `.exe` replaces the old one, then the app restarts. |
| Mac | The new app replaces the old one in Applications (SHA-256 verified), then the app restarts. |
| Linux AppImage | The AppImage file is replaced, then the app restarts. |
| Linux .deb | The new `.deb` is installed after you enter your password, then the app restarts. |

## Notices

Pharos CertPrep is an independent study tool. It is not affiliated with, sponsored by, or endorsed by CompTIA, Udemy, Andrew Ramdayal / TIA Education, Mike Meyers / Total Seminars / McGraw Hill, or Western Governors University. CompTIA, Network+, Security+, A+ and Project+ are trademarks of CompTIA, Inc. Other names are trademarks of their respective owners. Video lectures play only through your own licensed account, and nothing is copied or redistributed. All practice questions are original and are not actual exam questions.
