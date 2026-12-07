# Known issues — watch_core

Found 2026-12-07 by loading `watch_core` in a hidden 3D Slicer 5.12.4 (two CTs, buttons driven by script).
Line numbers refer to `watch_core/watch_core.py` at 47114d2.

| ID | Symptom | Evidence | Status | Notes |
|---|---|---|---|---|
| W1 | Reset deletes the reader's lesion markers | Start → mark 2 lesions → Stop → Reset: marker node gone (`reset()` line 415). Reset is enabled right after Stop | Open | Reset should only clear the clock; ask before touching markers |
| W2 | Elapsed time stored as the markers' label format | `stop()` line 422. Existing labels unchanged; points placed after Stop are named `1.2414…` | Open | Store on node attributes + results file |
| W3 | Nothing saved to disk | Save button commented out (line 175); no reader/case/time table | Open | Auto-save `.mrk.json` + one CSV row per Stop |
| W4 | Start again on the same scan makes a duplicate list and restarts the clock | Two nodes named `protot_010_rad` | Open | Reuse the scan's list; resume a running total |
| W5 | Start does not switch on marker placing | Interaction mode stays ViewTransform after Start | Open | Set persistent place mode |
| W6 | Stop after Reset crashes | `AttributeError` at line 422 (node removed, id kept) | Open | Buttons mostly prevent it |
| W7 | Clearing the volume picker raises | `updateParameterNodeFromGUI` line 344: `'NoneType' … GetID` | Open | Guard None |
| W8 | Other scans' markers hidden by 12-char name prefix | `partial_match` line 453; e.g. `ctorg_case_0001`/`_0002` collide; hidden lists never re-shown | Open | Link marker list to volume by node reference |
| W9 | Each module reload adds another "My view" layout item; opening the module forces the layout | 2 menu items after one reload (`set_layout` line 183) | Open | Add action once |
| W10 | Template leftovers | Sample-data registration, threshold parameter fields, `_checkCanApply` refers to missing `applyButton` | Open | Delete |

## Missing feature

- Jump to lesions: no crosshair-jump code exists (none in git history either). Proposed: table of the current scan's markers, row click → `slicer.modules.markups.logic().JumpSlicesToNthPointInMarkup(id, i, True)`, plus Next/Previous.

## Open rulings (operator)

1. Keep in this repo or move into `~/code/slicer_utils` next to `roi_delete`?
2. Should the reader see a running clock, or is it hidden (blinded study)?
