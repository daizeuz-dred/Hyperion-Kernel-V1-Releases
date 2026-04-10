
![hyperion](https://github.com/user-attachments/assets/5ad0ee6e-c817-4db6-b880-3445482aa5a7)

## **Hyperion Kernel v1.0 : "The Silent Peak"**

**Release Date:** April 11, 2026

**Target Device:** Realme 8i / Narzo 50 (spaced)

**Developer:** DΞΞZNUTZ | @daizeuz-dred

**Credits:** Based on source by @HELLINFIX

### **🎮 GPU & Gaming Power**
* **GPU Scaling Fix:** Implemented logic in `ged: ski` to correctly handle GPU frequency scaling in Hz from the PowerHAL.
* **Boost Level Control:** Fixed GPU boost level nodes and corrected permissions in `drivers: ged` to ensure performance modes trigger correctly.
* **Ged HAL Stability:** Resolved compilation errors in `ged_hal.c` related to `kernfs_node` for a stable build environment.

### **🚀 Performance & Smoothness**
* **Log Spam Suppression:** Silenced massive kernel log overhead by disabling `SCP_sensorHub` "cannot find cmd" and `oplus_charger` BCC log spam.
* **Aggressive Thermal Profile:** Implemented a custom thermal profile and aggressive fast-charging logic in `drivers: power` to maintain peak speeds longer.
* **Thermal Overrides:** Hardcoded high-performance thermal trip points (48°C - 53°C) in `oplus_charger` to prevent aggressive throttling.
* **RAM Optimization:** Switched default zRAM compressor to **ZSTD** and configured for 70% zRAM allocation for improved multitasking.
* **Debug Stripping:** Disabled heavyweight kernel debug features (`CONFIG_SLUB_DEBUG`, `CONFIG_PAGE_POISONING`) to reduce CPU overhead.

### **🔋 Battery & Standby**
* **IRQ 295 Resolution:** Explicitly disabled `vibr_oc` in the device tree (`mt6781.dts`) to resolve a critical IRQ conflict that prevented deep sleep.
* **Vibrator Driver Fix:** Addressed the `genirq: Flags mismatch` error in the MediaTek vibrator driver for better standby efficiency.

### **🛡️ Security & Root**
* **KernelSU v3 Legacy (RKSU) :** Fully integrated Restricted KernelSU support for root stealth.
* **Filesystem Hooks:** Implemented mandatory hooks in `fs/` and `input.c` for secure and stable root operation.

### **🛠️ Technical Improvements**
* **Build Branding:** Updated the `update-binary` banner text for a custom Hyperion branding experience.

---
**Note:** This build is designed for users seeking maximum performance without sacrificing standby battery life. Flash via compatible recovery.
