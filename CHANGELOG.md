# GTAVXR changelog

## Linux launcher v1.14 (2026-11-29)

- Merged upstream GTAVXR 1.0.5 source while preserving the Linux installer, OpenXR timing diagnostics and SteamVR compositor safeguards.
- Fixed an upstream OpenXR bridge helper return type that prevented the merged code from compiling with MSVC.
- Validated the merge with a Windows x64 OpenXR bridge build and Linux launcher Python tests.
- The pinned official 1.0.5 runtime payload and launch defaults remain unchanged.
## Linux launcher v1.13 (2026-11-26)

- Added hash-verified SteamVR 2.19.5 Vulkan descriptor-pool workaround, retaining the earlier 2.19.3 fix. Separate SHA-256 verified backups and restore paths are used for each supported compositor.
- Validates original instruction bytes before patching, checks the exact patched hash, and refuses unrecognized or updated compositor binaries.
- Requires explicit first-use confirmation before modifying SteamVR. The changed executable remains shared by other VR games until restored or replaced by an update.
- Updated README and recovery instructions with an upfront warning about SteamVR modifications and an unverified third-party report of a possible wrist HUD OpenXR issue.
- Does not change GTAVXR wrist HUD settings. Half-rate rendering and some OpenXR frame-submission failures remain unresolved.

## Linux launcher v1.10 (2026-11-22)

- Added optional cross-thread bridge and world-eye capture timing, including lock contention, for rendered frames.
- Reports begin/capture/finish thread IDs, counts of captures on other threads, and nested OpenXR acquire/wait/release and D3D11 submit/Flush CPU wall times.
- Retains v1.8 and v1.9 timing output for comparison. Calls from other threads can overlap the measured frame interval and must not be subtracted from its duration.
- Keeps the installed runtime unchanged; no additional D3D11 Flush, GPU queries, or waits.

## Linux launcher v1.9 (2026-11-22)

- Added opt-in v1.9 render-thread timing to the isolated diagnostic bridge, built separately through GitHub Actions.
- Reports world-eye capture, remaining bridge calls, swapchain acquire/wait/release, D3D11 submission and existing Flush wall time, plus remaining unmeasured time between begin and finish.
- Keeps v1.8's full frame timing output for direct comparison; ignores non-rendered frames in the new v1.9 samples.
- No default runtime changes, additional D3D11 Flush calls or GPU readback. Results measure elapsed CPU wall time, not GPU execution.

## Linux launcher v1.8 (2026-11-21)

- Added opt-in v1.8 OpenXR wall-time telemetry and a session-local diagnostic DLL option, without replacing the installed runtime.

## Linux launcher v1.7 (2026-11-21)

- Replaced the v1.6 generic `winmm.dll` injection test with an opt-in, session-local NGX bridge forwarder. The alternate DLL loads the user's own OptiScaler as the Super Resolution provider; it leaves the original DLSS forwarder and official GTAVXR runtime completely unchanged.
- Added Windows x64 source, CMake build and CI artifact for the alternate forwarder, plus offline Python isolation tests. A built forwarder must be supplied using `--fsr-forwarder`.
- The FSR path uses a separate VR profile, provider configuration and session runtime; it does not add or replace files in the GTA V directory. Normal launches still use the original verified DLLs.
- Shortened the main README and moved detailed setup, configuration, FSR, recovery and troubleshooting information to `docs/linux/`.
- **Not yet validated in real VR:** Native Windows compilation, FSR 3/4 provider initialization, GPU backend selection and correct stereo output still require GitHub Actions and headset tests. This remains a bridge-provider experiment, not a standalone AMD FidelityFX SDK backend.

## Linux launcher v1.6 (2026-11-21)

- Added an experimental opt-in `--fsr 3|4` OptiScaler test mode for GTAVXR 1.0.5 under Proton.
- Accepts user-supplied OptiScaler and DLSS input DLLs; configures Wine loading, FSR settings, and a temporary SR-enabled VR profile without changing normal VR settings.
- Disables VR frame generation; preserves the SteamVR workaround and existing DXVK AMD workaround.
- Temporarily stages additional files with a verified journal; refuses conflicts, removes unmodified files after game exit and recovers after interrupted sessions.
- Python syntax and simulated staging, cleanup and configuration tests passed. Real interception, FSR activation and stereo VR gameplay remain unverified.

## Linux launcher v1.5 (2026-11-18)

- Updated the pinned official GTAVXR installer to upstream 1.0.5 (new URL, size, SHA-256, executable hash and runtime-file inventory).
- Added automatic detection and upgrade of verified Linux GTAVXR 1.0.2 installations, with a default-Yes update prompt; added an explicit `update` command.
- Added SHA-256 verified backups and rollback for installer-managed game/runtime files. Interrupted updates are recovered on the next normal run.
- Preserved existing VR Proton prefix, Story Mode saves and VR settings. Refuses modified, incomplete or unowned files instead of overwriting them.
- Changed the default local ZIP name to `GTAVXR-payload-v1.0.5.zip` so the old 1.0.2 ZIP is not mistakenly reused. A verified official 1.0.5 Windows EXE is downloaded when needed.
- Kept the SteamVR workaround version-locked and unchanged; no additional mods.
- Syntax and simulated bundle/upgrade/rollback tests passed. Live 1.0.5 download, install and gameplay require user testing.

## Linux launcher v1.4 (2026-11-17)

- Automatically downloads the official GTAVXR 1.0.2 Windows release when no local payload ZIP is available.
- Checks the pinned release asset's size and SHA-256 before inspecting or extracting its embedded release ZIP.
- Extracts the embedded ZIP without running GTAVXR.exe or requiring an external Windows extraction utility; validates the payload identity and manifest.
- Uses temporary storage for the downloaded EXE and payload, removing both after installation, repair, or failure.
- Preserves local ZIP support and adds --installer for an official local EXE and --no-download for offline operation.
- Keeps existing v1.3 installation, save management, verified SteamVR patch and launch functionality unchanged.


## Linux launcher v1.3 (2026-11-17)

- Added an experimental Linux installer and launcher for GTA V Legacy 1.0.3889.0 through Proton and SteamVR.
- Added automatic Steam library and Proton detection, installation checks, first-install prompt, verification and repair.
- Added version-locked, SHA-256 verified SteamVR 2.19.3 descriptor-pool patch management with backup and restore.
- Added isolated VR Proton prefix, non-destructive Story Mode save import and supported graphics settings enforcement.
- No additional GTA V mods are installed. The original GTAVXR 1.0.2 source and release history remain upstream-owned.

## 1.0.5

1.0.4 was a test candidate and was not published. Its changes are listed here with the 1.0.5 fixes.

### Added

- **Stereo Theatre** presents supported in-engine Story cutscenes on a fixed screen in stereo. **Stereo Theatre** is the default. A saved choice is preserved and can be changed under **VR Menu → Settings → Camera → Cutscenes**. [Cutscene camera guide](docs/VR_MENU.md#watch-cutscenes-in-stereo-theatre)
- **Quick recenter** outside SteamVR. Center both sticks, click **L3 + R3** and release both. SteamVR uses the same gesture for the VR menu and retains its configurable keyboard shortcut. [Runtime shortcuts](docs/VR_CONTROLS.md#open-the-vr-menu-and-recenter)
- Each free tracked hand uses the game's closed-fist pose when you squeeze its trigger while unarmed. The physical strike and guard controls keep their existing behavior. [Physical interaction](docs/VR_CONTROLS.md#physical-interaction)

### Fixed

- Fixed a crash when adjacent interiors reused the same entrance or exit portal and one of them unloaded.
- The Suite handles **Access is denied** when Windows still lists an exited GTA process. A live process still blocks launch and maintenance.
- Preserved stick-click timing when routing single clicks, double clicks and two-stick gestures. With the default controls, double-click **R3** from the driver's seat to switch between cockpit and third person. Click once and release to take out the phone. [Driving camera and phone bindings](docs/VR_CONTROLS.md#vr-action-bindings)
- Stereo Theatre falls back to the regular VR camera if its stereo frame cannot be presented. A failed pair is discarded together, and stale depth references are released.
- Added per-eye SR/NR diagnostics around presentation changes to help identify active rendering paths and fallbacks. [Graphics troubleshooting](docs/TROUBLESHOOTING.md#mods-and-graphics)
- If the first stick is still held when you press the second after the 0.1-second window, the second click is ignored until you release it. It no longer forms the **L3 + R3** gesture or the virtual D-pad, and it does not reach the game. The first click keeps its own action. [Runtime shortcuts](docs/VR_CONTROLS.md#open-the-vr-menu-and-recenter)
- **Check files** now also checks the runtime files the game loads from the Suite library, restores them, and reports success only when every file is correct. The Suite can rebuild a missing runtime record and damaged stored copies from this launcher's verified package. It reports files that need further attention. Files held by another program are named for a retry. [Repair and recover](docs/INSTALLATION.md#repair-and-recover)
- **Update GTAVXR** finishes an earlier update to another version that stopped half way, instead of refusing it, including the old files that update still had to remove. A stored file of an old version that no longer matches its record is kept in **reports\damaged-store** and reported, not deleted. [Update and keep your data](docs/INSTALLATION.md#update-and-keep-your-data)
- The Suite shows OFXR as generating frames only when OFXR's status belongs to the running game. When the status does not say whether OFXR is generating, the Suite says so instead of reporting no generation. The status is also shown on the Play screen while the game runs. Values OFXR has not measured show as **not measured**. **Create recommended profile** changes one setting in one OFXR profile. **Undo OFXR change** restores only that setting and keeps other edits, the encoding, and line endings. [OFXR Bridge](docs/GRAPHICS.md#ofxr-bridge)
- **Remove GTAVXR completely** lists libraries and launchers separately and says which DLSS models are removed and which are kept. [Remove GTAVXR completely](docs/INSTALLATION.md#remove-gtavxr-completely)
- Extended Suite validation for in-place updates from 1.0.0, 1.0.2 and the 1.0.4 candidates, and for portable launcher replacement. [Update and keep your data](docs/INSTALLATION.md#update-and-keep-your-data)

## 1.0.3 — development changes included in 1.0.5

- Corrected a Windows executable header issue in the game image that could prevent the OFXR layer from loading.
- Kept existing HUD images when the runtime refuses to grow a panel. A panel can retry or be omitted temporarily without dropping the game projection. Session or device failures still follow the normal recovery path.
- The Suite can offer **Update GTAVXR** when a newer package replaces an earlier candidate with the same version number. It recognizes eligible earlier launchers by their exact identity.

- Update names an occupied file and tells you when to retry. Check files distinguishes a blocked repair from files without a verified replacement.
- Choosing the recommended OFXR profile again makes Undo available after an editor changes the spelling of the off value.
- A crash can leave a size-limited local minidump and its exception signature in the session logs.

## 1.0.2

- Added SteamVR support through OpenXR. Quest 3 via Steam Link verified in Story Mode. Fixed world presentation and duplicate SteamVR startup waits.
- Restored subtitles and objective text in VR and added movable subtitles with a placement guide. HUD changes keep notifications and wanted stars visible in more cases.
- Select the exact Story save before launching a profile. Start a new story or import saves into the existing profile.
- Migrate 1.0.0 profiles in place, choose where the Suite stores its data, and remove GTAVXR completely from managed locations.
- Expanded remapping for special ability, cover, stealth, phone, vehicle camera, aircraft fire and aircraft weapon selection. Added a choice of grip or trigger for weapon support and reload interaction with the free hand.
- Improved graphics and content compatibility checks, disk-space messages, and interrupted-session recovery.

## 1.0

First public release of GTAVXR by LVL.

- Install, configure, and launch GTAVXR from the Suite.
- Explore the open world and play Story Mode missions in VR with OpenXR, head tracking, and motion controllers.
- Manage saves by profile, copy your GTA V Legacy progress, or start a new story.
- Use the integrated Trainer and Script Host for compatible mods.
- Import content packs and choose graphics options by profile.
- Browse code and tests for individual components.

[Compatibility](docs/COMPATIBILITY.md) · [Known issues](docs/KNOWN_ISSUES.md)
