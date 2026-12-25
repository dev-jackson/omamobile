<!-- SPDX-License-Identifier: MIT -->
# Bluetooth plan (cusco / SM6450, WCN3990 over UART)

Status (2026-12-25): **the controller starts, wakes up after idle and finds nearby
devices**, from RAM. The stage stays open: CONTRIBUTING.md asks for pairing and A2DP
audio, and nothing was paired yet.

Goal: `hci0` with its firmware, then a scan. Pairing and audio come later.

[V] = read from the phone or from source. [I] = inference, still to check.

## Facts

- [V] Bluetooth is part of the WCN3990 that also does Wi-Fi. Its serial port is
  engine 5 of the second QUP, at `0xa94000`, interrupt SPI 358, on GPIO 14 to 17
  (CTS, RTS, TX, RX). RX is also the wake-up pin.
- [V] The clock driver had no clocks for that engine. They come from the stock
  driver: source at `0x28618`, divider at `0x28744`, branch at `0x28610`.
- [V] GPIO 61 is the chip's `SW_CTRL` output: high while it is awake.
- [V] The factory address is in the `utags` partition, as `bt_mac`.

| Supply | Rail | Voltage used | Stock range |
| --- | --- | --- | --- |
| I/O | PM6450 L22B | 1.8 V | 1.7-1.9 V |
| Crystal | PM6150L L1E | 1.8 V | 1.7-1.9 V |
| RFA | PM6450 L14B | 1.304 V | 1.304 V |
| Antenna | PM6150L L10E | 3.0 V | 3.0-3.312 V |

## Design

- `hci_uart` with the QCA protocol, on `qcom,geni-uart`. Both are mainline.
- The device tree adds the UART, its pins, L22B and the Bluetooth node.

## Runbook

1. Boot from RAM, without storage drivers. Load the RPMh regulators.
2. Start the WPSS, then load `hci_uart`. Expect `QCA setup on UART is completed`.
3. Set the factory address with `btmgmt public-addr` and power the controller on.
4. Wait at least five seconds, so that it goes to sleep, and scan. Only count
   devices: keep names and addresses out of the repository.

## Results

- [V] **The controller does not answer until the WPSS runs.** With the four
  supplies on and the WPSS off, every command timed out.
- [V] **It is a WCN3991 for the driver.** With `qcom,wcn3990-bt` the version reply
  had one byte too many. With `qcom,wcn3991-bt` it reports SoC `0x40014320`, ROM
  `0x0302`, and asks for `crbtfw32.tlv` and `crnv32u.bin`.
- [V] **The files from the phone do not wake up.** With Motorola's
  `BTFM.CHE.3.2.1-00270` the controller sleeps, and 20 wake-up bytes from Linux
  get no reply. With the linux-firmware files, `BTFM.CHE.3.2.0.c2-00044`, it
  answers the first one. [I] The reason may be the settings file, whose
  deep sleep entry differs, or the patch; they were not tested apart.
- [V] After a clean boot, three scans of 10 to 16 seconds, two of them after idle,
  found 7, 8 and 8 devices, BR/EDR and LE, the strongest at -36 dBm. No error in
  the log.
- [V] Wi-Fi and Bluetooth scan at the same time: 3 and 4 networks and 8 devices
  each time, without errors.
- [V] The clean branch, `cusco-pr/06-bluetooth`, found 10 devices in each of three
  scans, two after idle and one during a Wi-Fi scan, without errors.
- [V] The factory address works.

## Open questions

- The driver finds no address and leaves the controller unconfigured. The
  installed system has to read it from `utags`, read-only, as for Wi-Fi.
- Something has to start the WPSS before `hci_uart` loads.
- The radio settings of the linux-firmware file are not the phone's own, so range
  and transmit power may differ from stock.
- Not tested: pairing, audio, traffic, Bluetooth during Wi-Fi traffic, suspend.
