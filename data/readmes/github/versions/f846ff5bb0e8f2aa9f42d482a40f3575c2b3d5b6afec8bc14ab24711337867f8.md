<div align="center">

<p>
  <strong>简体中文</strong> ·
  <a href="./README.en.md">English</a> ·
  <a href="./docs/README.ja.md">日本語</a> ·
  <a href="./docs/README.ko.md">한국어</a>
</p>

<a href="https://langcore-live2d-studio.togetherconsider.workers.dev/"><img src="./public/icon-192.png" width="76" alt="LangCore Live2D Studio"></a>

# LangCore Live2D Studio

打开语核酱的互动工作台，试试眨眼、转头和口型同步，再把喜欢的瞬间做成全息卡。

**[打开语核酱公益站](https://langcore-live2d-studio.togetherconsider.workers.dev/)**　·　[快速开始](#start-here)　·　[角色胶囊](#characters)　·　[创意工坊](#showcase)

<a href="https://langcore-live2d-studio.togetherconsider.workers.dev/"><img src="./docs/preview.png" width="100%" alt="LangCore Live2D Studio"></a>

`WebGL2`　`Physics3`　`MediaPipe`　`ARKit 52`

</div>

<p align="center">
<a href="./docs/langcore-design.jpg"><img src="./docs/langcore-design.jpg" width="48%" alt="LangCore"></a>
<a href="https://mp.weixin.qq.com/s/B-A4C9KAOdot0ZRJD1IBAA"><img src="./docs/wechat-feature.jpg" alt="语核科技官方公众号专访" width="48%" /></a>
</p>

语核酱的角色形象版权归语核科技所有。

## License

[AGPL-3.0-only](./LICENSE) · [Artwork & credits](./docs/ASSETS_LICENSE.md)

<a name="characters"></a>

## 角色胶囊

点击动图，在 Studio 中试玩对应角色。 [作者署名与素材来源](./public/characters/CREDITS.md) · [CC BY-NC-ND 4.0](./docs/ASSETS_LICENSE.md)

<p align="center">
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=langcore"><img src="./docs/capsules/langcore.gif" alt="语核酱" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=dafeiyu"><img src="./docs/capsules/dafeiyu.gif" alt="大肥鱼" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=idunn"><img src="./docs/capsules/idunn.gif" alt="伊登" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=xiongmaoren"><img src="./docs/capsules/xiongmaoren.gif" alt="熊猫人" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=nukoruku"><img src="./docs/capsules/nukoruku.gif" alt="ぬこるく" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=lunahsin"><img src="./docs/capsules/lunahsin.gif" alt="Luna 2 · 狐仙" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=sori"><img src="./docs/capsules/sori.gif" alt="索莉" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=lana"><img src="./docs/capsules/lana.gif" alt="LanA" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=kuroha"><img src="./docs/capsules/kuroha.gif" alt="黑羽" width="18.8%" /></a>
  <a href="https://langcore-live2d-studio.togetherconsider.workers.dev/?char=yukishi"><img src="./docs/capsules/yukishi.gif" alt="雪汐" width="18.8%" /></a>
</p>

<details>
<summary>角色投稿与宣传授权</summary>

**投稿到顶栏胶囊：** 通过[角色胶囊申请表](https://github.com/Misakago/langcore-live2d-studio/issues/new?template=05-capsule-slot.yml)提交完整人设、设定图和原作者授权声明，获维护者特批后再开 PR。 胶囊角色可署名用于非商业宣传。商业推广及其他商用须事先取得原作者书面授权。 [CC BY-NC-ND 4.0](./docs/ASSETS_LICENSE.md)

</details>

## AI 娘合集

点击工作台顶部头像，切换到「AI 娘合集」，即可选择 17 套角色造型。选中角色后，可以在「表情」里试试眨眼、星芒惊喜和不同口型。要直接打开某套造型，在工作台地址后加上 `?char=ai-deepseek` 等角色参数。

<p align="center">
  <img src="./public/characters/ai-claude/avatar.png" alt="Claude 娘" width="15%" />
  <img src="./public/characters/ai-deepseek/avatar.png" alt="DeepSeek 娘" width="15%" />
  <img src="./public/characters/ai-gemini/avatar.png" alt="Gemini 娘" width="15%" />
  <img src="./public/characters/ai-gpt/avatar.png" alt="GPT 娘" width="15%" />
  <img src="./public/characters/ai-mimo/avatar.png" alt="MiMo 娘" width="15%" />
  <img src="./public/characters/ai-llama-cozy/avatar.png" alt="Llama 娘 · 插兜" width="15%" />
</p>

合集使用社区作者创作的拟人立绘。各角色沿用原作者的授权，详见[署名与逐包许可](./public/characters/CREDITS.md#ai-娘合集--ai-girls-collection)。仓库包含 [17 张原图及离线还原完整图层的说明](./artwork/ai-girls/README.md)。



<a name="quick-start"></a>

<a name="start-here"></a>

## 快速开始


1. **选角色**。点左上角的角色头像切换，角色卡下方可查看原作者。手机在底栏打开表情、面捕、说话、参数、图层和物理面板，点同一项可收起。
2. **调画面**。电脑上拖动画面、滚轮缩放，手机用双指缩放和平移，切到 **手动** 后也能单指拖动。双击舞台或按 `0` 居中。按 `R` 重置参数，按 `Ctrl/⌘ + Z` 撤销。点顶部的 **命令菜单**，或按 `⌘K` / `Ctrl+K`，按分类浏览工具。在「全部」或「编辑」输入参数名或 ID，按回车直达滑杆。
3. **试面捕或说话**。首次开启相机或麦克风时按浏览器提示授权。隐私模式会遮住预览，停止采集请关闭相应设备。选用云端朗读前请核对接口地址，文本和密钥会发送给选定的服务。
4. **保存作品**。用 **快照** 保存 PNG，用 **更多 → 导出造型** 留下可再次导入的编辑数据。分享链接能还原角色、视角和内置卡片样式，本机上传的图片、音乐和配饰需另存。全息卡可以导出离线 HTML，SAR 闪卡可以[导出、发布与分享](./docs/SAR_CARD_PUBLISHING.md)。
5. **提意见或求助**。点顶部的 **框选提意见**，在模型上拖框、写下建议，复制图文或下载标注图。标注不会自动发送。

### 本地运行

```bash
npm install
npm run dev
```

构建 100% 离线自包含静态产物（`base: './'`，零外部 CDN 依赖）：

```bash
npm run build
```

一键部署至 Cloudflare Workers Static Assets：

```bash
npm run deploy
```

正式发版会走 GitHub Actions：发布 **Release** 即自动部署（`.github/workflows/deploy.yml`）。仓库 Secrets 需配置 `CLOUDFLARE_API_TOKEN`（Workers Scripts Edit）和 `CLOUDFLARE_ACCOUNT_ID`，然后 `gh release create`。也可在 **Actions → Deploy Cloudflare Workers → Run workflow** 手动跑。


## 制作角色

语核酱的 47 个图层由 Nano Banana 3 从一张设定图拆出。WebGL2 负责网格变形，MediaPipe 在本地追踪 52 项面部信号。

[Agent Skill](./.agents/skills/nb3-live2d-studio/SKILL.md) · [新角色适配清单](./docs/CHARACTER_COMPATIBILITY_CHECKLIST.md) · [FAQ](./docs/FAQ_REMAKE.md) · [绑定指南](./docs/LIVE2D_BEST_PRACTICES.md) · [转头原理](./docs/FACE_TURN.md) · [WebGL2](./src/engine/webglRenderer.ts) · [Physics3](./src/engine/physics.ts)

### [四轮拆件与检查](./scripts/nb3-batch-split/README.md)

1. 准备一张正面全身立绘。已有对齐的透明分层时，可跳过生成步骤。
2. 身体 → 脸与头发并行 → 眼睛。最多生成 21 个角色部件和 1 张背景，空部件会跳过。
3. 首轮补齐遮挡区，脸后发色与后颈暗部保持一致。先看 `rear_hair.png`，再看 `compare.jpg`，核对发根、肩颈和眼睫毛。左右眼以整对眼睛的中心分界，角色右眼 `_R` 在画面左侧。每次替换部件后重新检查转头效果。


**[SAR 闪卡](./docs/SAR_CARD_PUBLISHING.md)** · 在闪卡库选择卡面与特效，在「使用中」保存整卡。视频优先导出 MP4，支持 VP9 的浏览器可回退到 WebM。继续编辑或分享用 `.sarcard.json`。


<details>
<summary>核心特性</summary>

- **Nano Banana 3 47 层精细拆件**：每眼 7 层果冻眼结构（眼白 Stencil 蒙版、虹膜、双层高光、星星眼、上下睫毛、双眼皮、微笑闭眼）、6 层 AIUEO + VBridger 口腔、无耳脸模 + 反视差双耳 + 高视差鼻尖、分层刘海/侧发/后发/呆毛、发光机械猫耳、独立双臂、百褶裙摆与垂坠飘带。
- **零 SDK 自研 WebGL2 2.5D 引擎**（`src/engine/`）：不依赖闭源 Cubism SDK；实现 4×4 三次贝塞尔曲面变形（FFD）、1D 贝塞尔路径变形、`Body → Neck → Head` 统一前向运动学（大幅转头零头颈错位），以及地道二次元渲染约定（**透眉、透眼、动态刘海额头投影**）。
- **Physics3 耦合多段摆锤物理**（`src/engine/physics.ts`）：10 组耦合摆锤实时驱动刘海、三段侧发/后发、高弹呆毛、机械猫耳、2D 果冻眼高光晃动、外眼角睫毛微颤、百褶裙摆与机能飘带。
- **纯本地隐私面捕**（`src/engine/faceTracker.ts`）：离线打包 MediaPipe Face Landmarker（ARKit 52）+ 逐通道 One-Euro 自适应滤波 + 麦克风音频口型 + **隐私模式**（默认开启，隐藏摄像头画面，仅渲染暗色面部捕捉点云）。
- **单图层独立放大预览**：点击任意拆件缩略图即可在灯箱中 `50%–500%` 缩放平移、切换亮暗透明棋盘格底色，并支持单层 PNG 下载。
- **真·透明桌面浮窗（桌宠模式）**（本地开发可用）：在 `npm run dev` 启动后点击顶部工具栏「桌宠」按钮，即可将当前角色（含自行导入的 Live2D 角色）抠出为无边框透明置顶桌宠，支持透明区像素级穿透、`Ctrl + 左键` 快速切换穿透、120Hz 跟手拖拽与滚轮/角标等比缩放、右键与系统托盘菜单，以及全屏/遮挡不中断的独立面捕与口型同步。
- **全端适配与 5 语言切换**：遵循 Material Design 3 + Apple HIG 毛玻璃设计规范，内置 **简体中文 / 繁體中文 / English / 日本語 / 한국어** 一键切换、明暗双主题、移动端多点触控捏合缩放与非阻塞半高抽屉。

</details>

<details>
<summary>附带可复用 Agent Skill（`nb3-live2d-studio`）</summary>

本仓库内置了一套完整封装、经过实战验证的 **Agent Skill**：[`.agents/skills/nb3-live2d-studio/SKILL.md`](./.agents/skills/nb3-live2d-studio/SKILL.md)。任何支持 Skill 的 AI Coding Agent（如 Antigravity、Claude Code、Cursor 等）都可以直接读取它，将**任意一张角色设定图**端到端复现为商用级 Web Live2D Studio：

- **主流程入口**：[`.agents/skills/nb3-live2d-studio/SKILL.md`](./.agents/skills/nb3-live2d-studio/SKILL.md) — 6 阶段。用户喜欢结果之后，可以建议一段 [创意工坊](https://github.com/Misakago/langcore-live2d-studio/discussions) 回复。
- **4 份模块化技术参考（按需渐进式加载）**：
  - [`nb3-part-decomposition.md`](./.agents/skills/nb3-live2d-studio/references/nb3-part-decomposition.md) — 商用 47 层拆件 `zIndex` 规范、Nano Banana 3 提示词策略与 `pngjs` 像素对齐提取。
  - [`webgl2-rig-physics-anime.md`](./.agents/skills/nb3-live2d-studio/references/webgl2-rig-physics-anime.md) — 零 SDK WebGL2 贝塞尔曲面变形、硬件 Stencil 蒙版、`Body → Neck → Head` 防头颈错位、防斜眼畸变与二次元透眉/透眼/刘海投影。
  - [`studio-ui-tracking-mobile.md`](./.agents/skills/nb3-live2d-studio/references/studio-ui-tracking-mobile.md) — MD3 + Apple HIG 桌面/移动端双工作台、纯本地 MediaPipe ARKit 52 + One-Euro 滤波、隐私点云模式与多点触控交互。
  - [`packaging-qa-cloudflare.md`](./.agents/skills/nb3-live2d-studio/references/packaging-qa-cloudflare.md) — 零外部 CDN 静态打包、Playwright WebGL 视觉验收、演示录屏与 Cloudflare Workers Static Assets 部署。

**复用方式**：将 `.agents/skills/nb3-live2d-studio/` 复制到你的项目 `.agents/skills/`（或全局 `~/.gemini/config/skills/`）目录，发给 Agent 一张人设图并让它按 `nb3-live2d-studio` 执行即可。

</details>

## 去中心化 GitHub 扩展包与插件体系（`?pkg=owner/repo`）

无需提 PR、无需 Fork 重新部署，任何公开 GitHub 仓库都可以作为纯前端扩展源，通过一条链接一键分享 **全量 Live2D 角色、自定义配饰、声明式表情/动作/背景主题包，以及沙箱交互小插件**：

- **官方三合一模板仓库**：**[Misakago/langcore-live2d-package-template](https://github.com/Misakago/langcore-live2d-package-template)**（点击 **Use this template** 即可创建自己的仓库）

官方模板仓库开箱内置完整 `langcore.json`（schema v1）示例：
1. **全量 Live2D 角色（`characters/`）**：47 层完整角色直接通过 jsDelivr / GitHub Raw 远程加载，支持切换为主角或加入多角色舞台。
2. **自定义配饰挂件（`assets/octocat-headband.png`）**：512×320 透明 RGBA 章鱼猫头饰，同时向后兼容 `?accessories=owner/repo` 链接与本地 PNG 试戴。
3. **声明式插件（`plugins/cyber-vibes/`）**：零代码扩展自定义表情、循环动作时间轴与舞台渐变背景主题（默认安全）。
4. **沙箱脚本小插件（`plugins/pomodoro-buddy/`）**：专注番茄钟互动挂件，运行在禁止 `allow-same-origin` 且注入严格 CSP（`default-src 'none'`）的隔离 `iframe` 中，需用户显式点击「信任并运行」授权后通过受控 `postMessage` RPC 驱动角色。

SAR 立体闪卡（卡面、镭射特效、整卡）也走同一套：在 `langcore.json` 的 `sarCards` 里列出 `.sarcard.json` 文件，再分享 `?pkg=owner/repo&sar=<卡片文件名>`。详见 [docs/SAR_CARD_PUBLISHING.md](docs/SAR_CARD_PUBLISHING.md)。

> **第三方内容免责声明**：第三方 GitHub 仓库的角色、配饰与插件均由各自作者托管与维护，本项目不对第三方仓库内容负责；沙箱脚本插件绝不随 URL 静默执行，必须经用户二次授权后运行。

<a name="community-workshop"></a>

<a name="showcase"></a>

## 创意工坊

点击封面查看原作，展开下方列表查看作者与出处。 [社区讨论](https://github.com/Misakago/langcore-live2d-studio/discussions)

<!-- WORKSHOP_GRID_START -->
<p align="center">
  <a href="https://x.com/YoloEster114/status/2130903344223048012"><img src="./docs/workshop/yoloester114.jpg" alt="唐奶蛙 · @YoloEster114" width="28.50%" /></a>
  <a href="https://x.com/zhu12588768/status/2130926710745079858"><img src="./docs/workshop/zhu12588768.jpg" alt="一张设定图 · @zhu12588768" width="14.29%" /></a>
  <a href="https://x.com/bei351009016/status/2130868098966380893"><img src="./docs/workshop/bei351009016.jpg" alt="本地 Qwen · @bei351009016" width="26.16%" /></a>
  <a href="https://www.bilibili.com/video/BV1GNCzzsEnb/"><img src="./docs/workshop/bv1gnczzsenb.jpg" alt="制作过程 · 叫她小仙女以冬" width="25.05%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV19UCEzeEcp/"><img src="./docs/workshop/bv19ucezeecp.jpg" alt="直出大肥鱼 · 银河系第三旋臂交通委" width="15.72%" /></a>
  <a href="https://www.bilibili.com/video/BV1JECHzQEjp/"><img src="./docs/workshop/bv1jechzqejp.jpg" alt="双子座 · Viderkiher1124" width="25.36%" /></a>
  <a href="https://github.com/Molinzzj/langcore-live2d-studio"><img src="./docs/workshop/molinzzj-sunconure.jpg" alt="小太阳 2K · @Molinzzj" width="27.56%" /></a>
  <a href="https://www.bilibili.com/video/BV193CpzLEaZ/"><img src="./docs/workshop/bv193cpzleaz.jpg" alt="诗音 Sion · 刀鸽" width="25.36%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV1z7CHzpEe9/"><img src="./docs/workshop/bv1z7chzpee9.jpg" alt="星月魔女 · 梦凛Estrella" width="28.50%" /></a>
  <a href="https://www.bilibili.com/video/BV1HMCJzDEyG/"><img src="./docs/workshop/bv1hmcjzdeyg.jpg" alt="大肥鱼 WebGL2 · 奶茶味的香草" width="28.50%" /></a>
  <a href="https://x.com/rascal8023/status/2131203467033403740"><img src="./docs/workshop/rascal8023.jpg" alt="清原星罗 360° · @rascal8023" width="19.86%" /></a>
  <a href="https://x.com/yukidaruma05329/status/2131211812389757137"><img src="./docs/workshop/yukidaruma05329.jpg" alt="龙角修女（移动端） · @yukidaruma05329" width="17.15%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV1JJCWzfEQj/"><img src="./docs/workshop/bv1jjcwzfeqj.jpg" alt="手绘精修 OC · 一只星立" width="21.97%" /></a>
  <a href="https://github.com/cyxc1124/xiaocaomiao-live2d"><img src="./docs/workshop/xiaocaomiao.png" alt="小草喵 · @cyxc1124" width="20.50%" /></a>
  <a href="https://x.com/ChifungHui/status/2131584288466587936"><img src="./docs/workshop/chifunghui.png" alt="Zankou · @ChifungHui" width="18.89%" /></a>
  <a href="https://www.bilibili.com/video/BV1FDyczPEhb/"><img src="./docs/workshop/bv1fdyczpehb.jpg" alt="吸血鬼小姐 Seria · 87 层 · YOUTH_TH" width="32.64%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV1ZdyczfET5/"><img src="./docs/workshop/bv1zdyczfet5.jpg" alt="斩魔大圣 · 艾尔・阿吉芙 · Kamishiroアリス" width="31.33%" /></a>
  <a href="https://www.bilibili.com/video/BV1n8ywziEYN/"><img src="./docs/workshop/bv1n8ywzieyn.jpg" alt="艾比希斯 · 三形态切换 · 冥花Lotus" width="31.33%" /></a>
  <a href="https://www.bilibili.com/video/BV1NZCxzrEx7/"><img src="./docs/workshop/bv1nzcxzrex7.jpg" alt="米基哈基米 · Gemini 网页版 · 狸猫戴礼帽" width="31.33%" /></a>
</p>
<p align="center">
  <a href="https://github.com/liuzi226308-ai/langcore-live2d-workshop-pack"><img src="./docs/workshop/liuzi226308-ai.jpg" alt="四角色精选包 · @liuzi226308-ai" width="39.20%" /></a>
  <a href="https://github.com/zhuiyingzi/saki-Live2d"><img src="./docs/workshop/layer-study-48.svg" alt="绫濑沙季 · 48 层拆件记录 · @zhuiyingzi" width="24.93%" /></a>
  <a href="https://t.bilibili.com/1280860815074787381"><img src="./docs/workshop/marisa1130-elysia.jpg" alt="爱莉希雅 · 42 层 · marisa1130" width="15.84%" /></a>
  <a href="https://x.com/SUTIESSSS/status/2131750677089300694"><img src="./docs/workshop/sutiessss-whale.jpg" alt="小鲸鱼 · 50 个部件 · @SUTIESSSS" width="14.03%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV1RWyAz8ERs/"><img src="./docs/workshop/saki-beach.jpg" alt="绫濑沙季 · 盛夏海滩演示 · 小坠的小龙娘" width="30.10%" /></a>
  <a href="https://github.com/Kana2581/kisaki-uniform-live2d"><img src="./docs/workshop/kana2581-kisaki.jpg" alt="Kisaki · 制服（33 层） · @Kana2581" width="17.31%" /></a>
  <a href="https://github.com/zhangsan-feng/shuangxian-live2d"><img src="./docs/workshop/shuangxian.jpg" alt="霜弦 · 银发女剑士（59 层） · 流年 (@zhangsan-feng)" width="16.49%" /></a>
  <a href="https://www.bilibili.com/video/BV1mPCyz8EZ3/"><img src="./docs/workshop/bv1mpcyz8ez3.jpg" alt="四时小路 Live2D 测试 · Solar1SS" width="30.10%" /></a>
</p>
<p align="center">
  <a href="https://www.bilibili.com/video/BV1eaCyz3ECe/"><img src="./docs/workshop/bv1eacyz3ece.jpg" alt="伊登 · 闪亮登场 · 奶块余途" width="31.44%" /></a>
  <a href="https://x.com/qingshiyan/status/2132141546275561938"><img src="./docs/workshop/qingshiyan-x-embed.jpg" alt="仙知的 Live2D 模型演示 · 仙知 (@qingshiyan)" width="17.28%" /></a>
  <a href="https://x.com/Ruben_Victorey/status/2132115459122319647"><img src="./docs/workshop/ruben-geek-x-embed.jpg" alt="ギーク · 71 部件与手绘修复 · ゆずඊ (@Ruben_Victorey)" width="17.63%" /></a>
  <a href="https://x.com/sis_feliscatus/status/2132070920554729762"><img src="./docs/workshop/neneko-studio-x-embed.jpg" alt="家猫ねねこ · 模型更新 · 家猫ねねこ (@sis_feliscatus)" width="27.65%" /></a>
</p>
<p align="center">
  <a href="https://x.com/parumezan6/status/2131893469820150244"><img src="./docs/workshop/parumezan-iphone-x-embed.jpg" alt="43 部件 · iPhone 面捕 · パルメザン (@parumezan6)" width="28.27%" /></a>
  <a href="https://github.com/chenxiang256/ayanami-live2d-pkg"><img src="./docs/workshop/chenxiang256-ayanami.png" alt="凌波丽 · 粗花呢短外套（39 层） · @chenxiang256" width="22.62%" /></a>
  <a href="https://github.com/vivianhaydon/lily-live2d"><img src="./docs/workshop/vivianhaydon-lily.png" alt="莉莉 · 柯基调酒师（38 层） · @vivianhaydon" width="12.01%" /></a>
  <a href="https://github.com/2217173240/nso-duo-live2d"><img src="./docs/workshop/2217173240-nso-duo.jpg" alt="超天酱 &amp; 糖糖 · 双形态（111 / 103 层） · @2217173240" width="31.09%" /></a>
</p>

<details>
<summary>作品与创作者 (35)</summary>

<ol>
  <li><a href="https://x.com/YoloEster114/status/2130903344223048012">唐奶蛙</a> · @YoloEster114</li>
  <li><a href="https://x.com/zhu12588768/status/2130926710745079858">一张设定图</a> · @zhu12588768</li>
  <li><a href="https://x.com/bei351009016/status/2130868098966380893">本地 Qwen</a> · @bei351009016</li>
  <li><a href="https://www.bilibili.com/video/BV1GNCzzsEnb/">制作过程</a> · 叫她小仙女以冬</li>
  <li><a href="https://www.bilibili.com/video/BV19UCEzeEcp/">直出大肥鱼</a> · 银河系第三旋臂交通委</li>
  <li><a href="https://www.bilibili.com/video/BV1JECHzQEjp/">双子座</a> · Viderkiher1124</li>
  <li><a href="https://github.com/Molinzzj/langcore-live2d-studio">小太阳 2K</a> · @Molinzzj</li>
  <li><a href="https://www.bilibili.com/video/BV193CpzLEaZ/">诗音 Sion</a> · 刀鸽</li>
  <li><a href="https://www.bilibili.com/video/BV1z7CHzpEe9/">星月魔女</a> · 梦凛Estrella</li>
  <li><a href="https://www.bilibili.com/video/BV1HMCJzDEyG/">大肥鱼 WebGL2</a> · 奶茶味的香草</li>
  <li><a href="https://x.com/rascal8023/status/2131203467033403740">清原星罗 360°</a> · @rascal8023</li>
  <li><a href="https://x.com/yukidaruma05329/status/2131211812389757137">龙角修女（移动端）</a> · @yukidaruma05329</li>
  <li><a href="https://www.bilibili.com/video/BV1JJCWzfEQj/">手绘精修 OC</a> · 一只星立</li>
  <li><a href="https://github.com/cyxc1124/xiaocaomiao-live2d">小草喵</a> · @cyxc1124</li>
  <li><a href="https://x.com/ChifungHui/status/2131584288466587936">Zankou</a> · @ChifungHui</li>
  <li><a href="https://www.bilibili.com/video/BV1FDyczPEhb/">吸血鬼小姐 Seria · 87 层</a> · YOUTH_TH</li>
  <li><a href="https://www.bilibili.com/video/BV1ZdyczfET5/">斩魔大圣 · 艾尔・阿吉芙</a> · Kamishiroアリス</li>
  <li><a href="https://www.bilibili.com/video/BV1n8ywziEYN/">艾比希斯 · 三形态切换</a> · 冥花Lotus</li>
  <li><a href="https://www.bilibili.com/video/BV1NZCxzrEx7/">米基哈基米 · Gemini 网页版</a> · 狸猫戴礼帽</li>
  <li><a href="https://github.com/liuzi226308-ai/langcore-live2d-workshop-pack">四角色精选包</a> · @liuzi226308-ai</li>
  <li><a href="https://github.com/zhuiyingzi/saki-Live2d">绫濑沙季 · 48 层拆件记录</a> · @zhuiyingzi</li>
  <li><a href="https://t.bilibili.com/1280860815074787381">爱莉希雅 · 42 层</a> · marisa1130</li>
  <li><a href="https://x.com/SUTIESSSS/status/2131750677089300694">小鲸鱼 · 50 个部件</a> · @SUTIESSSS</li>
  <li><a href="https://www.bilibili.com/video/BV1RWyAz8ERs/">绫濑沙季 · 盛夏海滩演示</a> · 小坠的小龙娘</li>
  <li><a href="https://github.com/Kana2581/kisaki-uniform-live2d">Kisaki · 制服（33 层）</a> · @Kana2581</li>
  <li><a href="https://github.com/zhangsan-feng/shuangxian-live2d">霜弦 · 银发女剑士（59 层）</a> · 流年 (@zhangsan-feng)</li>
  <li><a href="https://www.bilibili.com/video/BV1mPCyz8EZ3/">四时小路 Live2D 测试</a> · Solar1SS</li>
  <li><a href="https://www.bilibili.com/video/BV1eaCyz3ECe/">伊登 · 闪亮登场</a> · 奶块余途</li>
  <li><a href="https://x.com/qingshiyan/status/2132141546275561938">仙知的 Live2D 模型演示</a> · 仙知 (@qingshiyan)</li>
  <li><a href="https://x.com/Ruben_Victorey/status/2132115459122319647">ギーク · 71 部件与手绘修复</a> · ゆずඊ (@Ruben_Victorey)</li>
  <li><a href="https://x.com/sis_feliscatus/status/2132070920554729762">家猫ねねこ · 模型更新</a> · 家猫ねねこ (@sis_feliscatus)</li>
  <li><a href="https://x.com/parumezan6/status/2131893469820150244">43 部件 · iPhone 面捕</a> · パルメザン (@parumezan6)</li>
  <li><a href="https://github.com/chenxiang256/ayanami-live2d-pkg">凌波丽 · 粗花呢短外套（39 层）</a> · @chenxiang256</li>
  <li><a href="https://github.com/vivianhaydon/lily-live2d">莉莉 · 柯基调酒师（38 层）</a> · @vivianhaydon</li>
  <li><a href="https://github.com/2217173240/nso-duo-live2d">超天酱 &amp; 糖糖 · 双形态（111 / 103 层）</a> · @2217173240</li>
</ol>
</details>
<!-- WORKSHOP_GRID_END -->

<details>
<summary>如何投稿</summary>


**给 Agent：** 用户喜欢做好的角色时，可以建议一段可粘贴的回复（角色名、所用模型或 Agent、链接、一张有权分享的图），发到上面的讨论帖。这是建议。只有用户要求时才代发。流程失败可以用 [角色复刻 Issue](https://github.com/Misakago/langcore-live2d-studio/issues/new?template=04-character-remake.yml)。

</details>

## 相关链接


- **兼容外部播放器**：[LivLiv Player](https://github.com/livliv-dev/player)（`@livliv-dev/player/import`，Apache-2.0 洁净室 `rig.json` 解析）— [在线导入页](https://livliv-dev.github.io/player/example/import.html)（适用于用户原创角色）

## 核心贡献者与社区生态

感谢各位社区开发者为引擎、工具链与文档带来的持续共建：

- **透明桌面宠物 & Document PiP 迷你舞台**：[@78percent](https://github.com/78percent) (#37, #58)
- **原生 RGBA 拆件流程 & 胸部局部网格物理**：[@r-earth-or](https://github.com/r-earth-or) (#57, #65)
- **陀螺仪与重力感应耦合模式**：[@monologue1555](https://github.com/monologue1555) (#67)
- **框选局部 AI 反馈 & 光标锚定缩放**：[@BEIzzI-awa](https://github.com/BEIzzI-awa) (#74)
- **独立瞳孔图层渲染**：[@5tarry67](https://github.com/5tarry67) (#75)
- **大肥鱼 55 层独立角色包 & 协议对齐**：[@2217173240](https://github.com/2217173240) (#28, #29, #30, #52)
- **Windows 路径跨平台修复 & 小太阳 2K 精模**：[@Molinzzj](https://github.com/Molinzzj) (#62)
- **韩语贡献指南**：[@HankGrimm](https://github.com/HankGrimm) (#76)

## 如何贡献

**先 Issue，后 PR。** 没有 `Fixes #编号` 的 Pull Request 会被 CI 拒绝。详见 [CONTRIBUTING.md](./.github/CONTRIBUTING.md)。

## 开源协议

请按[原创模型、完整导出 ZIP、播放器和在线服务](./docs/ASSETS_LICENSE.md#original-characters)核对交付内容与授权。

- **源代码（`src/`、`scripts/`、`.agents/` 与工程配置）**采用 **[GNU AGPL-3.0](./LICENSE)**。分发构建产物时须按协议提供对应源码。修改版向远程用户提供网络交互时，须显著提供免费获取该版本完整对应源码的入口。
- **角色立绘、拆分层模型与演示素材**默认采用 **[CC BY-NC-ND 4.0](./docs/ASSETS_LICENSE.md)**。AI 娘合集的美术资产按各自角色目录内的 [LICENSE.md](./public/characters/CREDITS.md#ai-娘合集--ai-girls-collection) 执行。
- **第三方依赖资产（`public/mediapipe/`）**：沿用上游 Apache-2.0 协议。
