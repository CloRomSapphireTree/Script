# HÆ°á»›ng dáº«n Clone Tree & Sign Key â€” Neoteric-OS (CLO / Android 17) cho Xiaomi Sapphire

TÃ i liá»‡u nÃ y tá»•ng há»£p Ä‘áº§y Ä‘á»§ cÃ¡c lá»‡nh chuáº©n Ä‘á»ƒ sync/clone tree tá»« `CloRomSapphireTree` (nhÃ¡nh `17`), cáº¥u hÃ¬nh signing keys vÃ  build ROM **Neoteric-OS (`cnb` / Android 17)** cho **Xiaomi Redmi Note 13 4G (`sapphire` / `sapphiren`)**.

---

## 1. Sync source Neoteric-OS

```bash
mkdir -p neo && cd neo
repo init -u https://github.com/Neoteric-OS/android_manifest -b cnb
repo sync -c --force-sync --optimized-fetch --no-tags --no-clone-bundle --prune -j$(nproc --all)
```

---

## 2. Clone Device Trees, Vendor & Dependencies

Cháº¡y tá»« thÆ° má»¥c gá»‘c source ROM (`~/neo`):

```bash
# ==========================================
# Clone Device Trees for Sapphire (CLO / 17)
# ==========================================
echo "Cloning Device Trees for Sapphire..."

rm -rf device/xiaomi/sapphire-kernel
git clone -b 17 https://github.com/CloRomSapphireTree/device_xiaomi_sapphire-kernel device/xiaomi/sapphire-kernel

rm -rf device/xiaomi/sepolicy
git clone -b 17 https://github.com/WibuRachSapphireTree/device_xiaomi_sepolicy device/xiaomi/sepolicy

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

## 3. Clone HALs & SEPolicy cho SM6225 (CLO)

> [!IMPORTANT]
> **KHÃ”NG clone `hardware/qcom-caf/common`** trÃªn Neoteric-OS / ROM base CLO (vÃ¬ CLO Ä‘Ã£ dÃ¹ng `device/qcom/common`). Thay vÃ o Ä‘Ã³ chá»‰ cáº§n táº¡o 3 symlink `os_pickup` á»Ÿ cuá»‘i Ä‘oáº¡n lá»‡nh bÃªn dÆ°á»›i.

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

# Báº¯t buá»™c: táº¡o symlink os_pickup cá»§a CLO cho hardware/qcom-caf/sm6225
ln -sf ../../../device/qcom/common/os_pickup.bp hardware/qcom-caf/sm6225/Android.bp
ln -sf ../../../device/qcom/common/os_pickup.mk hardware/qcom-caf/sm6225/Android.mk
ln -sf ../../../../device/qcom/common/os_pickup_audio-ar.mk hardware/qcom-caf/sm6225/audio/Android.mk

echo "============================"
echo "HALs cloned successfully"
echo "============================"
```

---

## 4. CÃ¡ch Sign Key (chá»n 1 trong 2 cÃ¡ch)

> [!WARNING]
> Chá»‰ dÃ¹ng **1 trong 2 cÃ¡ch** bÃªn dÆ°á»›i (khÃ´ng Ä‘á»ƒ Ä‘á»“ng thá»i cáº£ `certs/releasekey.*` vÃ  `vendor/lineage-priv/keys/keys.mk` Ä‘á»ƒ trÃ¡nh ghi Ä‘Ã¨ láº«n nhau).

### CÃ¡ch 1: DÃ¹ng bá»™ `priv-keys` cÃ³ sáºµn (KhuyÃªn dÃ¹ng â€” kÃ½ luÃ´n cáº£ APEX overrides)

File `device/xiaomi/sapphire/sapphire.mk` Ä‘Ã£ cÃ³ sáºµn `-include vendor/lineage-priv/keys/keys.mk`, nÃªn chá»‰ cáº§n giáº£i nÃ©n vÃ o `vendor/`:

```bash
rm -rf /tmp/sapphire_keys vendor/lineage-priv certs
git clone https://github.com/Huy7684/Keys-for-unofficial-rom /tmp/sapphire_keys
unzip -q /tmp/sapphire_keys/lineage-priv.zip -d vendor/
rm -rf /tmp/sapphire_keys

# Kiá»ƒm tra Ä‘Ã£ cÃ³ Ä‘á»§ key chÆ°a
ls -la vendor/lineage-priv/keys/keys.mk vendor/lineage-priv/keys/releasekey.*
```

### CÃ¡ch 2: Tá»± táº¡o key má»›i theo chuáº©n Neoteric-OS (`certs/`)

Neoteric-OS cÃ³ sáºµn hÃ m `genkeys` trong `vendor/neoteric/build/envsetup.sh`. Khi cÃ³ `certs/releasekey.*`, `vendor/neoteric/target/product/neoteric-target.mk` sáº½ tá»± Ä‘á»™ng include `vendor/neoteric/target/product/sign.mk`:

```bash
rm -rf vendor/lineage-priv certs
source build/envsetup.sh
genkeys
```

Hoáº·c táº¡o thá»§ cÃ´ng khÃ´ng cáº§n há»i tÆ°Æ¡ng tÃ¡c (Ä‘áº·t subject theo Ã½ mÃ y):

```bash
rm -rf vendor/lineage-priv certs
mkdir -p certs
SUBJECT="/C=VN/ST=HCM/L=HCM/O=Sapphire/OU=Sapphire/CN=Sapphire/emailAddress=huyplus7684@gmail.com"
for key in releasekey devkey platform shared media networkstack nfc testkey sdk_sandbox bluetooth; do
    ./development/tools/make_key "certs/$key" "$SUBJECT" <<< ""
done
```

---

## 5. Build ROM

```bash
source build/envsetup.sh

# Chá»n 1 trong 3 biáº¿n thá»ƒ:
# - eng       : láº§n Ä‘áº§u bring-up, cÃ³ sáºµn adb root + debug dá»… báº¯t logcat
# - userdebug : dÃ¹ng háº±ng ngÃ y / test á»•n Ä‘á»‹nh
# - user      : báº£n phÃ¡t hÃ nh cuá»‘i
lunch sapphire-cp2a-eng
# lunch sapphire-cp2a-userdebug
# lunch sapphire-cp2a-user

# Build OTA zip (Neoteric-OS_sapphire-*.zip)
m bacon
```

File ROM sau khi build xong sáº½ náº±m táº¡i:
```
out/target/product/sapphire/Neoteric-OS_sapphire-5.0-*.zip
```

