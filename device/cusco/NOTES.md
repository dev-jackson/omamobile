<!-- SPDX-License-Identifier: MIT -->
# Motorola Edge 50 Fusion (cusco) bring-up notes

Stage 0: stock facts from one retail Motorola Edge 50 Fusion, read over adb
without root, newest first. Nothing has been written to the phone. Captures
(`getprop`, the partition map, `/proc`, `lsmod`) stay off the repository; the
facts from them are quoted here, without serial numbers, the IMEI or MAC
addresses.

[V] = read from the phone or from source. [I] = inference, still to check.

## 2026-12-24: stock facts (read-only, adb, no root)

The phone was on stock Android 14 with a locked bootloader, booted from slot
A. No device tree, `dmesg` or memory map was taken: those need root or a
booted kernel.

- [V] Model XT2429-1 (`ro.boot.hardware.sku`), device `cusco`
  (`ro.product.device`), hardware revision `pvt`.
- [V] SoC: `SM6450` (`ro.soc.model`), platform `parrot`
  (`ro.board.platform`), `soc_id` 537.
- [V] CPU: 8 cores, four `0xd05` (Cortex-A55) and four `0xd41` (Cortex-A78).
- [V] RAM: `MemTotal` 7640844 kB (an 8 GB phone).
- [V] GPU: Adreno 710 (`gpu_model` reads `Adreno710v1`).
- [V] Build `U2UU34.40-108-3`, security patch 2024-08-01. Stock kernel
  5.10.198 (`android12-9`).
- [V] Boot state: `flash.locked` 1, `verifiedbootstate` green, `veritymode`
  enforcing, AVB 1.2. **The bootloader is locked.** Unlocking it wipes
  `userdata`; the owner decides that. Nothing has been unlocked.
- [V] A/B with virtual A/B and dynamic partitions (`super`). First API level
  34, board first API level 31.
- [V] UFS host `1d84000.ufshc`, USB controller `a600000.dwc3`.
- [V] `ro.boot.dtb_idx` 0, `ro.boot.dtbo_idx` 0.
- [V] Encryption: file-based.
- [V] Display: 1080x2400 at 60, 90 and 120 Hz.
- [V] Loaded or shipped vendor modules include `goodix_brl_mmi` (touch),
  `aw882xx_dlkm`, `wcd937x_dlkm` and `wcd938x_dlkm` (audio),
  `qca_cld3_adrastea` with `icnss2` (Wi-Fi) and `st21nfc` (NFC).

### Partitions

Read from `/dev/block/by-name`. Sizes and slot state come from
`fastboot getvar all`, not taken yet.

| LUN | Holds |
| --- | --- |
| `sda` | `ddr`, `hw` |
| `sdb`, `sdc` | `xbl`, `xbl_config`, `shrm` (one LUN per slot), `apdp`, `apdpb` |
| `sdd` | slot A: `boot_a`, `init_boot_a`, `vendor_boot_a`, `dtbo_a`, `recovery_a`, `vbmeta_a`, `abl_a`, `modem_a`, `fsg_a` and the rest of the slotted firmware |
| `sdf` | slot B: the same set, `boot_b` included |
| `sde` | `userdata`, `super`, `metadata`, `misc`, `persist`, `modemst1`, `modemst2`, `fsc`, `devinfo`, `frp`, `utags` and others |

What this means for the port:

- **`boot_b` and `userdata` are on different LUNs, and neither is `sda`.** The
  guard's `UFS_RW_LUNS` would have to name `sde` and `sdf`. `sde` also holds
  `persist`, `modemst*` and `devinfo`, so the guard has to be shown to keep
  those read-only here before any storage write.
- [V] The shared init looks for `userdata` only under `/sys/block/sda`
  (`initramfs/init`, the hand-over to Arch), so it would not find this
  phone's root on `sde`. `UFS_RW_LUNS` covers the guard, not that lookup. It
  has to change before an install, not before a RAM-only first light.
- **`userdata` has no slot suffix.** Installing there erases Android's data,
  though stock's slot A partitions stay.
- Slot flags live in the GPT on Qualcomm A/B phones. This phone has no
  CONTRIBUTING.md §3.1 entry, so nothing marks slot B.

## Sources for a device tree

Motorola publishes GPL sources. In `MotorolaMobilityLLC/kernel-devicetree`,
tag `MMI-U2UU34.40-24-7` (same series as this phone's build, but older):

- [V] `qcom/parrot.dtsi` describes the SoC, and `qcom/parrot-cusco-*` the
  board: touch, charger, fingerprint, NFC, sensors, thermal and the Wi-Fi
  antenna switch.
- [V] `parrot-cusco-evb-overlay.dts` has `qcom,msm-id = <537 0x10000>`. The
  537 matches this phone's `soc_id`.
- [V] Touch: `goodix,gt9916` on SPI (`qupv3_se9_spi`), reset on GPIO 131,
  interrupt on GPIO 65, I/O supply enable on GPIO 126, `avdd` from L28B.
- [V] The touch node names two panels, `tm_vtdr6115` and `csot_vtdr6115`.
  Which one this phone has is not known yet.

### cusco and cuscoi

The same marketing name covers a second board, `cuscoi`. In that tag:

- [V] Both boards include the same `parrot-cusco-common-overlay.dtsi`, and
  their touchscreen files are identical.
- [V] Their top-level overlays differ only in the model and compatible names,
  `qcom,msm-id` (537 for cusco, 613 for cuscoi) and `qcom,board-id`
  (`<0x45 0x9000>` for cusco, `<0x44 0x9000>` for cuscoi).

So a cuscoi board description is a useful reference for this phone, but its
images carry the wrong IDs and firmware. They must not be flashed here.

## Kernel: what the tree already has

- [V] The published kernel has no `sm6450` or `parrot` device tree by name.
  The SoC description is the first piece of work, before any board file.
- [V] `sm4450.dtsi` is there. [I] It may be a useful starting point; its
  clocks, pins and interrupts have not been compared with parrot's.

## Plan

Following CONTRIBUTING.md §5:

1. Keep verified factory firmware for this variant as the way back.
2. `fastboot getvar all`, for partition sizes and slot state. It needs a
   reboot into the bootloader, which asks the owner first.
3. A minimal device tree, built offline: CPUs, timer, interrupt controller,
   framebuffer, USB and buttons. No storage node.
4. The owner's decision on unlocking the bootloader, which wipes `userdata`.
5. RAM-only first light with `fastboot boot`, if this bootloader allows it.
6. A read-only backup of every partition except `userdata` and `super`
   (CONTRIBUTING.md §3.3), before anything is flashed. A locked phone cannot
   give it without root, so it needs step 5's RAM boot with the storage guard
   shown to hold. It belongs after stock's first boot following the unlock,
   because that boot rewrites the modem's state.
7. A CONTRIBUTING.md §3.1 entry, in its own pull request, before any slot B
   write.
