# Knight Online 2641 — Offset & Pointer Map

Reverse-engineered memory map for the Knight Online **Patch 2641** client, prepared for research, tooling, and interoperability analysis.

- **ImageBase:** `0x00400000`
- **OEP:** `0x005EE0EE` · **WinMain:** `0x00EE1600` · **TimeDateStamp:** `0x6B2B18CE`
- **PE SHA-256:** `C4078380B1943281FC89DA6A1D3B159920F800798D84BEF8C5184A8B8445530A`
- **Source:** Static analysis (Hex-Rays) + RTTI (955 classes / 888 vtables, 100% coverage)

## Contents

| # | Section | Entries |
|---|---------|--------:|
| 1 | Global pointers & engine state (`KO_PTR_*`) | 125 |
| 2 | Game table pointers (`CN3TableBase<*>`) | 101 |
| 3 | VTable addresses (`KO_VFT_*`) | 894 |
| 4 | Function addresses & packet handlers (`KO_FNC_*`, `KO_OPC_*`) | 688 |
| 5 | Character struct offsets (`CPlayerMySelf` / `CPlayerBase`) | 107 |
| 6 | Entity map offsets (`CPlayerOtherMgr`) | 6 |
| 7 | Main scene & UI window offsets (`CGameProcMain`) | 387 |
| 8 | Party list & member offsets (`CUIPartyOrForce`) | 42 |
| 9 | Inventory, skill bar, loot, genie, pet & UI offsets (`KO_OFF_*`) | 207 |
| 10 | `.tbl` row-struct field offsets | 232 |

**2,789 verified entries** in total (`225` pointers, `894` vtables, `491` functions, `168` packet opcodes, `942+` struct/UI offsets). Each entry includes a Turkish functional description without AoB/XSIG signatures for a clean, compact format.

## File

- [`ko-2641-offsets.txt`](ko-2641-offsets.txt) — Full 2641 offset, pointer, vtable, function, and struct map.

## Notes

- All addresses and offsets are specific to the **Patch 2641** binary matching the `PE SHA-256` listed in the file header.
- Shared for educational, research, and interoperability purposes.
