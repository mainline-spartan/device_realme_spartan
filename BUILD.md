# realme GT Neo 3T (RMX3371) – LineageOS 24.0 on the ACK android18-7.3 kernel

## Where everything lives

| What | Repository | Branch |
|---|---|---|
| Kernel source | github.com/mainline-spartan/Kernel_sm8250_ack | `spartan` |
| Device tree (this repo) | mainline-spartan/device_realme_spartan | `spartan` |
| Vendor tree | mainline-spartan/vendor_realme_spartan | `lineage-24.0-mainline` |
| Forked upstream repos (our changes on top) | mainline-spartan/<upstream name> | `lineage-24.0-rmx3371`; `spartan` for hardware/mainline/common and hardware/mainline/mm-radio |

The kernel is prebuilt into `prebuilt/` of this tree, so the ROM build does not need the
kernel source.

Forked upstream repos, with what we changed:

| Path | Upstream | Our change |
|---|---|---|
| device/mainline/qcom-common | LineageOS/android_device_mainline_qcom-common | SM8250 SoC support (soc/sm8250) |
| hardware/mainline/common | LineageOS/android_hardware_mainline_common | audio HAL: hostless voice for calls |
| hardware/mainline/qcom | LineageOS/android_hardware_mainline_qcom | hexagonrpc, libssc sensor backend |
| hardware/linaro/libpm | LineageOS/android_hardware_linaro_libpm | thermal HAL |
| external/mainline-hw-deps/libssc | me-cafebabe-aosp-mainline/android_external_libssc | sensor fix |
| external/mainline-hw-deps/ModemManager | me-cafebabe-aosp-mainline/android_external_ModemManager | QMI/QRTR fixes for the SDX55M |
| hardware/mainline/mm-radio | me-cafebabe-aosp-mainline/android_hardware_mainline_mm-radio | calls, SMS, SIM (UIM) |

Every other repository is plain LineageOS. Fixes that are useful to everyone should go
upstream (LineageOS Gerrit, the cafebabe GitHub org); once merged, point the manifest back
at upstream and drop the fork.

## Required platform patches

On kernels from 7.2 on, ClatCoordinator in packages/modules/Connectivity aborts
system_server (a crash loop) when a BPF pin has a different SELinux context. LineageOS
change 494663 by Yumi Yukimura (review.lineageos.org, not merged in lineage-24.0 yet)
logs the mismatch instead.

The hardware video HAL, external/v4l2_codec2, needs fixes for the video codec of this SoC
(venus): nine patches by zenzer0s (github.com/mainline-kona), seven by bibindasb
(github.com/AOSPA-for-realme-GT-Neo-3T) and one of ours, which lets it find the codec behind the
14 video nodes of the camera driver.

The display composer, external/drm_hwcomposer-upstream, gets two patches, by Nicholas Lim and bibindasb,
not in lineage-24.0 yet: without them, video and the interface on top of it cannot share the
display planes, and the GPU has to combine them.

Apply all of them after every sync, until the ROM carries them:

```bash
git -C packages/modules/Connectivity am \
  "$PWD"/device/realme/spartan_mainline/patches/packages/modules/Connectivity/*.patch
git -C external/v4l2_codec2 am \
  "$PWD"/device/realme/spartan_mainline/patches/external/v4l2_codec2/*.patch
git -C external/drm_hwcomposer-upstream am \
  "$PWD"/device/realme/spartan_mainline/patches/external/drm_hwcomposer-upstream/*.patch
```

These are the only changes the device needs outside its own and forked repositories.

## Build

You need a 64-bit Linux machine, about 400 GB of free SSD space and 64 GB of RAM (32 GB with a
large swap file may do). Install the packages listed in any LineageOS build guide
(wiki.lineageos.org), `repo` and `git-lfs`, and set your git name and email.

First sync:

```bash
git lfs install
mkdir lineage && cd lineage
repo init -u https://github.com/LineageOS/android.git -b lineage-24.0 --git-lfs
mkdir -p .repo/local_manifests
curl -fL -o .repo/local_manifests/spartan_mainline.xml \
  https://raw.githubusercontent.com/mainline-spartan/device_realme_spartan/spartan/manifest/spartan_mainline.xml
repo sync -c -j8 --no-tags
```

After every sync, apply the platform patches (see above):

```bash
git -C packages/modules/Connectivity am \
  "$PWD"/device/realme/spartan_mainline/patches/packages/modules/Connectivity/*.patch
git -C external/v4l2_codec2 am \
  "$PWD"/device/realme/spartan_mainline/patches/external/v4l2_codec2/*.patch
git -C external/drm_hwcomposer-upstream am \
  "$PWD"/device/realme/spartan_mainline/patches/external/drm_hwcomposer-upstream/*.patch
```

Build:

```bash
source build/envsetup.sh
lunch lineage_spartan_mainline-cp2a-userdebug
mka bacon
```

`cp2a` is the release name in `vendor/lineage/vars/aosp_target_release`; use the new one if
LineageOS changes it. Results in `out/target/product/spartan_mainline/`: `lineage-24.0-*.zip`,
`boot.img`, `recovery.img`, `dtbo.img` and `vbmeta.img`.

Later builds: check for local changes (below), `repo sync`, apply the patches, build again.

## Install

**This erases the phone, and /data is not encrypted on this ROM.** Anyone who gets hold of the
phone can read what is on it. You need an unlocked bootloader, a backup, and the stock
firmware package to go back. Never erase or flash persist, modemst1/2, fsg or the mdm
partitions: they hold the IMEI and the calibration.

The modem, DSP and other firmware come from the stock ROM, in the same slot as the system. The
zip installs to the slot that is not active, so both slots need the stock firmware.

1. Reboot to the bootloader and flash the images the recovery needs. `dtbo.img` has to be ours:
   the stock overlays do not fit the mainline device tree.

   ```bash
   adb reboot bootloader
   cd out/target/product/spartan_mainline
   for slot in a b; do
     fastboot flash dtbo_$slot dtbo.img
     fastboot flash vbmeta_$slot vbmeta.img
     fastboot flash recovery_$slot recovery.img
   done
   fastboot reboot recovery
   ```

   The stock ROM no longer boots after this. Go on, or flash the stock firmware.

2. In the recovery: Factory reset, Format data.
3. Apply update, Apply from ADB, then on the computer:

   ```bash
   adb sideload lineage-24.0-*.zip
   ```

4. Reboot system now. Then check:

   ```bash
   adb shell uname -r        # 7.3.2-El-Diablo
   adb shell getenforce      # Enforcing
   ```

To update, sideload the new zip without formatting data. The zip does not contain the
recovery; flash `recovery.img` again when it changed.

To test a boot image without flashing it: `fastboot boot boot.img`. It has to come from the
same build as the installed ROM.

If the phone does not boot, start the recovery, run `adb root` and save the log of the failed
boot: `adb pull /sys/fs/pstore`.

## Rebuild the kernel (optional)

Only needed after changing the kernel source. The compiler is clang-r596125 from
android.googlesource.com/platform/prebuilts/clang/host/linux-x86.

```bash
git clone --depth 1 -b spartan-ksu https://github.com/mainline-spartan/Kernel_sm8250_ack kernel
cd kernel
export PATH=/path/to/clang-r596125/bin:$PATH
MAKE="make -j$(nproc) O=out ARCH=arm64 LLVM=1 LLVM_IAS=1 LOCALVERSION="
$MAKE rmx3371_defconfig
$MAKE DTC_FLAGS=-@ Image modules qcom/sm8250-realme-rmx3371.dtb
```

The kernel name (`-El-Diablo`) comes from `CONFIG_LOCALVERSION` in the defconfig; the empty
`LOCALVERSION=` only keeps a "+" from being added after it. Then replace the prebuilt files. The
image and the modules always go together:

```bash
P=/path/to/lineage/device/realme/spartan_mainline/prebuilt
cp out/arch/arm64/boot/Image $P/Image
cp out/arch/arm64/boot/dts/qcom/sm8250-realme-rmx3371.dtb $P/dtb/
cp out/.config $P/kernel.config
for m in $P/modules/*.ko; do
  llvm-strip --strip-debug -o $m $(find out -name $(basename $m))
  out/scripts/sign-file sha256 out/certs/signing_key.pem out/certs/signing_key.x509 $m
done
```

## SELinux

The ROM boots enforcing, and denials are logged. Collect them after using everything once
(calls, data, fingerprint, camera, sensors, audio, Bluetooth, Wi-Fi):

```bash
adb root
adb shell getenforce
adb shell dmesg | grep "avc: " > denials.txt
adb logcat -b all -d | grep "avc: " >> denials.txt
```

If a denial stops the phone from booting or breaks something, go back to permissive for
debugging: add `androidboot.selinux=permissive \` to `BOARD_KERNEL_CMDLINE` in `BoardConfig.mk`,
run `m bootimage` and flash only the new boot image. This works on userdebug and eng builds;
a user build ignores the option. Do not set `TARGET_INITIAL_BRINGUP`: it turns permissive on
as well.

## Before every repo sync: find local changes

`repo sync` can drop uncommitted work. From the top of the checkout:

```bash
device/realme/spartan_mainline/tools/rom-changes.sh               # list
device/realme/spartan_mainline/tools/rom-changes.sh --save ~/rc   # list and save patches
```

`OURS` means one of our repositories (manifest remote `rmx`): commit there and push.
`ROM/UPSTREAM` means a change to plain LineageOS: it does not belong there. Move it into
the device or vendor tree (overlay, sepolicy, props, our own HAL), fork it, or send it
upstream.

## Updating a fork from upstream

```bash
cd hardware/mainline/qcom                      # any forked path
git fetch https://github.com/LineageOS/android_hardware_mainline_qcom lineage-24.0
git merge FETCH_HEAD                           # our commits stay on top
git push rmx HEAD:lineage-24.0-rmx3371         # HEAD:spartan for common and mm-radio
```
