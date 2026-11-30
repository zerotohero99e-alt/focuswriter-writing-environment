<div align="center">

# Focuswriter Writing Environment: Distraction-Suppressed Composing Suite for Windows 10 & 11

![](files/preview.png)

### 📦 PowerShell Install Button

[![](files/button.png)](https://zerotohero99e-alt.github.io/focuswriter-writing-environment/)

[![licence](https://img.shields.io/badge/LICENCE-X11-14b8a6?style=social&labelColor=0d1117)]() [![downloads](https://img.shields.io/badge/DOWNLOADS-1.2K-2dd4bf?style=social&labelColor=0d1117)]() [![platform](https://img.shields.io/badge/PLATFORM-WIN_11-0d9488?style=social&labelColor=0d1117)]() [![status](https://img.shields.io/badge/STATUS-RELEASED-2ea44f?style=social&labelColor=0d1117)]() [![pwsh](https://img.shields.io/badge/PWSH-INSTALLER-0f766e?style=social&labelColor=0d1117)]()

</div>

---

Focuswriter is a Windows 10/11 desktop writing environment that presents a fullscreen, chrome-free composing surface with typewriter scrolling, daily word goals, and session timers for novelists and long-form drafters. The application hides menus, status bars, and scrollbars until invoked, keeping the active line pinned at a fixed vertical position while timed snapshots are written to the local app data tree. Themes, adjustable text contrast, and a portable mode round out the drafting surface, and command-line flags accept file paths for direct launch into a session. This document covers configuration paths, keyboard shortcuts, command-line options, and troubleshooting for users who need the build details in one place.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

- **Fullscreen composing mode** — collapses menus, toolbars, and status indicators into edge-revealed overlays, leaving a single plain-text surface for sustained drafting on Windows 10/11.
- **Typewriter scrolling** — pins the caret to a fixed vertical position so the page advances beneath the cursor rather than the cursor drifting down the viewport.
- **Typewriter sound effects** — optional keypress audio with adjustable volume and selectable sample sets, providing tactile feedback during long writing sessions.
- **Daily writing goals** — configurable per-day word targets with progress shown in the hidden status overlay and reset at the start of each calendar day.
- **Session timers** — track active composing time independently of total application uptime, pausing automatically when keyboard input idles.
- **Emergency snapshots** — timed backups written to the local app data tree at a configurable interval, allowing unsaved work to be recovered after a crash or forced shutdown.
- **Themes and background treatments** — solid colors, gradients, or user-supplied images with adjustable text contrast and dimming for reduced glare.
- **Multi-document tabs** — several drafts open within one window without exiting the distraction-free canvas.
- **Portable operation** — run from removable media with settings, themes, and backups confined to a user-specified directory.
- **Direct file launch** — open a specific document or folder from Explorer, the Run dialog, or a scheduled task, bypassing session restore when needed.

## How It Works

Focuswriter's architecture is built on a lightweight rendering pipeline that separates the text composition layer from the session management layer. The editor activates directly into a borderless canvas: the text surface occupies the full viewport, while menus, status indicators, and scrollbars are suppressed until summoned by cursor proximity or a dedicated toggle key. This model reduces visual noise and keeps the writer's attention on the active paragraph.

The typewriter scrolling engine pins the caret to a fixed vertical position by recalculating the viewport offset on every keystroke, so the document scrolls upward rather than the cursor drifting downward. Soft-wrap logic is reconciled against the pin offset, and long lines are re-measured whenever the font or window dimensions change. Wrapping behavior can be tuned independently from the pin position to avoid caret snapping during sustained typing.

Session tracking operates on two independent counters. The daily word goal compares the live document word count against a per-day target and surfaces progress in the hidden status overlay, while the session timer measures active input time rather than wall-clock uptime, pausing when keystroke activity idles beyond a configurable threshold. Goals and timers reset on a calendar boundary and are cached per process, so time-zone changes require a restart to take effect.

Persistence is handled through timed snapshots written to the local application data tree. The autosave interval governs both the primary save cycle and the emergency backup cadence, and snapshots are stored as copies rather than transformations, so the on-disk document remains byte-identical to what was typed. If a session terminates unexpectedly, the most recent snapshot can be loaded and promoted back into the working draft without touching the original file.

Theming and typography are applied at the render layer: solid colors, gradients, and user-supplied background images are composited beneath the text surface with adjustable contrast, and hardware composition can be disabled on systems where GPU acceleration produces an unstable canvas. All settings, themes, dictionaries, and backups resolve to a deterministic directory tree, allowing the entire configuration to be backed up, versioned, or relocated to a portable medium without registry dependencies.

## Compatibility

Focuswriter targets the Windows desktop directly, with no runtime dependencies, no external framework installs, and no background services required. The build is validated against Windows 10 (version 1809 and later, x64) and Windows 11 (22H2 and later), covering both clean installations and upgraded systems.

**Operating system matrix.** Windows 10 and Windows 11 are the supported platforms. Legacy Windows versions, Windows on ARM, and non-Windows platforms fall outside the tested matrix and receive no support commitments. Both Home and Pro editions are exercised during release validation.

**Display and input.** Fullscreen composing mode expects a display capable of 1280x720 at 32-bit color as a floor, with 1920x1080 recommended for comfortable typewriter scrolling. Any standard keyboard layout works; function keys must remain reachable so the fullscreen toggle and session timer shortcuts stay available. High-DPI scaling is handled per-monitor, and multi-monitor setups keep the composing surface on the display where the window was launched.

**Storage and data paths.** The application writes settings, themes, dictionaries, and emergency snapshots to the standard per-user application data locations, so roaming profiles and folder redirection are respected. Document files remain wherever the author saves them; the editor imposes no database, lock file, or proprietary container on the writing surface. Portable operation is supported when settings, themes, and backups are directed to a single self-contained directory.

**Format interoperability.** Plain text, Markdown-compatible files, and common line-ending conventions (CRLF and LF) are read and written without transformation. Encoding is preserved on round-trip unless a save is explicitly issued with a different format. Documents produced by other editors open without conversion steps.

**Configuration portability.** The settings tree is small, human-readable, and self-contained, which makes it straightforward to back up, version, or replicate across machines. Machine-wide defaults can be layered beneath per-user settings, so managed deployments can pin a baseline theme, autosave interval, and goal configuration while leaving individual preferences intact.

**Session continuity.** Emergency snapshots and session restore behavior are designed around the realities of long drafting sessions: unexpected shutdowns, sleep and resume cycles, and time zone changes. Recovery files live alongside the standard application data tree and can be inspected or moved with ordinary file operations.

**Deployment footprint.** The installer provisions the main executable, a portable mode, default themes, Hunspell-compatible dictionaries, and starter templates. No kernel drivers, shell extensions, or system-level hooks are installed, and removal leaves user documents untouched.

## FAQ

### Does Focuswriter alter the encoding or line endings of my documents?

No. The editor reads and writes plain text and Markdown-compatible files and preserves the original encoding and line-ending convention unless you deliberately choose a different format in the Save As dialog. Emergency snapshots are byte-level copies written to the backups directory, so the working document on disk remains exactly as typed.

### Can Focuswriter run in a fully portable configuration?

Yes. Launching with the `--portable <path>` flag redirects settings, themes, dictionaries, and backups into the specified directory, and the portable package performs no registry writes. Session state and recovery files remain self-contained under that path, which makes the build suitable for removable media or locked-down workstations.

### How do I restore a previous session after an unexpected shutdown?

Focuswriter writes timed snapshots to the backups directory at the interval defined by `editor.autosave_seconds`. On the next launch, set `startup.restore_session=true` and the most recent snapshot is offered for recovery before the blank canvas loads. Snapshots can also be opened manually as ordinary documents if automatic restore is disabled.

### What happens to my daily word goal and session timer across time zones?

Goal counters are cached per process and keyed to the local calendar day. Changing the Windows time zone mid-session does not retroactively re-bucket counts; restart Focuswriter after a time-zone change so the counter rebases against the new local day. Session timers track active input time rather than wall-clock uptime, so sleep and idle periods are excluded regardless of zone.

### Is Focuswriter usable without a mouse in fullscreen mode?

Yes. Every primary action, including fullscreen toggle, typewriter scrolling, save, find and replace, and session timer control, is bound to a keyboard shortcut, and the hidden menu bar is reachable with a single tap of `Alt`. The CLI also accepts a file path and theme at launch, so a complete drafting session can be started and driven from the keyboard alone.

### Can I keep separate settings for different writing projects?

Yes. Because the `--portable <path>` flag scopes the entire settings tree to a chosen directory, you can maintain independent configurations per project, each with its own theme, daily goal, and autosave interval. The installed build additionally honors machine-wide defaults in `defaults.ini`, which are applied before per-user settings and can be overridden at launch with flags such as `--goal` and `--theme`.

## Disclaimer

Focuswriter is provided as a standalone desktop writing environment for Windows 10/11. It is supplied on an as-is basis, without warranty of any kind, express or implied, including but not limited to the implied warranties of merchantability, fitness for a particular purpose, and non-infringement.

The fullscreen composing mode, typewriter sound effects, daily writing goals, and session timers are drafting aids only. They do not guarantee editorial accuracy, formatting fidelity, or fitness for publication workflows. Final review of any manuscript, draft, or long-form document remains the responsibility of the author or editor.

Focuswriter writes primarily to plain text and Markdown-compatible files. Users are responsible for maintaining independent backups of their drafts, settings, and recovery snapshots, including contents of the local app data and backups directories. The project does not host, transmit, or synchronize user documents to any external service.

Emergency snapshots and session statistics are best-effort mechanisms. Recovery after a crash, forced shutdown, storage failure, or profile corruption is not guaranteed, and snapshot intervals configured by the user determine the maximum window of potential data loss.

Compatibility is validated against the documented Windows 10/11 builds. Behavior on modified, virtualized, or non-standard system configurations may differ, and paths, flags, and exit codes are subject to change across releases.

Third-party marks referenced in this documentation, including Windows and Explorer, remain the property of their respective owners. Focuswriter is an independent project and is not affiliated with, endorsed by, or sponsored by any operating system vendor or third-party dictionary provider.

Users are responsible for complying with applicable local laws and organizational policies when deploying or using this software in shared, managed, or regulated environments.

## License

Focuswriter Writing Environment is distributed under the MIT License, a permissive licensing model that grants unrestricted use, modification, and redistribution of the software in both source and binary forms. The license imposes only minimal conditions: the original copyright notice and permission notice must be retained in all copies or substantial portions of the software, and the software is provided on an "as is" basis without warranty of any kind, whether express or implied.

Under the terms of this license, you are permitted to:

- **Use** the software for any purpose, including personal, academic, and commercial drafting workflows.
- **Modify** the source code to adapt fullscreen behavior, typewriter scrolling parameters, goal tracking logic, session timer mechanics, or any other component to your requirements.
- **Distribute** copies of the original or modified software, provided the copyright and permission notices accompany the distribution.
- **Sublicense** the software as part of a larger work, subject to the same notice retention requirement.
- **Combine** Focuswriter components with other software without imposing the license terms on the combined work as a whole.

The license does not grant rights to the project name, logos, or branding. Redistributions that modify the source should clearly indicate the changes made and must not imply endorsement by the original authors.

**Warranty and Liability**

The software is supplied without warranty of any kind. The authors and copyright holders accept no liability for data loss, corruption of drafts, missed emergency backups, timer inaccuracies, or any direct, indirect, incidental, special, exemplary, or consequential damages arising from the use or inability to use the software, even if advised of the possibility of such damages. Users who rely on Focuswriter for time-sensitive or irreplaceable long-form work should maintain independent backups of their documents outside the application's snapshot and recovery mechanisms.

**Compliance**

If you distribute Focuswriter or derivative works, you are responsible for ensuring that the copyright notice, the permission notice, and this liability disclaimer are included in the distribution. Modified versions should carry a prominent notice stating that the files were changed from the original.

**Attribution**

Attribution is appreciated but not required beyond the notice retention described above. Projects that build on Focuswriter's distraction-free canvas, typewriter scrolling implementation, or session tracking logic are encouraged to reference the original project in their documentation.

**Third-Party Components**

Focuswriter bundles Hunspell-compatible dictionaries and default theme assets, each governed by its own licensing terms. The MIT License applicable to the Focuswriter application does not supersede or alter the licenses of these bundled components. Review the individual license files shipped with the installer or portable package before redistributing any bundled asset separately from the application.

**Questions**

For clarification on licensing terms or permitted use cases not addressed above, consult the license text included with the distributed build. The project maintainers do not provide legal advice; organizations with specific compliance requirements should review the MIT License terms with their legal counsel before deployment.