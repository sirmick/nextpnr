# RAMB36 timing fixes for review

These are draft PR descriptions for [openXC7/nextpnr](https://github.com/openXC7/nextpnr).
Both branches start at [fbefa69e](https://github.com/openXC7/nextpnr/commit/fbefa69ef5073a5d6bbb72d16bdd25b6a95a7a17).
Review each commit separately. This file lives only on the review branch.
OpenAI Codex assisted with the patches, tests and drafts.

| Proposed change | Code and regression | Result after rebuilding xc7a50t |
|---|---|---|
| [Upper address bit 14](#upper-address-bit-14) | [67872f0](https://github.com/sirmick/nextpnr/commit/67872f03a58edd575daf978a57b42585c62a60c8) | 52/52 passed |
| [Registered port B](#registered-port-b) | [5f66175](https://github.com/sirmick/nextpnr/commit/5f661752e4b8d98392c7c3ebfe2e2a1fa4168606) | 53/53 passed |

## Upper address bit 14

**Proposed title**

xilinx: time address bit 14 on both RAMB36 upper ports

The packed RAMB36E1 has `ADDRARDADDRU14` and `ADDRBWRADDRU14`, but the
chipdb generator stops both upper-half address buses at bit 13. Timing
analysis therefore misses setup and hold checks on these two inputs.

Generate 15 address checks per half, using `CLKARDCLKU` and `CLKBWRCLKU`
for the upper-half pins. The lower-half checks and RAMB18 timing stay
unchanged. Bit 15 is a separate lower-only cascade input outside this change.

The pinned [site metadata](https://github.com/openXC7/nextpnr-xilinx-meta/tree/0e64ad3c2720ea3f1aea31c635cc66896bd13bb7)
for Artix-7, Kintex-7, Spartan-7, Virtex-7 and Zynq-7000 has address bits
0–14 on both halves and bit 15 on L only.

The regression extends the inverter test to check each upper bit 14
against its own clock. On fbefa69e both checks fail on both RAMs.
After regenerating the xc7a50t database, all 52 tests in
`XilinxClockEdgeTest` and `XilinxPackTest` pass.

This requires a chipdb rebuild. [PR #234](https://github.com/openXC7/nextpnr/pull/234)
addresses a separate issue with clock selection on wide SDP reads.

## Registered port B

**Proposed title**

xilinx: select registered port B delays for x18 READ_FIRST RAMB36 buffers

In a 500 MHz PCIe buffer, a RAMB36E1 with `DOB_REG=1` still used the
unregistered clock-to-output delay. The xc7a50t regression reproduced
this on fbefa69e. Both the registered and unregistered x18 RAMs reported
2,454 ps. The [Artix-7 BRAM_L SDF](https://github.com/openXC7/prjxray-db/blob/8d6875ce04dbc9917aae791811e2fa4a72217ab4/artix7/timings/BRAM_L.sdf)
gives a maximum of 882 ps for the registered case.

Add one timing variant for non-ECC TDP RAMB36 with both ports in
`READ_FIRST` mode. Select it for x18 B reads when only B is registered
and both REGCLKB inputs share the B clock net. This builds on
[PR #130](https://github.com/openXC7/nextpnr/pull/130), which connects
the register clocks during packing.

The new test packs a pair of RAMs with distinct A and B clocks and checks
data and parity on both ports. The two B comparisons fail on fbefa69e.
The patched executable with the old database retains the old values.
After rebuilding the xc7a50t database all 53 tests in `XilinxClockEdgeTest`
and `XilinxPackTest` pass.

Separate importer checks covered Artix-7, Zynq-7000, Spartan-7, Virtex-7
and [proposed Kintex-7 SDFs](https://github.com/openXC7/prjxray-db/pull/47).
Only the 32 DOBDO and four DOPBDOP clock-to-output arcs differ between
the two variants. Without the registered SDF cell or with a timing
calibration file, the original variants remain intact.

The comparison checks model selection. It does not establish silicon
timing, address SDP mode, or add register-enable and reset checks.

## Reproduce the C++ tests

Run in a clean checkout of either code branch with its pinned submodules
and a fresh build directory. Set XRAY to the prjxray-db checkout at
`8d6875ce04dbc9917aae791811e2fa4a72217ab4`.

```bash
git submodule update --init tests 3rdparty/googletest himbaechel/uarch/xilinx/meta
cmake -S . -B build -DARCH=himbaechel -DHIMBAECHEL_UARCH=xilinx \
  -DHIMBAECHEL_PRJXRAY_DB="$XRAY" -DHIMBAECHEL_XILINX_DEVICES=xc7a50t \
  -DBUILD_TESTS=ON -DBUILD_GUI=OFF -DBUILD_PYTHON=OFF -DUSE_IPO=OFF \
  -DCMAKE_BUILD_TYPE=Release
cmake --build build --target nextpnr-himbaechel-test -j4
build/nextpnr-himbaechel-test --gtest_filter='XilinxClockEdgeTest.*:XilinxPackTest.*'
```

To reproduce the original failures, apply only the changed
`himbaechel/uarch/xilinx/tests/clock_edge_test.cc` from one branch to
the base revision and rebuild in a separate directory.
