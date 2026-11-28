# Essential PH-1 (`mata`) Android 10 (`QQ1A.200105.032`) Root 完整教程与避坑指南

> [!NOTE]
> 本文面向 **Essential PH-1 (`mata`)** 最终官方系统 **Android 10 (`QQ1A.200105.032`，2020-02-05 安全补丁)**，整理了实际刷机过程中经过验证的完整流程与关键硬件/协议避坑经验。为保护隐私，文中所有路径与设备标识均使用 `<工作目录>`、`<设备序列号>` 等占位符。
>
> 文档日期：2026-11-28。
>
> English version: [README.md](README.md).

---

## 一、动手前必看的 7 个核心大坑

Essential PH-1 虽是早年旗舰，但它的 Bootloader、USB 控制器和 A/B 分区逻辑有非常多“现代教程不会提前告诉你”的专有坑。动手前请先逐条对照：

1. **AMD CPU 电脑 Fastboot 硬件死锁（最大元凶，务必优先换 Intel 电脑）**
   - **现象**：在 AMD CPU（如 AMD Ryzen 平台，无论 Windows 11 还是 Linux，无论 `platform-tools` r25/r29/r34 还是 v37）上，执行 `fastboot flash` 时会卡死在 `Sending 'boot_a'` 约 **54~55 秒**，随后报错：
     `Sending 'boot_a' FAILED (remote: 'unknown command')`
   - **原因**：新版 `fastboot` 在传输镜像前会先向手机发送 `getvar:is-logical:boot_a`。PH-1 的老旧 Bootloader 不认识该命令并回复 `FAILunknown command`，而 **AMD xHCI USB 主控会卡死该 USB IN 端点的回包直到超时**。
   - **实测对比**：换用 **Intel CPU 电脑** 后，使用完全相同的 `platform-tools 37.0.3-16887417` 与 Google WinUSB 驱动，刷入 `48.7 MB` 镜像仅耗时 **`0.583s`**（`Sending 0.251s` + `Writing 0.267s`），刷入 `32.9 MB` 镜像仅耗时 **`0.675s`**。
   - **建议**：遇到 `Sending` 卡住几十秒直接换 Intel CPU 的电脑操作，不要在 AMD 主机上反复折腾线材或重装系统。

2. **线材与 USB 接口选择**
   - **必须使用**：电脑机身**原生 USB-A 接口** + 质量可靠的**第三方 USB-A to USB-C 数据线**。
   - **避坑**：避免使用 Essential 原装 C-to-C 短线，也尽量避免直接插在主板的 Thunderbolt / USB4 Type-C 口上（极易触发枚举失败或 `Sending` 丢包）。

3. **Fastboot 出错或热重启后必须“冷重置”**
   - 一旦发生 `FAILED` 报错，或用 `fastboot reboot bootloader` 热重启回到 `FastBoot Mode`，手机端的 USB 状态机很可能已经半挂起。
   - **正确做法**：**拔掉 USB 线 → 长按 `电源键 + 音量减` 3~5 秒强制重新冷启动进入 `FastBoot Mode` → 重新插上 USB 线 → 等待 2 秒** 再执行下一条命令。

4. **Bootloader 的 `boot__a` 双下划线 Bug 与禁用命令**
   - 直接执行 `fastboot flash boot xxx.img` 会因 PH-1 Bootloader 的已知 Bug 拼接成 **`boot__a`**（双下划线）导致报错。
   - **正确做法**：**显式指定槽位与 `flash:raw`**，即：
     `fastboot flash:raw boot_a xxx.img`（若当前激活槽位为 `b`，则改写 `boot_b`）。
   - 此外，PH-1 的 Bootloader **禁用了 `fastboot boot xxx.img`（单次引导）**，也不支持现代的 `fastbootd` 用户态 Fastboot。若要退出 Fastboot 正常开机，在手机界面按音量键选 `Restart` 按电源键即可。

5. **旧版 TWRP (`twrp-3.2.3-0-mata.img`) 在 Android 10 上无法启动**
   - 网上广泛流传的 `twrp-3.2.3-0-mata.img`（2018-09 编译，Android 8.1 镜像头，`49,881,088` 字节）会被 `QQ1A.200105.032` 的 Bootloader 直接拒绝，刷入后尝试进 Recovery 只会弹回 `FastBoot Mode`。
   - **替代方案**：如需临时 Recovery（例如用 `dd` 备份原厂 `boot`），请使用官方 **LineageOS Recovery (`mata`)**；且刷入后必须在 FastBoot 界面用音量键手动选择 **`Recovery mode`** 进入（不要用 `fastboot reboot`），进入后依次点 **`Advanced -> Enable ADB`** 才能连上电脑。

6. **A/B 双槽位 OTA 版本错位陷阱**
   - PH-1 没有独立的 `recovery` 分区，Recovery 打包在 `boot` 分区内。
   - 如果手机以前是通过系统 OTA 升级到 Android 10 的，另一个未激活槽位（例如 `boot_b`）里往往还留着**旧版 Android 9（如 `PQ1A.190105.112`）**的内核。**千万不要在没核对镜像头（`ANDROID!` / OS Version）的情况下直接拿 `boot_b` 修补后刷给 `boot_a`**。
   - 同样，如果你刚为了进 LineageOS Recovery 而把 Recovery 刷进了 `boot_a`，切记**不要直接把那份带 Recovery 的 `boot_a` 拿去 Magisk 修补**，必须先恢复官方原厂 Android 10 `boot.img`。

7. **Android 10 下 ADB 的 USB 模式与授权弹窗**
   - 在 Android 10 系统内开启 USB 调试后，**USB 用途请保持默认的 `No Data Transfer（仅充电 / 无数据传输）`**。此时设备暴露单一 ADB 接口（`VID_2E17&PID_C032`），Windows 11 可自动绑定 `winusb.inf`；切到 `File Transfer` 会切换为复合设备 PID，反而容易导致驱动识别异常。
   - 电脑端先执行 `adb wait-for-device`，让主机持续挂载等待，手机屏幕上才会稳定弹出 **`Allow USB debugging?`** 授权确认框。

---

## 二、准备软件与官方文件

| 组件 | 说明与获取来源 | 关键校验 / 备注 |
| :--- | :--- | :--- |
| **Android SDK Platform-Tools** | Google 官方 `adb` / `fastboot` 工具包 | 建议使用新版（如 `37.0.3`），并配合 **Intel CPU 电脑** |
| **Google USB Driver** | Google 官方 WinUSB 驱动 | 用于在 Fastboot 模式下为手机绑定 `Android Bootloader Interface` |
| **Magisk 安装包 (`.apk`)** | GitHub 官方仓库 `topjohnwu/Magisk` | 实测 **Magisk v30.7** 可正常完成修补并获取 `MAGISKSU` |
| **原厂底包 `PH1-Images-QQ1A.200105.032.zip`** | Essential 官方镜像归档站点：<br><https://essential-images.netlify.app/> | 整包 `SHA256`:<br>`3b02ec475e8ae567f709e7cdfef1316f177a30f4bf797ab44e372735375f2ace` |
| **提取出的原厂 `boot.img`** | 从上述 `PH1-Images-QQ1A.200105.032.zip` 内解压获取 | 大小：`24,458,544` 字节<br>`SHA256`:<br>`95002605367a812a11b69ed8a3a0aba9b301bde13a68d59ae527e11d990073ed` |
| **LineageOS Recovery (`mata`)** *(仅路线 B 需要)* | 官方 Wiki 与下载页：<br><https://wiki.lineageos.org/devices/mata/install><br><https://download.lineageos.org/mata> | 当需要进 Recovery 底层备份分区时替代失效的旧版 TWRP |

**社区参考文档**（遇到特定问题时可对照）：
- 设备硬件与 Bootloader 说明：<https://mata.readthedocs.io/en/latest/>
- Essential PH-1 刷机与 `boot__a` 讨论：<https://android.stackexchange.com/a/239257>、<https://android.stackexchange.com/questions/261859>

---

## 三、完整 Root 流程

### 第 1 步：确认前提条件与安装驱动

1. **确认系统版本**：手机已在 `QQ1A.200105.032`（Android 10），且 **Bootloader 已解锁**（FastBoot 界面 `DEVICE STATE - unlocked`）。
   > 若尚未解锁，需先在手机「开发者选项」中打开 `OEM unlocking`，进入 FastBoot 后执行 `fastboot flashing unlock`（**会清空全部用户数据**，请提前备份）。
2. **安装 Fastboot 驱动（Windows）**：
   - 将手机按「冷重置」方式进入 `FastBoot Mode` 并连上 Intel 电脑的原生 USB-A 口。
   - 打开「设备管理器」，若看到带黄色叹号的 `Android` / `Essential` 设备（硬件 ID 通常为 `VID_2E17&PID_C009`）：
   - 右键选择 **更新驱动程序 → 浏览我的电脑以查找驱动程序 → 让我从计算机上的可用驱动程序列表中选取 → Android Device（或从磁盘安装指向已下载的 Google USB Driver `android_winusb.inf`）→ 选择 `Android Bootloader Interface`**。
3. **验证连接与当前槽位**：
   ```powershell
   cd <工作目录>\platform-tools
   .\fastboot.exe devices
   .\fastboot.exe getvar current-slot
   ```
   记录输出的当前激活槽位（下文以最常见的 `current-slot: a`、即 `boot_a` 为例；若返回 `b`，请将命令中的 `boot_a` 替换为 `boot_b`）。

---

### 第 2 步：选择 Root 路线

> [!TIP]
> **优先推荐路线 A**：最简洁、不用动 Recovery，也不会误覆写当前系统的 `boot` 分区。仅当你想先对手机当前分区的真实内容做一次全量 `dd` 备份时，再走路线 B。

#### 路线 A（推荐）：直接用原厂 `boot.img` 修补并刷入

1. **核对原厂 `boot.img` 哈希**：
   从 `PH1-Images-QQ1A.200105.032.zip` 中解压出 `boot.img` 到 `<工作目录>`，确认其大小为 `24,458,544` 字节且 SHA256 为 `95002605367a812a11b69ed8a3a0aba9b301bde13a68d59ae527e11d990073ed`。
2. **开机安装 Magisk 并修补镜像**：
   - 手机正常开机进入 Android 10，确保 USB 调试已开启，USB 模式保持 `No Data Transfer`。
   - 电脑端先执行等待命令，再在手机上点允许 USB 调试授权：
     ```powershell
     .\adb.exe wait-for-device
     .\adb.exe devices
     ```
   - 安装 Magisk App 并把原厂 `boot.img` 推入手机下载目录：
     ```powershell
     .\adb.exe install <工作目录>\Magisk-v30.7.apk
     .\adb.exe push <工作目录>\boot.img /sdcard/Download/boot.img
     ```
   - 在手机上打开 **Magisk App**：点击 **安装 (Install) → 选择并修补一个文件 (Select and Patch a File)** → 选中 `/sdcard/Download/boot.img` → 等待输出 `magisk_patched-xxxxx.img`。
3. **拉回修补后的镜像到电脑**：
   ```powershell
   .\adb.exe pull /sdcard/Download/magisk_patched-xxxxx.img <工作目录>\magisk_patched.img
   ```
4. **进 FastBoot 刷入修补镜像**：
   - 拔线，长按 `电源键 + 音量减` 冷重启进入 `FastBoot Mode`，等待 2 秒后插回 Intel 电脑 USB-A 口：
   ```powershell
   .\fastboot.exe -s <设备序列号> flash:raw boot_a <工作目录>\magisk_patched.img
   ```
   - 看到 `Sending` 与 `Writing` 在 1 秒左右均显示 `OKAY` 后，在手机 FastBoot 界面用音量键选中 **`Restart`**，按电源键重启开机。

---

#### 路线 B（进阶）：先经 LineageOS Recovery 备份原分区，再修补刷入

如果你希望在刷入任何修改前，先把手机里现有的 `boot_a` / `boot_b` 原样拉一份备份：

1. **刷入 LineageOS Recovery 并手动进入**：
   ```powershell
   .\fastboot.exe -s <设备序列号> flash:raw boot_a <工作目录>\lineage-recovery.img
   ```
   **切勿执行 `fastboot reboot`**。在手机 FastBoot 屏幕上按音量键切到 **`Recovery mode`**，按电源键进入；进入后点 **`Advanced -> Enable ADB`**。
2. **拉取备份并检查槽位版本**：
   ```powershell
   .\adb.exe shell "dd if=/dev/block/by-name/boot_a of=/tmp/boot_a.img bs=4096"
   .\adb.exe shell "dd if=/dev/block/by-name/boot_b of=/tmp/boot_b.img bs=4096"
   .\adb.exe pull /tmp/boot_a.img <工作目录>\backup_boot_a.img
   .\adb.exe pull /tmp/boot_b.img <工作目录>\backup_boot_b.img
   ```
   > [!WARNING]
   > 此时拉出的 `backup_boot_a.img` 是包含 LineageOS Recovery 的镜像，且 `backup_boot_b.img` 可能是旧版 Android 9（例如 `PQ1A.190105.112`），**切勿直接把这两者拿去 Magisk 修补**！
3. **恢复原厂 Android 10 `boot.img` 后再修补**：
   - 冷重启进 `FastBoot Mode`，刷回原厂 `PH1-Images-QQ1A.200105.032` 中的 `boot.img`：
     ```powershell
     .\fastboot.exe -s <设备序列号> flash:raw boot_a <工作目录>\boot.img
     ```
   - 在 FastBoot 菜单选择 `Restart` 正常开机，之后完全按照上文 **路线 A 第 2~4 步** 完成修补与刷入。

---

### 第 3 步：开机确认与完成 Magisk 环境配置

1. **首次进入系统后的关键操作**：
   - 解锁进入桌面后打开 **Magisk App**。
   - 若你在 Recovery 等 `/data` 未解密环境下做过修补，或 Magisk 提示需要修复/补充运行环境，点击 Magisk 旁的 **安装 (Install) → 选择 `直接安装（推荐）` (`Direct install (recommended)`)** 并重启一次。
   - **绝对不要选择 `安装到未使用的槽位（OTA 后）` (`Install to inactive slot`)** —— 如果你的另一个槽位是旧版 Android 9 或非同版本底包，刷过去会直接无法启动或系统错乱。
2. **ADB 命令行验证 Root 权限**：
   - 打开 Magisk App（或通过 `adb shell` 触发首次弹窗），在手机上点击 **允许 (Grant)** Shell 的超级用户请求后执行：
   ```powershell
   .\adb.exe shell "su -c 'id && magisk -v'"
   ```
   若返回 `uid=0(root)` 及 `30.7:MAGISKSU`（或你使用的 Magisk 版本号），说明 Root 已完全生效。

---

## 四、救砖与应急恢复速查

只要 Bootloader 没有损坏（能按 `电源键 + 音量减` 进 `FastBoot Mode`），Essential PH-1 几乎不会真正变砖：

- **症状**：刷入错误的镜像后卡开机动画、无限重启，或直接弹回 `FastBoot Mode`。
- **一分钟恢复方法**：
  1. 拔掉 USB 线，长按 `电源键 + 音量减` 冷重启进入 `FastBoot Mode`，再连回 **Intel CPU 电脑的原生 USB-A 口**。
  2. 刷回 `PH1-Images-QQ1A.200105.032.zip` 解压出的原厂 `boot.img`（注意使用 `flash:raw` 和准确槽位）：
     ```powershell
     .\fastboot.exe -s <设备序列号> flash:raw boot_a <工作目录>\boot.img
     ```
  3. 手机屏幕选 `Restart` 即可恢复官方无 Root 系统正常开机。

---

## 五、文末延伸阅读（可选）：4GB 内存老手机 24 小时插电自动化场景的优化思路

如果这台 Root 后的 Essential PH-1 不是拿来当主力日用机，而是**长期插着电脑 USB 线、由外部脚本或 AI Agent 7×24 小时操控运行 App**，可以在完成 Root 后按以下思路自行撰写 Magisk 模块或配置系统（以下仅介绍通用技术方向）：

1. **电池防鼓包与长寿策略（70%~80% 迟滞充电保护）**
   - **痛点**：长期插在电脑 USB 上保持 100% 满电浮充，锂电池极易衰减甚至鼓包。
   - **通用思路**：利用高通骁龙平台在 `/sys/class/power_supply/battery/` 下的充电控制节点（如 `input_suspend` 或 `charging_enabled`），写一个轻量级的 `service.sh` 后台守护脚本定时轮询电量与状态：
     - 当电量 `>= 80%` 时置位 `input_suspend = 1`（停止向电芯充电，由外部供电维持系统功耗或缓慢自耗）；
     - 当电量掉到 `<= 70%` 时恢复 `input_suspend = 0` 重新开始充电；
     - 结合唤醒锁与充电器在线状态判断，避免在 79%~80% 之间反复高频启停开关。

2. **4GB 内存防杀后台策略（ZRAM 扩容 + 内存回收调优）**
   - **痛点**：PH-1 仅有 4GB RAM，同时运行现代臃肿 App 与自动化辅助服务时极易触发 LMK（Low Memory Killer）杀后台。
   - **通用思路**：在 Magisk `post-fs-data.sh` 或 `service.sh` 中对虚拟内存做重新规划：
     - 卸载原有的小容量 `/dev/block/zram0`（出厂往往偏小，如仅 512MB~1GB），改为按当前空闲内存需求重建更大的 **ZRAM**（如 2GB）并优先选用低 CPU 开销的 `lz4` 压缩算法；
     - 适当调高 `/proc/sys/vm/swappiness`（如 100~120）与调整 `page-cluster`（设为 0 以减少单页随机读延迟），同时收紧 `dirty_background_ratio` 与 `vfs_cache_pressure`，让系统优先把不活跃页面压进 ZRAM，从而保住前台与关键自动化目标 App 不被杀掉。

3. **系统精简与 UI 响应优化**
   - **冻结运营商与冗余预装**：通过 `pm disable-user --user 0 <package>`（可随时 `pm enable` 无损还原）停用海外运营商定制组件及无用系统服务，比直接暴力删 `/system` 文件更安全且保留可逆性。
   - **简化交互环境**：关闭锁屏（设为无锁屏）并延长屏幕自动休眠时间；通过 `settings put global` 将 `window_animation_scale`、`transition_animation_scale`、`animator_duration_scale` 设为 `0`，大幅减少自动化脚本等待界面动画的时间；同时通过 `dumpsys deviceidle whitelist` 将需要长期保活的后台服务加入 Doze 白名单，防止息屏断连。
