# DescartesOS OTA Repository

Official OTA metadata and device update catalog for DescartesOS (Android 17 / lineage-24.0).

## Repository Structure

```
OTA/
├── README.md
├── changelogs/
│   └── {device}.txt
└── {device}.json
```

## Update URL Specifications

- **Device OTA JSON**: `https://raw.githubusercontent.com/DescartesOS/OTA/lineage-24.0/{device}.json`
- **Changelog**: `https://github.com/DescartesOS/OTA/blob/lineage-24.0/changelogs/{device}.txt`
- **Releases**: `https://github.com/DescartesOS/OTA/releases`
- **Issues / Bug Reports**: `https://github.com/DescartesOS/OTA/issues`

## JSON Schema & Fields

Each `{device}.json` contains a `response` array with one update object:

```json
{
  "response": [
    {
      "maintainer": "Maintainer Name",
      "oem": "Device OEM",
      "device": "Device Model / Marketing Name",
      "filename": "DescartesOS-17.0-<date>-<device>-v<version>.zip",
      "download": "https://github.com/DescartesOS/OTA/releases/download/<tag>/DescartesOS-17.0-<date>-<device>-v<version>.zip",
      "timestamp": 1700000000,
      "md5": "md5checksum",
      "sha256": "sha256checksum",
      "size": 1234567890,
      "version": "17.0",
      "os_patch_level": "2026-10-05",
      "os_sdk_level": 36,
      "buildtype": "Weekly",
      "forum": "https://forum.xda-developers.com/...",
      "gapps": "",
      "firmware": "",
      "modem": "",
      "bootloader": "",
      "recovery": "",
      "paypal": "https://paypal.me/...",
      "telegram": "https://t.me/...",
      "dt": "https://github.com/DescartesOS/android_device_<oem>_<device>",
      "common-dt": "https://github.com/DescartesOS/android_device_<oem>_<soc>-common",
      "kernel": "https://github.com/DescartesOS/android_kernel_<oem>_<soc>"
    }
  ]
}
```

### Required Fields
- `filename`: Full filename of the build zip.
- `download`: Direct download URL pointing to the GitHub Release asset.
- `timestamp`: Unix timestamp (seconds) of `ro.system.build.date.utc`.
- `sha256`: SHA-256 hash of the build zip (used as `downloadId` by Updater).
- `size`: Size of the build file in bytes.
- `version`: ROM version string (e.g. `17.0`).

### Optional Metadata Fields
- `maintainer`: Name / nickname of the device maintainer.
- `oem`: Original Equipment Manufacturer (e.g. Google, OnePlus, Xiaomi).
- `device`: Device marketing name.
- `md5`: MD5 hash of the build zip.
- `buildtype`: Build release type (`Testing`, `Alpha`, `Beta`, `Weekly`, `Monthly`).
- `os_patch_level`: Android security patch date (`YYYY-MM-DD`).
- `os_sdk_level`: Android SDK integer level.
- `forum`: URL to the device's release or support thread.
- `gapps`: URL for recommended GApps package (if not built-in).
- `firmware`: URL for required device firmware.
- `modem`: URL for required modem image.
- `bootloader`: URL for required bootloader image.
- `recovery`: URL for recommended recovery image.
- `paypal`: Donation link for the maintainer.
- `telegram`: Support group / channel URL.
- `dt`: Device tree repository URL.
- `common-dt`: Common device tree repository URL.
- `kernel`: Kernel tree repository URL.

## Changelog Format

Device changelogs should be placed in `changelogs/{device}.txt`:

```
Highlights & Device Specific Changes:
Build type: Weekly
Device: Device Name (codename)
Device maintainer: Maintainer Name

===== YYYY-MM-DD =====
- Change description
```
