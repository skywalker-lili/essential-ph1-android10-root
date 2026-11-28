# Essential PH-1 (`mata`) Android 10 (`QQ1A.200105.032`) Root Guide & Pitfall Reference

> [!NOTE]
> Tested guide for rooting the **Essential PH-1 (`mata`)** on its final stock **Android 10 (`QQ1A.200105.032`, 2020-02-05 security patch)** build, covering verified steps and hardware/protocol pitfalls. All local paths and device identifiers use generic placeholders (`<workdir>`, `<serial>`).
>
> Document date: 2026-11-28.
>
> 中文版见 [README.zh-CN.md](README.zh-CN.md)。

---

## 1. Seven Critical Pitfalls Before You Start

The Essential PH-1 has several legacy bootloader, USB host-controller, and A/B partition quirks that typical generic Magisk guides do not mention. Check every item below before flashing:

1. **AMD CPU Fastboot Hardware Deadlock (The #1 Culprit — Switch to an Intel Host First)**
   - **Symptom**: On AMD CPU hosts (such as AMD Ryzen systems, tested across both Windows 11 and Linux, and across `platform-tools` r25/r29/r34/v37), `fastboot flash` hangs on `Sending 'boot_a'` for **~54–55 seconds** and then fails with:
     `Sending 'boot_a' FAILED (remote: 'unknown command')`
   - **Root cause**: Modern `fastboot` sends `getvar:is-logical:boot_a` before `download`. The older PH-1 bootloader does not support dynamic partitions and responds with `FAILunknown command`, which causes **AMD xHCI USB host controllers to stall the phone's USB IN endpoint reply until timeout**.
   - **Verified comparison**: Switching to an **Intel CPU host** with the exact same `platform-tools 37.0.3-16887417` and Google WinUSB driver flashed a `48.7 MB` image in **`0.583s`** (`Sending 0.251s` + `Writing 0.267s`) and a `32.9 MB` image in **`0.675s`**.
   - **Recommendation**: If `Sending` stalls for tens of seconds, move directly to an Intel PC rather than swapping cables or reinstalling Windows on AMD.

2. **Cables & USB Ports**
   - **Use**: A native **USB-A port** on the computer + a reliable third-party **USB-A to USB-C** data cable.
   - **Avoid**: Essential's short stock C-to-C cable and direct Thunderbolt / USB4 Type-C ports (prone to enumeration failures and `Sending` drops).

3. **Always Cold-Reset FastBoot After Any Error or Warm Reboot**
   - After any `FAILED` fastboot error or a warm `fastboot reboot bootloader` bounce back to `FastBoot Mode`, the phone's USB state machine can remain half-wedged.
   - **Do this instead**: **Unplug the USB cable -> hold `Volume Down + Power` for 3–5 seconds to cold-boot into `FastBoot Mode` -> plug the USB cable back in -> wait 2 seconds** before running the next command.

4. **Bootloader `boot__a` Double-Underscore Bug & Disabled Commands**
   - Running `fastboot flash boot xxx.img` triggers a known PH-1 bootloader bug that resolves the target partition as **`boot__a`** (double underscore) and fails.
   - **Fix**: Explicitly pass the slot and `flash:raw`:
     `fastboot flash:raw boot_a xxx.img` (or `boot_b` if your active slot is `b`).
   - Also note: PH-1's bootloader **disables `fastboot boot xxx.img` (one-time live boot)** and has no userspace `fastbootd`. Use the on-device volume keys to highlight **`Restart`** and press Power to boot normally.

5. **Legacy TWRP (`twrp-3.2.3-0-mata.img`) Will Not Boot on Android 10**
   - The widely mirrored `twrp-3.2.3-0-mata.img` (2018-09 build, Android 8.1 boot header, `49,881,088` bytes) is rejected by the `QQ1A.200105.032` bootloader and bounces straight back to `FastBoot Mode`.
   - **Alternative**: If you need a working Recovery (e.g., to `dd`-dump partitions), use the official **LineageOS Recovery (`mata`)**. After flashing it, manually choose **`Recovery mode`** in the FastBoot menu (do not use `fastboot reboot`), then tap **`Advanced -> Enable ADB`**.

6. **A/B Slot OTA Version Mismatch Trap**
   - The PH-1 has no standalone `recovery` partition; recovery lives inside `boot`.
   - On OTA-updated devices, the inactive slot (e.g., `boot_b`) often still holds an older **Android 9 (`PQ1A.190105.112`)** image. **Never patch `boot_b` blindly to flash onto `boot_a`** without inspecting its `ANDROID!` header / OS version first.
   - Similarly, if you flashed LineageOS Recovery into `boot_a` to pull backups, **never patch that recovery-containing `boot_a` with Magisk** — restore the stock Android 10 `boot.img` first.

7. **Android 10 ADB USB Mode & Authorization Prompt**
   - After enabling USB debugging in Android 10, **leave USB preferences on `No Data Transfer`**. In this mode the phone exposes a single ADB interface (`VID_2E17&PID_C032`), which Windows 11 auto-binds to `winusb.inf`; switching to `File Transfer` changes the USB PID to a composite MTP+ADB device that often breaks driver binding.
   - Run `adb wait-for-device` on the PC first so the host stays attached and reliably triggers the **`Allow USB debugging?`** prompt on the phone.

---

## 2. Required Official Software & Files

| Component | Source & Notes | Verified Hashes / Details |
| :--- | :--- | :--- |
| **Android SDK Platform-Tools** | Official Google `adb` / `fastboot` | Tested with `37.0.3` on an **Intel CPU host** |
| **Google USB Driver** | Official Google WinUSB driver | Used on Windows to bind `Android Bootloader Interface` in FastBoot mode |
| **Magisk `.apk`** | Official GitHub `topjohnwu/Magisk` | Tested with **Magisk v30.7** (`MAGISKSU`) |
| **Stock Package `PH1-Images-QQ1A.200105.032.zip`** | Essential image archive:<br><https://essential-images.netlify.app/> | Archive `SHA256`:<br>`3b02ec475e8ae567f709e7cdfef1316f177a30f4bf797ab44e372735375f2ace` |
| **Extracted Stock `boot.img`** | Extracted from `PH1-Images-QQ1A.200105.032.zip` | Size: `24,458,544` bytes<br>`SHA256`:<br>`95002605367a812a11b69ed8a3a0aba9b301bde13a68d59ae527e11d990073ed` |
| **LineageOS Recovery (`mata`)** *(Route B only)* | Official Wiki & Downloads:<br><https://wiki.lineageos.org/devices/mata/install><br><https://download.lineageos.org/mata> | Replaces broken legacy TWRP when raw `dd` partition backups are needed |

**Community References**:
- Device hardware & bootloader notes: <https://mata.readthedocs.io/en/latest/>
- Essential PH-1 `boot__a` & fastboot discussions: <https://android.stackexchange.com/a/239257>, <https://android.stackexchange.com/questions/261859>

---

## 3. Step-by-Step Root Procedure

### Step 1: Prerequisites & Windows Driver Setup

1. **Verify OS & Unlocked Bootloader**: Confirm the phone is on Android 10 (`QQ1A.200105.032`) with an unlocked bootloader (`DEVICE STATE - unlocked` in `FastBoot Mode`).
   > If locked, enable `OEM unlocking` in Developer Options, boot into FastBoot, and run `fastboot flashing unlock` (**wipes all user data**).
2. **Install the FastBoot Driver (Windows)**:
   - Cold-boot the phone into `FastBoot Mode` and plug it into a native USB-A port on your Intel host.
   - Open **Device Manager**. If an unknown/yellow-warning `Android` or `Essential` device appears (`VID_2E17&PID_C009`):
   - Right-click -> **Update driver -> Browse my computer for drivers -> Let me pick from a list of available drivers on my computer -> Android Device** (or **Have Disk** pointing to Google USB Driver `android_winusb.inf`) -> choose **`Android Bootloader Interface`**.
3. **Verify Connection & Active Slot**:
   ```powershell
   cd <workdir>\platform-tools
   .\fastboot.exe devices
   .\fastboot.exe getvar current-slot
   ```
   Note the active slot (examples below assume `current-slot: a`, i.e. `boot_a`; replace `boot_a` with `boot_b` if yours is `b`).

---

### Step 2: Choose Your Rooting Route

> [!TIP]
> **Route A is recommended**: simplest, leaves recovery untouched, and avoids accidentally patching a recovery image instead of stock `boot`. Use Route B only if you want a raw `dd` dump of the phone's existing slots beforehand.

#### Route A (Recommended): Patch Stock `boot.img` Directly via Magisk App

1. **Verify Extracted Stock `boot.img`**:
   Extract `boot.img` from `PH1-Images-QQ1A.200105.032.zip` into `<workdir>` and confirm size `24,458,544` bytes and SHA256 `95002605367a812a11b69ed8a3a0aba9b301bde13a68d59ae527e11d990073ed`.
2. **Install Magisk & Patch `boot.img` in Android**:
   - Boot into Android 10 with USB debugging enabled and USB mode kept on `No Data Transfer`.
   - Wait for ADB and accept the authorization dialog on the phone:
     ```powershell
     .\adb.exe wait-for-device
     .\adb.exe devices
     ```
   - Install Magisk and push stock `boot.img`:
     ```powershell
     .\adb.exe install <workdir>\Magisk-v30.7.apk
     .\adb.exe push <workdir>\boot.img /sdcard/Download/boot.img
     ```
   - Open **Magisk** on the phone -> **Install -> Select and Patch a File** -> choose `/sdcard/Download/boot.img` -> wait for `magisk_patched-xxxxx.img`.
3. **Pull the Patched Image**:
   ```powershell
   .\adb.exe pull /sdcard/Download/magisk_patched-xxxxx.img <workdir>\magisk_patched.img
   ```
4. **Flash via `fastboot flash:raw`**:
   - Unplug USB, cold-boot into `FastBoot Mode` (`Volume Down + Power` for 3–5s), wait 2s after reconnecting to the Intel USB-A port, then flash:
     ```powershell
     .\fastboot.exe -s <serial> flash:raw boot_a <workdir>\magisk_patched.img
     ```
   - Once both `Sending` and `Writing` report `OKAY` (~1s), highlight **`Restart`** on the phone and press Power.

---

#### Route B (Advanced): Back Up Slots via LineageOS Recovery First

1. **Flash LineageOS Recovery & Boot Manually**:
   ```powershell
   .\fastboot.exe -s <serial> flash:raw boot_a <workdir>\lineage-recovery.img
   ```
   **Do NOT run `fastboot reboot`**. Use the volume keys in FastBoot to select **`Recovery mode`**, press Power, then tap **`Advanced -> Enable ADB`**.
2. **Dump & Pull Both Slots**:
   ```powershell
   .\adb.exe shell "dd if=/dev/block/by-name/boot_a of=/tmp/boot_a.img bs=4096"
   .\adb.exe shell "dd if=/dev/block/by-name/boot_b of=/tmp/boot_b.img bs=4096"
   .\adb.exe pull /tmp/boot_a.img <workdir>\backup_boot_a.img
   .\adb.exe pull /tmp/boot_b.img <workdir>\backup_boot_b.img
   ```
   > [!WARNING]
   > `backup_boot_a.img` here contains LineageOS Recovery, and `backup_boot_b.img` may be an older Android 9 image (e.g., `PQ1A.190105.112`). **Do NOT patch either backup with Magisk!**
3. **Restore Stock Android 10 `boot.img` and Patch**:
   - Cold-boot into `FastBoot Mode` and flash the stock `QQ1A.200105.032` `boot.img`:
     ```powershell
     .\fastboot.exe -s <serial> flash:raw boot_a <workdir>\boot.img
     ```
   - Select **`Restart`**, then follow **Route A steps 2–4** above.

---

### Step 3: Post-Boot Magisk Completion & Root Verification

1. **First Boot in Magisk App**:
   - Unlock the phone and open **Magisk**.
   - If you patched from an environment without `/data` mounted (or if Magisk prompts to finalize setup), tap **Install -> `Direct install (recommended)`** and reboot once.
   - **Never choose `Install to inactive slot (After OTA)`** — if your inactive slot still contains Android 9 or a mismatched build, booting it will break or soft-brick the device.
2. **Verify Root Over ADB**:
   - Grant the superuser prompt on the phone when running:
     ```powershell
     .\adb.exe shell "su -c 'id && magisk -v'"
     ```
   - Seeing `uid=0(root)` and `30.7:MAGISKSU` (or your installed Magisk version) confirms full root access.

---

## 4. Emergency Unbrick Quick Reference

As long as the bootloader is intact (`Volume Down + Power` reaches `FastBoot Mode`), recovering from a bad `boot` flash takes about a minute:

1. Unplug USB, cold-boot into `FastBoot Mode`, and connect to a native USB-A port on an **Intel CPU host**.
2. Flash the stock `boot.img` extracted from `PH1-Images-QQ1A.200105.032.zip`:
   ```powershell
   .\fastboot.exe -s <serial> flash:raw boot_a <workdir>\boot.img
   ```
3. Highlight **`Restart`** on the phone to return cleanly to stock Android 10.

---

## 5. Optional Reading: Tuning a 4GB RAM Device for 24/7 USB-Tethered Automation

If you repurpose a rooted Essential PH-1 as a dedicated desk node tethered to a PC 24/7 for script or AI-agent app control rather than daily phone use, three general Magisk/system tuning ideas apply well here:

1. **70%–80% Hysteresis Charge Limiting (Battery Longevity)**
   - Keeping a Li-ion battery pinned at 100% over USB 24/7 accelerates swelling and degradation.
   - On Qualcomm platforms, a lightweight Magisk `service.sh` loop can poll battery capacity and toggle `/sys/class/power_supply/battery/input_suspend` (or `charging_enabled`): set `input_suspend = 1` at `>= 80%`, re-enable (`0`) at `<= 70%`, and check charger-online state plus a wake lock guard to avoid rapid flapping around the threshold.

2. **4GB RAM Retention (Larger LZ4 ZRAM + VM Tuning)**
   - With only 4GB of RAM, modern heavy apps plus accessibility/automation services easily trigger aggressive Low Memory Killer eviction.
   - In Magisk `post-fs-data.sh` / `service.sh`, resetting the small stock `/dev/block/zram0` to a larger ZRAM allocation (e.g., 2GB) with low-overhead `lz4` compression, alongside tuning `/proc/sys/vm/swappiness` (e.g., 100–120), `page-cluster` (`0`), `dirty_background_ratio`, and `vfs_cache_pressure`, helps keep target foreground/background apps resident in compressed memory.

3. **De-bloating & UI Latency Reduction**
   - Use reversible `pm disable-user --user 0 <package>` commands (easily undone with `pm enable`) instead of deleting `/system` files to freeze carrier bloatware and unused services.
   - Disable the lock screen, lengthen screen sleep timeout, set `window_animation_scale`, `transition_animation_scale`, and `animator_duration_scale` to `0` via `settings put global` to eliminate transition delays during UI automation, and add persistent services to `dumpsys deviceidle whitelist` so Doze does not drop background tasks.
