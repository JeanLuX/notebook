# Samsung Galaxy Book6 Ultra (NP960UJG-KG2FR) on Linux

## System

Checked on 28 November 2026 after the upgrade from Aurora 44 (kernel `7.1.5-200.fc44.x86_64`).

- Model: Samsung Galaxy Book6 Ultra (NP960UJG-KG2FR | PVAL)
- CPU: Intel Core Ultra X7 358H
- iGPU: Intel Arc B390
- RAM: 32 GB
- Storage: 1 TB Samsung NVMe SSD and 4 TB Crucial P3 Plus NVMe SSD
- Operating system: Aurora DX `testing-45.20261126.2` (Fedora 45 Kinoite)
- Kernel: `7.3.4-300.fc45.x86_64`
- BIOS: `PVAL.2.5.40.0`
- Desktop: KDE Plasma 6.8.3 on Wayland

## Display

### Internal OLED panel

- Resolution: 2880x1800
- Refresh rates: 60 Hz and 120 Hz
- In the current session, `kscreen-doctor --outputs` reports 2880×1800 at 60 Hz, 150% scale and adaptive sync set to `Never`. KDE uses the `SDC4228S_SRGB.icm` profile with the color power preference set to `prefer accuracy`.
- The panel EDID advertises BT.2020 RGB and SMPTE ST 2084/PQ with approximately 1100 nits peak brightness in a CTA block nested inside DisplayID 2.0. Aurora 45 still ships `libdisplay-info-0.3.0-2.fc45`. The upstream parser fix for nested CTA blocks is included from 0.4.0.
- This installation has `KWIN_FORCE_ASSUME_HDR_SUPPORT=1` in `/etc/environment`. With that override, KDE reports `HDR: disabled` and `Wide Color Gamut: disabled`. On Aurora 44, KDE reported both as `incapable` without the override. Native detection on Aurora 45 has not been retested.
- In earlier playback tests with HDR enabled, HDR content displayed correctly and SDR content appeared dimmer than expected.
- References: [KWin HDR EDID override](https://invent.kde.org/plasma/kwin/-/merge_requests/7337), [libdisplay-info nested CTA fix](https://chromium.googlesource.com/external/gitlab.freedesktop.org/emersion/libdisplay-info/+/73ec53d800275cce4b8a4af6af03ea2aac9912fd), [Samsung panel measurements](https://www.notebookcheck.com/Samsung-Galaxy-Book6-Ultra-im-Test-Beeindruckender-Multimedia-Laptop-mit-tollem-OLED-und-RTX-5070.1243968.0.html)

### Adaptive Sync and Panel Replay

The current kernel command line has no `xe.enable_panel_replay` override. The following observations are from Aurora 44. Adaptive Sync stability has not been retested on kernel 7.3.4.

- With Adaptive Sync enabled, `xe.enable_panel_replay=0` helped avoid intermittent artifacts, an unusable screen and occasional crashes under internal display load. The workaround appeared to reduce battery life slightly.
- With Adaptive Sync disabled, occasional artifacts still appeared after repeated sleep/wake cycles with Electron applications. Forcing Adaptive Sync on made the cursor and touchpad feel sluggish.

## Audio

- The installed `cirrus-audio-firmware-20261019-1.fc45` package supplies the shared CS35L57 DSP firmware and all six `144dca0a` coefficient files. The current boot log records `Calibration applied` for each amplifier. Manual extraction is unnecessary on this installation.
- Ubuntu and Debian packages checked on 22 August 2026 did not yet contain the exact `144dca0a` files; other distributions may require the fallback procedure until their packages update.
- Fallback extraction procedure: [AUDIO-CIRRUS-FIRMWARE-EXTRACTION.md](./AUDIO-CIRRUS-FIRMWARE-EXTRACTION.md)
- Related issue: https://github.com/antoinecellerier/speaker-tuning-to-easyeffects/issues/27
- The WirePlumber 0.5.19 configuration still applies a gain of 0.704969 on the left and 1.0 on the right for the built-in speaker sink. The sink name still matches the rule. The gains were chosen by ear on this unit before the upgrade: [AUDIO-SPEAKER-BALANCE-WIREPLUMBER.md](./AUDIO-SPEAKER-BALANCE-WIREPLUMBER.md)
- Related issue: https://bugzilla.kernel.org/show_bug.cgi?id=221964

## Storage

Both NVMe drives contain a LUKS partition. Throughput and hardware encryption were not tested after the upgrade. Earlier observations on the 1 TB drive:

- LUKS encryption limits NVMe throughput to about 4 GB/s instead of approximately 7 GB/s unencrypted. Daily usage is generally not noticeably affected.
- SSD appears to support OPAL. Correct configuration could offload encryption to the SSD controller and provide near-native performance.
- On Windows 11, performance appears to remain near maximum with BitLocker enabled.

## Sensors and Input

### Ambient light sensor

- At boot, `intel_ish_ipc` loaded `intel/ish/ish_ptl_2e43544c_0984c2b3_c9144d85.bin` (461312 bytes). The Samsung firmware is installed under `/etc/firmware`, and the running kernel has `firmware_class.path=/etc/firmware`.
- Linux exposes both `als` (ambient light) and `prox` (proximity) under `/sys/bus/iio/devices/`. KDE reports `Automatic brightness: supported, enabled`.
- The generic `ish_ptl.bin` previously failed with `ISH loader: cmd 2 failed 10`. The OEM file and installation steps are documented in the [ambient light sensor guide](./AMBIENT-LIGHT-SENSOR-FIRMWARE-EXTRACTION.md).

### Fingerprint reader

USB enumerates the Egis `ETU906Axx-E` reader (`1c7a:05d5`). With `libfprint 1.94.100` and `fprintd 1.94.5`, the fprintd `GetDevices` call returns an empty list, so fingerprint enrollment is unavailable. An experimental driver is discussed in the [libfprint Egis issue](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/issues/9).

### Touchpad and keyboard shortcuts

Fn+F1 (Settings), Fn+F10 (microphone mute) and Fn+F11 (camera toggle) did not work in earlier tests. The current boot log still shows unknown Samsung ACPI notifications (`0x42`, `0x73`). The individual keys were not retested. [Samsung Galaxy Book driver issue](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/108)

## Camera

The `intel-ipu7` driver binds to the Panther Lake IPU (`8086:b05d`) and authenticates its firmware. The kernel then logs `no subdev found in graph`. Although the driver exposes ISYS capture nodes, `cam -l` (libcamera 0.7.2) reports `No sensor found for /dev/media0` and lists no cameras. The internal webcam remains unavailable through libcamera. [Intel IPU7 driver discussion](https://github.com/intel/ipu7-drivers/issues/73#issuecomment-4881775585)

## Thermal Management

`/sys/firmware/acpi/platform_profile_choices` lists `low-power balanced performance`. The active profile at inspection was `low-power`. The driver still logs `unrecognized performance mode 0x17`, and neither `quiet` nor `max_fan` is exposed.

**Overheating observed on Aurora 44.** The fans sometimes stayed off in `balanced` after a cold start or a switch from `low-power`, leaving the chassis dangerously hot under CPU/GPU load. Switching to `performance` and back to `balanced` restored fan activity on this unit. Fan behavior under load has not been verified on Aurora 45. [Related Samsung Galaxy Book driver report](https://github.com/joshuagrisham/samsung-galaxybook-extras/issues/95#issuecomment-5307708030)

## Power Management

The current kernel exposes `s2idle` as its only sleep mode. The battery-life and standby figures below are from before the upgrade.

- Battery life is good and likely comparable to Windows 11 in practical use; no strict side-by-side benchmark performed.
- More than 12 hours is achievable for software development workloads at 20% brightness using Tuned Power Save.
- A lighter, more optimized IDE than Visual Studio Code may exceed 15 hours under similar conditions.
- Sleep mode (`s2idle`) has relatively low drain, approximately 0.38% per hour, though it remains less efficient than a MacBook.

### Intel Low Power Mode Daemon (LPMD)

LPMD uses Panther Lake’s hybrid design to save power during light activity. On the Core Ultra X7 358H, it can concentrate work on the four low-power E-cores (CPUs 12–15), then make all 16 cores available as the workload changes.

LPMD reads the [Panther Lake configuration](./lpmd/intel_lpmd_config_F6_M204.xml) from `/etc/intel_lpmd/intel_lpmd_config_F6_M204.xml`. It enables automatic core selection for KDE Balanced (`BalancedDef=0`) and Power Saver (`PowersaverDef=0`). Performance keeps all cores available (`PerformanceDef=-1`).

**Benchmark note:** Some benchmarks size their worker pool at startup. If only four cores are available then, the score can understate full-CPU performance even after all 16 become available. For full-CPU comparisons, use the same Performance profile before each run. [Intel LPMD documentation](https://github.com/intel/intel-lpmd#dynamic-cpu-selection-and-power-settings)
