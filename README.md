# AMD SFH Renoir 2-in-1 Tablet Fix & Auto-Rotation

> Working AMD Sensor Fusion Hub (`amd_sfh`) driver patches and hardware gravity auto-rotation for AMD Ryzen 4000 (Renoir) 2-in-1 convertible laptops on Linux (tested on Dell Inspiron 7405 2-in-1 + Hyprland / Wayland).

---

##  The Problem

For years, Linux users on AMD Ryzen 4000 Renoir 2-in-1 laptops (Dell Inspiron 7405 2-in-1, HP Envy x360, Lenovo Yoga 6) found that tablet mode and screen auto-rotation were completely non-functional. 

Upstream Linux kernels suffered from multiple compounded bugs:
1. **Memory Corruption & Kernel Panics:** Renoir MP2 uses a 32-bit DMA engine. Upstream drivers requested `DMA_BIT_MASK(64)`, causing DMA buffer allocations above 4GB. The hardware truncated addresses to 32 bits, overwriting random user/process memory and triggering `MCE: hardware memory corruption` faults.
2. **Firmware Timeout:** `intr_disable` defaulted to `true`, preventing Renoir MP2 firmware from acknowledging commands.
3. **Dropped Motion Reports:** In `amd_sfh_client.c`, `cli_data->report_type` was uninitialized, which misrouted 15-byte feature reports into the input report handler. The kernel HID subsystem rejected every report with `-EINVAL` (`Event data for report 1 was too short (15 vs 14)`), freezing accelerometer readings.

This repository provides:
- **A fully patched, DKMS-managed `amd_sfh` kernel driver** resolving all 3 upstream bugs.
- **A Wayland / Hyprland auto-rotation daemon (`auto_rotate.py`)** with real-time screen rotation, 1:1 touch coordinate mapping (`output = "eDP-1"`), and stylus transformation.
- **A systemd user service** ensuring persistence across reboots.

---

##  Tested Hardware
- **Device:** Dell Inspiron 7405 2-in-1 (AMD Ryzen 7 4700U Renoir)
- **OS:** Arch Linux (Kernel 7.2.x / 6.x)
- **Compositor:** Hyprland (0.56.x with Lua configuration)
- **Sensors Detected:** Accelerometer (`accel_3d`), Gyroscope (`gyro_3d`), Magnetometer (`magn_3d`), Operating-Mode (`op_idx`)

*Should also work on HP Envy x360 (Renoir) and Lenovo Yoga 6 (Renoir) convertible laptops.*

---

##  Quick Install (1-Line Setup)

Clone the repository and run the installer:

```bash
git clone https://github.com/WhiteDoor6767/amd-sfh-renoir-fix.git
cd amd-sfh-renoir-fix
chmod +x install.sh
./install.sh
```

The script will:
1. Register and build the patched `amd_sfh` driver via DKMS (automatically survives future kernel updates).
2. Load the driver.
3. Install the auto-rotate daemon to `~/.config/hypr/scripts/auto_rotate.py`.
4. Enable and start `auto-rotate.service` in your user systemd session.

---

##  Hyprland Integration

If using Hyprland with Lua (`hyprland.lua`), ensure `~/.config/hypr/custom/execs.lua` starts the service:

```lua
hl.on("hyprland.start", function ()
    hl.exec_cmd("systemctl --user start auto-rotate.service")
end)
```

The daemon writes directly to `~/.config/hypr/monitors.lua` and applies synchronous touch matrix updates via:
```lua
hl.config({
    input = {
        touchdevice = { transform = <val>, output = "eDP-1" },
        tablet = { transform = <val>, output = "eDP-1" }
    }
})
```

---

##  Verification

1. **Verify DKMS status:**
   ```bash
   dkms status amd_sfh
   # Output: amd_sfh/1.0, <kernel-version>, x86_64: installed
   ```

2. **Watch live gravitational sensor readings:**
   ```bash
   watch -n 0.2 "cat /sys/bus/iio/devices/iio:device*/in_accel_*_raw"
   ```
   *(Rotate or tilt the laptop — the numbers dynamically update!)*

3. **Monitor rotation logs:**
   ```bash
   journalctl --user -u auto-rotate -f
   ```

---

##  Upstream Kernel Submission

The clean `v2` patch series (rebased on `hid.git#for-next`, as the `node_type` HID report routing fix is already queued in `for-7.4/amd_sfh`) is archived in `patches/`:
- `[PATCH v2 0/2] HID: amd_sfh: Fix MP2 DMA mask and add Dell Inspiron 7405 quirk`
- `[PATCH v2 1/2] HID: amd_sfh: Limit DMA mask to 32 bits on pre-SFH1.1 MP2`
- `[PATCH v2 2/2] HID: amd_sfh: Add DMI quirk for Dell Inspiron 7405 2-in-1`

Archived on [lore.kernel.org/linux-input](https://lore.kernel.org/linux-input/?q=gururajnaik166%40gmail.com).

---

## 📄 License
GPL-2.0 (matching the Linux Kernel).
