# OPPO Pad Mini (OPD2515) · 原生 macOS 27.3 掌上生产力

<div align="center">

**简体中文** | [English](README_EN.md)

### **「Apple 十年不肯造的终极形态，我们亲手把它变成了现实。」**

**把 iPadOS 灵魂级触控交互，原汁原味注入满血桌面级原生 macOS 27.3**  
**塞进一台 8.8 英寸 · 2.5K (1680×2520) · 144Hz OLED · 5.39mm 超薄旗舰小平板！**

<table>
  <tr>
    <td align="center" width="57%">
      <img src="assets/screenshots/hero-handheld-landscape.png" alt="横屏手握生产力形态（2.99mm 极窄边框 · 骁龙 8 Gen 5 · macOS 27.3 实机画面）" width="100%" /><br/>
      <b>横屏生产力形态（90° · 2520×1680 · 144Hz OLED）</b><br/>
      <sub>屏幕内为实机无损 PNG 直出 · <a href="assets/screenshots/01-hero-about-this-mac.png">查看原图</a></sub>
    </td>
    <td align="center" width="43%">
      <img src="assets/screenshots/hero-handheld-portrait.png" alt="竖屏单手掌持形态（Safari + Liquid Glass 虚拟键盘实机画面）" width="100%" /><br/>
      <b>竖屏掌持形态（0° · 1680×2520 · 裸机无外设）</b><br/>
      <sub>屏幕内为实机无损 PNG 直出 · <a href="assets/screenshots/08b-portrait-productivity-keyboard.png">查看原图</a></sub>
    </td>
  </tr>
</table>

<p>
  <img src="assets/screenshots/auto-rotate-demo.gif" alt="类 iPadOS 四向自动旋屏与竖屏虚拟键盘实机动态演示" width="680" /><br/>
  <sub><b>ADSP 6 轴 IMU 四向自动旋屏动态演示</b>（实机帧缓冲直出：横屏 90° ↔ 竖屏 0° 零拷贝硬件直出 + 竖屏 Liquid Glass 虚拟键盘无缝适配）</sub>
</p>

> **不是远程桌面、VNC 或模拟器。**  
> 这是直接裸金属运行在高通 **骁龙 8 Gen 5（SM8845P / 8 核 Oryon）+ Adreno 829 Metal GPU + 306 GiB UFS 4.0** 上的**原生 ARM64e macOS 27.3（Golden Gate `26C5035r`）**——支持 **60/90/120/144Hz OLED 真高刷与原生亮度滑块**、**原生 AirDrop**、**AV1 10-bit 硬解**、**SuperVOOC 67W + 第三方 USB-PD PPS 快充**、**OPPO Pencil 3 主动笔**、**类 iPadOS 触控/软键盘/自动旋屏/锁屏套件**，以及**脱线无损 Android ↔ macOS 双系统**。

[更新日志 (v0.4.0)](CHANGELOG.md) · [AI 一句话引导](#ai-agent-一句话自动引导启动) · [降级解锁与 Root](docs/UNLOCK_AND_ROOT_GUIDE.md) · [从零装机 (0→1)](docs/FIRST_TIME_INSTALL.md) · [安全升级 (→v0.4.0)](docs/UPGRADE_GUIDE.md) · [日常启动](docs/BOOT_GUIDE.md) · [无损双系统](docs/DUALBOOT_GUIDE.md) · [从源码构建](docs/BUILD_FROM_SOURCE.md) · [风险说明](#风险说明与免责声明) · [校验清单](releases/SHA256SUMS.txt)

</div>

---

> **最新版本 [`v0.4.0`](https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release/releases/tag/v0.4.0)**：前后双摄像头 + 后置手电筒（原生 `CMIOExtension`）、原生双槽 OTA 系统更新引擎与 Liquid Glass 更新界面、117 px 物理圆角 / 自适应菜单栏 / 鼠标四角防越界（PR #18）、「照片」闪退与 iCloud 同步修复（PR #19 + `AdrenoMetal#2`），以及 QuickTime High 画质闪烁与 2.4 GHz Wi-Fi 稳定性根治。  
> 完整版本历史请见 **[CHANGELOG.md](CHANGELOG.md)**，从任意旧版本 100% 无损升级请见 **[docs/UPGRADE_GUIDE.md](docs/UPGRADE_GUIDE.md)**。

---

## AI Agent 一句话自动引导启动

本仓库内置面向 AI 助手的安全规范 **[AGENTS.md](AGENTS.md)**（只读体检先行、严禁盲刷关键分区与 `EF00` 误设、自动核验 SHA-256 与机型）。用 **Claude Code / Codex / Cursor / Antigravity / T3 Code** 打开本仓库，直接发送以下任意一句话即可自动执行：

- **① 全新从零装机（0→1，构建 16.4 GiB 根盘 + 提取本机固件 + 首次 `--init-data`）**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md` 与 `docs/FIRST_TIME_INSTALL.md`，先运行 `scripts/check_prereqs.sh` 只读体检我这台 OPPO Pad Mini (`OPD2515`) 还缺少哪些前置条件，用 `scripts/build_shngroot.py` 和 `scripts/extract_vendor_fw.sh` 带我一步步补齐（涉及写盘的步骤必须先备份并征得我明确确认），就绪后完成首次 `--init-data` 引导并部署外置固件与随行套件。

- **② 日常零写盘纯内存启动**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md`，先运行 `scripts/check_prereqs.sh` 只读检查环境与 GBL (`canoe`) 状态，全部就绪后用 `scripts/boot_macos.sh` 纯内存零写盘启动原生 macOS 27.3。

- **③ 部署脱离电脑线无损双系统**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md` 与 `docs/DUALBOOT_GUIDE.md`，先做只读体检和 GPT/`efisp` 完整备份，展示变更清单与 1 分钟回滚方案并经我明确确认后，再部署 `0700` FAT32 双系统引导。

- **④ 从 `v0.1.0`–`v0.3.2` 无损升级至 `v0.4.0`（保留全部个人数据，512 GB / 256 GB 通用）**：
  > 请严格阅读并遵守本仓库的 `AGENTS.md` 与 `docs/UPGRADE_GUIDE.md`，绝不要使用 `--init-data`。先校验解压 `v0.4.0` 镜像并完成纯内存试跑；若已部署 `p17 unixnu_esp`，先备份并用 `scripts/prepare_esp_upgrade.py --existing-toml ... --set-ui-scale 4 --enable-boot-guard` 将全部 5 个内核组件（含新版 `.gpuaddon` 与 `.trustcache`）写入 `next` 槽位（推荐同步更新新版 `UniXNU.efi` 以启用 FDT-less Boot Guard 自动回退；从 `v0.2.5` 及更早版本升级时**务必同步更新 `EFI/UniXNU/Drivers/DarwinBoot.efi` 与 `unixnu.toml` 启动参数**，保持 `stable` 不动），经我确认后再写入升格；最后更新随行套件（推荐更新 `OPDTouchControl.app` 启用系统更新/手电筒，按需安装 `OPDCamera-kit.tar.zst` 启用前后双摄）。

- **⑤ 一键采集脱敏诊断包排查问题（100% 只读）**：
  > 请严格遵守 `AGENTS.md`（仅只读，绝不写盘）。运行 `python3 scripts/collect_logs.py` 自动探测平板状态并生成脱敏诊断包 `opd2515-diag-*.zip`（或阅读我提供的桌面导出包中的 `SUMMARY.md`、`hardware.json`、`sysctls.txt` 与 `klog-current.log`），给出最可能的根因和最小安全排查步骤。

---

## 核心亮点

1. **纯触控 + 主动笔的掌上 macOS 生态（无需外接键鼠）**：原生 5 点直触 + 解锁原生「系统设置 → 触控板」11 项多指手势（四指双击毫秒切换）；Liquid Glass 虚拟键盘（6KRO / 悬浮迷你 / 竖屏全宽 / 终端快捷键栏 / 长按变 2D 光标板）+ Rime 中文输入法 + **OPPO Pencil 3 主动笔与磁吸无线充** + 大按钮 PIN / 3×3 手势锁屏 + 四向 IMU 零拷自动旋屏。
2. **2.5K 144Hz OLED 视网膜屏 + 真息屏休眠**：`60/90/120/144 Hz` 动态热切、原生控制中心 OLED 亮度滑块、Display P3 广色域持久化 + True Tone + HBM，以及 DSI PHY v7.2 5-lane ULPS 真息屏（息屏低至 `539 mW`）与零闪屏电源键秒醒。
3. **满血旗舰硬件 + 苹果生态**：骁龙 8 Gen 5（8 核 Oryon + ARMv8 硬件加密）、Adreno 829 Metal（120 Hz 深度降温稳帧）、Iris 4 全格式含 AV1 10-bit 600 fps 硬解、UFS 4.0（`73,648 IOPS` / `1,079 MB/s`，306 GiB 持久 Data 卷 + ROSV 原生支持 Xcode CLT）、WCN7750 Wi-Fi（WPA3 H2E / HE80 / 定位 / 自恢复）+ **原生 AirDrop** + 原生蓝牙 + **SuperVOOC 67W & 第三方 USB-PD PPS 双快充**。
4. **零写盘尝鲜 + 脱线无损双系统**：支持 `fastboot boot` 零写盘纯内存体验，也支持 LUN0 独立 `512 MiB` 双槽位 ESP——出门不带线，开机按住「音量上键」即可在 macOS 27.3 与原厂 Android 间自由切换。

---

## 全量适配硬件与功能 · 100% 实机直出截图画廊

> 以下 **20+ 张实机截图全部采集自实机运行的 OPPO Pad Mini（BOE 2.5K 144Hz OLED 帧缓冲原生直出，无裁剪、零 P 图）**。

### 1. 原生系统身份与旗舰算力基座（Snapdragon 8 Gen 5 · 8 核 Oryon · 10.31 GB LPDDR5X）

| 原生「关于本机」与桌面总览 | 系统设置 · 通用 → 关于（`OPPO Pad Mini 8.8-inch, 2026` & `PROLED XDR`） |
| :---: | :---: |
| ![关于本机](assets/screenshots/01-hero-about-this-mac.png) | ![通用关于](assets/screenshots/01b-general-about-proled-xdr.png) |
| **OPPO Pad Mini · Qualcomm Snapdragon 8 Gen 5 · 10.31 GB · macOS Golden Gate 27.3** | 完整识别 `OPPO Pad Mini (8.8-inch, 2026)` 与 `Built-in PROLED XDR Display (2520 × 1680)` |

| 系统信息 · 完整 OPPO Pad Mini 硬件身份 | 全硬件实机验证终端（Adreno 829 / ARMv8 Crypto / Iris 4 / UFS 4.0 / `smmu_err=0`） |
| :---: | :---: |
| ![系统信息](assets/screenshots/03-system-info-hardware.png) | ![实时硬件遥测面板](assets/screenshots/13-hardware-telemetry-dashboard.png) |
| 精准识别 `OPD2515_16.0.8.310(CN01)` 固件版本与 `DarwinBoot-OPD2515` 引导器 | 实时核验 8 核 Oryon 硬件加密 ISA、Adreno 829 Metal、144Hz 档位、Iris 4 与 `smmu_err=0` |

---

### 2. BOE 8.8 英寸 2.5K 144Hz OLED 视网膜屏 + macOS 27.3 原生控制中心全联动

| 系统设置 · 原生 `144 / 120 / 90 / 60 Hertz` 四档高刷 + Retina HiDPI | macOS 27.3 原生控制中心全硬件联动 |
| :---: | :---: |
| ![144Hz OLED 显示器设置](assets/screenshots/02-display-144hz-oled-hidpi.png) | ![macOS原生控制中心](assets/screenshots/09-macos-control-center-live.png) |
| **`OPPO Pad Mini 8.8 Retina` · `2520×1680` · True Tone · 原生 144Hz 菜单可选** | Wi-Fi + 蓝牙 + AirDrop「所有人」+ BOE OLED 硬件亮度滑块 + 双扬声器音量全联动 |

---

### 3. iPadOS 灵魂注入：Liquid Glass 多点虚拟键盘（横屏停靠 / 悬浮迷你 / 竖屏全宽三形态）

| 横屏停靠态 Liquid Glass 虚拟键盘 + Safari / Terminal 多窗口办公 | 悬浮迷你深色虚拟键盘（专属终端快捷键栏 `^C/^D/^L/^R/Home/End`） |
| :---: | :---: |
| ![停靠态虚拟键盘](assets/screenshots/04-ipados-keyboard-docked.png) | ![悬浮迷你虚拟键盘](assets/screenshots/05-ipados-keyboard-floating.png) |
| 0ms 零延迟直触、6KRO 无冲、Key Flicks 划键、顶部全套日常编辑快捷键 | 像 iPadOS 一样任意拖拽悬浮在屏幕角落，单手拇指敲命令行写代码毫无压力 |

| 竖屏单手掌持形态 · Safari + 全宽 Liquid Glass 虚拟键盘 | 四向自动旋屏动态演示（横屏 90° ↔ 竖屏 0° 实机帧缓冲） |
| :---: | :---: |
| ![竖屏虚拟键盘](assets/screenshots/08b-portrait-productivity-keyboard.png) | ![自动旋屏动态演示](assets/screenshots/auto-rotate-demo.gif) |
| 竖屏模式下自动重排全宽软键盘，双手握持即可像 iPad mini 一样舒适打字浏览 | ADSP 6 轴 IMU 触发零拷贝硬件旋屏，触控坐标、音量键与虚拟键盘全链路同步 |

---

### 4. Goodix GT9966 原生 5 点直触 + 解锁原生 macOS 触控板 11 项手势 + 液态玻璃控制中心

| 解锁原生「系统设置 → 触控板」（11 项全量多指手势） | 1:1 原厂清透 Liquid Glass 触控控制中心（`OPDTouchControl.app` 展开态） |
| :---: | :---: |
| ![原生触控板设置](assets/screenshots/06-native-trackpad-11-gestures.png) | ![清透液态玻璃控制中心](assets/screenshots/07-opd-liquid-glass-control-center.png) |
| 在 8.8 寸触控屏上原生解锁全套 MacBook 触控板多指手势，四指双击直触↔触控板秒切 | 无边框悬浮清透液态玻璃，直触/触控板/软键盘/锁屏/旋屏/11 项手势一站式调节 |

---

### 5. 8.8 寸自定义 Liquid Glass 触控锁屏（PIN + 九宫格手势）+ 四向自动旋屏 + 桌面双系统切换

| 自定义 Liquid Glass 大按钮 PIN 锁屏界面（横屏双栏 + 单手偏置） | 自定义 Liquid Glass 3×3 九宫格手势锁屏界面（一键切换 PIN / 手势 / 密码） |
| :---: | :---: |
| ![自定义Liquid Glass PIN锁屏](assets/screenshots/14a-lockscreen-pin.png) | ![自定义Liquid Glass 九宫格手势锁屏](assets/screenshots/14b-lockscreen-pattern.png) |
| 原生覆盖冷开机与电源键锁屏，大按钮直触输入即自动解锁系统登录钥匙串 | 专属 3×3 液态玻璃九宫格手势锁屏，支持偏左/居中/偏右单手布局与隐私模式 |

| 类 iPadOS 四向自动旋屏（6 轴 IMU + 动态音量键 + 液态玻璃旋转 HUD） | `OPDTouchControl` 底部双系统一键切换胶囊（+ 触控锁屏快捷配置） |
| :---: | :---: |
| ![四向自动旋屏与HUD](assets/screenshots/08-auto-rotate-portrait.png) | ![双系统一键切换入口](assets/screenshots/07b-opd-dualboot-controls.png) |
| 实拍「`已旋转至 竖屏 (0°) · 自动旋转开启 · 触控与音量已对齐`」清透 HUD 与四向面板 | 桌面直接点「**重启 / 切系统**」或「**GBL Fastboot**」（带二次确认，安全切回 Android） |

---

### 6. WCN7750 满血 Wi-Fi（38 信道全 DFS / 802.11ax / WPA3）+ 真·原生 AirDrop 隔空投送

| 原生「系统设置 → Wi-Fi」（WCN7750 2.4/5 GHz 满血连接与扫描） | Finder 真·原生 AirDrop 隔空投送（`OPPO Pad Mini · Everyone`） |
| :---: | :---: |
| ![Wi-Fi设置](assets/screenshots/10a-wifi-settings.png) | ![AirDrop隔空投送](assets/screenshots/10b-airdrop-finder.png) |
| 完整支持 802.11 a/b/g/n/ac/ax、38 信道含全 DFS、WPA3-SAE/PMF 与原生菜单栏图标 | 实机 `awdl0` 双向极速互传 Mac/iPhone（实测 105 MiB 文件 SHA-256 逐字节一致） |

---

### 7. 原生蓝牙（A2DP AAC + HFP 16kHz mSBC 通话麦）+ 双 TFA9866 扬声器 + 内置麦克风

| 原生「系统设置 → 声音」（双扬声器 + `OPPO Pad Mini Microphone` 实时电平） | 原生「系统设置 → 蓝牙」（可被发现为 `OPPO Pad Mini` + 耳机/iPhone 配对） |
| :---: | :---: |
| ![音频扬声器与麦克风](assets/screenshots/11a-audio-speakers-mic.png) | ![蓝牙外设](assets/screenshots/11b-bluetooth.png) |
| 双 TFA9866 立体声外放 + WCD9378 内置麦克风（右上角橙色录音灯与电平条实时响应） | 原生 `bluetoothd`，实测 TWS 蓝牙耳机 A2DP 听歌 + HFP 16kHz mSBC 语音清晰通话 |

---

### 8. PMIC-GLINK 真实电池遥测（80% 护电池）+ 306 GiB 持久化 UFS 4.0 高速存储

| 原生「系统设置 → 电池」（实时电量、健康度、24 小时充放电与亮屏曲线） | 原生「系统设置 → 存储空间」（独占 306 GiB / 328.56 GB 持久化 APFS Data 卷） |
| :---: | :---: |
| ![电池遥测](assets/screenshots/12a-battery.png) | ![UFS 4.0 持久化存储](assets/screenshots/12b-storage-ufs4.png) |
| 对接 SOCCP PMIC-GLINK，支持 `OUTPUT_SUSPEND` 80% 充电上限滞回护电池与 539mW 息屏 | UFS 4.0 Legacy SDB `QD=16` + SPI 265 中断并发，实测 `73,648 IOPS` / `1,079 MB/s` |

---

## 硬件与系统能力适配总览表

| 子系统 | 芯片 / 硬件规格 | 状态 | 实机实证能力 |
|---|---|:-:|---|
| **CPU & 安全加密** | Qualcomm SM8845P（8 核 Oryon，最高 `3.80 GHz`） | 已完备 | 8 核 SMP、SCMI 调频、PSCI C4（+ CL5 深睡底座，默认关）、ARMv8 `AES/PMULL/SHA1/SHA256`、TSENS 49 路温控 |
| **内存** | 12 GB LPDDR5X | 已完备 | macOS 可用 **`10.31 GiB`**，原生识别 `LPDDR5X` |
| **GPU 图形加速** | Qualcomm Adreno 829 (`gen80900`) | 已完备 | 原生 Metal 桌面、`NativeAdrenoMetal`（`IOSurface` 500 ms 缓存 + 内联编码 + 231 条共享 Shader Cache）、AGX RT-NC 零 `dc civac`、0.3 ms GMU IFPC，稳锁 **120 Hz** 深度降温 |
| **屏幕与亮度** | BOE XN254 8.8" `1680×2520` OLED | 已完备 | **`60/90/120/144 Hz` 动态热切**、**原生控制中心/系统设置 OLED 亮度滑块（#8）**、Display P3 持久化 + True Tone + HBM、四向零拷旋屏、**息屏面板真休眠 `0x28/0x10` + 5-lane DSI ULPS（`539 mW`）与零闪屏唤醒（#9）** |
| **视频硬解 / 硬编** | Qualcomm Iris 4 (`vpu40_1v`) | 已完备 | H.264 / HEVC / VP9 / **AV1 8&10-bit P010 硬解（`480–630 fps`）** + H.264/HEVC 硬编 + **HDR10 PQ / HLG BT.2020** 透传 |
| **触控、主动笔与交互** | Goodix GT9966 + OPPO Pencil 3 + `OPDTouchControl` v3 | 已完备 | 10 MHz SPI 智能休眠 + 5 点直触 + 解锁原生触控板 11 手势；**OPPO Pencil 3 主动笔 HID + MT5806 磁吸无线充 + 灵动岛 HUD**；Liquid Glass 虚拟键盘、Rime 中文输入法、6 ControlWidget、PIN/3×3 手势锁屏 |
| **Wi-Fi & AirDrop** | Qualcomm WCN7750 | 已完备 | 2.4/5 GHz 38 信道（全 DFS）、802.11ax HE80/HE160 + **RX Block Ack REO（#12）**、**WPA3-SAE H2E/PMF（#7）**、**CoreLocation 定位（#13）**、**WPSS 自恢复（#10）** + **原生 AirDrop (`awdl0`)** |
| **蓝牙与音频** | WCN7750 BT + 双 TFA9866 + WCD9378 | 已完备 | 原生 `bluetoothd`（A2DP AAC + HFP 16 kHz mSBC 通话麦）、立体声外放、内置麦克风、实体电源/动态音量键 |
| **传感器中枢** | ADSP SSC（IMU / ALS / 霍尔 / 地磁） | 已完备 | 四向自动旋屏 + 屏下光感自动亮度 + 霍尔磁吸皮套合盖息屏/唤醒 + 3 轴地磁 |
| **电池、双协议快充与 RTC** | PMIC-GLINK + 双 `SC8547D` + PMK8550 RTC | 已完备 | **SuperVOOC v5 原厂快充（最高 67W）+ 第三方 USB-PD PPS 双电荷泵直充 / Fixed 9V/12V 回退（#14）** + 80% 护电池上限 + 跨重启硬件 RTC |
| **存储、系统与诊断** | 512 GB UFS 4.0（LUN0） | 已完备 | `QD=16` GIC 并发（**`73,648 IOPS` / `1,079 MB/s`**）、306 GiB 持久 Data 卷、**ROSV 共享空间 + `/Library/Apple` 自动迁移（#4，支持 Xcode CLT / `.pkg`）**、脱线双系统、`512 KiB klog` 黑匣子与 `collect_logs.py` |
| **USB-C 外设 / OTG** | DWC3 xHCI + UCSI 2.1 + OTG 5V | 可选开启 | 对齐原厂 ColorOS 策略：冷启零写入默认关闭，可在 **OPPO Pad 控制中心**（菜单栏弹窗或「电源与系统」设置页）一键开启 USB-C OTG（默认 USB 2.0 稳定模式 + 受保护 5V 反向供电，外接键鼠/扩展坞不限使用时长，无外设闲置 10 分钟自动关闭，可选登录后自动启用与 USB 3.x 实验模式；插电脑自动优先保持串口与 `en1` 网卡） |
| **实验性 / 路线图** | PSCI CL5、DP AltMode、摄像头 | 演进中 | PSCI CL5 深睡底座已落盘（默认关闭）；DP AltMode 视频输出、完整 SS3 深睡与摄像头规划中，见 [FAQ 与路线图](docs/FAQ_AND_RECOVERY.md) |

---

## 仓库发布物清单

所有二进制发布件均附带 SHA-256 校验（[releases/SHA256SUMS.txt](releases/SHA256SUMS.txt)）：

| 路径 | 体积 | 说明 |
|---|---:|---|
| [`releases/opd2515-macos-27.3-boot.img.zst`](releases/opd2515-macos-27.3-boot.img.zst) | ~45 MiB | **完整 Header v0 RAMDisk 启动镜像（`v0.4.0`，解压 `184 MiB`）**：含前后双摄/手电筒驱动、OTA p17 写租约、117 px 圆角/菜单栏、照片修复、`AdrenoMetal` 补丁与全部更新 |
| [`releases/efi/UniXNU.efi`](releases/efi/UniXNU.efi) / [`DarwinBoot.efi`](releases/efi/DarwinBoot.efi) / [`unixnu.toml.template`](releases/efi/unixnu.toml.template) | 113K / 60K / 1.7K | 脱线双系统 EFI 套件（`v0.4.0` `UniXNU.efi` 补齐 FDT-less Boot Guard 兜底；`unixnu.toml.template` 含 `[ui] scale = 4`；`DarwinBoot.efi` 与 `v0.3.0` 一致） |
| [`releases/companion/OPDTouchControl.app.tar.zst`](releases/companion/OPDTouchControl.app.tar.zst) | 2.95 MiB | **v0.4.0** 纯 AppKit Liquid Glass 控制中心 + **系统更新 OTA（内嵌 `opd-updater`）** + **手电筒开关** + USB-C OTG + 首次引导 + 6 ControlWidget + 硬件监控 + 虚拟键盘 |
| [`releases/companion/OPDCamera-kit.tar.zst`](releases/companion/OPDCamera-kit.tar.zst) | 30 KiB | **v0.4.0 新增** 原生 macOS 27.3 `CMIOExtension` 前后双摄插件（免 `sudo` 用户域 `install.sh`，已匹配 `v0.4.0` 静态信任缓存） |
| `opd2515-v0.4.0.opdpkg` + `manifest.json[.sig]`（GitHub Release Assets） | 48 MiB | **v0.4.0 新增** Ed25519 签名在线/离线双槽 OTA 更新包（支持 `OPDTouchControl` 系统更新页签或 `opd-updater` 直接安装） |
| [`releases/companion/OPDUnlock-kit.tar.zst`](releases/companion/OPDUnlock-kit.tar.zst) | 203 KiB | 8.8 寸大按钮 Liquid Glass PIN & 3×3 手势锁屏解锁插件（含 `#+=` 符号层与 1 秒恢复脚本） |
| [`releases/companion/OPDPenBridge-kit.tar.zst`](releases/companion/OPDPenBridge-kit.tar.zst) | 1.3 MiB | **v0.3.1** OPPO Pencil 3 随行套件：全新 Liquid Glass 图标、液态玻璃灵动岛 HUD、BLE 电量/磁吸态与双击侧键桥接 |
| [`releases/companion/opd-hw-check.tar.zst`](releases/companion/opd-hw-check.tar.zst) | 7.3 KiB | 零依赖硬件体检终端 CLI（`opd-hw-check --doctor` / `--json`） |
| `OPDInputMethod.app.tar.zst`（GitHub Release Assets） | 40.4 MiB | **v0.3.1** 自包含 `InputMethodKit` + `librime` + `rime-ice` 雾凇拼音中文输入法（含 Liquid Glass 图标） |
| [`scripts/check_prereqs.sh`](scripts/check_prereqs.sh) · [`boot_macos.sh`](scripts/boot_macos.sh) | — | 100% 只读前置体检脚本；一键校验解压并纯内存 `fastboot boot`（首次建盘支持 `--init-data`） |
| [`scripts/build_shngroot.py`](scripts/build_shngroot.py) · [`extract_vendor_fw.sh`](scripts/extract_vendor_fw.sh) | — | 0→1 装机工具：从 Apple 官方 `26C5035r` IPSW 构建校验 `SHNGROOT v2`；从本机 Android 提取视频/传感器固件 |
| [`scripts/extract_esp_kit.py`](scripts/extract_esp_kit.py) · [`prepare_esp_upgrade.py`](scripts/prepare_esp_upgrade.py) | — | 脱线双系统 EFI 拆包与双槽位 ESP 宿主机 0 写盘安全升级准备脚本 |
| [`scripts/collect_logs.py`](scripts/collect_logs.py) · [`usb_console.py`](scripts/usb_console.py) · [`AGENTS.md`](AGENTS.md) | — | 一键多通道脱敏诊断包采集工具、USB-C 串口调试终端、AI Agent 安全操作规范 |

---

## 实机适配机型与引导前置条件

### 1. 实机已验证适配机型（请严格核对！）

| 核验维度 | 实机已验证真值 | 兼容性说明 |
|---|---|---|
| **设备名称 / 型号** | **OPPO Pad Mini（`OPD2515` / 内部代号 `OP6548L1` / `ivy`）** | **唯一完成全栈实机验证机型**，严禁在其他品牌或非 SM8845P 平板上盲目引导 |
| **处理器平台** | 高通骁龙 8 Gen 5（`SM8845P` / `alor` / `canoe`，8 核 Oryon） | 依赖实机 `canoe` 设备树与 SMMU 上下文布局 |
| **内存与存储规格** | **12 GB LPDDR5X + 512 GB / 256 GB UFS 4.0** | `12+512 GB` 开箱默认 `306 GiB` Data 种子；**`12+256 GB` 社区已实机验证 `HEALTHY`**，配合 `--seed data-128g.dbr.zst` / `data-96g.dbr.zst` 无需重编内核（详见 [FIRST_TIME_INSTALL.md](docs/FIRST_TIME_INSTALL.md)）；`8 GB / 16 GB` 运存请先只读核对 |
| **屏幕面板** | BOE XN254 8.8" `1680×2520 @ 60–144 Hz` OLED | 144Hz 切频、DCI-P3 与 DSI PHY v7.2 ULPS 针对该面板实测签收 |
| **实机基线固件** | `OPD2515_16.0.8.310(CN01)` | **官方 ColorOS 助手支持直接降级回退的版本**（实机正是由 ColorOS 17 降级至此版本完成 BL 解锁、GBL 部署与永久 KernelSU Root，详见 [降级解锁与 Root 教程](docs/UNLOCK_AND_ROOT_GUIDE.md)） |

> **重要须知：单靠 `184 MiB` 启动镜像无法直接开机！**  
> 本仓库发布的 `opd2515-macos-27.3-boot.img`（`184 MiB`）仅包含引导器、XNU 内核、硬件驱动、Turnip GPU 插件与空白 `306 GiB` Data 稀疏种子，**不含 Apple 版权所有的 `16.395 GiB` macOS 27.3 操作系统本体**。  
> **首次在全新 OPPO Pad Mini 上安装，必须先按 [docs/FIRST_TIME_INSTALL.md](docs/FIRST_TIME_INSTALL.md) 完成 0→1 前置准备**（解锁 Root → 部署 GBL → 划出 `328 GiB` `p16 unixnu` → 用 `scripts/build_shngroot.py` 从 Apple 官方 `26C5035r` IPSW 构建并写入 `16.395 GiB SHNGROOT v2` → 用 `scripts/extract_vendor_fw.sh` 提取本机视频/传感器固件 → 首次运行一次 `bash scripts/boot_macos.sh --init-data` 初始化 `306 GiB SHNGDATA`）。

### 2. 引导前置条件清单

| 序号 | 前置条件 | 首次从零装机 (0→1) | 日常内存启动 (`fastboot boot`) | 脱线双系统 (`unixnu_esp`) |
|:-:|---|:-:|:-:|:-:|
| 1 | 宿主机已安装 `zstd`、`fastboot`、`python3`（装机与双系统还需 `adb`，macOS 装机另需 `blacktop/tap/ipsw`） | 必需 | 必需 | 必需 |
| 2 | 平板确认为 **OPPO Pad Mini (`OPD2515` 512 GB / 256 GB)**、**Bootloader 已解锁**且具备 Root（KernelSU/Magisk） | 必需 | 仅需已解锁 | 必需 |
| 3 | 已部署支持 AArch64 EFI 启动的 **GBL Fastboot（仅支持 GBL，不支持 Android 原厂 Fastboot，`fastboot getvar product` 须返回 `canoe`）** | 必需 | 必需 | 必需 |
| 4 | LUN0 `p16 unixnu`（512 GB 推荐 `328 GiB`；256 GB 推荐 `150` 或 `118 GiB`）已通过 `scripts/build_shngroot.py` 写入 `16.395 GiB` macOS 27.3 (`26C5035r`) `SHNGROOT v2` 根系统盘 | 必需 | 必需 | 必需 |
| 5 | `p16` 中段持久化 `SHNGDATA` 已执行过一次 `boot_macos.sh --init-data`（256 GB 加 `--seed ./data-128g.dbr.zst`）完成初始化 | 必需（仅首次） | 已完成 | 已完成 |
| 6 | 已用 `scripts/extract_vendor_fw.sh` 从本机 Android 提取 `vpu40_1v.mbn` + `sensors_registry.bin` 并拷入 macOS `/Users/macos/Library/Firmware/` | 必需（硬解/旋屏） | 已完成 | 已完成 |
| 7 | 已完成 LUN0 主/备 GPT 与 `efisp` 原始只读备份 | 强制必需 | 建议 | 强制必需 |

### 3. 一键只读检查前置条件（0 写盘，强烈建议引导前先跑！）

```bash
# 纯只读自动检测：宿主机工具 + 镜像 SHA-256 + 机型 OPD2515 + 解锁状态 + GBL(canoe) + 分区就绪度
bash scripts/check_prereqs.sh
```

> 也可以手动分项快速核验：
> - **Android 开机态（USB 调试已开）**：
>   ```bash
>   adb shell getprop ro.product.model          # 应含 OPD2515
>   adb shell getprop ro.boot.flash.locked      # 0 表示已解锁
>   adb shell su -c "ls -l /dev/block/by-name/unixnu /mnt/vendor/persist/efisp/BOOTENTRIES"
>   ```
> - **GBL Fastboot 态（仅支持 GBL Fastboot，不支持 Android 原厂 Fastboot，详细进入步骤见下方）**：
>   ```bash
>   fastboot devices                            # 应列出设备序列号
>   fastboot getvar product                     # 必须返回 canoe（确认为 GBL Fastboot，而非原厂 Android ABL！）
>   ```

### 4. 如何进入 GBL Fastboot（详细分步指南）

> **重要声明**：本项目**仅支持 GBL Fastboot**，**不支持** Android 原厂 Fastboot（请勿使用 `adb reboot bootloader`，也不要用「电源键 + 音量下键」进入原厂 ABL Fastboot）。

1. **将平板关机或重启**：先将平板彻底关机（或在系统中点击重启；如画面无响应可长按电源键 10 秒强制断电）。
2. **按住「音量上键」触发 Boot Menu**：
   - 关机状态下，**先按住「音量上键（Vol+）」不放，再按「电源键」开机**（重启时则在屏幕黑屏/刚亮起瞬间按住「音量上键」不放）。
   - 保持按住「音量上键」，直到屏幕出现黑底白字 **`Entering Boot Menu`** 提示后**立即松开所有按键**，静等约 3 秒（系统会等待松手并清空按键缓冲，防止误触菜单）。
3. **在 Boot Menu 中选择 `Enter Fastboot`**：
   - 屏幕显示 **`Boot Menu`** 后，按 **音量上 / 下键** 移动光标选中 **`Enter Fastboot`**，按 **电源键** 确认。
   - 屏幕变为黑底白字 **`FASTBOOT MODE`**，即表示已成功进入 GBL Fastboot；此时用支持数据的 USB-C 数据线连接电脑。
4. **电脑端核验确认为 GBL Fastboot**：
   - 执行 `fastboot devices` 与 `fastboot getvar product`，确认返回 **`product: canoe`** 后再运行启动脚本。

> 若平板当前已在运行本版 macOS：无需手动按实体键，直接点击桌面菜单栏 `OPDTouchControl.app` 底部的 **「GBL Fastboot」** 按钮（带二次确认），或在 USB-C 串口输入 `reboot gbl` / SSH 执行 `sysctl -w kern.opd2515_reboot_gbl=1`，约 7 秒自动直进 **`FASTBOOT MODE`**。

---

## 快速上手路径

### 阶段 0：全新 OPPO Pad Mini 从零安装（首次必读，只需做一次）

如果你的平板是刚解锁的新机（还没有 `p16 unixnu` 分区和 `16.4 GiB` macOS 系统盘），请先按完整 7 步教程操作（仓库已内置自动化构建与哈希校验脚本）：
**[docs/FIRST_TIME_INSTALL.md · 从零安装与 100% 可复现前置教程（0→1）](docs/FIRST_TIME_INSTALL.md)**

### 阶段 1：日常零写盘内存启动（已完成阶段 0 后）

```bash
# 1. 克隆本公开仓库
git clone https://github.com/GuangYiDing/OPPO-Pad-Mini-macOS-Release.git
cd OPPO-Pad-Mini-macOS-Release

# 2. 按上方「如何进入 GBL Fastboot」4 步操作，待屏幕显示 FASTBOOT MODE 后用 USB-C 线连接电脑
# 3. 先做纯只读前置条件体检（0 写盘，核验 product=canoe 与镜像 SHA-256）
bash scripts/check_prereqs.sh

# 4a. 【仅全新装机第一次启动】初始化 306 GiB 持久化 SHNGDATA Data 卷（切勿日常重复执行）：
bash scripts/boot_macos.sh --init-data

# 4b. 【日常每次启动】运行一键校验 + 解压 + 纯内存启动脚本（绝不写盘、保留全部数据！）：
bash scripts/boot_macos.sh
```

> **初始系统登录凭据**：镜像内预置的初始管理员账户名与密码均为 **`macos`**（用户名：`macos`，密码：`macos`；同样适用于首次 SSH 登录与 `sudo`，建议首次进入桌面后在「系统设置 → 用户与群组」中按需修改密码）。

### 阶段 2：脱离电脑线无损双系统（出门不带线，开机一键选 Android / macOS）

完整分步说明、GPT 分区类型 **`0700` 防踩坑必读红线**、双内核保底部署以及 **1 分钟无损回滚方案**，请务必通读：
**[docs/DUALBOOT_GUIDE.md · 脱离电脑线无损双系统完整教程](docs/DUALBOOT_GUIDE.md)**

---

## 风险说明与免责声明

在下载、引导或部署双系统之前，请务必完整阅读并充分评估以下风险，**确认接受并自行承担全部后果后再行操作**：

1. **解锁 Bootloader 与官方保修 / 安全特性风险**：
   - 解锁 Bootloader 会清除设备数据，可能导致官方保修失效、TEE / Play Integrity / Widevine L1 高清版权认证降级，以及部分银行/政企应用触发环境检测。
2. **机型不匹配与误操作变砖风险**：
   - 本镜像**仅实机验证适配 OPPO Pad Mini（`OPD2515` 12GB/512GB）**，切勿在其他机型或未核验硬件规格的设备上强行启动或写入分区。
   - **严禁**对 `boot_a`、`abl_*`、`xbl_*`、`efisp`（`sde88`）、`persist` 执行 `fastboot flash`、`erase` 或 `format`；部署双系统时若误将 `p17 unixnu_esp` 设为 `EF00`（而非 `0700`），将导致原厂引导配置错乱，必须严格遵守文档操作。
3. **数据丢失风险（务必先备份）**：
   - 任何涉及调整 LUN0 GPT 分区表的脱线双系统部署，均存在因断电、命令输错或扇区边界误判引发 Android `userdata` 或 macOS `Data` 卷数据丢失的风险；操作前**必须**把重要个人数据及原始 GPT/`efisp` 备份到外部电脑。
4. **研究型移植系统稳定性与硬件边界提醒**：
   - 本项目属于社区底层硬件移植，不提供商业级稳定性承诺；尽管已通过长时间压测与 `smmu_err=0` 验收，极端场景下仍可能偶发重启、应用兼容差异或耗电偏高（DP AltMode 视频输出、完整 SS3 深度休眠、摄像头与 USB-C Host 仍在演进中，长时间高负载请注意机身散热与电量，切勿作为唯一主力数据盘）。
5. **知识产权与免责声明**：
   - 本仓库为独立技术研究与个人极客分享，与 **Apple Inc.**、**OPPO** 及 **Qualcomm** 均无任何官方关联、授权或背书。所有脚本、文档与引导件均按“现状（AS IS）”提供，不对任何直接或间接的设备损坏、数据丢失或收益损失承担责任。
