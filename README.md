<div align="center">

<img src="docs/pbo/0-hero.svg" alt="G-Helper with a PBO scalar slider and corrected per-core Curve Optimizer for AMD Strix Point" width="100%">

<br>

![CPU](https://img.shields.io/badge/Strix%20Point-Ryzen%20AI%209%20HX%20370-ED1C24?logo=amd&logoColor=white)
![SMU](https://img.shields.io/badge/SMU-B.5D.B.0-6E40C9)
![Verified](https://img.shields.io/badge/writes-verified%20by%20readback-1E7B34)
![.NET](https://img.shields.io/badge/.NET-10-512BD4?logo=dotnet&logoColor=white)
![Platform](https://img.shields.io/badge/Windows%2011-x64-0078D4)
[![License](https://img.shields.io/badge/license-GPL--3.0-555555)](LICENSE)

**[seerge/g-helper](https://github.com/seerge/g-helper) with two Strix Point changes, reverse engineered from the SMU firmware.<br>Unofficial and not affiliated with or supported by the G-Helper project.**

Code: [PBO slider](https://github.com/XEF2ZQ/g-helper-strix-pbo/commit/4ed463e5a68239e55e783b1cbf921017553217a7) · [per-core fix](https://github.com/XEF2ZQ/g-helper-strix-pbo/commit/d43e25b4faa8c735bc872ec62fa6195893970c62) · [Upstream README](docs/README.md)

</div>

---

## ⚡ In 30 seconds

| Question | Answer |
|---|---|
| **What** | A **PBO scalar slider** (1× to 4×, per mode) and a **fix for per-core Curve Optimizer** addressing |
| **Does the write land?** | **Yes.** Every 0.5× step reads back exactly. A 10× request is clamped to 4× and reported as `Failed (SMU kept 4.0x)` |
| **Is it faster?** | **Not in what I measured.** 5.12 GHz single-core and 3.84 GHz all-core at both 1× and 4× |
| **Risk** | A higher scalar permits more voltage: more heat, faster silicon ageing. Default is 1× |
| **Scope** | Strix Point only, hidden on every other CPU. Tested on one HX 370 |

<p align="center"><img src="docs/pbo/fans-power.png" width="560" alt="Fans and Power window with the PBO Scalar slider under Undervolting"></p>

---

## 🎚️ PBO scalar

<p align="center"><img src="docs/pbo/1-how-it-works.svg" width="100%" alt="Capability check, set, FIT limit, readback, report"></p>

| PSMU | Purpose | Payload |
|---|---|---|
| `0x82` | Overclocking capability | bit 2 = PBO / Curve Optimizer allowed |
| `0x3E` | Set scalar | `scalar × 100`, clamped to the chip maximum |
| `0x0F` | Get scalar | IEEE-754 float |

- **Status is not proof.** `0x3E` returns OK for clamped and ignored writes, so `SetPboScalar` compares the readback.
- **Same flow as undervolting.** Apply, Auto Apply, Factory Defaults and Read Limits all cover it. Modes without Auto Apply return to 1×.
- **Config:** `pbo_scalar_<mode>` in hundredths; `max_pbo` sets the slider maximum.

## 🧩 Per-core Curve Optimizer

<p align="center"><img src="docs/pbo/3-core-map.svg" width="100%" alt="Strix Point Curve Optimizer core map"></p>

This affects the `cpu_uv_cores` config only. The all-core slider was already correct.

## 📏 Measured

<p align="center"><img src="docs/pbo/2-measured.svg" width="100%" alt="Readback per requested scalar, and clocks at 1x and 4x"></p>

The scalar only helps when the reliability limit is the binding one. Here single-core sits at the boost cap and all-core is probably power limited.

## ⚠️ Limitations

- One laptop (Zephyrus G16 GA605WI), one firmware, one undervolt. Loads on a few cores were not measured.
- The SMU code was exercised on hardware in a G-Helper Experimental build. This branch carries the same code; it was compiled and its window rendered, but not run as the daily app.
- The order of the four Zen 5 slots is inferred from the firmware, not tested core by core.
- No boost clock override: those commands sit behind a closed silicon gate.

## 🔁 Build

```powershell
$env:GITHUB_ACTIONS = 'true'   # otherwise the build closes a running G-Helper
dotnet publish app\GHelper.csproj -c Release -r win-x64 --no-self-contained -p:PublishSingleFile=true -p:Platform=x64
```

Based on upstream commit [`ddece35f`](https://github.com/seerge/g-helper/commit/ddece35f). The in-app updater still points to upstream and would replace this build.

All credit for G-Helper goes to [seerge](https://github.com/seerge) and its contributors. SMU access uses [PawnIO](https://github.com/namazso/PawnIO).
