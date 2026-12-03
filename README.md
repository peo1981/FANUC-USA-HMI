# FANUC USA — Simulator Rev06

English-only, two themes, offline UI prototype. Run/Stop switches illustration state and three robot demo labels. No cloud video control; MP4 retained as resource for future desktop test. One overview PNG reused without adding large images.

Eight navigation sections: Overview, Robots, Conveyors, Buffers, Air/Trays, Stations, Camera, Messages. Supplies page offers air present/lost and trays available/low/empty. Stations page injects three robot faults and conveyor index timeout. Reset clears injected message and station summary only, not all demo inputs.

Light and dark are separate UI instances; each retains its own demo state, so a theme switch is not a shared machine-state test. No live values or safety states. No scheduled timers, actual process sequencer or PLC control. Camera view reserved; URL, protocol and credentials not supplied; no invented stream.

Transport configuration: two trays per index; three indexes between adjacent robot zones (two intermediate transit stops); six buffers, six slots each. A/B/C process basis remains subject to commissioning and validation. Demo actions do not implement machine interlocks.

Verification: all YAML parses; sibling names unique; 184 Set targets resolve. Actual Optix runtime interaction and final layout PENDING user Emulator test. Rollback source is b7353de, dated prechange UI backup retained.

## Rev07 Set pointer fix
User runtime reported Method Set variable {Empty} not found. Relative DynamicLinks on 184 VariableToModify arguments replaced with explicit GUID NodeId values (Namespace 7), matching official Set serialization. Target nodes given stable deterministic GUIDs. This fixes the source binding representation; actual instance remapping and runtime behavior PENDING user test. First test DARK THEME, then ROBOTS, then AIR / TRAYS. Header REV07.
