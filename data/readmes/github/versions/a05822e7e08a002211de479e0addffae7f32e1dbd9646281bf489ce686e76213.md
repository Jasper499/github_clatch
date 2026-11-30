<div align="center">
  <img src="docs/icon.png" alt="Reloc Icon" width="96" height="96" />
  <h1>Reloc</h1>
  <p><strong>面向 iPhone 与 iPad 的本机虚拟外设定位模拟工具</strong></p>
  <p>
    基于 Swift 与 Objective-C 构建 · 支持简体中文、繁體中文、英文、日文、韩文与阿拉伯文 · 通过本机虚拟外设实现外设级定位注入
  </p>
  <p>
    <strong>中文</strong> · <a href="./README_en.md">English</a> · <a href="./README_ja.md">日本語</a> · <a href="./README_ar.md">العربية</a>
  </p>
  <p>
    <a href="#停更说明"><img src="https://img.shields.io/badge/Status-Discontinued-6E7781?style=flat-square" height="20" /></a>
    <a href="#系统兼容性"><img src="https://img.shields.io/badge/Platform-iOS%20%7C%20iPadOS%2016.0%2B-0A84FF?style=flat-square" height="20" /></a>
    <a href="#从源码构建"><img src="https://img.shields.io/badge/Stack-Swift%20%7C%20ObjC-F05138?style=flat-square" height="20" /></a>
    <a href="#免责声明与许可证"><img src="https://img.shields.io/badge/License-AGPL--3.0-red?style=flat-square" height="20" /></a>
  </p>
</div>

---

## 停更说明

> [!NOTE]
> **本项目现已停止更新与维护。**
>
> Reloc 始终免费开源且**仅限用于开发调试**，但因近期出现倒卖、灰黑产滥用及部分不可控原因，决定停止更新与维护，后续不再提供新版本发布、系统兼容适配及技术支持。也请大家注意甄别，切勿花钱购买，更请勿将本项目用于任何灰黑产或违法违规用途。

---

## 简介

**Reloc** 是一款运行在 iPhone 与 iPad 本机的外设级定位模拟应用。应用直接通过系统 `CoreAccessories` 在本机创建虚拟外设连接与 iAP2 端点，完成 iAP2 链路同步、MFi-v3 鉴权及 NMEA-0183（`$GPGGA` / `$GPRMC`）报文流式下发，使系统以标准外设 GPS 身份接收实时坐标。

**无需实体外设、无需电脑、无需设备配对文件、无需代理回环、VPN 或依赖 Wi-Fi**，蜂窝网络下同样可单机完成定位注入。

---

## 核心功能

| 模块 | 能力说明 |
| :--- | :--- |
| **定格定位** | 地图点击选点、视野内实时搜索联想（Apple `MKLocalSearch` + OpenStreetMap Nominatim 兜底）、手动输入 WGS-84 / GCJ-02 坐标与海拔、自动查询真实地形海拔、多级反地理编码兜底、选点距真实位置测距与 >15 km 远距离预警、运行中浏览并热更新目标位置 |
| **轨迹模拟** | 支持 **贴路规划**（多途经点沿路规划、长按拖动途经点微调）、**手绘轨迹**（单指描画操场跑道/公园环线，靠近起点自动平滑闭合）与 **GPX 导入/导出**（GPX 1.0/1.1），支持 **中段起跑**（拖动起跑进度条从路线任意位置出发）；内置步行/跑步/骑行/驾车 4 档预设、实时调速与 **配速（min/km）显示**、拟真配速波动与转弯减速、可选 **模拟红绿灯/短暂停顿**；支持单次/折返/闭合循环及 **目标里程 / 目标圈数自动停止** |
| **虚拟摇杆** | 独立 **360° 悬浮虚拟摇杆** 自由漫游模式，支持实时推杆转向、4 档快捷速度与自由调速，支持 **锁定航向自动巡航**（后台持续按锁定方向匀速行进） |
| **多源地图与纠偏** | 默认使用 **Apple 地图（MapKit 原生）** 并内置精确中国大陆多边形 GCJ-02 ↔ WGS-84 双向纠偏（港澳台与海外零偏移）；同时内置免 API Key 的 **全球街道图（Esri） / OpenStreetMap / 全球卫星图** 纯原生 WGS-84 瓦片地图；可选 ±0.6 m 自然微漂移与关闭灵动岛后台提示 |
| **本机直连与防回弹** | 本机虚拟外设通道断线自动退避重连；提供 **一键刷新定位服务（画中画悬浮倒计时，支持自动 7s/18s 或自定义 7s/15s/30s）**；内置 Surge / Shadowrocket / Loon / Clash 安全防回弹代理规则（仅屏蔽 `gs-loc`，保留 Apple 地图与搜索） |
| **长时后台保活** | 纯原生定位后台运行（无静默音频冲突与额外功耗）、事件驱动低唤醒循环、单调时钟防校时卡死、瞬态断线与意外退订自动退避自愈 |
| **快捷指令与自动化** | 提供原生 Apple 快捷指令：**开始虚拟定位**、**开始收藏路线**、**指定坐标定位**（支持 WGS-84/GCJ-02）与 **关闭虚拟定位**（均支持开关画中画浮窗）；同时支持 `reloc://start`、`reloc://route`、`reloc://favorite`、`reloc://stop` URL Scheme |
| **数据与实测** | 收藏夹支持 **分组标签、关键词搜索与完整编辑（坐标/海拔/备注）**；支持收藏与路线 **JSON 整库备份/迁移与去重合并导入**；内置简中、繁中、英、日、韩、阿 6 语切换（含阿拉伯语 RTL 适配）；内置 `CoreLocation` 实测面板与协议日志 |

---

## 与其他定位方案的差异

非越狱 iOS 生态中常见的单机定位工具主要分为三类技术路线：**本机虚拟外设（Reloc）**、**MitM 网络定位改写（MitM 版 Wloc）** 与 **开发者定位模拟（RoamControl 等）**。三者在注入层级、前置依赖、系统标识与策略兼容性上存在本质区别：

| 对比维度 | Reloc（本机虚拟外设） | MitM 类 Wloc（网络定位改写） | RoamControl（开发者定位模拟） |
| :--- | :--- | :--- | :--- |
| **底层原理** | 通过系统 `CoreAccessories` 创建本机虚拟外设与 iAP2 端点，完成 MFi-v3 鉴权后流式注入 NMEA-0183（`$GPGGA` / `$GPRMC`） | 通过代理模块或本地 Packet Tunnel 对 `gs-loc`（`/clls/wloc`）执行 HTTPS 解密（MitM），改写返回的 Wi-Fi / 基站定位坐标 | 通过 `LocalDevVPN` 本地回环与设备配对，调用系统开发者位置模拟服务（与 Xcode `Simulate Location` 同源） |
| **前置环境依赖** | 仅需签名安装 App；**无需电脑、配对文件、VPN/代理回环或 CA 证书**，蜂窝网络可单机运行 | 需第三方代理工具（Surge / Shadowrocket / Loon / QX 等）或内置 Packet Tunnel，且须**安装并完全信任自签 CA 根证书** | 需安装并连接 **`LocalDevVPN`**、完成设备配对（部分系统首次需借助电脑） |
| **VPN 槽位占用** | **不占用**（本地 ≤15 km 无需代理；远距离可选防回弹规则可复用现有代理） | **占用**（依赖代理软件或 Packet Tunnel 接管流量） | **占用**（需保持 `LocalDevVPN` 隧道连接，难以直接与其他代理并存） |
| **`CoreLocation` 来源标识** | `isProducedByAccessory = true`<br>`isSimulatedBySoftware = false`（标准外设 GPS 身份） | `isProducedByAccessory = false`<br>`isSimulatedBySoftware = false`（常规网络定位） | `isProducedByAccessory = false`<br>`isSimulatedBySoftware = true`（系统明确标记为软件模拟） |
| **受信任资产版本 `1014` 影响** | **不受影响**（不进行 HTTPS MitM 解密，可选防回弹规则仅 `REJECT` 拦截） | **受信任资产版本为 `1014` 时失效，此前版本有效** | **不受影响**（不依赖 `gs-loc` MitM 解密） |
| **主要局限** | 需自签/侧载安装；>15 km 远距离受 `CLNmeaScreener` 筛查（需配防回弹规则或关闭 Wi-Fi/飞行模式）；后台受 Jetsam 管控 | **受信任资产版本 `1014` 下 MitM 失效**；高版本 iOS `locationd` 缓存顽固，常需飞行模式或重启清缓存 | 需维护设备配对状态与 `LocalDevVPN` 隧道；系统层面带有 `isSimulatedBySoftware = true` 软件模拟标记 |

---

## 系统兼容性

| 设备 / 系统 | 支持状态 | 说明 |
| :--- | :---: | :--- |
| **iPhone · iOS 16.0+** | 支持 | 已在 iOS 16.0 及以上未越狱真机实测通过 |
| **iPad · iPadOS 16.0+** | 支持 | 已在 iPadOS 16.0 及以上真机实测通过，支持 Wi-Fi 与蜂窝版 iPad |

> 本机虚拟外设通道仍需有效的 **MFi-v3** 凭据才能通过系统的外设鉴权。

---

## 使用方式

1. 打开 Reloc，在 **「定位」** 页通过地图选点、地址搜索或手动输入 WGS-84 坐标（自动匹配地形海拔，也支持手动修改），点击 **开始定位**。
2. 若开始定位后系统位置尚未切换，点击首页的 **「一键刷新定位服务」**，按画中画浮窗提示关闭系统「定位服务」，等待 7 秒后重新开启。
3. 首页显示 **「外设定位已生效」** 后，即可切换到其他 App 使用。
4. 结束时点击 **「停止并恢复」**；若系统仍保留旧位置缓存，可按提示执行恢复真实位置的刷新流程。

> 协议握手与数据 ACK 仅代表报文已送达外设通道，定位是否真正生效请以首页状态或 **「实测与日志」** 页的 `CoreLocation` 实测坐标及外设来源标志为准。
>
> **远距离提示（>15 km）**：本地 15 km 以内定位与轨迹在正常开启 Wi-Fi 与蜂窝网络下即可持续平滑运行；如模拟距离真实位置超过 15 km 的跨城/跨国坐标或轨迹，建议配置下方 **[远距离防回弹代理规则](#远距离防回弹代理规则)**（屏蔽 `gs-loc`，无需断网），或开启飞行模式并在「设置 → 无线局域网」中彻底关闭 Wi-Fi，以避免系统 `CLNmeaScreener` 按附近 Wi-Fi/基站回弹坐标。

---

## 远距离防回弹代理规则

当模拟坐标与真实位置相距 **>15 km**（跨城 / 跨国）时，iOS `locationd` 会通过 `gs-loc.apple.com` 与 `gs-loc-cn.apple.com` 查询附近 Wi-Fi / 基站数据库以复核位置，可能导致外设定位被 `CLNmeaScreener` 拦截、航位推算冻结或回弹。

通过代理工具仅拒绝（`REJECT`）这两个定位校验域名，即可在**保持正常联网、无需开启飞行模式**的前提下大幅提升远距离与长时后台会话稳定性。可在 App 内 **「设置 → 防回弹代理规则」**（或首页 >15 km 预警条右侧 **「代理规则」** 按钮）一键复制或导出模块文件，也可直接添加以下规则：

**Surge（`.sgmodule`）/ Shadowrocket（`.module`）/ Loon（`.plugin`）**

```ini
#!name=Reloc Anti-Snapback
#!desc=Block Apple Wi-Fi/Cell location verification domains (gs-loc) to stabilize long-distance virtual GPS without breaking Apple Maps.

[Rule]
DOMAIN,gs-loc.apple.com,REJECT
DOMAIN,gs-loc-cn.apple.com,REJECT
```

**Clash / Stash / Mihomo**

```yaml
rules:
  - DOMAIN,gs-loc.apple.com,REJECT
  - DOMAIN,gs-loc-cn.apple.com,REJECT
```

**Quantumult X**

```ini
[filter_local]
host, gs-loc.apple.com, reject
host, gs-loc-cn.apple.com, reject
```

> **重要提示**：仅屏蔽 `gs-loc.apple.com` 与 `gs-loc-cn.apple.com` 即可，**切勿**泛域名拦截 `ls.apple.com`，否则会导致 Apple 地图底图加载、地点搜索与沿路规划失效。启用规则后，如系统已有旧网络缓存，配合执行一次「一键刷新定位服务」效果最佳。

---

## 快捷指令

Reloc 提供 4 项 iOS 原生 **Apple 快捷指令（App Intents）**，均支持开关「显示画中画刷新浮窗」并支持 `reloc://` URL Scheme：

| 动作名称 | 功能说明 |
| :--- | :--- |
| **开始虚拟定位** | 弹窗选择收藏地点（或固定某点）→ 启动虚拟外设定位 → 可选拉起刷新倒计时浮窗并跳转系统「定位服务」页清除缓存（同时输出 `prefs:root=Privacy&path=LOCATION`） |
| **开始收藏路线** | 直接加载并启动一条已收藏的轨迹路线，可选弹出刷新浮窗并跳转系统「定位服务」页 |
| **指定坐标定位** | 直接传入任意经纬度（支持 WGS-84 与 GCJ-02）与海拔启动虚拟外设定位，适合 NFC 与自动化联动 |
| **关闭虚拟定位** | 断开虚拟外设通道 → 可选拉起恢复倒计时浮窗并跳转系统「定位服务」页清除残留缓存，快速切回本机真实 GPS |

> 建议在系统设置中将 Reloc 的定位权限设为 **「始终」**，以保证切换至其他 App 或锁屏后的长时后台稳定性。

---

## 从源码构建

### 环境要求

- macOS 与 Xcode
- [XcodeGen](https://github.com/yonaskolb/XcodeGen)（`brew install xcodegen`）

项目采用纯 Swift + Objective-C 实现，无需 Rust 或额外桥接库。

### 1. 准备 MFi-v3 凭据

自行准备有效的 MFi-v3 凭据并放入以下本地路径（已配置 `.gitignore`，请勿提交到仓库）：

- `Reloc/Resources/MFi/certificate.p7b`
- `Reloc/Resources/MFi/identity.pk8`

### 2. 生成工程并构建

```bash
xcodegen generate

xcodebuild build \
  -project Reloc.xcodeproj \
  -scheme Reloc \
  -configuration Release \
  -sdk iphoneos \
  -derivedDataPath build/DerivedData \
  CODE_SIGNING_ALLOWED=NO
```

### 3. 打包未签名 IPA（可选）

```bash
rm -rf build/Payload && mkdir -p build/Payload
ditto build/DerivedData/Build/Products/Release-iphoneos/Reloc.app build/Payload/Reloc.app
(cd build && zip -qr Reloc.ipa Payload)
```

在 Xcode 中配置自己的签名直接安装，或对打包后的 `build/Reloc.ipa` 自行签名安装。应用 Bundle ID 为 `dev.reloc.ios`，显示名称为 `Reloc`。

---

## 常见问题

<details>
<summary><strong>1. 开始定位或停止定位后，系统位置没有立刻切换 / 恢复？</strong></summary>

定位数据进入 `locationd` 后仍可能受到系统筛选与缓存策略影响：

- **开始定位后未切换**：点击首页的 **「一键刷新定位服务」**，按画中画浮窗提示关闭系统「定位服务」7 秒后再重新开启，即可促使系统立即切换到外设定位源。
- **停止定位后仍停留在旧位置**：Reloc 停止时会释放本机外设端点并恢复本机定位；若室内弱信号下系统仍缓存上次位置，使用停止后的刷新流程即可恢复真实定位。
</details>

<details>
<summary><strong>2. 为什么协议日志显示握手 / ACK 成功，但地图位置没有变化？</strong></summary>

iAP2 握手与 NMEA ACK 仅表示数据已成功发送至本机虚拟外设通道，不代表 `locationd` 已采纳该坐标作为当前定位源。请结合首页状态和 **「实测与日志」** 页的 `CoreLocation` 实测数据与 `isProducedByAccessory` 标志判断，必要时执行一次定位服务刷新。
</details>

<details>
<summary><strong>3. 为什么默认 Apple 地图在中国大陆会显示「高德地图」？</strong></summary>

受中国大陆测绘合规要求影响，iOS 原生 `MapKit` 在中国大陆环境下会自动使用高德地图底图与角标。如需无高德字样的纯国际 WGS-84 地图，可在地图右侧图层按钮或 **「设置」** 页切换为 **全球街道图 / OpenStreetMap / 全球卫星图**（全部免 API Key）。
</details>

<details>
<summary><strong>4. 为什么轨迹定位不生效、出发后不动或中途回弹？</strong></summary>

轨迹定位不生效通常由以下两类系统机制引起：

1. **尚未在起点完成外设锁定**：为避免系统还未切换到外设源就空跑路线，Reloc 启动轨迹后会先在起点高频发送 NMEA，直到 `CoreLocation` 实测确认外设来源（`isProducedByAccessory = true` 且与起点误差 `< 25 m`）后才会真正开始沿轨迹推进；若一直提示「等待锁定起点」，请先执行一次定位服务刷新。
2. **iOS 底层 `CLNmeaScreener` 远距离筛查拦截**：`locationd` 在接收外设 NMEA 时，会持续比对手机扫描到的附近 **Wi-Fi（约 15 km 阈值）** 与 **蜂窝基站 / LAC（约 1.4 km ~ 149 km 阈值）**：
   - **本地 15 km 以内轨迹**：正常开启 Wi-Fi 与蜂窝网络即可持续平滑移动；
   - **超过 15 km 的跨城 / 跨国轨迹**：一旦系统扫描到附近 Wi-Fi 或基站与模拟坐标距离过远，后续移动点位会被 `CLNmeaScreener` 拦截并退化为 `@ClxADL` 航位推算冻结或直接回弹到真实位置（此时 Reloc 会自动原地暂停等待重新锁定）。

**解决方法**：模拟距离真实位置 **超过 15 km** 的连续轨迹时，推荐启用 **[远距离防回弹代理规则](#远距离防回弹代理规则)**（在 Surge / Shadowrocket / Loon / Clash / Quantumult X 中 `REJECT` `gs-loc.apple.com` 与 `gs-loc-cn.apple.com`，可保持正常联网）；或开启 **飞行模式** 并在「设置 → 无线局域网」中彻底关闭 Wi-Fi（控制中心关闭仍会扫描），即可稳定持续沿道路移动。
</details>

<details>
<summary><strong>5. 为什么远距离（跨城 / 跨国）定位刷新后仍然不生效？</strong></summary>

画中画浮窗给出的 **7 秒倒计时** 仅是常规近距离场景下的参考时长，**不要完全死守 7 秒提示**：

- 远距离切换坐标时，iOS `locationd` 对本机真实 GNSS、Wi-Fi 与基站融合缓存的保留周期更长，仅关闭 7 秒后立即重新打开，系统仍可能沿用旧缓存并拒绝新的外设坐标。
- **解决方法**：如果重新开启「定位服务」后位置没有切换成功，请**再次关闭系统「定位服务」，耐心等待更长的时间（例如 15–30 秒，必要时可延长至 45–60 秒，或在设置中将画中画刷新倒计时调整为自动 7s/18s 或 15s/30s）后再重新启用**；若依然受附近网络干扰回弹，请启用 **[防回弹代理规则](#远距离防回弹代理规则)**，或在「设置 → 无线局域网」中彻底关闭 Wi-Fi / 开启飞行模式后再试。
</details>

<details>
<summary><strong>6. 为什么不能无限期长时间在后台运行（挂机一段时间后可能中断）？</strong></summary>

Reloc 的本机虚拟外设通道直接运行在 App 进程内，受非越狱 iOS 系统后台管控机制制约，无法像越狱系统守护进程（daemon）一样永久常驻：

1. **系统内存回收（Jetsam）**：在后台挂机期间，若前台使用相机、大型游戏、视频剪辑等高内存占用应用，iOS 会优先清理后台应用进程；一旦 Reloc 被系统终止，虚拟外设通道即刻断开，系统会逐步切回真实 GPS。
2. **后台定位权限与休眠策略**：若未将定位权限设为 **「始终」**，或设备开启了 **低电量模式**、长时间锁屏进入深度休眠，系统（RunningBoard / CoreLocation）会主动挂起或回收后台定位资格。
3. **后台周期性网络重校验**：长时间挂机时，系统 `locationd` 仍会定期通过 Wi-Fi / 蜂窝基站复核位置，远距离坐标可能因此被重新拦截或回弹。

**延长稳定运行时间的建议**：

- 在系统设置中将 Reloc 的定位权限设为 **「始终」** 并保持 **「精确位置」** 开启；
- 远距离（>15 km）长时挂机建议开启 **[防回弹代理规则](#远距离防回弹代理规则)**（屏蔽 `gs-loc.apple.com` 与 `gs-loc-cn.apple.com`）；
- 关闭 **低电量模式**，挂机期间尽量减少切换高内存消耗应用；
- 在设置页开启 **「自然微漂移」**，并可将 NMEA 发送间隔适当调大至 **2.0–3.0 秒** 以降低后台 CPU 唤醒频率与功耗；
- 若会话意外被系统回收，重新打开 Reloc 首页后可直接点击 **「恢复」** 一键续接上次定位。
</details>

<details>
<summary><strong>7. 为什么配置了 <code>gs-loc</code> 代理规则后，远距离定格定位仍可能出现 <code>dead_reckoning_screening_block</code> 并回弹？</strong></summary>

日志中的 `dead_reckoning_screening_block` **不是**运动传感器/陀螺仪检测，而是 `CLNmeaScreener` 拦截外设 NMEA 后，`locationd` 的 `@ClxADL` 航位推算模块在 10–30 秒内滑行、垂直精度持续膨胀（`>= 20 m`）并最终回退真实位置的表现；**无论是定格定位还是轨迹模拟，超过 15 km 都会经过同一套筛查机制**。

代理规则可屏蔽 `locationd` 联网查询新瓦片，但在跨城/跨国场景下仍有三种绕开网络的触发途径：

1. **本机离线缓存**：`locationd` 已在本地持久化缓存常驻地（家/公司）的附近 Wi-Fi BSSID 与基站/LAC 瓦片，断网也能命中；
2. **系统守护进程绕过代理**：`locationd` 属于系统进程，若代理软件未接管系统全局流量，校验请求可能直连；
3. **本机双频 GNSS 信号**：靠近窗边或户外时，本机卫星芯片无需网络即可搜星并与远距离 NMEA 冲突。

**最稳操作建议**：

- **务必前往「设置 → 无线局域网」彻底关闭 Wi-Fi**（仅在控制中心点击关闭只是断开当前连接，后台仍会持续扫描附近 Wi-Fi 触发筛查）；
- 需要最高稳定性时，在室内远离强卫星信号处同时开启 **飞行模式 + 设置内彻底关闭 Wi-Fi**；若缓存极其顽固，可先关闭系统「定位服务」并重启手机一次，开机后再开启 Reloc 并打开定位服务。
</details>

<details>
<summary><strong>8. 自签安装或导入 IPA 时报错损坏 / Bundle ID 不匹配（如 <code>does not match "Reloc.i"</code>）怎么办？</strong></summary>

在 iOS 上直接通过 **Safari** 下载 GitHub Release 中的 `.ipa` 文件时，部分系统版本存在概率性的下载截断/损坏问题，导致导入 AltStore、SideStore、LiveContainer 或其他自签工具时提示安装包损坏或 Bundle ID 不匹配。

- **解决方法**：避免使用 iOS Safari 直接下载 IPA，改用 **Chrome、电脑端浏览器或第三方下载工具** 重新下载，确认文件完整后再导入签名工具安装。
</details>

<details>
<summary><strong>9. 为什么「一键刷新」跳转到了设置首页而不是「定位服务」？可以全自动开关定位吗？</strong></summary>

- **无法自动开关定位服务**：iOS 沙盒严格禁止未越狱第三方 App 修改系统的「定位服务」总开关，因此每次切换远距离坐标或清除顽固缓存时仍需手动开关一次。
- **无法直接从 App 跳进子菜单**：iOS 18 及更新系统限制第三方 App 直接打开 `App-Prefs:` / `prefs:` 深度链接，因此 App 内按钮只能跳转到系统设置。
- **一步直达方案**：使用 Reloc 内置的 **Apple 快捷指令**（或在 **「设置 → 快捷指令」** 一键复制 `prefs:root=Privacy&path=LOCATION`），在系统「快捷指令」App 中配合「打开 URL」动作即可一步直达「隐私与安全性 → 定位服务」。
</details>

<details>
<summary><strong>10. 找不到 MFi-v3 凭据怎么办？新版为什么没有「设备连接 / 配对」页了？蜂窝网络能用吗？</strong></summary>

- **普通用户无需自行准备凭据**：GitHub Releases 中已提供可直接签名安装的预编译未签名 IPA；仅从源码自行编译时才需开发者自行向 Apple 申请并放入本地 `certificate.p7b` / `identity.pk8`。
- **新版已彻底去除配对与回环**：自 v1.0.3 起 Reloc 改用本机虚拟外设方案，底部 Tab 固定为「定位 / 设置 / 实测与日志」，**不再需要配对文件（`.plist` / `.rppairing`）、电脑、LocalDevVPN 或任何代理回环**。
- **支持蜂窝网络**：单机在 4G/5G 蜂窝数据下即可直接运行，无需连接 Wi-Fi。
</details>

<details>
<summary><strong>11. 如何隐藏顶部的蓝色定位状态栏 / 灵动岛胶囊？为什么系统设置里没有「后台 App 刷新」开关？</strong></summary>

- **隐藏灵动岛 / 蓝条**：先到系统 **「设置 → 隐私与安全性 → 定位服务 → Reloc」** 将权限设为 **「始终」**，再回到 Reloc 的 **「设置」** 页关闭 **「灵动岛 / 后台定位指示器」** 即可（若仅授予「使用 App 期间」，系统会强制显示蓝条无法隐藏）。
- **没有「后台 App 刷新」开关属于正常**：Reloc 依靠系统原生 **后台定位模式（`UIBackgroundModes: location`）** 维持后台运行，不依赖「后台 App 刷新」，只要保持定位权限为 **「始终」** 即可。
</details>

<details>
<summary><strong>12. 在 LiveContainer 等环境中，或通过「分享到 Reloc」导入 GPX / JSON 备份没反应怎么办？</strong></summary>

- 最新版已全面改用原生 UIKit `UIDocumentPickerViewController`（复制模式）并关闭原地文件访问权限，同时注册了 `.gpx` / `.xml` / `.json` 文档类型，支持按扩展名与文件内容自动识别；无论是应用内选择文件，还是从微信、文件、隔空投送直接分享到 Reloc，均会在沙盒内自动拷贝导入并切回地图页展示。
- 若之前在旧版或 LiveContainer 中遇到文件置灰、点击无反应或分享无响应，请升级至最新版 IPA；导入新 GPX 路线前请先停止正在运行的轨迹会话。
</details>

<details>
<summary><strong>13. 是否支持 iOS 15 或越狱 / 巨魔设备？</strong></summary>

Reloc 最低支持 **iOS / iPadOS 16.0+**，不兼容 iOS 15（缺少所需系统 API 与 SwiftUI / AppIntents 能力）。iOS 15 越狱或巨魔用户可直接使用对应系统的底层定位工具。
</details>

<details>
<summary><strong>14. 为什么在部分特定 App 中无法使用，或提交的 Issue 被直接关闭？</strong></summary>

Reloc 仅面向外设定位通信协议研究、应用开发调试与常规测试场景，**不对任何涉及打卡、规避风控/规则校验或其他违反相关规定与目标平台条款的使用场景提供适配与支持，相关咨询或 Issue 反馈将一律不予处理并直接关闭**。此外，本项目现已停止更新与维护，不再处理新的 Issue 或提供技术支持，遇到使用问题请优先查阅本文档及上述常见问题自行排查。
</details>

---

## 免责声明与许可证

> **免责声明**：本项目仅用于外设定位通信协议研究、应用开发调试与自动化测试。使用者须严格遵守所在地区法律法规及目标服务的使用条款，因滥用本软件产生的一切后果由使用者自行承担。

本项目依据 **GNU Affero General Public License v3.0 (`AGPL-3.0-only`)** 开源发布，完整条款请参阅 [LICENSE](./LICENSE)。任何基于本项目的修改版本在分发或通过网络提供交互服务时，均须在相同 AGPL-3.0 协议下公开完整对应源代码。
