# Sony Ericsson Xperia Arc S (LT18i / anzu) – LineageOS 14.1

## Device
- **Model:** Sony Ericsson Xperia Arc S (LT18i)
- **Codename:** anzu
- **ROM:** LineageOS 14.1 (Android 7.1.1 Nougat) – Unofficial LegacyXperia build

## Download
- **Signed ROM ZIP:** [Download here](https://easyupload.io/d/g4DC8#DOj20ILGiK)
- Note: The ROM ZIP is **already signed** (with test-keys) and ready for flashing.
- If you re-download the original ZIP from LegacyXperia, it will **not** be signed and will fail signature verification in CM Recovery (Error 21). You must sign it yourself with `signapk.jar` and the testkeys.

## Prerequisites
- **Unlocked Bootloader** – required. You need an unlock code from Sony.
  - Check status: dial `*#*#7378423#*#*` → Service info → Configuration → Rooting Status.
  - If it says `Bootloader unlock allowed: Yes`, you can request the unlock key from Sony.
  - **Important:** The IMEI has 15 digits, but Sony's unlock page only accepts **14 digits** – leave out the last digit.
  - Unlock command (Fastboot): `fastboot.exe -i 0x0fce oem unlock 0xKEY` (replace KEY with your code).
- **SD Card** – mandatory for installation. Must have a **FAT32 partition** (Class 10 recommended).
- **Drivers** – Windows Fastboot drivers installed (e.g. from Flashtool).

## Installation Steps
1. Extract `boot.img` from the ROM ZIP.
2. Put the phone in **Fastboot mode**: turn off, hold **Menu button** + connect USB (blue LED).
3. Flash the kernel:fastboot flash boot boot.img
fastboot reboot4. During reboot, press **Volume Down** repeatedly until the recovery appears.
5. In recovery, **wipe/format** `system`, `data`, `cache`.
6. Enable **ADB Sideload** (Apply update → Apply from ADB).
7. On the PC:adb sideload lineage-14.1-20170514-UNOFFICIAL-LegacyXperia-anzu.zip8. **First boot takes 15–25 minutes** – do not turn off the device.

8. **First boot takes 15–25 minutes** – do not turn off the device.

## Important: Re-flashing after Power-Off
- **If the device is turned off (or the battery is removed), it may fail to boot again and will require a fresh flash.**
- In that case, simply repeat the installation steps: flash `boot.img` via Fastboot, boot into recovery, wipe, and sideload the signed ROM ZIP again.
- Keep the signed ROM ZIP and `boot.img` available on your PC at all times.

## Notes
- The **boot.img** from the ROM ZIP contains the recovery (TWRP/CM Recovery). Fastboot is never overwritten, so you can always recover from a failed flash.
- If the ZIP is not signed and you get **Error 21 / Signature verification failed**, sign it yourself with `signapk.jar` + `testkey.x509.pem` + `testkey.pk8`.
