# Neoteric-OS (CLO / Android 17) Build Guide for Xiaomi Sapphire

Complete guide for syncing Neoteric-OS (`cnb` / Android 17), cloning the CLO-ported Sapphire trees and SM6225 HALs from `CloRomSapphireTree`, configuring signing keys, and building for **Xiaomi Redmi Note 13 4G (`sapphire` / `sapphiren`)**.

---

## 1. Sync Neoteric-OS Source

```bash
mkdir -p neo && cd neo
repo init -u https://github.com/Neoteric-OS/android_manifest -b cnb
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)
```

---

## 2. Clone Device Trees, Kernel, Vendor & Dependencies

Run from the root of the ROM source tree (`~/neo`):

```bash
# ==========================================
# Clone Device Trees for Sapphire (CLO / 17)
# ==========================================
echo "Cloning Device Trees for Sapphire..."

rm -rf device/xiaomi/sapphire-kernel
git clone -b 17 https://github.com/CloRomSapphireTree/device_xiaomi_sapphire-kernel device/xiaomi/sapphire-kernel

rm -rf device/xiaomi/sepolicy
git clone -b 17 https://github.com/CloRomSapphireTree/device_xiaomi_sepolicy device/xiaomi/sepolicy

rm -rf device/xiaomi/sapphire
git clone -b 17 https://github.com/CloRomSapphireTree/device_xiaomi_sapphire device/xiaomi/sapphire

rm -rf vendor/xiaomi/sapphire
git clone -b 17 https://github.com/CloRomSapphireTree/vendor_xiaomi_sapphire vendor/xiaomi/sapphire

rm -rf hardware/xiaomi
git clone -b lineage-24.0 https://github.com/LineageOS/android_hardware_xiaomi hardware/xiaomi

rm -rf hardware/dolby
git clone -b 16 https://github.com/WibuRachSapphireTree/hardware_dolby hardware/dolby

rm -rf packages/apps/EuiccPolicy
git clone -b lineage-24.0 https://github.com/LineageOS/android_packages_apps_EuiccPolicy packages/apps/EuiccPolicy

echo "============================"
echo "Device Trees cloned successfully"
echo "============================"
```

---

## 3. Clone HALs & SEPolicy for SM6225 (CLO)

> [!IMPORTANT]
> **Do NOT clone `hardware/qcom-caf/common`** on Neoteric-OS / CLO-based ROMs (CLO uses `device/qcom/common` instead). Create the 3 CLO `os_pickup` symlinks below so Soong and Make pick up `hardware/qcom-caf/sm6225`.

```bash
# ==========================================
# Clone HALs & SEPolicy for SM6225 (CLO)
# ==========================================
echo "Cloning HALs for SM6225..."

mkdir -p hardware/qcom-caf/sm6225/audio

rm -rf hardware/qcom-caf/sm6225/audio/agm
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/vendor_qcom_opensource_agm.git hardware/qcom-caf/sm6225/audio/agm

rm -rf hardware/qcom-caf/sm6225/audio/pal
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/vendor_qcom_opensource_arpal-lx.git hardware/qcom-caf/sm6225/audio/pal

rm -rf hardware/qcom-caf/sm6225/audio/primary-hal
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_audio.git hardware/qcom-caf/sm6225/audio/primary-hal

rm -rf hardware/qcom-caf/sm6225/data-ipa-cfg-mgr
git clone -b 17 https://github.com/CloRomSapphireTree/vendor_qcom_opensource_data-ipa-cfg-mgr.git hardware/qcom-caf/sm6225/data-ipa-cfg-mgr

rm -rf hardware/qcom-caf/sm6225/dataipa
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/vendor_qcom_opensource_dataipa.git hardware/qcom-caf/sm6225/dataipa

rm -rf hardware/qcom-caf/sm6225/display
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_display.git hardware/qcom-caf/sm6225/display

rm -rf hardware/qcom-caf/sm6225/media
git clone --depth 1 -b lineage-24.0-caf-sm6225 https://github.com/sapphire-sm6225/hardware_qcom_media.git hardware/qcom-caf/sm6225/media

rm -rf device/qcom/sepolicy_vndr/sm6225
git clone -b 17 https://github.com/CloRomSapphireTree/device_qcom_sepolicy_vndr.git device/qcom/sepolicy_vndr/sm6225

# Required: CLO os_pickup symlinks for hardware/qcom-caf/sm6225
ln -sf ../../../device/qcom/common/os_pickup.bp hardware/qcom-caf/sm6225/Android.bp
ln -sf ../../../device/qcom/common/os_pickup.mk hardware/qcom-caf/sm6225/Android.mk
ln -sf ../../../../device/qcom/common/os_pickup_audio-ar.mk hardware/qcom-caf/sm6225/audio/Android.mk

echo "============================"
echo "HALs cloned successfully"
echo "============================"
```

---

## 4. Setup Signing Keys (Choose ONE Method)

> [!IMPORTANT]
> On Neoteric-OS, `build/make/core/config.mk` checks `filter certs/%,$(DEFAULT_SYSTEM_DEV_CERTIFICATE)` to set `BUILD_KEYS := release-keys`.
> If keys are placed in `vendor/lineage-priv/keys/` instead of `certs/`, AOSP sets `ro.*.build.tags=dev-keys` even on `user` builds.
> **Always put your signing keys in `certs/`** (and remove `vendor/lineage-priv/` to avoid conflicts).

### Option A: Clone Your Full Keys Bundle into `certs/` (Recommended — 1 Command, `release-keys` + APEX Overrides)

Clone the `certs` branch of `Keys-for-unofficial-rom` directly into `certs/` at the root of the ROM source tree. It includes all core keys, APEX certificate overrides, `Android.bp`, and `keys.mk` configured for `certs/releasekey`. `device/xiaomi/sapphire/sapphire.mk` automatically includes `-include certs/keys.mk`, and Neoteric-OS tags the build as **`release-keys`**:

```bash
rm -rf vendor/lineage-priv certs
git clone -b certs https://github.com/Huy7684/Keys-for-unofficial-rom certs

# Verify keys are installed in certs/
ls -la certs/keys.mk certs/releasekey.* certs/platform.*
```

### Option B: Generate Brand-New Keys with Neoteric-OS `genkeys` (`certs/`)

Neoteric-OS provides a built-in `genkeys` helper in `vendor/neoteric/build/envsetup.sh`. When `certs/releasekey.*` exists, `vendor/neoteric/target/product/neoteric-target.mk` automatically includes `vendor/neoteric/target/product/sign.mk` and tags the build as **`release-keys`**:

```bash
rm -rf vendor/lineage-priv certs
source build/envsetup.sh
genkeys
```

Or generate them non-interactively with a custom certificate subject:

```bash
rm -rf vendor/lineage-priv certs
mkdir -p certs
SUBJECT="/C=VN/ST=HCM/L=HCM/O=Sapphire/OU=Sapphire/CN=Sapphire/emailAddress=huyplus7684@gmail.com"
for key in releasekey devkey platform shared media networkstack nfc testkey sdk_sandbox bluetooth; do
    ./development/tools/make_key "certs/$key" "$SUBJECT" <<< ""
done
```

---

## 5. Build the ROM

```bash
source build/envsetup.sh

# Pick a build variant:
# - eng       : initial bring-up / debugging (root adb & full logging enabled)
# - userdebug : daily testing
# - user      : final release
lunch sapphire-cp2a-userdebug
# lunch sapphire-cp2a-user
# lunch sapphire-cp2a-eng

# Optional: verify release-keys before starting m bacon (should print certs/releasekey and release-keys)
for v in DEFAULT_SYSTEM_DEV_CERTIFICATE BUILD_KEYS BUILD_VERSION_TAGS; do
    echo "$v = $(get_build_var $v)"
done

# Build OTA package (Neoteric-OS_sapphire-*.zip)
m bacon
```

The output OTA package will be located at:
```
out/target/product/sapphire/Neoteric-OS_sapphire-5.0-*.zip
```
