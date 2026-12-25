<!-- SPDX-License-Identifier: MIT -->
# Battery plan (cusco / SM6450, PM7250B through the ADSP)

Status (2026-12-25): **planned, nothing built or tested.** The owner allowed
one step: start the ADSP from RAM with its stock firmware, only to read the
battery.

Goal: level, voltage, current, temperature and charging state in
`/sys/class/power_supply`. Charge control is not part of this plan.

[V] = read from the phone or from source. [I] = inference, still to check.

## Facts

- [V] Stock disables the PM7250B gauge and charger nodes. Android reads them
  from the ADSP, over the `PMIC_RTR_ADSP_APPS` channel of `pmic_glink`.
- [V] The ADSP's loader is at `0x03000000`, its memory at `0x87300000`, 33 MiB.
  Stock votes `cx` and `mx` at level 384 for it.
- [V] Its firmware is signed and comes from the phone's stock firmware. It is
  not in this repository and must not be published.
- [I] `qcom_battmgr` should work with the SM8350 variant of its messages.

## Design

- `qcom_q6v5_pas` starts the ADSP; GLINK over SMEM carries `pmic_glink`;
  `qcom_battmgr` exposes the battery. All three are mainline drivers.
- The device tree adds the IPCC, SMP2P, the ADSP and the `pmic-glink` node.
- One change per boot: the mailbox first, then the ADSP, then the battery.

## Risks

- **The ADSP takes over charging**, as it does under Android. Linux must not
  write any charge limit, current or voltage.
- The phone may hang or restart. USB may drop, and the USB shell with it.
- A wrong memory region ends in a hypervisor fault and a restart.

## Runbook

1. Note level, voltage and temperature in Android.
2. Boot from RAM, without storage drivers and without the ADSP. Check that the
   mailbox and SMP2P load with no error.
3. Start the ADSP. Watch the log and the temperature for ten minutes.
4. Load `pmic_glink` and `qcom_battmgr`. Only read.
5. Stop and return to Android if the battery passes 45 C, the readings make no
   sense, or the ADSP restarts.

Gate: level within 3 points, voltage within 100 mV and temperature within 3 C
of Android's values, taken a few minutes apart.

## Results

None yet.

## Open questions

- Does the ADSP need other services (`pd-mapper`, `tqftpserv`) before it
  starts the charger domain?
- Does USB stay up when the ADSP takes the Type-C port?
