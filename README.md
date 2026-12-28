# Vendor files for the Nokia Lumia 1520 (bandit)

Proprietary files for the LineageOS 18.1 port. **This repository is public
and contains no blob**: the files of the 1520 are taken from your own phone
and stay in a local folder ignored by git.

## Files of the 1520 (local only)

`extract-local.sh` fills `proprietary-local/` (in `.gitignore`) from the
folder where the bandit installer/kit extracted the phone's files
(`private/firmware-YYYYMMDD-HHMMSS/`, with `split/`, `stock/` and their
`.sha256` lists). It checks the hashes, copies the files and writes
`proprietary-local/SHA256SUMS` and `SOURCE`.

```bash
./extract-local.sh                         # newest private/firmware-* above this folder
./extract-local.sh /path/to/private/firmware-20261101-160046
```

Run it in every checkout you build from (for example
`los18/vendor/nokia/bandit`): the build container only sees the source tree.

| From the phone (`stock/Windows/system32`, `split/`) | Installed as |
|---|---|
| `qcadsp8974.mbn` → `adsp.mdt/.bNN` | `/vendor/firmware/adsp.*` |
| `qcdsp28974.mbn` → `modem.mdt/.bNN`, `qcdsp1v28974.mbn` → `mba.b00` + `mba.mdt` (headers) | `/vendor/firmware/modem.*`, `mba.mdt`, `mba.b00` |
| `qcwcnss8974.mbn` → `wcnss.mdt/.bNN` | `/vendor/firmware/wcnss.*` |
| `qcvss8974.mbn` → `venus.mdt/.bNN` | `/vendor/firmware/venus.*` |
| `qcwlan8974cfg.dat` (same format as `WCNSS_cfg.dat`) | `/vendor/firmware/wlan/prima/WCNSS_cfg.dat` |
| `<Name>_cal_8974.acdb` | `/system/etc/acdbdata/MTP/MTP_<Name>_cal.acdb` |

The ACDB files are converted on the way (`tools/acdb-apptype.py`): Windows
Phone indexes the audio processing calibration by app type
`0x11134`-`0x1113F`, while the msm8974 `libacdbloader` asks for `0x11130`, so
with the files as they come from Windows no calibration and no ADM/ASM
topology ever reached the ADSP (`-8` in the log). The script renames
`DEFAULT_RX`/`DEFAULT_TX` to `0x11130` in the calibration tables and in the
app type → topology lists; nothing else changes.

`bandit-vendor.mk` lists whatever is present in `proprietary-local/` before
the generic files, so the 1520 files win. If the folder is missing the build
still works, without them (and without Venus firmware).

Not taken from the phone yet: the WCNSS NV (`WCNSS_qcom_wlan_nv.bin`, the
generic one from `msm8974-common` is used; the Windows registry has no
separate copy), MAC addresses, EFS/modem data. Per-device data is never
committed here.

## Camera (`proprietary/vendor/{bin,lib,firmware}`, committed)

Same files as the Lumia 930 vendor tree (the two phones share the camera
modules):

- the 2014 mm-camera2 stack of the OnePlus One (`mm-qcamera-daemon`, the
  `libmmcamera2_*` modules, C2D/CPP/JPEG libraries, `cpp_firmware_v1_2_0.fw`,
  the DW9714 AF tuning libraries), from TheMuppets' `proprietary_vendor_oneplus`
  (bacon, lineage-18.1); only `libmmcamera2_sensor_modules.so` is changed, with
  its sensor list renamed to `karma` (rear) and `skyphd` (front);
- `libchromatix_karma_*.so` and `libchromatix_skyphd_*.so`: the rear and front
  module tuning (colour matrices, white balance references, colour shading).
  On the rear one noise filter, sharpness and tone curves follow the original
  camera data of the module; the two `*_bin10us.so` are the binning files with
  the exposure table scaled for the 10 us sensor lines;
- `libactuator_dw9714_*.so`: focus tuning, with the rest position of the lens
  at infinity for this module (step 369 instead of 404/420);
- `lumia-ois-104541NN.bin`: firmware, init and mode blocks of the rear focus /
  OIS controller for each Karma module revision; the kernel loads the one of
  the module it reads.

## Generic MSM8974 blobs

Adreno, QMI/RIL, location and the other common blobs come from TheMuppets
(`proprietary_vendor_oppo`, `msm8974-common`, lineage-18.1), included by
`bandit-vendor.mk`. The OnePlus One Venus firmware it carries is filtered
out.

## Credits

- [TheMuppets](https://github.com/TheMuppets) — `proprietary_vendor_oppo`
  (generic MSM8974 blobs) and `proprietary_vendor_oneplus` (bacon camera stack).
- OnePlus and OPPO — the OnePlus One / Find 7 camera stack.
- [LineageOS](https://github.com/LineageOS) — `android_device_oppo_msm8974-common`
  (layout of the blob lists, Wi-Fi/audio configuration).
- [KorelisLabs/lumia-1520-mainline](https://github.com/KorelisLabs/lumia-1520-mainline)
  (HEAD `04f8972`) — list of the 1520 firmware images and `tools/pil-split.py`,
  used by the kit to split them into `.mdt`/`.bNN`.
- [WPinternals](https://github.com/ReneLergner/WPinternals) — mass storage
  access used to extract the files from the phone.
