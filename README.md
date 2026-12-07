# XLarp
# USE THE RELEASE FILE

# xLARP — DISCLAIMER, TROUBLESHOOTING, CREDITS & LICENSE

**Please read this disclaimer carefully before downloading, installing, using, modifying or distributing xLarp.**

## 1. Nature of the Project

xLarp is an independent, unofficial community-developed software project intended to provide compatibility and technical support for running a game on PC hardware and software configurations.

xLarp is not developed, published, sponsored, approved or endorsed by Rockstar Games or Take-Two Interactive.

This project is not an official Rockstar Games product, PC port, release or service.

## 2. Game Files & Ownership

xLarp is intended to operate with game files obtained separately by the user.

Unless explicitly stated in the applicable release, xLarp does not include or grant access to GTA VI game files, executables, source code, proprietary assets, audio, databases or other copyrighted game content.

Users are responsible for obtaining and using their own legitimate game copies and ensuring that their use of those files complies with applicable laws and the relevant platform and game terms.

xLarp does not grant users any ownership rights, licenses or permissions to Rockstar Games or Take-Two Interactive intellectual property.

## 3. Copyright & Intellectual Property

All third-party software, game content, trademarks, logos, assets and other intellectual property remain the property of their respective owners.

The names Grand Theft Auto, GTA, GTA VI, Rockstar Games and Take-Two Interactive are trademarks or registered trademarks of their respective owners.

Nothing in this project or disclaimer is intended to claim ownership of third-party intellectual property.

## 4. User Responsibilities

By using xLarp, you agree that:

- You are responsible for ensuring that your use of xLarp complies with applicable laws.
- You will obtain game files through legitimate means.
- You will not use xLarp to infringe copyrights or other intellectual property rights.
- You understand that compatibility software may require technical configuration and troubleshooting.
- You are responsible for backing up your game files, saves, settings and other important data before making changes.
- You understand that modifying game files or using unofficial compatibility software may cause unexpected behavior.

## 5. No Warranty

xLarp is provided **"AS IS" and "AS AVAILABLE"**, without warranties of any kind, to the maximum extent permitted by applicable law.

The developers and contributors make no guarantees regarding:

- Successful installation or launch.
- Compatibility with every GPU, CPU, operating system or driver version.
- Stable performance or consistent frame rates.
- Correct rendering of every texture, shader, lighting effect or visual feature.
- Compatibility with future game updates or driver releases.
- Error-free operation or uninterrupted availability.
- Preservation of user settings, saves or other data.

Use the software at your own risk.

## 6. Limitation of Liability

To the maximum extent permitted by applicable law, the developers, maintainers and contributors shall not be liable for damages arising from the installation, use, inability to use, modification or distribution of xLarp.

This includes, but is not limited to:

- Hardware or software damage.
- Loss or corruption of game saves, files or settings.
- System instability, crashes or unexpected shutdowns.
- Data loss.
- Compatibility failures.
- Performance issues.
- Errors caused by third-party software, drivers or user modifications.

Nothing in this disclaimer excludes or limits liability where such exclusion or limitation is prohibited by applicable law.

## 7. Third-Party Software & Drivers

xLarp may interact with or depend on third-party software, libraries, GPU drivers, compatibility layers and other components.

These components remain subject to their own licenses and terms.

The xLarp developers are not responsible for changes, failures, bugs or compatibility problems introduced by third-party software or driver updates.

Users should obtain drivers and supporting software from their respective official sources.

## 8. Experimental Software

xLarp is experimental compatibility software.

Certain features may be incomplete, unstable, unavailable or subject to change between releases.

Shader translation, graphics rendering, memory management, input handling, audio and other compatibility features may behave differently depending on hardware and software configurations.

Errors, visual glitches, missing effects, crashes and performance fluctuations may occur.

Features may be changed, removed or discontinued without prior notice.

## 9. No Official Rockstar Support

xLarp is an independent community project.

Rockstar Games and Take-Two Interactive do not provide technical support, warranty services or troubleshooting assistance for xLarp.

For problems involving xLarp, users should refer to the project's official documentation, release notes and community support channels.

## 10. Acceptance of Disclaimer

By downloading, installing, using, modifying or distributing xLarp, you acknowledge that you have read and understood this disclaimer.

If you do not agree with these terms, do not download, install, use or distribute xLarp.

---

# 11. TROUBLESHOOTING & COMMON ERRORS

The following information describes possible troubleshooting steps for commonly reported errors.

These suggestions are hardware- and configuration-dependent. They are not guaranteed fixes.

###  We created a newer and faster program for this. If you want a quicker one, open LarpControlCenter.exe and do it faster. 

### 11.1 GPU Device Removed

**Error:**

`exit -2005270523`

Often associated with `0x887A0005` after the loading screen.

**Description:**

This error indicates that the GPU device was removed or became unavailable to the application.

**NVIDIA troubleshooting:**

Open PowerShell as Administrator and run the following command, adjusting the path to match your installation:

```powershell
& "C:\path\to\xLarp\bin\larp.exe" nv-profile --mb 2048
```

If necessary, try `1024` instead of `2048`.

**For GPUs with 8–12 GB of VRAM:**

- Launch using `series-s.cmd`.
- Open `options.ini`.
- Set:

```ini
stream_budget = 2500
```

### 11.2 AMD Shader Compilation Crash

**Error:**

`exit -1073741819`

Hexadecimal equivalent: `0xC0000005`.

Reported on AMD RX 9060 XT, RX 9070 and RX 9070 XT GPUs.

**Description:**

If the crash occurs inside `amdxc64.dll` during shader compilation, it may be related to the AMD graphics driver or shader compiler.

**Suggested troubleshooting:**

1. Install the newest applicable Windows AMD driver package from the AMD Radeon [Test] pre-release channel.
2. Close xLarp.
3. Clear the `xLarp\cache` directory.
4. Launch xLarp again.

For release-channel information, consult:

[AMD driver channel documentation](https://github.com/gamingwithhomie/larp/blob/main/docs/releases.md#channels)

Driver availability and compatibility may change over time.

### 11.3 WaterTarget: No Host Copy

**Error:**

`exit -1073740791`

Associated message:

`WaterTarget: no host copy`

**Description:**

This may indicate that the application is using the wrong GPU or that available VRAM is insufficient.

**Suggested troubleshooting:**

1. Open Windows Settings.
2. Navigate to System → Display → Graphics.
3. Add or locate `xLarp\bin\larp.exe`.
4. Set its graphics preference to **High Performance**.
5. Launch using `series-s.cmd`.
6. Open `options.ini` and set:

```ini
stream_budget = 2000
```

This may be particularly relevant to laptops and systems with integrated and dedicated GPUs.

### 11.4 Missing Texture Database

**Error:**

`exit -2147483645`

Associated crash location:

`+0x3e42541`

Reported after the title screen.

**Description:**

This error may indicate that the required graphics texture database is missing.

**Check the following file:**

```text
<game_dir>\data\ttdb\graphics\ttdb_graphics.ttpf
```

Expected file size:

```text
34,411,776 bytes
```

Incomplete game dumps may be missing the `graphics` subfolder or its contents.

Verify that the required file exists and is complete.

### 11.5 Custom Output Resolution Assertion

**Error:**

`exit -2147483645`

Associated crash location:

`+0x247af2d`

Reported at:

`System Init, Frame 0`

**Description:**

This error may be caused by an unsupported custom output resolution in older builds.

**For older versions:**

Open `settings.ini` and remove the custom `resolution = ...` entry.

**For newer versions:**

This issue is reported as fixed in version v4 and later.

The following resolutions are supported by the updated legacy UI layout and 2 MiB-aligned UI pool sizing:

- `2560x1440`
- `1920x1080`
- `1664x936`
- `1280x720`

For the latest release, visit:

[ xLarp Releases](https://github.com/gamingwithhomie/larp/releases/latest)

### 11.6 Missing Replacement Shaders

**Error:**

`Error: no replacement shaders: none of these folders exists`

**Description:**

This usually indicates that `larp.exe` was launched outside the complete xLarp package or that required directories are missing.

**Suggested troubleshooting:**

Ensure the executable is located inside:

```text
xLarp\bin\
```

The complete package should include the required directories, including:

```text
shader-replace\
dlss\
fsr\
```

Launch using the appropriate script:

```text
series-s.cmd
```

or

```text
series-x.cmd
```

Do not move `larp.exe` away from the package's required directory structure.

### 11.7 Keyboard, Mouse or Controller Not Responding

**Description:**

Input devices may not respond immediately during startup.

**Suggested troubleshooting:**

- Wait for the pipeline compilation progress bar to finish.
- If using a DualSense controller, close Steam and DS4Windows temporarily to prevent controller input conflicts.
- Try reconnecting the controller after the game has finished initializing.

### 11.8 Missing controls.ini or Save Migration

**Description:**

The `controls.ini` file is optional.

**To create it:**

Copy:

```text
docs/controls.example.ini
```

to:

```text
xLarp\controls.ini
```

**For save migration:**

Copy both:

```text
saves\
storage\
```

into:

```text
xLarp\data\7952987A\
```

For additional instructions, consult:

[Save migration documentation](https://github.com/gamingwithhomie/larp/blob/main/docs/setup-and-quickstart.md#4-migrating-game-saves-darner--victory--foxhound--larp)

### 11.9 Missing Phone Call Voice Audio

**Description:**

Missing voice audio during phone calls was reported as fixed in:

`v2026.12.05-enhanced-v5`

and later versions.

The reported improvements include:

- `DECODE_CONVERT_OPUS` and `CONVERT_PCM` sample-rate conversion through `xapu.dll`.
- XMA2 overlap carry/resume handling through `acphal.dll`.

Users experiencing this issue should check whether they are running a version containing the relevant fixes.

[Download the latest xLarp release](https://github.com/gamingwithhomie/larp/releases/latest)

---

## 11.10 Troubleshooting Disclaimer

The troubleshooting information above is provided for informational purposes only.

Error codes and their possible causes may vary depending on hardware, drivers, operating system versions, game files and xLarp releases.

The suggested commands and configuration changes should be applied carefully.

Always back up important files before changing settings, clearing caches or modifying the installation.

The developers and contributors do not guarantee that any listed troubleshooting procedure will resolve a particular issue.

---

# 12. CREDITS, CONTRIBUTORS & LICENSE

xLarp builds upon the work of several upstream projects and benefits from the contributions, research, testing and support of the wider community.

We would like to recognize and thank everyone whose work helped make this project possible.

## 12.1 Upstream Foundations

The following projects and their respective contributors provided foundational code, compatibility implementations, technical references and development resources.

- **CNF (`larp` commit `1c2a608`, `GPL-3.0-or-later`)** — Original Larp base preserved untouched on the [`stock-original`](https://github.com/gamingwithhomie/larp/tree/stock-original) branch.

- [**VIctory**](https://github.com/Marvisak/VIctory) by Marvisak and contributors (`GPL-3.0-or-later`).

- [**Darner**](https://github.com/tyr0nsur/Darner) and contributors (`GPL-3.0-or-later`) — Contributions and implementations involving DualSense HID, button prompts, `nv-profile`, HDR10, exposure, AMD `amdxc64` fixes, phone audio, direct mouse camera and Z-ROX controller hold.

- [**XCL**](https://github.com/ivall/xcl) by ivall and contributors (`GPL-2.0-only`) — Used as a behavioral reference.

All upstream projects retain their respective licenses and copyright notices. Their inclusion or use does not imply endorsement of xLarp.

## 12.2 AI-Assisted Development & Tools

**OpenAI Codex** — Used as an AI-assisted development tool for code inspection, technical analysis, debugging assistance, compatibility investigation and targeted code translation.

Codex is a development tool, not an independent project maintainer, human contributor or copyright holder.

All AI-assisted modifications should remain subject to project review, testing and applicable third-party licensing requirements.

OpenAI and Codex are not affiliated with, endorsed by or responsible for the xLarp project.

## 12.3 Community Contributors & Maintainers

Huge thanks to everyone whose pull requests, debugging, DRED/RGD captures, hardware testing, research and technical contributions helped make this fork possible.

### Core Reviewers, GPU, Shaders, Memory & Stability

`@vanya890`, `@ZerefDragnee1l`, `@Kal0s-design`, `@weidana678-star`, `@snakeed`, `@erdtreefaithful`, `@yyc160`, `@kadiratesdev`, `@ambrosia-works`, `@Lakanya`, `@smacket-dev`, `@prikhi`, `@SteamEngineAmur`, `@ExzoTikStyle`, `@unluckiestly`, `@mikakod`, `@az1111mb`, `@HolyRoses`, `@DriifterSelf`, `@Logan1h`, `@iws322112`, `@rtho782`, `@kirksw`, `@talfour`, `@Sans0001010`, `@owsware`, `@Bud-Open`.

Special recognition to **Mitto** for the `drawn-pipelines.txt` hot-PSO residency design.

### AMD RDNA Debugging, Live-Quads Breakthrough & Community Forks

`@Dyll-Dot`, `@Skilletz-ttv`, `@Spo7ty`, `@iceboerg00` (`larp-amd`), `@Bov3rs` (`larp-amd`), `@Zelbrad` (`VIda-LARP`), `@StormicK` (`larp-amd-linux`), and **@MrStuffnStuff** ([`MrStuffnStuff/larp-amd-linux`](https://github.com/MrStuffnStuff/larp-amd-linux)).

### Linux / SteamOS / Proton

`@cadae`, `@r32601366`.

### Controls, Input, Ultrawide, UI & Localisation

`@greedtv92`, `@IndianStalker`, `@Kassadd`, `@860776819`, `@Logard0`, `@Lynat1k`, `@Wraithstalker90`, `@H-Bole`, `@Magn-coder`, `@SheppardX`, `@Omnicrash`, `@compl3xity1337`.

### Fluxer Community Moderators

- **Xinsys** (`Xinsys#6772`)
- **NotPecunia** (`9soqko#7988`)

We sincerely appreciate the time, effort and knowledge contributed by everyone listed above.

## 12.4 Open-Source License & Compliance

xLarp incorporates or builds upon components distributed under different open-source licenses.

Applicable licensing obligations remain in effect for each component.

In particular:

- CNF, VIctory and Darner are identified as GPL-3.0-or-later projects.
- XCL is identified as GPL-2.0-only.
- Modifications and redistributed derivative works must comply with the applicable license terms.
- Original copyright notices, attribution requirements and license texts must be preserved where required.
- Third-party dependencies may carry additional licensing obligations.

For the exact licensing terms, consult the original repositories and their respective LICENSE files.

**This credits section does not replace, modify or override any upstream software license.**

## 12.5 Acknowledgment

This project would not exist in its current form without the upstream developers, community contributors, testers, researchers, maintainers and open-source projects acknowledged above.

Thank you to everyone who helped make xLarp possible.

**Built upon open-source work. Improved through community contributions.**

---

## 13. TRADEMARK NOTICE

Grand Theft Auto, GTA, GTA VI, Rockstar Games and Take-Two Interactive are trademarks or registered trademarks of their respective owners.

All other third-party names, trademarks, project names and intellectual property mentioned in this document remain the property of their respective owners.

xLarp is an independent, unofficial community project and is not affiliated with, endorsed by, sponsored by or supported by Rockstar Games or Take-Two Interactive.

**Third-party intellectual property notice:** All trademarks, project names, usernames and associated intellectual property remain the property of their respective owners.
