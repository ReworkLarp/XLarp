# XLarp
# LEGAL DISCLAIMER, COPYRIGHT NOTICE & USER AGREEMENT

**PLEASE READ THIS NOTICE BEFORE DOWNLOADING, INSTALLING OR USING THIS SOFTWARE.**

Last Updated: December 7, 2026

## 1. Nature of This Project

Larp is an independent, unofficial software project developed to provide PC compatibility, translation and execution functionality for supported game software.

This project is not an official product of Rockstar Games, Take-Two Interactive Software, Inc., or any of their subsidiaries, affiliates, partners or associated companies.

Larp is not endorsed, sponsored, approved or affiliated with Rockstar Games or Take-Two Interactive.

All references to Grand Theft Auto VI (GTA VI), GTA 6, Rockstar Games and other third-party trademarks are made solely for identification and compatibility purposes.

## 2. No Game Files Included

**THIS PROJECT DOES NOT DISTRIBUTE OR INCLUDE ANY GRAND THEFT AUTO VI GAME FILES.**

The software package does not intentionally contain, provide, host or redistribute:

- Original GTA VI game executables.
- Proprietary Rockstar Games source code.
- Original game assets, textures or models.
- Original audio, music or voice recordings.
- Copyrighted game maps or environments.
- Proprietary game databases.
- Original game archives or packaged resources.
- Unauthorized copies of any commercial game content.

Users are responsible for obtaining their own legitimate game copy through legally authorized channels.

The software is intended to operate using game files independently obtained by the user.

**Downloading Larp does not grant ownership, access rights or a license to GTA VI.**

## 3. Copyright and Intellectual Property

Grand Theft Auto VI and all associated original intellectual property belong to their respective rights holders, including Rockstar Games and Take-Two Interactive.

All third-party trademarks, copyrights, logos, game assets and proprietary materials remain the property of their respective owners.

This project does not claim ownership of any third-party intellectual property.

The Larp project and its independently developed components are separate from the original game.

No part of this project should be interpreted as transferring, licensing or granting rights to copyrighted Rockstar Games material.

## 4. User Responsibilities and Legal Compliance

By downloading, installing or using this software, you acknowledge that:

1. You are responsible for obtaining your own legitimate copy of any required game software.
2. You are responsible for complying with applicable copyright laws in your jurisdiction.
3. You will not use this project to distribute unauthorized copies of copyrighted game files.
4. You will not redistribute proprietary game assets through this project.
5. You are responsible for ensuring that your use of the software complies with applicable laws and third-party software licenses.
6. You understand that compatibility, functionality and performance may vary depending on your hardware, operating system, drivers and game files.

The developers do not authorize copyright infringement, unauthorized redistribution or other unlawful use.

## 5. No Warranty

THIS SOFTWARE IS PROVIDED "AS IS" AND "AS AVAILABLE", WITHOUT WARRANTIES OF ANY KIND, EXPRESS OR IMPLIED, TO THE MAXIMUM EXTENT PERMITTED BY APPLICABLE LAW.

The developers do not guarantee:

- Successful game startup.
- Compatibility with every GPU.
- Compatibility with every Windows version.
- Stable performance or frame rates.
- Successful shader compilation.
- Complete functionality.
- Error-free execution.
- Compatibility with future game updates.
- Recovery of corrupted game files or saved data.

Users acknowledge that experimental compatibility software may cause crashes, instability, graphical problems or unexpected behavior.

## 6. Limitation of Liability

To the maximum extent permitted by applicable law, the developers and contributors shall not be liable for damages arising from the use or inability to use this software, including:

- Data loss.
- Corrupted configuration files.
- Lost saved games.
- Software crashes.
- Hardware or driver incompatibilities.
- Performance degradation.
- System instability.
- Loss of access to third-party services.

Nothing in this notice excludes liability that cannot legally be excluded under applicable law.

Users are encouraged to maintain backups of important files before installing or updating the software.

## 7. Third-Party Software and Drivers

Larp may interact with or depend on third-party components, including:

- AMD Radeon drivers.
- NVIDIA graphics drivers.
- Microsoft Windows components.
- GPU shader compilation libraries.
- Graphics compatibility tools.
- Other independently maintained software.

These components are provided and maintained by their respective developers.

Larp is not responsible for changes, defects, licensing terms or compatibility issues introduced by third-party software.

Users should obtain drivers and supporting components from their official providers.

## 8. Experimental Software Notice

Some features may be experimental, incomplete or hardware-dependent.

Shader translation, graphics compatibility, memory allocation and GPU resource handling may produce unexpected results.

Error messages and troubleshooting recommendations in this document are provided for informational purposes only. They are not guaranteed solutions.

## 9. No Official Rockstar Support

This project does not provide official Rockstar Games technical support.

Issues involving the original game, Rockstar accounts, official game services, licenses or online functionality should be directed to the appropriate official support channels.

## 10. Acceptance of This Notice

By downloading, installing or using Larp, you acknowledge that you have read and understood this notice.

If you do not agree with these conditions, do not download, install or use the software.

---

# TROUBLESHOOTING & ERROR REFERENCE

The following table documents known errors, their possible causes and suggested troubleshooting procedures.

These solutions are hardware- and version-dependent and are not guaranteed to resolve every occurrence.

| Symptom / Error | Cause & Fix |
|---|---|
| **`exit -2005270523`** (`0x887A0005` after loading screen) | **GPU Device Removed.** On NVIDIA, run `& "C:\path\to\Larp\bin\larp.exe" nv-profile --mb 2048` (or `1024`) from **Administrator PowerShell**. On 8–12 GB cards, use `series-s.cmd` and set `stream_budget = 2500` in `options.ini`. |
| **`exit -1073741819`** (`0xC0000005` on AMD RX 9060 XT / 9070 / 9070 XT) | If the fault is in **`amdxc64.dll`** during shader compilation, update to the newest **Windows AMD** package from the **AMD Radeon [Test]** pre-release and clear `Larp\cache` before relaunching. See [release channels](docs/releases.md#channels). |
| **`exit -1073740791`** (`WaterTarget: no host copy`) | **Wrong GPU or out of VRAM.** Force `Larp\bin\larp.exe` to **High Performance** in Windows Graphics Settings (particularly useful for laptops/iGPUs), launch `series-s.cmd`, and set `stream_budget = 2000` in `options.ini`.
