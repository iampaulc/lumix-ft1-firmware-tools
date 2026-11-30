# Panasonic Lumix DMC-FT1 / DMC-TS1 - Reverse Engineering & Modding Blueprint

## 1. Hardware & Encryption Summary

- **Camera**: Panasonic Lumix DMC-FT1 / DMC-TS1
- **SoC / CPU**: Venus Engine HD (MN103S / AM33) (`mn10300:LE:32:default`)
- **RTOS**: uITRON
- **Firmware**: `FT1__120.bin` (v1.20, `10028544` bytes / `0x990600`)
- **UPD Mode 2 Integrity**:
  - MD5 (`@0x040..0x04F`): `fa016ef2ee6f660396f083fe5de7aa3b` (100% verified)
  - Bit-for-bit roundtrip SHA-256: `49ac89061ec6889ac2d6f8a437f39bc902aae1ba19e558f17d3d8fde184da254`
- **SDRAM Load Address (VMA)**: `0x77900000`
- **Ghidra 12.2 C Decompilation**: **9 582 functions** (**99.76% clean**, 411 628 lines, 9.97 MB) in `decompiled/ft1_program_all.c`

---

## 2. Partition Table (13 Partitions)

| # | Name | File Offset | Size | Flash Address |
| :--- | :--- | :--- | :--- | :--- |
| `00` | `boot` | `0x600` | `0x4000` (16 KB) | `0x00000000` |
| `01` | `program` | `0x4600` | `0x480000` (4608 KB) | `0x00010000` |
| `02` | `storage` | `0x484600` | `0x0` (0 KB) | `0x00600000` |
| `03` | `eep_ow_a` | `0x484600` | `0x2000` (8 KB) | `0x00600000` |
| `04` | `eep_ow_b` | `0x486600` | `0x2000` (8 KB) | `0x00604000` |
| `05` | `eep_adj` | `0x488600` | `0x3000` (12 KB) | `0x00608000` |
| `06` | `eep_fix` | `0x48b600` | `0x5000` (20 KB) | `0x0060b000` |
| `07` | `history` | `0x490600` | `0x10000` (64 KB) | `0x00610000` |
| `08` | `osdover` | `0x4a0600` | `0x240000` (2304 KB) | `0x00620000` |
| `09` | `osddata` | `0x6e0600` | `0x280000` (2560 KB) | `0x00860000` |
| `10` | `ninsho_demo` | `0x960600` | `0x10000` (64 KB) | `0x0110c000` |
| `11` | `ninsho_fc1` | `0x970600` | `0x4000` (16 KB) | `0x0111c000` |
| `12` | `ninsho_fc2` | `0x974600` | `0x1c000` (112 KB) | `0x01120000` |

---

## 3. Automated Firmware X-Ray (`lumix_fw_tool.mjs scan`)

```text
=== LUMIX FIRMWARE X-RAY: FT1 v1.20 ===
Partitions: 13
Program VMA (detected): 0x77900000
Free Code Cave (0xFF) : 0x46b25c..0x47ffff (83.4 KB)
  DMC-          -> 0xff10:"DMC-FT1"
  .upd          -> 0x2d6fcf:"A:\\FT1e.upd", 0x2d6fda:"A:\\FT1.upd"
  .AHX          -> 0x2e4f5c:"w\\FT1.AHX", 0x2e4f66:"\\FT1E.AHX"
  FIRMWARE.BIN  -> 0x323915:"B:\\FIRMWARE.BIN", 0x323925:"A:\\FIRMWARE.BIN"
  ROMDATA.BIN   -> 0x3238f7:"B:\\ROMDATA.BIN", 0x323906:"A:\\ROMDATA.BIN"
  SETUP.ADJ     -> 0x3238db:"wB:\\SETUP.ADJ", 0x3238e9:"A:\\SETUP.ADJ"
  .RW2          -> 0x323aaa:".RW2", 0x3257fc:".RW2"
  .RAW          -> 0x323ab0:".RAW", 0x3257f6:".RAW"
  AVCHD         -> 0x2cf2c0:"wAVCHD Mux    Plug-in", 0x2d051c:"wAVCHD Demux  Plug-in", 0x31ed77:"AVCHDI_Initialize ERR=%x"
OSD Magic / Battery   : 0x12345678 / lockout @ 0xb6518
```
