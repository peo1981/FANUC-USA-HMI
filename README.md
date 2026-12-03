# FANUC USA — Animation Lab Rev03

Offline visual workbench, 2026-12-03. Internal project name retained FANUC_USA_HMI_Test_Rev00 so existing Optix paths stay valid.

## Test

1. Stop Emulator, Pull latest main, close/reopen project, then Play.
2. Confirm header ANIMATION LAB / REV03 and four cards.
3. LIVE dot should pulse automatically. This is independent of all switches.
4. Turn GRIPPER switch ON: gripper moves vertically down/up. OFF stops this test.
5. Turn PRODUCT BELT ON: product moves horizontally. Test OFF.
6. Turn TRAY INDEX ON: tray moves along rail. Test OFF.
7. Turn BUFFER GATE ON: silver plate moves sideways while housing stays still. Test OFF.
8. Try several switches simultaneously; inspect NEW Studio Output and Emulator Output messages.

Animations use native SequentialAnimation/NumberAnimation. Duration is Int32 milliseconds; Target uses a DynamicLink to the visual property @NodeId, matching the official FeaturesDemo2 reference. Four switches are linked directly to their own animation group, independent of PLC/model tags.

## Assets and limits

ProjectFiles/res/animation_lab holds separate transparent PNGs and overview.png. Images generated with built-in imagegen from CAD-inspired visual style; gripper, product and housing are illustrative, not manufacturing drawings or approved product appearance. This is a component test, not a completed three-robot machine animation or full 3D engine. No PLC writes or machine control. Existing Model/Demo is retained for compatibility but is not used by these controls. Original user sketch is preserved hidden.

## Verification

Local checks: YAML syntax, JSON Value notation, animation target resolution, switch paths, resource presence, matching Duration datatype. Optix runtime cannot be executed locally here; actual cloud import and motion remain PENDING until tested. Report and Git journal are stored in the engineering workspace, not treated as passed FAT/SAT.

Rollback: use previous commit d50f31e after review, or the local pre-change Git bundle. Do not load this UI test onto machine equipment.
