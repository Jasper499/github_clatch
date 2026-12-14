# banana3-25d-parallax

**简体中文** | [English](README_en.md)

> 𝕏 **Follow [@maobao_ai](https://x.com/maobao_ai) on X** for more controllable AI visual skills（关注 X 获取更多可控 AI 视觉开源 Skill）

> **一张静态平面图 → 并行原生 RGBA 拆层 → 60fps 真实 3D 视差短视频（零 AI 变形）**  
> Turn ONE flat image into a 60fps 2.5D parallax reel using Nano Banana 3 native RGBA layer decomposition.

> 🔥 **Part 2 商业海报新技能**：想把商品图 / 人像照做成带 AI 卖点分析 & 3D 空间文字穿插的 60fps 杂志/电商动态海报？请看姊妹仓库 [banana3-3d-poster](https://github.com/maobao-ai/banana3-3d-poster)

![2.5D 宣传效果预览](assets/showcase_promo.png)

![5层原生RGBA拆图与回叠校验](assets/showcase_layers.png)

---

## 核心功能

* **智能动态分层（3~6 层）**：先分析画面的物理景深与避坑点（外边框、水印、地面倒影、静态雨丝、前景缺口顺序），按画面结构动态决定最优层数，不硬凑层数。
* **分批并发直出原生真透明 PNG（最多 3 路防风控）**：按**最多 3 路并发**分批调用 Antigravity 内置 `Nano Banana 3`（`image-generator`），前批完成后再启下一批，避免高并发触发限流风控；无需绿幕抠图，直接输出 4 通道原生 RGBA PNG 并自动补全被遮挡背景。
* **强制留存提示词**：每次任务自动生成 `prompts.md` 与 `prompts.json`（含网页端一键拆层 + 逐层单拆提示词），配额受限时可直接去网页端补齐无缝续跑。
* **60fps 真实透视投影渲染（支持低 / 中 / 高三档立体感）**：内置基于 `OpenCV` + `FFmpeg` 的 3D 摄像机投影渲染器，提供 `low`（克制微动）/ `medium`（默认 · 平衡电影感）/ `high`（强立体冲击）三档预设，支持自定义 Z 轴景深、独立微动（悬浮/摇曳/旋涡缓转）与 3D 氛围特效（萤火、星尘、飘雨），像素 100% 锁定原画不崩坏。
* **独立时间戳目录管理**：每个任务自动按 `YYYYMMDD_HHMMSS` 建独立目录，素材、提示词、QA 验收图与成片清晰归档。

---

## 环境要求

1. **Agent 环境**：[Google Antigravity](https://antigravity.google/)（已内置 `Nano Banana 3` 图像编辑能力，也可搭配支持 Agent Skills 的工具使用）
2. **Python 3.10+** 及依赖：
   ```bash
   pip install -r requirements.txt
   ```
   *(依赖：`pillow`、`numpy`、`opencv-python`)*
3. **FFmpeg**：需安装并加入系统 `PATH`（用于 H.264 60fps MP4 编码）

---

## 安装方式

### 方式 1：Antigravity 全局安装（推荐，所有项目生效）

**Windows (PowerShell):**
```powershell
git clone https://github.com/maobao-ai/banana3-25d-parallax.git "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax"
pip install -r "$env:USERPROFILE\.gemini\config\skills\banana3-25d-parallax\requirements.txt"
```

**macOS / Linux:**
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git ~/.gemini/config/skills/banana3-25d-parallax
pip install -r ~/.gemini/config/skills/banana3-25d-parallax/requirements.txt
```

### 方式 2：单项目工作区安装
```bash
git clone https://github.com/maobao-ai/banana3-25d-parallax.git .agents/skills/banana3-25d-parallax
```

---

## 使用方法

安装完成后，在 Antigravity 对话框里**直接拖入一张图**，发一句话即可：

```text
用 banana3-25d-parallax 把这张图做成 2.5D 视频
```

Agent 会自动执行完整流水线：
1. 自动创建 `./25d-tasks/YYYYMMDD_HHMMSS/` 并裁去纯色外灰边；
2. 分析最佳景深分层方案并写入 `prompts.md` / `prompts.json`；
3. 分批调用 Nano Banana 3（每次最多 3 路并发，其余排队等待）拆出所有原生透明 RGBA 图层；
4. 自动校验 Alpha 通道并生成回叠对比图 `qa/qa_layers_composite.png`；
5. 生成 `scene_config.json` 并渲染 `output/parallax_25d_60fps.mp4` + 关键帧验收图。

---

## 产物目录结构

```text
25d-tasks/20261210_002600/
├── original_raw.jpg          # 原始图片备份
├── original_clean.png        # 自动去边框后的底图
├── prompts.md                # 中文分析 + 网页端/逐层英文提示词
├── prompts.json              # 结构化分层配置
├── scene_config.json         # 3D 摄像机、Z轴深度、微动与粒子参数
├── layers/                   # L1.png .. LN.png（原生真透明 RGBA）
├── qa/                       # 图层回叠校验图 + 视频4帧验收图
└── output/
    └── parallax_25d_60fps.mp4
```

---

## Author

* X (Twitter): [@maobao_ai](https://x.com/maobao_ai)
* License: [MIT](LICENSE)
