# FANUC USA — Video Dashboard Rev04

Offline UI prototype, 2026-12-03. Native Video centered on a 1280x800 light dashboard. User-supplied clip is a temporary illustration of another machine, not FANUC configuration evidence. Original source unchanged.

After Pull/reopen, confirm REV04. Video should auto-play muted and loop. PLAY PREVIEW, PAUSE PREVIEW and STOP / RESTART POSITION call native Video methods only. No PLC commands; robot/conveyor/safety status unknown. Configuration cards show 3 delta robots, 2 conveyors, 6 buffers with 6 slots each. Navigation captions are prototype layout, not implemented pages.

Video path: ProjectFiles/Video/kling_20260517_VIDEO_Image1Indu_5430_0.mp4. Replace media later while preserving UI. Original user sketch retained hidden.

Local checks cover YAML, resources and event pointers; actual cloud/native playback PENDING. Codec marker avc1 indicates AVC, not proof of successful runtime decode. Previous animation workbench Rev03 had no motion per user report. Rollback source available at commit 1bcf09b and dated backup. Do not deploy onto equipment.

## Rev05 navigation and cloud limitation
Five menu buttons now switch central pages: Overview, Robots, Conveyors, Buffers, Messages. Playback buttons also update a visible command label; this is a requested action, not proof of video playback. Native Video kept for desktop test. Rockwell Studio web release notes list Video and WebBrowser controls as unsupported in the cloud emulator: https://www.rockwellautomation.com/en-cz/docs/factorytalk-optix/current/release-notes-ditamap/application-notes/factorytalk-optix-studio-web.html . This supersedes expectation of cloud playback in Rev04. Exact installed-version behavior and desktop playback remain PENDING. No PLC commands.
