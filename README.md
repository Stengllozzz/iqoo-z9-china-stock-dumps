[🇬🇧 English](README.md) | [🇷🇺 Русский](README.ru.md)

---

# iQOO Z9 (Chinese Version) - Stock Partition Dumps

Welcome! This repository contains clean, stock partition dumps from a Chinese variant of the **iQOO Z9**.

## 📥 Download
All files (boot, dtbo, vbmeta, uefi, and the split `super.img`) are available in the **Releases** section.

👉 **[CLICK HERE TO GO TO DOWNLOADS](../../releases/latest)**

> **Note for `super.img`:** Due to GitHub limits, the 10.5 GB `super.img` is compressed and split into multiple `.7z` volumes. Download **all** parts and extract only the `.001` file using 7-Zip.

## 📱 Device Information
* **Device Model:** vivo V2361A (PD2361)
* **Android Version:** 16 (SDK 36)
* **Firmware Version:** PD2361_A_16.2.12.2.W10.V000L1
* **Kernel Version:** 5.15.197-g9b8a3ba875bb-dirty
* **Security Patch:** 2026-08-01
* **Active Slot:** _a
* **Dump Method:** KernelSU (ksud 3.3.1) / root shell

## ⚠️ Important Notice
* **NOT** included: `userdata`, `persist`, and `modem` partitions. These contain personal data, unique IMEI, and MAC addresses, and are excluded for privacy and security reasons.
* **WARNING:** Do not flash these images onto a different model or firmware version. Use them at your own risk. The author is not responsible for bricked devices.

## 💬 Found an issue?
If you find any problems with the dumps or have questions, feel free to reach out:
* **Telegram:** [@Stengllozzz](https://t.me/Stengllozzz)
* **Discord:** `stengllozzz`
