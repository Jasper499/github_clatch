# Google One 多商品订阅链路 · 复现笔记

> **免责声明**：本项目为技术研究与排错记录，仅适用于你本人拥有的账号与合规支付方式。文中行为都是特定时间点的实测结果，平台策略随时可能变化。不鼓励也不授权任何违反服务条款的使用方式，作者不对使用后果承担责任。不同意请立即停止阅读。

围绕 Google Play 多商品订阅（基础项 + 附加项）的链路研究：
从低价组合起步，通过 item 级换购把计划项换成高阶项，最后移除基础项使权益真正生效。

## 下载

不想 clone 就直接拿发行版：

| 包 | 内容 |
|---|---|
| [g1-tool-v0.1.0.zip](https://github.com/RX-003/g1-multiline-research/releases/download/v0.1.0/g1-tool-v0.1.0.zip) | 控制台工具（Windows）：3 个入口 + 18 个脚本 + 说明 + 状态文件示例 |
| [g1-docs-v0.1.0.zip](https://github.com/RX-003/g1-multiline-research/releases/download/v0.1.0/g1-docs-v0.1.0.zip) | 操作手册 + 踩坑清单，纯文本 |

其他版本见 [Releases](https://github.com/RX-003/g1-multiline-research/releases)。`module_910.apk` 没放进包里，怎么准备写在包内 `modules/HOWTO.txt`。

## 内容

| 文件 | 用途 |
| --- | --- |
| [docs/RUNBOOK.md](docs/RUNBOOK.md) | 操作手册：环境自检 → 资格闸门 → 三阶段下单 → 权益验证 → 故障处理 |
| [docs/PITFALLS.md](docs/PITFALLS.md) | 踩坑清单：现象 / 根因 / 处理 |
| [tool/](tool/) | Windows 控制台工具：菜单 / 单步注入 / 自检 / 状态同步 / 稳定验证 |
| [scripts/selfcheck.sh](scripts/selfcheck.sh) | 环境自检命令集 |

## 怎么用

- 要跑链路：把 `docs/RUNBOOK.md` 从头走一遍，闸门不过就别往下
- 要真操作：`tool/` 双击 `start.cmd`，装法和前提见 [tool/README.md](tool/README.md)
- 自己排错：查 `docs/PITFALLS.md` 的现象对照表

## 三条最重要的结论

1. Play 显示有高阶订阅 **不等于**权益已开通，唯一判据是 Google One 应用首页的「当前方案」
2. 基础项不移除，权益不生效——会员等级按订阅的基础项判定
3. 第三步的顺序是**先在 Play 关掉「自动续费」（取消订阅）再拉起收银台**；顺序反了会 `responseCode 6`、收银台秒退

## License

MIT
