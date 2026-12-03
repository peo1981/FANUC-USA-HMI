# FANUC USA — Simulator Rev06

English-only, two themes, offline UI prototype. Run/Stop switches illustration state and three robot demo labels. No cloud video control; MP4 retained as resource for future desktop test. One overview PNG reused without adding large images.

Eight navigation sections: Overview, Robots, Conveyors, Buffers, Air/Trays, Stations, Camera, Messages. Supplies page offers air present/lost and trays available/low/empty. Stations page injects three robot faults and conveyor index timeout. Reset clears injected message and station summary only, not all demo inputs.

Light and dark are separate UI instances; each retains its own demo state, so a theme switch is not a shared machine-state test. No live values or safety states. No scheduled timers, actual process sequencer or PLC control. Camera view reserved; URL, protocol and credentials not supplied; no invented stream.

Transport configuration: two trays per index; three indexes between adjacent robot zones (two intermediate transit stops); six buffers, six slots each. A/B/C process basis remains subject to commissioning and validation. Demo actions do not implement machine interlocks.

Verification: all YAML parses; sibling names unique; 184 Set targets resolve. Actual Optix runtime interaction and final layout PENDING user Emulator test. Rollback source is b7353de, dated prechange UI backup retained.

## Rev07 Set pointer fix
User runtime reported Method Set variable {Empty} not found. Relative DynamicLinks on 184 VariableToModify arguments replaced with explicit GUID NodeId values (Namespace 7), matching official Set serialization. Target nodes given stable deterministic GUIDs. This fixes the source binding representation; actual instance remapping and runtime behavior PENDING user test. First test DARK THEME, then ROBOTS, then AIR / TRAYS. Header REV07.

## Rev08 Programs / Production
User confirmed Rev07 buttons work. New shared Model/ProductionDemo stores selected program and manual demo counters across light/dark themes. Runtime restart persistence is NOT configured. Select 12 or 14 is a demo selection only, not a PLC/robot program load; 14 uses 6+6+2 and remains engineering-review format.

Production buttons explicitly label 2 trays x12 or x14 and are independent test injections, not inferred from selection. Buffer release +6 counts separately to avoid double-counting output. Completed output counters increment only on pair-complete test. Rolls/min and trays/min are counts in a manually controlled fixed 60-second test window, not a timed rolling estimator. Clear sample and reset totals are local demo actions. Future actual authoritative PLC counters, timestamps, storage/retentivity and shift boundaries require interface design.

Desktop: open source .optix or dated .optixz; compatible same/newer Optix, prefer 1.8.1.27. Upgrade a copy; newer project may not reopen in older Studio. Cloud Video limitation does not establish desktop codec success.

## Rev09 desktop media / command normalization
New navigation calls normalized to include ArrayIndex=0, matching working Rev07 Set argument shape (68 omissions corrected); runtime cause/acceptance still PENDING. Local native Video re-enabled, muted looping playback starts via RUN; STOP stops video. Selected program stays visible in header, Active demo program is copied on RUN and cleared on STOP. These are local preview states, not PLC-confirmed program states.
Open local FANUC_USA_HMI_Test_Rev00.optix from this checkout, not the MP4. Media path resolves to local ProjectFiles/Video automatically. Stop Studio before updating checkout; local Git sync is explicit, not automatic.

## Desktop 1.7 working copy — 2026-12-03
This is the selected desktop working branch desktop-1.7 based on 9ca4575 (Rev09). Open FANUC_USA_HMI_Test_Rev00.optix here using installed Studio1.7.1.46. Dependencies matched against installed modules: UI21.2, HMIProject9.0, Retentivity1.0, CoreBase6.1, NativeUI3.3, Core5.0. Empty HighAvailability category from1.8 excluded from root. Internal GUID/name/namespace and Secrets metadata preserved. This is a compatibility adaptation, actual1.7 import/runtime/video decode still PENDING.
Media is local at ProjectFiles/Video/kling_20260517_VIDEO_Image1Indu_5430_0.mp4. Choose program under Programs, return Overview, RUN to request video playback. Program/Production navigation correction still needs runtime acceptance. Original1.8 main checkout kept separately at Programs/FANUC_USA_HMI_Git; do not edit both copies concurrently or upgrade this working branch unintentionally.

## Desktop1.7 Video Fix01
User runtime49 reported no behaviour/observer for Play/Stop on MainWindow/Light/DesktopVideo. Four native method ObjectPointer values changed from static type GUID to runtime-relative DynamicLink (Mode2), matching official video-control pattern. Autoplay true, muted loop. Static MachineIllustration and running-marker overlay removed. This is source fix, actual media decode and runtime pointer resolution remain PENDING. Header DESKTOP1.7 / VIDEO FIX01. Studio-normalized files preserved with a dated full ZIP backup before change.

## iRVision View02
Latest user request supersedes right-side thumbnail/pop-up plan. Left menu iRVision switches the same central region to a clearly labelled camera placeholder; Overview returns to robot illustration video. Camera navigation requests Stop on robot video; Overview requests Play. No second stream URL/video known or configured. Both themes updated; existing page visibility bindings preserved. Runtime navigation/media retest PENDING.

## Operator HMI Rev10 — desktop1.7
Latest user-approved menu regrouping: Overview, Programs, Production, Stations, Manual, Doors, Alarms, Settings; iRVision switches central media view. Source remains Optix1.7.1.46.

Shared Model/OperatorDemo now drives BOTH themes and page navigation. Theme changes preserve selected/active demo program, menu, counters, requests and settings within current runtime session. Earlier theme-copy limitation superseded for this revision. No runtime restart persistence configured.

Overview: local robot video, Run/Stop PREVIEW, Feed REQUEST, System Reset REQUEST, feed/air/Packline/lock summaries, shift counters, abbreviated alarm summary with Open Alarms, encoder-speed placeholder. Programs select12/14; Run copies selected to active DEMO label, not actual PLC active program. Apply records request only. Production manual +2tray events increment Shift/Session/Total and fixed manual60s sample counters.

Stations consolidates robots/buffers/conveyors/Packline/air info. Manual has local Auto/Manual selection; finger/reset/home REQUEST buttons enabled only in demo Manual, log request only, never address robot outputs. Six finger-controller mapping unresolved. Doors shows8 unknown sensor states and unknown locks; Lock/Unlock only log requests. Alarms includes Reset/Ack request previews. Settings has uncommissioned demo numeric values for feed delay, product/index speed %, stop position unitsTBD and buffer open time; test bypass-banner buttons affect UI only, not safety bypass. All actual hardware states unknown.

Persistent bypass banner is labelled DEMO TEST; no real safety input connected. No hardware/safety/real sequence changes. Real permissives, thresholds, timing ranges, stop semantics and PLC interfaces require separate design/approval. Current source includes no actual PLC commands.

Static validation:394 command GUID targets,124 shared model links, YAML, unique names/IDs and unchanged MP4 presence PASS. Desktop runtime/rendering/new buttons and video playback still PENDING. Use dated full ZIP backup before this revision for rollback. Header OPERATOR HMI / REV10 / DEMO.
