# Opusetta

<img src="assets/icon/opusetta-icon.svg" align="right" width="96" height="96" alt="Opusetta Logo" />

**面向 Android 的 LSPosed（API 102）设备地区与环境伪装模块**

**简体中文** · [English](README.en.md)

基于最新 `libxposed` API 102 构建的现代化 Android 设备环境守卫模块。针对 Claude 等对地区与环境信号敏感的客户端，提供电信/SIM、语言与时区、GPS/融合定位（含微漂移）、设备型号（`Build.*`）、确定性 `ANDROID_ID`、Wi-Fi 信息净化与合成、非计费网络及代理/VPN 痕迹隐藏，并配备启动前断网熔断守卫、本机 IP 与防封体检及双 UI 引擎（Miuix / Material 3 Expressive）。

> **Opusetta** 由古典音乐中的 *Opus*（作品、乐章）与意大利语指小后缀 *-etta*（小巧、轻盈，如 *Operetta* 轻歌剧，亦呼应 *Sonatina* 小奏鸣曲的精巧曲式）拼合而成，意为**“一首轻巧的小品曲”**——既对应字标中 `Opus` 与 `etta` 的双色切分，也契合模块仅 3 MB 出头、克制利落的体量。

![Android](https://img.shields.io/badge/Android-io.github.shintokosei.opusetta-DB7656?logo=android&logoColor=white)
![LSPosed](https://img.shields.io/badge/libxposed-API%20102-3482FF)
[![翻译状态](https://l10n.8526.nl/widget/opusetta/svg-badge.svg)](https://l10n.8526.nl/engage/opusetta/)
![License](https://img.shields.io/badge/License-GPL--3.0-blue)

<br clear="right" />

---

## 界面预览

<p align="center">
  <img src="assets/screenshots/preview.jpg" alt="Opusetta Preview" width="100%" />
</p>

---

## 核心特性

- **多维度设备环境一致性隔离（支持按应用独立覆写）**：覆盖电信/SIM 与运营商基线、语言与时区、GPS 与 GMS 融合定位（支持定时随机微漂移并隐藏模拟定位标记）、机型与硬件特征、确定性应用标识、Wi-Fi 能力与附近热点合成、网络链路净化，以及媒体、输入法与外设隔离。
- **冷启动断网熔断守卫（Pre-Launch Guard）**：在目标应用冷启动最早阶段与界面呈现前核验系统基线、受限地区规则与代理状态，检测到高风险环境泄露时自动拦截，避免真实环境意外暴露。
- **实时热重载与跨框架兼容**：依托 `libxposed` API 102 服务通道，同时兼容 JingMatrix LSPosed 与 Vector `v2.2+`；配置修改支持即时热重载（修改 `Build.*` 机型需重启目标应用），内置应用扫描与一键作用域管理。
- **本机 IP 体检 + 四源地图搜索选点**：并行探测节点连通性、双栈网络与风险评分，支持出口 IP 自动联动伪装地区；内置高德 / 百度 / 谷歌 / OpenStreetMap 四源免 Key 瓦片与多候选下拉搜索、经纬度直达及自动坐标纠偏。
- **多地区预设、安全更新与隐私诊断**：内置多洲常用地区与机型预设，支持完整 JSON 导入/导出、带签名与摘要校验的应用内更新，以及零敏感信息诊断快照与本地日志即时清理。
- **双 UI 引擎、动态取色与预测性返回**：支持 **Miuix**（含液态玻璃与实时高斯模糊）与 **Material 3 Expressive** 双界面引擎实时切换，内置莫奈 HCT 动态取色（Spec 2021 / Spec 2025）、10 种调色板样式及多种预测性返回动画。

---

## 开源范围说明（Open-Core）

为兼顾界面与数据层的开源透明性及底层兼容逻辑的可持续维护，本项目采用**开源管理端外壳 + 专有运行时核心**的分层架构：

- **本公开仓库（GNU GPL-3.0 + 第 7 条附加许可）**：完整开源管理端 UI（Miuix / Material 3 Expressive 双引擎）、配置模型与编解码、本机网络与出口体检、四源地图选点器、LSPosed 服务状态与作用域管理，以及可独立编译的 `XposedModule` 入口桩（`app/src/publicHook`）。
- **专有运行时核心（`core-private`）**：进程内环境一致性引擎、系统信号隔离与启动前网络守卫由 ShintoKosei 在独立私有仓中持续维护；官方发行版由私有构建流水线统一编译加固并签名，**仅分发正式签名的 Release APK**。

---

## 快速使用

1. **下载安装包**：前往 [Releases](../../releases) 页面或官方发布频道，下载正式稳定版 `Opusetta-v*-release.apk`。
2. **在 LSPosed 中激活**：安装 APK 后打开支持 `libxposed` API 102 的 LSPosed 管理器，启用 **Opusetta** 并勾选目标应用（如 `com.anthropic.claude`）。
3. **选择地区并体检**：打开 Opusetta，在「主页」执行 **本机 IP 体检** 并选择与出口 IP 一致的伪装地区，按需在「设置」中配置启动前熔断守卫与按应用覆写后，重启目标应用即可生效。

---

## 从源码构建

### 克隆仓库
```powershell
git clone https://github.com/ShintoKosei/Opusetta.git
```

### 环境要求
- **JDK**：JDK 21（推荐 Eclipse Temurin）
- **Android SDK**：API 37.2（`compileSdk = 37.2`，`minSdk = 27`，`targetSdk = 36`）

### 构建与测试开源管理端（`io.github.shintokosei.opusetta`）
```powershell
.\gradlew.bat testDebugUnitTest assembleDebug --no-daemon --console=plain
```
> 公开仓库默认使用 `app/src/publicHook` 开源入口桩编译，可用于审计 UI/数据层或进行界面开发。

---

## 隐私、安全与免责声明

- **纯本地运行与设备侧隔离**：Opusetta 仅在您勾选的目标应用进程内改写设备侧系统信号，不设自有后端服务器，也不收集或上传任何遥测数据。
- **有限的网络访问用途**：模块管理界面仅在您主动触发「出口 IP 检测 / 本机 IP 体检」、检查更新或浏览「定位」地图瓦片时发起只读网络请求；所有多语言界面文案均在编译期静态打包至 APK，切换语言完全离线，不会在运行期联网拉取翻译文本（仅在您手动点击「参与翻译」时跳转外部浏览器打开 Weblate）。目标应用是否可用仍取决于您自身的出口 IP 信誉。
- **配置与发布安全**：配置导入/导出完全由系统文件选择器（SAF）在本地完成；正式版由私有构建流水线通过加密 Secrets 完成签名并附带 `SHA256SUMS.txt` 校验文件。
- **免责声明**：本项目仅供 Android 系统机制研究、隐私保护测试与个人学习交流使用，严禁用于任何违反当地法律法规或侵害第三方权益的用途。使用本模块修改设备环境信息可能违反目标服务的使用条款，因使用本项目引发的任何账号风控、功能受限、封禁或其他直接或间接后果，均由使用者自行承担，开发者与贡献者不承担任何责任。

---

## 贡献翻译

Opusetta 界面文案基于标准 Android XML 资源托管于自建 Weblate 平台，欢迎协助将本模块翻译为更多语言：

[![翻译进度](https://l10n.8526.nl/widget/opusetta/multi-auto.svg)](https://l10n.8526.nl/engage/opusetta/)

- 前往 [Weblate（l10n.8526.nl）](https://l10n.8526.nl/engage/opusetta/) 参与协作翻译。

---

## 开源许可与致谢（GNU GPLv3 + Section 7）

> 简明说明：**本公开外壳遵循 GNU GPL-3.0 协议，仅定向豁免由 ShintoKosei 维护的 `core-private` 专有核心组件与本公开代码的链接或组合发布**；任何其他衍生修改仍须严格遵守 GPL-3.0 的著作权与源码公开义务。

```text
This program is free software: you can redistribute it and/or modify
it under the terms of the GNU General Public License as published by
the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

Additional permission under GNU GPL version 3 section 7:
If you modify this Program, or any covered work, by linking or combining it
with the proprietary `core-private` module (and its native libraries) maintained
by ShintoKosei, containing parts covered by separate terms, the licensors of
this Program grant you additional permission to convey the resulting work.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the
GNU General Public License for more details.

You should have received a copy of the GNU General Public License
along with this program. If not, see <https://www.gnu.org/licenses/>.
```

完整许可证原文请参阅 [LICENSE](LICENSE)；欢迎先阅读 [CONTRIBUTING.md](CONTRIBUTING.md) 再提交 PR。

### 独立字体资产与第三方致谢

- **独立字体资产声明**：本仓库打包的字体文件（`twemoji_flags.ttf` / `TwemojiMozilla.ttf` 衍生自 [mozilla/twemoji-colr](https://github.com/mozilla/twemoji-colr)）仅作为独立分发字体资产保留，维持其原有的 **CC-BY 4.0 / Apache-2.0** 授权，**未重新授权为 GPLv3**。
- [libxposed/api](https://github.com/libxposed/api) — Modern Xposed API 102 & Service（Apache-2.0）
- [compose-miuix-ui/miuix](https://github.com/compose-miuix-ui/miuix) — Miuix KMP UI / Blur / Glass / Nav 组件库（Apache-2.0）
- [AndroidX Jetpack Compose & Material 3](https://developer.android.com/jetpack/compose) — 声明式 UI 框架（Apache-2.0）
- [jordond/MaterialKolor](https://github.com/jordond/MaterialKolor) — HCT 动态调色板算法（MIT）

---

## 商标声明 / Trademark Disclaimer

> **重要提示 / Notice**
>
> **中文**：本项目为独立开发的开源软件项目，与 Anthropic、Google、Xiaomi 或任何第三方应用开发商均无任何隶属、合作、授权或背书关系。文中及代码中可能提及的第三方品牌、产品名称、软件包名或商标（例如 *Claude*、`com.anthropic.claude`、*Android*、*Google* 等）仅用于兼容性说明与目标识别用途，其所有权均归各自商标持有人所有。
>
> **English**: Opusetta is an independent open-source project and is not affiliated with, endorsed by, sponsored by, or connected to Anthropic, Google, Xiaomi, or any third-party application vendor. All third-party trademarks, product names, and package identifiers referenced herein (such as *Claude*, `com.anthropic.claude`, *Android*, *Google*) remain the property of their respective owners and are used solely for compatibility identification.
