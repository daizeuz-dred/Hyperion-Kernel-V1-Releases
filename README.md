
![hyperion](https://github.com/user-attachments/assets/5ad0ee6e-c817-4db6-b880-3445482aa5a7)

## **Hyperion Kernel v1.0 : "The Silent Peak"**

**Release Date:** April 11, 2026

**Target Device:** Realme 8i / Narzo 50 (spaced)

**Developer:** DΞΞZNUTZ | @daizeuz-dred

**Credits:** Based on source by @HELLINFIX

---

### **🎮 GPU & Gaming Power**
* **GPU Scaling Fix:** Implemented logic in `ged: ski` to correctly handle GPU frequency scaling in Hz from the PowerHAL.
* **Boost Level Control:** Fixed GPU boost level nodes and corrected permissions in `drivers: ged` to ensure performance modes trigger correctly.
* **Ged HAL Stability:** Resolved compilation errors in `ged_hal.c` related to `kernfs_node` for a stable build environment.

### **🚀 Performance & Smoothness**
* **Advanced CPU Boosting:** Integrated an optimized CPU boost driver for improved touch-response and significantly faster app opening times.
* **Smart Workqueue Offloading:** Implemented logic to offload unbound system tasks from performance cores to efficiency cores, reducing UI micro-stutters.
* **Low-Latency Scheduling:** Reduced scheduling latency and jitter through optimized process management.
* **Log Spam Suppression:** Silenced massive kernel log overhead by disabling `SCP_sensorHub` and `oplus_charger` BCC log spam.
* **Aggressive Thermal Profile:** Implemented a custom thermal profile and fast-charging logic to maintain peak speeds longer during heavy sessions.
* **Thermal Overrides:** Hardcoded high-performance thermal trip points (**48°C - 53°C**) in `oplus_charger` to prevent aggressive throttling.
* **RAM Optimization:** Switched default zRAM compressor to **ZSTD** with **70%** allocation for superior multitasking.
* **Debug Stripping:** Disabled `CONFIG_SLUB_DEBUG` and `CONFIG_PAGE_POISONING` to reduce CPU overhead and improve memory speed.

### **🔋 Battery & Standby**
* **IRQ 295 Resolution:** Explicitly disabled `vibr_oc` in the device tree (`mt6781.dts`) to resolve a critical IRQ conflict that prevented deep sleep.
* **Vibrator Driver Fix:** Addressed the `genirq: Flags mismatch` error in the MediaTek vibrator driver for better standby efficiency.

### **🛡️ Security & Root**
* **KernelSU v3 Legacy (RKSU):** Fully integrated Restricted KernelSU support for advanced root stealth and security.
* **Filesystem Hooks:** Implemented mandatory hooks in `fs/` and `input.c` for secure and stable root operation.

### **🛠️ Technical Improvements**
* **Precise Cluster Mapping:** Hardcoded bitmasks for **LITTLE (63)** and **Big (192)** cores in `arch/arm64/Kconfig` to ensure the scheduler perfectly respects the Helio G96 architecture.
* **Topology Optimizations:** Integrated cluster definitions and `cpu_lp_mask` logic to optimize core allocation for background processes.

---

**Note:** Flash via compatible recovery.
