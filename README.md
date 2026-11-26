# LUMIYA DC Enclosure

A round two-part enclosure for the **LUMIYA DC light controller** PCB, modelled in **FreeCAD**.

## Files

| File | Description |
| --- | --- |
| `lumiyaDCcase.FCStd` | FreeCAD document — enclosure + PCB assembly |

## What's inside

- `topCase` — the domed lid, with an opening over the PIR and two screw posts
- `bottomCase` — the round tray, with a central opening and side holes for wiring
- `LUMIYA_DC_1` — the PCB STEP import plus the component models placed on it
  (buck converter, terminal block, MOSFETs, pots, caps, resistors, headers)

## Dimensions

| Part | Size |
| --- | --- |
| Assembled case | ≈ **Ø47 × 25 mm** |
| Top dome | ≈ Ø45 × 15 mm |
| Bottom tray | ≈ Ø47 × 12 mm |
| PCB inside | Ø40.5 mm circle |

2 mm corner fillets on the tray, 0.5 mm on the lid rim.

## Notes

This was a first attempt at FreeCAD, so the document is built the simple way: a part-design body per shell and the PCB brought in as STEP. The top shell is coloured semi-transparent instead of using an exploded view — you can see the board and the parts, without the extra setup. An exploded view is on the list for a future revision.

Open the file in FreeCAD 1.x (or later) to inspect or edit it.
