# fujifilm-x100s-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X100S** (`FPUPDATE.DAT`, v1.33).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X100S** |
| **Processor** | Unknown |
| **Firmware File** | `FPUPDATE.DAT` (v1.33, 27.36 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `bd0530be00e22d9e807f295acb51693c1ede47e5ee6d276169a67c7beb7cf08d` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0xec25c.bin` | `0xec25c` | 32-bit | `0x61c400` | `0x692610` | 1 | `decompiled/stream_00_0xec25c.c.gz` |
| `stream_01_0x22825c.bin` | `0x22825c` | 32-bit | `0xeeba40` | `0x1076ab0` | 1 | `decompiled/stream_01_0x22825c.c.gz` |

## Usage

Inspect or unpack your own official `FPUPDATE.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FPUPDATE.DAT
node open-camera-firmware.mjs unpack FPUPDATE.DAT unpacked/
```
