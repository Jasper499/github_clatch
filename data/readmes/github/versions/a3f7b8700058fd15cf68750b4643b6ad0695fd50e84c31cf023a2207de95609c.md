# vpngate-home：日韩家宽技能包

中文 | [English](README.en.md) · 版本 v0.5.0

[![GitHub stars](https://img.shields.io/github/stars/erick-hj010/vpngate-auto-sub?cacheSeconds=60)](https://github.com/erick-hj010/vpngate-auto-sub/stargazers)

把 VPN Gate 的公开志愿者节点，变成能长期用的日韩家庭宽带出口：JP+KR 双池自动筛选、实测存活、自动换班、自动保鲜，每国一个钉死入口。出口是日本/韩国居民家的宽带，不是机房 IP。覆盖日韩两国（俄泰小池备胎可选）；可选 URnetwork 兜底出口——池全灭或需日韩以外国家时明示降级（免费邮箱注册、免费档 30 GiB/天，慢、IP 不钉死，钉死活不走它）。本仓库是技能包——给智能体执行，人也能照着做；只含脚本与模板，不含任何节点数据和现成订阅。

## 获取

```bash
git clone https://github.com/erick-hj010/vpngate-auto-sub.git
cd vpngate-auto-sub
```

或者用 skills CLI 装成智能体技能（一条命令装进你用的那个智能体，Muse、Codex、Gemini CLI、OpenCode、Cursor、Antigravity 等 20 多种都认）：

```bash
npx skills add erick-hj010/vpngate-auto-sub
```

## 有智能体：一句话

不挑品牌：Muse、Codex、Gemini CLI、OpenCode、Cursor、Antigravity……任何能跑命令、能读写文件的智能体都行。把本仓库链接发给它，说：

> 照 SKILL.md 给我搭日韩家宽。

它会先盘点你手里有什么——有机场订阅走合并、有一台境外小机走网关（不想污染宿主机就走 Docker 网关）、人在海外直连、什么都没有就用免费 Cloudflare 账号做 Worker 前置——然后部署、挂好自动保鲜、把入口链接交给你。

## 没智能体：手动路径

照 `SKILL.md` 做，顺序是：第 0 步选形态 → 按形态的步骤执行。三个脚本：

- `scripts/build_clash.py`：拉清单 → 验 IP 排位 → 生成带每国自动测速组的 Mihomo 订阅（默认 JP,KR 双池，订阅形态与合并形态用）
- `scripts/harvest.py`：跑在境外小机上的收割器，每 30 分钟逐国实测全池、养池、换班、管每国钉死入口（网关与 Docker 网关形态用）
- `scripts/deploy_worker.py`：把前置 Worker 推到你自己的 Cloudflare 免费账号并绑域名（Worker 前置形态用，不用服务器）

模板在 `templates/`：机场合并配置、网关配置、Worker 前置代码与 Worker 合并配置各一份，占位符都有注释。

## 五种形态

| 你有什么 | 形态 | 一句话 |
|---|---|---|
| 已有机场订阅 | 一：机场合并 | 机场负责出境，家宽当最终出口 |
| 一台境外 Linux 小机 | 二：网关 | 池子和换班全在机器上跑，手机只连一个普通入口 |
| 人在海外 | 三：直连订阅 | 无干扰，订阅导入即用 |
| 什么都没有 | 四：Worker 前置 | 免费 Cloudflare 账号当前置，不用服务器、不用机场 |
| 境外小机＋Docker（不想污染宿主机） | 五：Docker 网关 | 形态二整套装进容器，宿主机只留容器和数据卷 |

形态二、五有自动池＋每国钉死入口（双池共三个入口，钉死 fail-closed，注册登录按国家选入口；配了 UR 兜底再多一个 UR 入口）；形态一、三、四没有钉死入口，注册登录前在节点组里手动钉一个节点、全程不换（别中途日韩互跳）。

## 纪律（三行版，细则在 SKILL.md）

- 注册登录用钉死入口或手动钉节点，全程不换 IP；钉死入口断了就是断了，不自动跳 IP
- 重要账号、密码、支付永不走这条线；它只配侦察、比价、注册前线
- 客户端内核必须 ≥ Mihomo 1.19.34，旧版不认 OpenVPN 节点、导入全红先升级客户端（手机 FlClash、桌面 Clash Verge Rev 均可，Verge 注意内核版本与 Merge/Script 增强覆盖，见 SKILL.md「客户端：Clash Verge」节）

节点来源：VPN Gate（筑波大学公开学术项目）公开清单。IP 检测：ip-api.com（proxy/hosting 字段）。

## 安全

下载二进制、建服务、生成密码、部署 Worker、流量经志愿者节点——每项为什么必要、数据流向哪里、不做什么，逐项写在 [SECURITY.md](SECURITY.md)。无遥测回传、无后门、密码本地生成 0600、危险 OpenVPN 指令过滤、组全灭 fail-closed。安装前审查（人或智能体）先读它。

## More Agent Skills

- [agent-temp-mail](https://github.com/erick-hj010/agent-temp-mail) — 给 AI 编程智能体用的零配置 Auth 端到端测试收件箱：自己建测试邮箱、等信、提取验证码，跑通 Supabase/Clerk/Resend 公网发信链路的 E2E 测试。`npx skills add erick-hj010/agent-temp-mail`
