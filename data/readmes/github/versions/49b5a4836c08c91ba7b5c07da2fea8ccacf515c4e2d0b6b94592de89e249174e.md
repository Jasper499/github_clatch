<div align='center'>
  <img src="./docs/assets/site/How-Agentic.png" alt="How-Agentic Banner" width="100%">
  <h1>How-Agentic</h1>
  <h3>🐋 《从零开始设计智能体》</h3>
  <p><em>从基本概念到系统构建，从上下文组织到环境交互，理解并设计能够行动的智能体</em></p>
  <img src="https://img.shields.io/github/stars/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub stars"/>
  <img src="https://img.shields.io/github/forks/datawhalechina/how-agentic?style=flat&logo=github" alt="GitHub forks"/>
  <a href="https://github.com/datawhalechina/how-agentic"><img src="https://img.shields.io/badge/GitHub-Project-blue?style=flat&logo=github" alt="GitHub Project"></a>
  <a href="https://datawhalechina.github.io/how-agentic/zh/"><img src="https://img.shields.io/badge/%E5%9C%A8%E7%BA%BF%E9%98%85%E8%AF%BB-Online%20Reading-green?style=flat&logo=readthedocs&logoColor=white" alt="在线阅读 · Online Reading"></a>
  <img src="https://visitor-badge.laobi.icu/badge?page_id=datawhalechina.how-agentic&left_color=%23555&right_color=%23007ec6" alt="访问计数 · Visitors">
</div>


## 🎯 项目介绍

> <em>很多小伙伴在看完 Datawhale 开源项目：[Hello-Agents 从零开始构建智能体](https://github.com/datawhalechina/hello-agents) 后，感觉意犹未尽，想要深入了解智能体为什么能够行动，以及有哪些值得继续探索的研究方向。How-Agentic 希望帮助大家对智能体的理解更进一步。</em>

&emsp;&emsp;2025 年被称为“Agent 元年”，而 2026 年已经迸发出许多与智能体相关的应用。此前，[Hello-Agents](https://github.com/datawhalechina/hello-agents) 系统梳理了 2025 年的智能体核心知识，2026 年 5 月发布的 [Agent Learning Hub](https://github.com/datawhalechina/Agent-Learning-Hub) 则整理了一份精炼的学习路线与开源项目索引。顺着这条脉络，我们希望在 How-Agentic 中把 2026 年的新知识点与代表性应用继续补齐并讲解清楚。

&emsp;&emsp;与此同时，借助 AI 工具学习已经是最便捷、高效的途径。既然如此，现在再写一本教程的意义在哪里？我更愿意把 <strong>How-Agentic：《从零开始设计智能体》</strong> 称为一本<strong>学习手册</strong>。它期望以简洁的语言梳理智能体相关知识点，保持较强的可操作性，并在下篇拆解几个当下热门的智能体应用的制作方法与核心知识点。学习过程中，我们也<strong>强烈建议大家配合 AI 工具边学边做</strong>。

## 📚 快速开始

> **项目维护者**：陈思州（Datawhale 成员 · [GitHub](https://github.com/jjyaoao) · [小红书](https://www.xiaohongshu.com/user/profile/67b9cc34000000000e013517)）

<div align="center">
  <p>📖 <strong>阅读方式：</strong><a href="https://datawhalechina.github.io/how-agentic/zh/">在线阅读</a> · <a href="tools/README.md">本地阅读</a> &nbsp;｜&nbsp; 💬 <strong>学习交流群：</strong><a href="https://github.com/datawhalechina/how-agentic/issues/1">点击查看群二维码</a></p>
</div>

## 📖 内容导航

<strong>上篇建立共同基础，下篇提供独立的专题路线。</strong>上篇系统讲解与智能体有关的基础知识，并配套可动手操作的小实验，帮助读者在实践中理解系统设计与取舍。下篇围绕智能体记忆、多智能体协作、自进化智能体、Agentic RL、具身智能体与 Agent Infra 六个专题展开，结合完整主题项目与分阶段拆解实验，帮助读者在建立整体认识的基础上，按兴趣独立切入并深入实践。

<details open>
<summary><strong>上篇：智能体基础</strong></summary>

前四章建议按顺序阅读，在同一个旅行助手代码上逐步增加工具组织、上下文管理、知识检索与记忆能力。

| 章节 | 核心内容 | 配套实践 |
| --- | --- | --- |
| [第⁠ ⁠1⁠ ⁠章⁠ ⁠认⁠识⁠智⁠能⁠体](docs/zh/part01/chapter01.md) | 拆解模型、工具与反馈如何组成持续运行的 Agent Loop，并从零实现旅行助手。 | [旅⁠行⁠助⁠手⁠起⁠步](code/chapter01/README.md) |
| [第⁠ ⁠2⁠ ⁠章⁠ ⁠工⁠具⁠与⁠执⁠行](docs/zh/part01/chapter02.md) | 设计 Agent Harness 与容错恢复，完成本地工具、MCP 与 Skills 等基建接入并按需加载 | [工⁠具⁠与⁠插⁠件](code/chapter02/README.md) |
| [第⁠ ⁠3⁠ ⁠章⁠ ⁠理⁠解⁠上⁠下⁠文](docs/zh/part01/chapter03.md) | 实现多轮任务状态、输入预算与压缩回读等上下文管理，并剖析 KV 与前缀缓存复用机制 | [上⁠下⁠文⁠管⁠理](code/chapter03/README.md) |
| [第⁠ ⁠4⁠ ⁠章⁠ ⁠知⁠识⁠与⁠记⁠忆](docs/zh/part01/chapter04.md) | 结合 RAG 混合检索重排与跨会话偏好 Memory，兼顾依据溯源与偏好更新，让回答有据可查 | [检⁠索⁠与⁠记⁠忆](code/chapter04/README.md) |

</details>

<details open>
<summary><strong>下篇：专题设计与实践</strong></summary>

掌握共同基础后，可以按兴趣任选一章切入。阅读与实践建议见[下篇导读](docs/zh/part02/introduction.md)。

| 章节 | 核心内容 | 主题项目 |
| --- | --- | --- |
| [第⁠ ⁠5⁠ ⁠章⁠ ⁠智⁠能⁠体⁠记⁠忆](docs/zh/part02/chapter05.md) | 打造具备长期记忆的 Personal Agent，实现时间版本管理、原文回读与小模型记忆整理微调 | [F⁠e⁠y⁠a⁠ ⁠个⁠人⁠助⁠手](code/chapter05/README.md) |
| [第⁠ ⁠6⁠ ⁠章⁠ ⁠多⁠智⁠能⁠体⁠协⁠作](docs/zh/part02/chapter06.md) | 编排分镜、制作、审阅与声音成员，构建自动创作与剪辑短片的协作流程 | [咕⁠铛⁠的⁠厨⁠房](code/chapter06/README.md) |
| [第⁠ ⁠7⁠ ⁠章⁠ ⁠自⁠进⁠化⁠智⁠能⁠体](docs/zh/part02/chapter07.md) | 实现可交互的智能体小镇小游戏，让智能体在与居民交互和筹备活动中沉淀经验并持续演化技能 | [灯⁠火⁠小⁠镇](code/chapter07/README.md) |
| [第⁠ ⁠8⁠ ⁠章⁠ ⁠A⁠g⁠e⁠n⁠t⁠i⁠c⁠ ⁠R⁠L](docs/zh/part02/chapter08.md) | 从计算器 GRPO 闭环到模拟退货环境，用交互轨迹与 GiGPO 直接训练决策策略 | [电⁠商⁠售⁠后⁠助⁠手](code/chapter08/README.md) |
| [第⁠ ⁠9⁠ ⁠章⁠ ⁠具⁠身⁠智⁠能⁠体](docs/zh/part02/chapter09.md) | 借助 VLA 驱动仿真双臂机器人完成套餐装盘，实践多视角感知、示范学习与闭环控制 | [机⁠器⁠人⁠小⁠食⁠铺](code/chapter09/README.md) |
| [第⁠ ⁠1⁠0⁠ ⁠章⁠ ⁠A⁠g⁠e⁠n⁠t⁠ ⁠I⁠n⁠f⁠r⁠a](docs/zh/part02/chapter10.md) | 拆解浏览器可见的沙盒电脑，实现执行隔离、断点恢复、并发调度与预算控制 | [A⁠g⁠e⁠n⁠t⁠ ⁠工⁠作⁠台](code/chapter10/README.md) |

</details>

### 配套代码与实验

本项目将正文与配套代码分离组织，各章均可按需单独配置环境并运行，完整说明见[配套代码](code/README.md)。

- **本地运行**：进入对应章节目录，按 `README.md` 配置环境即可。若章节需要外部素材与数据，按 [`resources/下载与放置.md`](resources/下载与放置.md) 下载放置一次资源包，供多章共用。
- **云端运行（推荐 GPU 章节）**：可直接使用 [AutoDL 公共镜像（待补充）](#)，已预置 CPU/API 环境、第 5、8、9 章 GPU 环境及共用资源包，使用步骤见[AutoDL 环境说明](deployment/autodl/README.md)。 AMD 算力资源获取方式见[AMD 算力支持（待补充）](deployment/amd/README.md)。

### PDF 版本下载

  ***本 How-Agentic PDF 教程完全开源免费。为防止各类营销号加水印后贩卖给多智能体系统初学者，我们将在 PDF 文件中添加不影响阅读的 Datawhale 开源标志水印，敬请谅解～***

> *How-Agentic PDF：制作中，预计两周内发布，届时更新下载链接。*
>
> *How-Agentic PDF 国内下载地址：待补充。*

## 💡 如何学习

&emsp;&emsp;本项目兼顾原理讲解与工程实践。阅读时不需要深厚的算法训练背景，也不必预先熟悉某个智能体框架，只要具备基础的 Python 语法、了解大模型的基本概念，并习惯借助 AI 工具辅助阅读代码与开发，就可以顺利上手。零基础或对智能体感兴趣的读者可以从上篇第 1 章开始。已经做过智能体应用的开发者，可以结合目录直接查阅具体机制。希望深入系统设计的在校学生、研究生和开发者，则可以在掌握上篇内容后选择下篇的某一条路线继续学习。

整体内容分为两部分。

- <strong>上篇：智能体基础。</strong> 围绕一个持续演进的旅行助手，带你从零掌握 Agent Loop、Harness 与工具接入、上下文管理、缓存复用以及 RAG 与记忆等核心机制，建立起理解和设计智能体系统的扎实基础。
- <strong>下篇：专题设计与实践。</strong> 聚焦记忆、多智能体协作、自进化、Agentic RL、具身智能体与 Agent Infra 六大热门方向。每个专题都配备完整主题项目与拆解实验，帮助你收获当下代表性智能体应用的设计思路、动手复现经验与系统取舍能力。

&emsp;&emsp;动手实践时，全书在 `code/` 目录中提供了完整的可运行代码，并准备了配套的云端镜像。配置环境、理解源码或排查报错时，也鼓励直接借助 AI 工具协助完成。作为一本持续演进的开源手册，遇到问题欢迎在 GitHub Issue 中提问，也欢迎通过 PR 分享思考与改进，一起参与项目共建！

## 🙏 贡献者

作为一本持续演进的开源手册，我们欢迎每一位学习者参与进来：

- 遇到正文勘误、代码报错或学习疑问，欢迎在 [GitHub Issue](https://github.com/datawhalechina/how-agentic/issues/new/choose) 中按对应小节发起反馈与讨论
- 如果你想介绍自己的论文工作、分享方法复现，或开辟尚未覆盖的新研究方向，欢迎直接提交[内容共创提案](https://github.com/datawhalechina/how-agentic/issues/new?template=03-co-creation.yml)，一起把下篇做得更丰富！

具体投稿约定与参与方式见[下篇导读](docs/zh/part02/introduction.md)与[贡献指南](CONTRIBUTING.md)。

### 特别感谢

最后，特别感谢以下组织与伙伴对本项目的大力支持（排名不分先后）：

<div class="table-scroll">
<table class="supporters" width="100%">
  <tr>
    <td width="25%" align="center" valign="top">
      <a href="https://www.datawhale.cn/"><img src="docs/assets/supporters/datawhale.svg" alt="Datawhale Logo" width="180" height="72"></a>
      <p><strong>Datawhale</strong></p>
      <p>感谢提供开源生态</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.tup.tsinghua.edu.cn/"><img src="docs/assets/supporters/tsinghua-press.svg" alt="清华大学出版社 Logo" width="180" height="72"></a>
      <p><strong>清华大学出版社</strong></p>
      <p>感谢提供出版协助</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.autodl.com/"><img src="docs/assets/supporters/autodl.svg" alt="AutoDL Logo" width="180" height="72"></a>
      <p><strong>AutoDL</strong></p>
      <p>感谢提供算力支持</p>
    </td>
    <td width="25%" align="center" valign="top">
      <a href="https://www.amd.com/"><img src="docs/assets/supporters/aup.svg" alt="AMD University Program (AUP) Logo" width="180" height="72"></a>
      <p><strong>AMD AUP</strong></p>
      <p>感谢提供算力支持</p>
    </td>
  </tr>
</table>
</div>

- 感谢 [@Sm1les](https://github.com/Sm1les)，[@Kichi](https://github.com/isaacahahah) 对本项目的帮助与支持
- 教程中可能会存在各种问题，欢迎各位学习者在 issue 批评指正~
- 感谢所有为本项目做出贡献的开发者们 ❤️

<!-- 仓库公开后，可将头像 src 替换为 https://contrib.rocks/image?repo=datawhalechina/how-agentic；迁移仓库时同步更新 repo 参数和贡献者列表链接。 -->
<div align="center">
  <a href="https://github.com/datawhalechina/how-agentic/graphs/contributors"><img src="https://avatars.githubusercontent.com/u/88936287?v=4" alt="贡献者 jjyaoao" width="64" height="64"></a>
</div>

## 🎓 引用

如果 How-Agentic 对您的研究或工作有所帮助，欢迎引用：

```bibtex
@misc{how_agentic2026,
  title  = {How-Agentic: Designing an AI Agent from Scratch},
  author = {Sizhou Chen},
  year   = {2026},
  url    = {https://github.com/datawhalechina/how-agentic},
  note   = {GitHub repository}
}
```


## 📜 开源协议

本作品采用<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">知识共享署名-非商业性使用-相同方式共享 4.0 国际许可协议</a>进行许可。

---

<div align="center">
  <p><strong>🐋 How-Agentic - 从零开始设计智能体</strong></p>
  <p><em>Designing an AI Agent from Scratch · From Fundamentals to Agent Design and Research</em></p>
</div>
