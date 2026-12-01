# Panasonic Lumix DMC-FT1 / DMC-TS1 - Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, decryption, re-signing, and full **Ghidra MN103S C decompilation (9 582 functions / 411 628 lines of C)** for the **Panasonic Lumix DMC-FT1 / DMC-TS1** (Venus Engine HD (MN103S / AM33), uITRON RTOS), powered by our universal **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`lumix_fw_tool.mjs`).

## Highlights

- **UPD Mode 2 Encryption Verified Bit-for-Bit**:
  - Stream cipher: **MT19937** + plaintext bit-parity index skip (same master key across 18 verified Lumix models).
  - MD5 verified (`@0x040`): `fa016ef2ee6f660396f083fe5de7aa3b`.
  - Roundtrip verified: `SHA-256 = 49ac89061ec6889ac2d6f8a437f39bc902aae1ba19e558f17d3d8fde184da254`.
- **Full C Decompilation Included (`decompiled/ft1_program_all.c`)**:
  - `01_program.bin` mapped at exact SDRAM execution base **`0x77900000`** (`mn10300:LE:32:default`).
  - **9 582 functions** decompiled (**99.76% clean**, **411 628 lines of C**, ~9.97 MB) + searchable index (`decompiled/functions_index.txt`).
- **All 13 Partitions Extracted (`decrypted_partitions/`)**.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `lumix_fw_tool.mjs` | Universal zero-dependency CLI ([open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)) |
| `decompiled/ft1_program_all.c` | Full Ghidra 12.2 C decompilation of `01_program.bin` (`@0x77900000`) |
| `decompiled/functions_index.txt` | Address, size, and name index of all discovered functions |
| `decrypted_partitions/` | All 13 extracted partitions + `partitions.json` |
| `FT1__120.bin` / `FT1__120_DECRYPTED.bin` | Official & decrypted v1.20 firmware images |
| `FT1_MODDING_BLUEPRINT.md` | Partition table, SDRAM base, service files, RAW/AVCHD & OSD targets |
| `HANDOFF.md` | Quick-start guide to resume modding on any PC |
| `ghidra_scripts/ExportAllC.java` | Headless Ghidra 12.x C export script |

---

## Quick Usage

```bash
node lumix_fw_tool.mjs info FT1__120.bin
node lumix_fw_tool.mjs decrypt FT1__120.bin FT1__120_DECRYPTED.bin
node lumix_fw_tool.mjs scan FT1__120_DECRYPTED.bin
node lumix_fw_tool.mjs unpack FT1__120_DECRYPTED.bin decrypted_partitions
node lumix_fw_tool.mjs repack FT1__120_DECRYPTED.bin decrypted_partitions FT1_MOD_DEC.bin
node lumix_fw_tool.mjs encrypt FT1_MOD_DEC.bin FT1_CUSTOM.bin --version 9.99
node lumix_fw_tool.mjs wrap-elf decrypted_partitions/01_program.bin ft1_program.elf auto
```
