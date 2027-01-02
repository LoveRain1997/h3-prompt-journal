<div align="center">

<img src="docs/images/banner.jpg" width="720" alt="H3 Prompt Journal Banner">

# 🎬 H3 Prompt Journal

**MiniMax H3 视频/舞蹈提示词案例日记 —— 42 篇真实反推与实测，每篇附可直接粘贴的完整提示词。核心资产是[舞蹈动链 H3 库](./case-studies/2026-10-dance-motion-chain-library/)。**

[![Cases](https://img.shields.io/badge/case_studies-42-blue)](./case-studies)
[![Upgraded](https://img.shields.io/badge/⬆️_已升级-H3_AutoVideo_Skillpack-2ea44f)](https://github.com/LoveRain1997/H3-AutoVideo-Skillpack)
[![Library](https://img.shields.io/badge/🎯_首选入口-舞蹈动链_H3_库_518+_链-orange)](./case-studies/2026-10-dance-motion-chain-library/)
[![Platform](https://img.shields.io/badge/model-MiniMax_H3-red)](https://github.com/MiniMax-AI/MiniMax-H3)
[![Results](https://img.shields.io/badge/🎬_成片演示-X_文章页-1DA1F2)](https://x.com/LoveUolanda/articles)

</div>

---

## ⬆️ 项目已升级：H3 AutoVideo Skillpack

本仓库的内容已并入并升级为 **[H3 AutoVideo Skillpack](https://github.com/LoveRain1997/H3-AutoVideo-Skillpack)** —— 一个面向 MiniMax H3 的完整创作编译工具链，从 Skill 总入口一直打通到执行记录与验收。

- **新仓库负责执行链路**：Skill 总入口 → 意图识别与任务分流 → 导演与专业知识 Skill → 创作设计与能力需求 → 执行能力判定（缺失 → 寻找替代实现 / 需要授权 → 用户裁决 / 满足 → 生成执行方案）→ 统一能力解析 → 展示配置与可修改参数 → 统一执行前检查 → 执行引擎（ComfyUI / Tela）→ 执行记录与验收。
- **本仓库保留为案例档案**：42 篇反推与实测、舞蹈动链 H3 库、拉片研究继续可读可检索；新的提示词工程、Skill 与执行链维护全部在新仓库进行。

<p align="center">
  <img src="docs/images/architecture-overview.png" width="880" alt="H3 AutoVideo Skillpack 业务链路：用户需求 → Skill 总入口 → 意图识别与任务分流 → 导演与专业知识 Skill → 创作设计与能力需求 → 统一能力解析 → 生成执行方案 → 统一执行前检查 → ComfyUI / Tela → 执行记录与验收">
</p>

<p align="center"><sub>H3 AutoVideo Skillpack 业务链路：从用户需求到执行记录与验收</sub></p>

---

## 这是什么

H3 提示词工程的难点不在调参数，而在**教会模型一种关于"转场与连续性"的思维方式**。

大多数公开 H3 提示词只描述"每个镜头里该出现什么"，所以生成出来是支离破碎的片段；能跑通的提示词描述的是**镜头必须遵循的连续物理逻辑**——人物从不消失、动作跨段续接、切点吸附在音乐事件上。本仓库把每一次跑通的过程都记录下来：真实尝试 → 踩过的坑 → 突破口 → 最终可用的提示词。

> 🎬 所有案例均由这些提示词实际生成，成片演示统一收录在 [X 文章页 @LoveUolanda](https://x.com/LoveUolanda/articles)。

---

## 🎯 从这里开始：舞蹈动链 H3 库（本仓库第一优先级资产）

> **如果你只点一个链接，点这个 →** [`case-studies/2026-10-dance-motion-chain-library/`](./case-studies/2026-10-dance-motion-chain-library/) · Rev.1.12

<p align="center">
  <a href="./case-studies/2026-10-dance-motion-chain-library/">
    <img src="case-studies/2026-10-dance-motion-chain-library/cover.png" width="420" alt="舞蹈动链 H3 库封面">
  </a>
</p>

案例是**结果**，这座库是**原料**。42 篇案例里的每一次编舞，几乎都从这座库里取链、拼舞、再回写；它不是某一支视频的提示词，而是把动作拆成了**可以像积木一样首尾相接的标准件**——每条链一个 2–8 拍的完整编舞单元，带明确的**入态 / 出态**，英文描述可直接粘进 H3，拍位用**相对拍**因此能挂到任何 BPM 网格上。

| 库里有什么 | 规模 |
|---|---|
| **反推动链扩展库（K 章）** | **K1–K518 · 121 支实测片 + 2 图**：逐片附背景人物档案、onset 实测 BPM、AIGC 判定与变装机制归纳 |
| 古风 / 宅舞 / 抖舞动链 | **C1–C49 古风身韵 · A1–A23 宅舞 · B 章抖舞 · D 章多人配合 12 条纪律** |
| 成品可直接粘贴范本 | **H 章 13 支 I2VA 全片反推 · L 章 T2VA 卡点续写 · J 章 9 支写真式** |
| 摄影机语言标准 | **I 章 25 类物理视角定义 · E 章 10 条实测运镜纪律**（另有 [System A](./case-studies/2026-10-physical-camera-position-library/) / [System B](./case-studies/2026-10-camera-movement-discipline-library/) 独立整理版） |
| Hero 与技术峰值 | **G 章五大技术族 · Hero Lock 写法 · 实现度分级** |
| 零丢失报告档案 | **`reports/` 18 件**：模板 v2 + D001–D015 逐片全文 + 聊天信息回收 SUPPLEMENT |

**为什么它是第一优先级**

1. **可复用性最高**：案例只能看，链能直接抄。`- H3:` 行就是可粘贴的英文动作描述，替换主语/道具即可跨项目复用。
2. **防漂移的硬规则都在「0 使用规则」**：三层结构、动作×运镜 **1:1 同步六原则**、旋转预算 ≤2、动作链**十要素**、生成前自检十条、**时间窗动作链完整性**（先定窗口容量再排动作）——这些是本仓库所有稳定输出的共同底座。
3. **已验证**：案例 [025 古风六段](./case-studies/2026-10-baifeng-mengchen-classical-dance-six-segment/)、[028 原地古风十七段](./case-studies/2026-11-yueyoukui-in-place-guofeng-dance-mv-17-segment/)、[029 单人舞台剧二十一段](./case-studies/2026-11-index-music-dance-theatre-21-segment/)、[031 范夫人古风九段](./case-studies/2026-11-fan-furen-indoor-guofeng-solo-dance-9-segment/) 全部为**直编本库**产出。

**三步上手**：① 读「0 使用规则」里的**十要素**与**时间窗容量表** → ② 按舞种选链（古风走 C 章、宅舞走 A 章）→ ③ 用文末**拼舞模板**按"建立→发展→扩展→高光→呼吸→收束"填 bar 表，再把每条链的 H3 行贴进分段提示词。

> 📌 **入库机制变更（Rev.1.12）**：K 章 K1–K518 已**封账**，存量链照常取用；新反推内容不再拆链，改为按整片档案制收入 `reports/`（全时间轴 + 人物/片型档案 + onset BPM + AIGC 判定 + 全量提示词）。

---

## 每篇案例的结构

```
case-studies/YYYY-MM-short-name/
├── README.md      <- 背景、问题、突破口、可复用的经验
└── prompt.md      <- 完整最终提示词，可直接粘贴进 H3
```

## 创作思路：音乐先行，动作跟随

本仓库一半以上的创作都是**从一首现有的歌出发**：先拿到音乐 → 切出 8–15 秒的分段 → 用 onset 检测建立节拍/卡点网格 → 让每一段编舞、转场、换装、运镜全部吸附在这条时间轴上。**音乐时间轴是 H3 稳定性的根基**——一条精确的时间码，同时驱动人物动作峰值与摄影机响应峰值（1:1 同步），H3 才不会漂。

音频切割工具：**[LoveRain1997/audio-lyric-splitter](https://github.com/LoveRain1997/audio-lyric-splitter)** —— 按 SRT 歌词把整首歌切成 H3 可用的分段音频。

动作从哪来：**全部走[舞蹈动链 H3 库](./case-studies/2026-10-dance-motion-chain-library/)** —— 按舞种取标准链（古风 C 章 / 宅舞 A 章 / 抖舞 B 章），用入态-出态对接、用十要素写全动力链，再按 bar 表拼成一支舞。

**没有现成音乐怎么办**：必须先让 AI 写出一段**详细的 BGM 提示词**（曲风/速度/乐器/段落/重音位置，越具体越好），把它集成进视频提示词里，并**同时写明"动作由这段 BGM 驱动"**——BGM 里的重音就是动作的峰值，BGM 的乐句就是分段边界。没有时间轴（无论来自真实音频还是文字化 BGM 网格），H3 的动作与运镜都会失去锚点而变得不稳定。

## 快速上手

以实际提示词需要的参数为准——每个案例的 `prompt.md` 头部写明了该案例所需的输入（锚定图数量与分工、音频、目标视频等）与使用方式，按各案例说明准备素材即可；没有音频的案例会集成 AI 生成的 BGM 提示词并让动作跟随它。

核心纪律速览：**音乐时间轴驱动一切 · 每段自包含 · 图 1 零外貌 · 全局规则拼进每一段（禁止规则段压底） · 卡点=onset · 分段间局部特写+动作续接 · 转场写成"动作钩子+切点原因+下段续动"**。

---

## 🧭 案例导航

> 先看核心资产 → **[舞蹈动链 H3 库](./case-studies/2026-10-dance-motion-chain-library/)**（518+ 条标准动作链，案例编舞的原料）；下面是按月份与主题展开的 42 篇案例。

### 2026-08 · 基础篇：运镜、结构与多主体

| 预览 | 案例 | 简介 |
|:---:|---|---|
| <img src="docs/images/004-furina-mv.jpg" width="160"> | [004 · Furina Windsurfing Fashion MV](./case-studies/2026-08-furina-windsurfing-fashion-mv/) | 分层参考架构 + 文本驱动高潮：角色主视觉/三视图装备/分段运镜指南多图分工。🎬 [成片](./case-studies/2026-08-furina-windsurfing-fashion-mv/result-video.mp4) · [运镜指南图](./case-studies/2026-08-furina-windsurfing-fashion-mv/picture-3-segment1-cinematography-guide.png) |
| <img src="docs/images/006-sticker-comedy.jpg" width="160"> | [006 · Sticker Character Kitchen Comedy](./case-studies/2026-08-sticker-character-kitchen-comedy/) | 贴纸角色混入真实厨房的混搭媒介喜剧。[角色贴纸图](./case-studies/2026-08-sticker-character-kitchen-comedy/picture-1-sticker-character.png) |
| <img src="docs/images/007-cinematic-reveal.jpg" width="160"> | [007 · Cinematic Character Reveal (Two-Part)](./case-studies/2026-08-cinematic-character-reveal-two-part/) | 两段式电影感角色揭示，BGM 跨段连续不断。🎬 [动作参考](./case-studies/2026-08-cinematic-character-reveal-two-part/reference-motion-sample.mp4) · [姿态库](./case-studies/2026-08-cinematic-character-reveal-two-part/picture-1-pose-library.png) |
| <img src="docs/images/008-finger-dance.jpg" width="160"> | [008 · First-Person Finger-Controlled Dance](./case-studies/2026-08-first-person-finger-controlled-dance/) | 单图输入实现第一人称"手指操控"舞蹈。🎬 [参考舞步](./case-studies/2026-08-first-person-finger-controlled-dance/reference-dance-demo.mp4) |
| — | [001 · Three-Person Occlusion-Linked Orbital Long Take](./case-studies/2026-08-three-person-orbital-long-take/) | 三人遮挡联动的环绕长镜头：谁被挡住、谁先出列，全部写进物理逻辑。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [002 · Asymmetric Speed-Ratio Duo Choreography](./case-studies/2026-08-dual-subject-speed-contrast/) | 双人不对称速度比编舞：一快一慢同框共舞的节奏控制。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [003 · Micro-Cam Anchor-Flow Flight](./case-studies/2026-08-single-subject-three-pose/) | 单人三姿态微运镜：锚点流动式贴身飞行机位。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [005 · Water Obstacle Variety Show](./case-studies/2026-08-water-obstacle-variety-show/) | 综艺式水上障碍闯关：节拍锚定的即兴表演。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |

### 2026-09 · 进阶篇：卡点、换装与连续舞蹈

| 预览 | 案例 | 简介 |
|:---:|---|---|
| <img src="docs/images/009-prank-cosswap.jpg" width="160"> | [009 · Three-Person Prank, Freeze Gag + Cos Swap](./case-studies/2026-09-three-person-prank-freeze-gag-cos-swap/) | 反推实战：三人恶作剧定格笑点 + 仅换皮肤的 Cos 换装。🎬 [成片](./case-studies/2026-09-three-person-prank-freeze-gag-cos-swap/result-video.mp4) |
| <img src="docs/images/010-snap-lock.jpg" width="160"> | [010 · Snap-Lock Editorial Reveal](./case-studies/2026-09-snap-lock-editorial-reveal/) | 音频吸附式 SNAP-LOCK 时尚揭示：两态相机 + 全程零外貌文本。🎬 [参考视频](./case-studies/2026-09-snap-lock-editorial-reveal/reference-video.mp4) |
| — | [011 · Song-Style Classical Dance (Six Segments)](./case-studies/2026-09-song-style-classical-dance-six-segment/) | 六段歌曲式身韵水袖舞：手递手英雄姿势阶梯 + 音乐不重启。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [012 · Editorial Lamp-Rhythm Fashion A/B](./case-studies/2026-09-editorial-lamp-rhythm-fashion-ab/) | 灯光节奏时尚片 A/B：暗奢甩裙 vs 甜美折脚跳，音乐驱动灯光切换。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [013 · Action-Chain Sock Fan Comedy](./case-studies/2026-09-action-chain-sock-fan-comedy/) | 25 状态物理状态机：脱袜-闻袜-扔镜头-弹回-光脚扇子舞的喜剧动作链。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [014 · Purple-Veil Pavilion Dance (Seven Segments)](./case-studies/2026-09-purple-veil-dance-seven-segment/) | 七段紫纱亭舞：驱动轮换编舞 + 细节切转场链 + 紫底暖键打光 + 永久面纱锁。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |

### 2026-10 · 大成篇：多段长舞与转场取证

| 预览 | 案例 | 简介 |
|:---:|---|---|
| <img src="docs/images/016-waterfront-solo.jpg" width="160"> | [016 · Waterfront Solo Dance (Two Segments)](./case-studies/2026-10-waterfront-solo-dance-two-segment/) | 水岸白裙独舞：低阈值切镜检测(≤0.08)逐帧取证单镜头真伪 + 小节吸附切分 + 链记法动作续接。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| <img src="docs/images/017-sock-showcase.jpg" width="160"> | [017 · Sock Showcase, Right-Entry Three-Shot](./case-studies/2026-10-sock-showcase-right-entry-three-shot/) | 三镜袜子展示：每个服装状态=独立镜头，画右一大步跨进入画、首帧已穿新装，跳切痕迹可见是特征。逐帧转场取证实录。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| <img src="docs/images/018-leg-lift-contact-cut.jpg" width="160"> | [018 · Leg-Lift Contact-Cut Stocking, Six Looks](./case-studies/2026-10-leg-lift-contact-cut-stocking-six-look/) | 抬腿触地即切袜·六形态：永久支撑腿 + 单一活动腿，"脚触地"这一物理事件=剪辑触发器（CONTACT=CUT）。AnimateDiff 渐变升级为利落硬切。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [015 · Xiashan Veiled Solo (Twelve Segments)](./case-studies/2026-10-xiashan-veiled-solo-twelve-segment/) | 十二段面纱独舞：双图分权（图1服装/图2脸+背+纱）+ 链记法编舞 + 切点原因转场 + 醉酒式运镜（只有相机醉，人物永不醉）。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| <img src="docs/images/019-identity-only-half-body.jpg" width="160"> | [019 · Identity-Only Half-Body Dance (Six Segments)](./case-studies/2026-10-identity-only-half-body-dance-six-segment/) | Identity-only 双图分权：图1只锁脸、图2只锁全身外观+环境，"图1半身像感"降级为纯镜头语言，开场零姿势继承（六段都从舞谱第一拍起跳）。111 BPM 六段连续可爱舞蹈，Motion Cut 全部切在未完成动作中间，Hero Action 专属镜头。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [022 · Classical Wuxia Dance (Thirteen Segments)](./case-studies/2026-10-classical-wuxia-dance-13-segment/) | 十三段真人古典武侠舞：每段 self-contained（同图 + 该段裁剪音频），节拍网格（90.5 BPM · 拍 0.663s / 小节 2.65s / 乐句 5.30s），段内 local 时间从 0 起算 + 音乐连续 hand-off + 参考图/武器状态硬保护（图中无剑则双手空），第 13 段纯器乐尾奏。附 20 条导演级方法论。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [023 · Kanzaki Sunny-Beach Sword-Dance MV (Eighteen Segments)](./case-studies/2026-10-kanzaki-beach-sword-dance-18-segment/) | 十八段真人海滩剑舞音乐 MV（230.034s · 139.5 BPM · 9 组 18 段）：图 1 人物+现场双锁（海滩不换景）；道具外观/状态双规则（Seg01–02 拔刀、Seg03–18 持刀+空鞘、全曲一把刀身一个鞘）；每段一镜到底 `[Shot 1]`、组间靠后期匹配剪辑；NO DEGREE LAW 物理机位、每段一个主运镜、景别服从当拍动作；纯表演式无对白无口型。附 11 章真人 MV 导演方法论 + 两次自检。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| <img src="case-studies/2026-10-summer-pool-beach-waterline-mv-4-segment/cover.png" width="160"> | [024 · Summer Pool/Beach/Waterline MV (Four Segments)](./case-studies/2026-10-summer-pool-beach-waterline-mv-4-segment/) | 四段真人夏日 MV（55s · 9:16 竖屏 · 音频窗口 00:00-10/10-25/25-40/40-55）：图 1 只锁人物身份、不复制姿势/背景/机位，四段都重传同一张图；倾斜构图=高位斜俯+画面滚转+海岸线对角（非简单歪相机）；Fixed Floor-Level POV 贴地垂直仰拍；第三段唯一硬切精确 00:03.000、00:08 为连续后退跟拍不切；第四段 split-level waterline 半水上半水下 + 泡沫前景逐步揭示、一镜到底。硬切与镜头内连续运动分开写。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| <img src="case-studies/2026-10-baifeng-mengchen-classical-dance-six-segment/cover.png" width="160"> | [025 · BaiFeng MengChen Classical Dance (Six Segments, Dual-Generation Cut)](./case-studies/2026-10-baifeng-mengchen-classical-dance-six-segment/) | 六段真人古风舞蹈 MV（79.882s · 105.25 BPM）：图 1 锁人物+完整环境、不重写外貌；从《舞蹈动链 H3 库》调用 C16/C17/C24/C28 等标准件重新编舞（进入路径/受力/峰值/惯性/回收）；第三段奉上完整 12.455s 原文提示词一条（不拆），实际以该原文双生成源片、手动剪辑，剪辑点全曲 33.916（local 6.958，Shot3结束/Shot4开始）；段内局部特写引导 vs 段间动作匹配分开；Dolly Zoom 只放关键失控点；人物称呼统一 Song Yu。附通用模板+五步手动剪辑流程。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |

### 2026-11 · 商业 MV 篇：多来源合并与制作方法论

| 预览 | 案例 | 简介 |
|:---:|---|---|
| — | [026 · Index Morning Trouble Commercial MV (Eighteen Segments)](./case-studies/2026-11-index-morning-trouble-commercial-mv-18-segment/) | 十八段真人商业 Idol MV（224.888s · 178 BPM · 16:9）：四张参考图分权（人物／运镜 A／运镜 B 路径／居住环境）；多来源合并 18 段（Rev.8.2–8.6 + 独立重写稿）；SEG06 从早餐桌静物重构为 178 BPM 舞蹈优先段落并加裙内同色系打底层；魔法书脑内化（删除现实实体书）；Spoken 结构化 `<Subject 1>` + `<d>[Japanese]</d>`；17 处转场动作匹配。🎬 成片见 [X 文章页](https://x.com/LoveUolanda/articles) |
| — | [027 · One Image + One Song Duet Lip-Sync MV (Seventeen Segments)](./case-studies/2026-11-one-image-one-song-duet-lipsync-mv/) | 十七段真人古装奇幻爱情 folk 对唱 MV（215.420s · 147.5 BPM · 4:3）：一张双人定妆图（只锁人物身份与服装）+ 整首歌，歌词感知切成 17 段、零切词；Full-Reference Mode 六字段；严格按 JSON `vocal` 标签绑定 S1/S2，68 句（F43/M24/D1）只选 24 个对口型窗口，单人唱口单人可见、唯一 Duet 双人同框；唱口镜头稳定、空手表演；第 03/07/11/16 段无可见唱口、Seg16 纯器乐。 |
| — | [028 · YueYouKui In-Place Guofeng Dance MV (Seventeen Segments)](./case-studies/2026-11-yueyoukui-in-place-guofeng-dance-mv-17-segment/) | 十七段写实古风竖屏舞蹈 MV（207.520s · 133.93 BPM · 9:16）：图 1 绝对锁定（人物+环境+光线零重写，全片空手）；**原地舞蹈硬约束**——不走动、不横穿场景、不逼近镜头，脚步只允许点步/盖步/并步/轴心转身；直接从《舞蹈动链 H3 库》调用 C1/C2/C3/C5/C7/C12/C16 古风身韵链并改造为无道具原地版；三 Hero 分落 SEG07 点步翻身探海线 / SEG13 掖腿转 / SEG16 高位延展（全片旋转合计 2 次）；歌词只做情绪不做插画、不对口型；每段 Shot 块动作与机位同段同时码，段尾出态即下段入口。 |
| — | [029 · INDEX Music-Dance Theatre Solo Stage Performance (Twenty-One Segments)](./case-studies/2026-11-index-music-dance-theatre-21-segment/) | 二十一段写实单人音乐舞台剧 MV（252.648s · 170.15 BPM · 9:16）：图 1 全程唯一人物母版（零外貌重写）、图 2 取上一段真实导出末帧锚定开场姿态/运动向量；真·单人舞台（无工作人员/伴舞/观众），全程持续悬浮舞蹈、不在地面行走或起跳落地；全片仅 SEG17 一次头朝下垂直下潜、SEG18 专门恢复竖直，完整竖轴旋转合计 2 次（SEG06/13）；动链库 Rev.1.12 直编并为无支撑悬浮改编（删地面承重链、抽上身路径、浮空反向配重）；Rev.8.3 用 20 个「身体局部落点→硬切→同局部近景接住→沿身体路径揭示→回到本段舞蹈」切口做段间接力；情绪非歌词插画，口型仅 SEG07/12/17(Come on!)/19；两段一组生成、SEG21 尾声单独出。附低清样片。 |
| — | [030 · Basketball Girl Cheer Dance MV (Four Independent Segments)](./case-studies/2026-11-basketball-girl-cheer-dance-mv-4-segment/) | 四段日系 K-pop 篮球应援舞 MV（50.04s · 150.50 BPM · 9:16）：Picture 1 全程全参考（金发短发不变）；歌词感知切 4 段零切词、每段自包含独立生成后期拼接，段间靠**局部特写开场匹配**（手掌/前臂/指尖）不靠模型续接；全程**虚空篮球 mime**——接球弧形空间/单手带动运球/五阶段投篮 follow-through，禁实体球特效球轨迹；全片折腕禁令；醉酒式物理运镜（贴鞋 25–35cm 起机、遮挡揭示、无角度标签）；附 ComfyUI 本地生成工作流（MiniMaxH3ReferenceToVideo + AddGuide 续接组）。🎬 [成片](./case-studies/2026-11-basketball-girl-cheer-dance-mv-4-segment/result-video.mp4) · 工作流上手文见 [docs](./docs/segmented-generation-guide.md) |
| — | [031 · Fan Furen Indoor Guofeng Solo Dance (Nine Segments, Hero Director's Cut)](./case-studies/2026-11-fan-furen-indoor-guofeng-solo-dance-9-segment/) | 九段室内古风独舞 MV（86.592s · 105 BPM · 9:16 · 动作链与 Hero 导演版 Rev.1.1）：图 1 **人物与整个室内空间一起锁死**（明令禁止反打空间/墙面背后/画外结构，不重打光不改色温）；道具清零、空手舞蹈、歌词只做情绪不做道具清单、无歌词口型；每条动作按「预载支撑→发起→动力传递→峰值→惯性→制动→入口」七段式写；**四 Hero 技术族互不替代**——SEG03 点步翻身接探海 / SEG05 紫金冠式腾空腿弧 / SEG07 跪姿螺旋扫腿起身 / SEG09 斜向大跳落地终章延展；反旋转填充（禁无意义 360°、禁摄影机绕人代转）；SEG02–09 全部**局部特写开场**——前段末 0.3–0.5s 落一个身体局部、后段首帧该局部近景、0.9–1.25s 真实后退横移升降揭示，只做视觉匹配不做动作续接，Hero 前必恢复全身。🎬 [成片 360p](./case-studies/2026-11-fan-furen-indoor-guofeng-solo-dance-9-segment/result-video.mp4) |
| <img src="case-studies/2026-11-action-motion-transfer-tutorial/picture-1-travelers-prayer-ribbons.png" width="160"> | [教程 · Action Motion Transfer（反推→切片→ComfyUI 出片）](./case-studies/2026-11-action-motion-transfer-tutorial/) | **双人动作迁移完整教程**：反推 skill 拆解白模舞参考 → 按乐句边界切 4 段（5.0/5.0/5.0/6.32s）→ ComfyUI 工作流传人物参考图与段片、设时长分辨率逐段生成 → 校验拼接。含参考分权规则、节点地图、上传/时间/分辨率逐项参数表、八项成片校验清单与翻车点；附可直接拖入的 `comfyui-workflow.json`、反推 skill 全文与本案例四段成品提示词。 |

### 2026-12 · 时尚写真、叙事 MV 与动作迁移翻拍篇：单图双职务 / 微距流光 / 动作写真 / 克苏鲁叙事 / 卧室偶像舞蹈 / 泳池换装翻拍 / 蓝天草地抖动翻拍 / 厚涂明日香 27 段翻拍 / 月夜圣诞舞厅 36-Job 双人舞 / 真希波 EVA 赛博三幕 9 段翻拍

| 预览 | 案例 | 简介 |
|:---:|---|---|
| <img src="case-studies/2026-12-crystal-cave-fashion-editorial-three-segment/picture-1-crystal-cave-blue-white-fantasy-girl.png" width="160"> | [032 · Crystal Cave Fashion Editorial (Three Segments)](./case-studies/2026-12-crystal-cave-fashion-editorial-three-segment/) | 水晶洞窟蓝白幻想少女三段时尚写真 MV（44.664s · 9:16）：**一张参考图上传两次做双图分权**（图 1 锁脸/发饰/洞窟环境与暖琥珀色彩，图 2 锁全身比例/服装/赤脚/飘带）；SEG01 五组回眸写真吸附 169 BPM 乐句点，SEG02 眼→眨眼→颧骨→鼻尖→唇的完整流光微距接四组时装写真（流光只从原图暖琥珀/冷蓝白色彩关系提取），SEG03 十五秒十组时尚动作写真——完整受力链、低位腿线、侧身腰胯、背身回眸，**无音频参考、不虚构 BPM 或音乐切点**；写真段 settled pose + 微活性，动作段 initiation→peak→brake→release 两套语法分离。附生成前自检与剪辑纪律。 |
| <img src="case-studies/2026-12-purple-cat-ear-bedroom-editorial-dual-prompt/picture-1-purple-cat-ear-bedroom-selfie.png" width="160"> | [033 · Purple Cat-Ear Bedroom Editorial (Dual Prompt)](./case-studies/2026-12-purple-cat-ear-bedroom-editorial-dual-prompt/) | 紫发猫耳少女梦幻卧室双提示词归档：**Prompt A** 12.65s 八镜写真蒙太奇（双图分权：图 1 开场帧/环境/猫耳几何，图 2 全身身份权威；腰胯→腿线→手腕微距→躯干→肩颈→脸→全身局部特写接力，切点由手/头动作动机驱动；猫耳五态物理动画 + 负面护栏；无音频不发明配乐）；**Prompt B** 15.000s 十姿 EDM 卡点（单图全参考，128 BPM 拍格 0.46875s/拍、1.875s/小节、32 拍满 15s；entry→peak→recovery，切点落拍后，全片仅一次整圈转身）。 |
| <img src="case-studies/2026-12-when-will-the-world-wake-justice-lady-16-segment/images/picture-1-world-master-emerald-lady.png" width="160"> | [034 · When Will The World Wake? · 正义小姐 MV (Sixteen Segments)](./case-studies/2026-12-when-will-the-world-wake-justice-lady-16-segment/) | 《When Will The World Wake?》正义小姐 16 段克苏鲁叙事舞蹈 MV（197.05s · 124.5 BPM · 9:16）：六场景首尾闭环（A01 书房→A02 镜廊→A03 空座→A04 失序宫殿→A05 深层意识→A06 重建舞厅→A03→A01）；常规段双人物参考 + 场景母图三图分权（图 1 全片人物/服装母版，图 2 仅锁脸/妆/发并排除紫披肩与坐姿，图 3 只锁无人场景）；SEG05/06/10/11/12/15 切换为人物图 + 分镜 A/B 的回忆式多人物参考组；每段独立自包含、音频切片段内从 0 起算 fully_copy、六类 Hero 各有专属动作与摄影逻辑；附全 16 段提示词、CF 2 秒试片 SEG01 版本与 26 张参考图。 |
| <img src="case-studies/2026-12-keai-idol-pink-bedroom-dance-7-segment/images/picture-1-pink-bedroom-blonde-idol.png" width="160"> | [035 · 这么可爱真是抱歉 · 粉室偶像舞蹈 MV (Seven Segments)](./case-studies/2026-12-keai-idol-pink-bedroom-dance-7-segment/) | 《这么可爱真是抱歉》7 段日系偶像风卧室舞蹈 MV（79.20s · 139.5 BPM · 9:16 · CF 1.0MP 低清晰度展示版 768×1376）：单张 `<Picture 1>` 同时锁人物与粉色卧室（fully_preserved，只给身份/场景/自然光、不给姿势），每段配该段预切原声 fully_copy 独立生成后顺序拼接；每段 4–5 镜、单镜 2 个 Major event，按「准备→拍点命中→回弹/保持」写毫秒时间戳；全身广角↔胸上/面部特写交替，比心/眨眼/送胯/转圈/合掌鞠躬/假赌气→真心告白七段情绪梯度；无演唱、无口型、无文字、无他人；附七段合订提示词与低清晰度完整成片。🎬 [成片（低清晰度）](./case-studies/2026-12-keai-idol-pink-bedroom-dance-7-segment/result-video-lowres.mp4) |
| <img src="case-studies/2026-12-pool-summer-remake-2-segment/images/picture-1-silver-blue-pool-summer-dress.png" width="160"> | [036 · 泳池夏日礼裙 × V01 单源换装翻拍 (Two Segments)](./case-studies/2026-12-pool-summer-remake-2-segment/) | 泳池夏日礼裙 15s hyperpop 图形棚单源换装翻拍（15.042s · 160 BPM · 9:16 · CF 1.0MP 低清晰度展示版 768×1376）：单张 `<Picture 1>` 只锁身份、银蓝长发、花饰与蓝白荷叶边挂脖礼裙，不作首帧；`<Video 1>` 严格定义动作、机位、硬切与 1–4 帧闪切，`<Audio 1>` 原声按 7.750s 同界预切 fully_copy；在 7.750s 硬切处分 SEG01/SEG02 独立生成、不共享首帧，SEG02 把 8 个高潮闪切逐块写成 0.250s 镜头；正文保留 `no added/removed/advanced/delayed` 动作迁移语义。🎬 [成片（低清晰度）](./case-studies/2026-12-pool-summer-remake-2-segment/result-video-lowres.mp4) |
| <img src="case-studies/2026-12-sky-grass-remake-2-segment/images/picture-1-blue-sky.png" width="160"> | [037 · 蓝天草地白衣舞 × 抖动剪辑翻拍 (Two Segments)](./case-studies/2026-12-sky-grass-remake-2-segment/) | 蓝天草地白衣舞 10.125s 逐拍抖动剪辑翻拍（130 BPM · 9:16 · CF 1.0MP 低清晰度展示版 768×1376）：单张 `<Picture 1>` 只锁身份、黑发半扎发饰与白色国风立领短上衣/金绣边层叠短裙，不作首帧；`<Video 1>` 提供动作、走位、裙摆物理与机位高度，原剪辑弃用；`<Audio 1>` 原声按 5.538s 节拍边界预切 fully_copy；SEG01/SEG02 独立生成、不共享首帧，`one-shake-one-shake` 逐拍抖动写成 1–2 帧轻碰/104–108% 推镜/2–4 帧横移跳切/2 帧停顿；音乐 00:09.620 收束后保持干净定格到 00:10.125。🎬 [成片（低清晰度）](./case-studies/2026-12-sky-grass-remake-2-segment/result-video-lowres.mp4) |
| <img src="case-studies/2026-12-asuka-remake-27-segment/images/picture-1-asuka-hangar-fullbody.png" width="160"> | [038 · 明日香 · 厚涂降世 × V02 逐镜翻拍 (Twenty-Seven Segments)](./case-studies/2026-12-asuka-remake-27-segment/) | 明日香 56.458s（1355 帧）双源结构翻拍（9:16 · CF 1.0MP 768×1376 · 24fps · 27 段独立 Ref2VA）：V01 前 20.167s 湿厚涂红颜料从红靴向上塑出人物的 3 段连续长镜 + V02 后 36.309s 霓虹机库/红墙鱼眼/白青网格/红礼盒/漫画对半插帧/故障图形的 24 段逐镜快切；`<Picture 1>` 全片唯一身份/橙色双马尾/完整红色插入服/红色高跟踝靴/霓虹机库权威，`<Picture 2>`（无脸机甲半侧）与 `<Picture 3>`（红黑白橙墨线纹理）仅用于 SEG20；不绑定 `<Video>`，源时间窗只作离线证据，每段预切 `<Audio 1>` 器乐 cover fully_copy、段内从 0 计时、不共享首帧；最终版剔除参考服不存在的腰带/腰缝/颈部丝带，SEG12/23/25 写实负片闪帧、VHS 撕裂、datamosh、RGB 色散与红黑半调；附 27 段完整提示词、3 张参考图与 11 个输入参数文件。 |
| <img src="case-studies/2026-12-bluehair-maid-cyber-guofeng-remake-12-segment/images/picture-1-bluehair-maid-cyber-guofeng.png" width="160"> | [039 · 蓝发女仆 · 赛博古风 × V02 侧身自拍 + V03 打底裤翻拍 (Twelve Segments)](./case-studies/2026-12-bluehair-maid-cyber-guofeng-remake-12-segment/) | 蓝发女仆 · 赛博古风 26.25s（630 帧）12 段整合翻拍（9:16 · CF 1.0MP 768×1376 · 24fps · 独立 Ref2VA）：Part A 为 V02 新版 3 段（11.25s / 270f）——侧身单手自拍、右手持机驱动镜头上下弹动、左手上举扫额按顶、极近贴脸整舌前伸展示舌体正中的银色弯杆舌钉，无吐舌段清除全部舌钉词防唇部银点；Part B 为 V03/K5 旧版打底裤 9 段（15.00s / 360f）——白瓷粉蓝棚/墨黑流光屏/月洞青花窗/白瓷庭院/青金宫灯霓虹廊/青花数据墙/白瓷墨屏/青花穹室/赤金符纹控室，裙下不透明白色全包覆棉质打底裤；全片共用同一张 `<Picture 1>` 身份服装权威、逐镜前景隔离 `<Video 1>` 迁移动作与机位、每段预切 `<Audio 1>` fully_copy、不共享首帧。🎬 [整合成片（26.25s）](./case-studies/2026-12-bluehair-maid-cyber-guofeng-remake-12-segment/result-video-combined-26s.mp4) · [Part A 三段合并](./case-studies/2026-12-bluehair-maid-cyber-guofeng-remake-12-segment/result-video-v02-3seg.mp4) |
| <img src="case-studies/2026-12-moonlit-christmas-ballroom-duet-36-job/images/picture-1-misaka-rose-gown.png" width="160"> | [040 · 月夜圣诞舞厅 · 双人舞 (25 Segments / 36 Jobs)](./case-studies/2026-12-moonlit-christmas-ballroom-duet-36-job/) | 月夜圣诞舞厅 292.16s（7012 帧）全曲双人舞（100 BPM · 9:16 · ComfyUI Ref2VA 768×1376 · 24fps · 25 段 / 36 Job）：美琴金橙玫瑰礼服 × 黑子红白金格兔耳裙，两张 `<Picture 1>/<Picture 2>` 身份服装权威；开灯全彩盛装、关灯暖金逆光黑胴体轮廓（8 个暗场 Job 硬切同轴）；胸高 50mm 近身全身 90% 画面；每 Job 独立自包含、预切 `<Audio 1>` fully_copy、不共享首帧；Job 级 DTW 36/36 aligned、速度 0.9936–1.0116×、原始母带连续合成 292.167s；SEG23-J02 删去“看表”手势并以 bare wrists + 格纹腕套正向锚定，密帧复核无腕表；附 36 份完整提示词、2 张参考图、9 个输入参数文件与低清成片。🎬 [成片（低清晰度）](./case-studies/2026-12-moonlit-christmas-ballroom-duet-36-job/result-video-lowres.mp4) |
| <img src="case-studies/2026-12-mari-eva-cyber-remake-9-segment/images/picture-1-mari-pink02-plugsuit.png" width="160"> | [041 · 真希波 · EVA 赛博三幕翻拍 × V01 屋顶写真 + V02 机库长舞 + V03 超快剪 (Nine Segments)](./case-studies/2026-12-mari-eva-cyber-remake-9-segment/) | 真希波 50.667s（1216 帧）三幕 EVA 赛博翻拍（9:16 · Tela Ref2VA 1.2MP 832×1472 · 24fps · 9 段独立生成）：`<Picture 1>` 全片唯一身份/棕红长卷发/蓝发箍/红框眼镜/战损粉色 02 插入服权威，`<Picture 2>` 仅 SEG01 由本地图生图派生的高位俯拍跪坐软参考；SEG01 本人开口说“前辈你在干嘛？”→ 镜头外前辈画外音“拍照啊。”她闭唇不动 → 静默停拍 → 静默吐舌约 0.65s → 收舌微笑（无音乐）；SEG02/03 NERV 屋顶逆光喝水与白墙四连拍 H3 原生配乐；SEG04/05 V02 两段长舞沿 8.640s 拍点独立分段，各绑预切 `<Video 1>` 动作与 `<Audio 1>` 源曲 fully_copy，段内三机位硬切；SEG06–09 V03 23 个微镜收成 4 个快剪 Job，A.T. 光纹/全息膜/MAGI 代码雨/力场翼/亮粉箔/RGB/故障色块/紫色驾驶舱，末段握拳逼近张掌遮镜压黑；各 Job 段界硬切、不共享首帧。附 9 段完整提示词、2 张参考图、14 个输入参数文件与低清成片。🎬 [成片（低清晰度）](./case-studies/2026-12-mari-eva-cyber-remake-9-segment/result-video-lowres.mp4) |

### 2027-01 · 古风宅舞长曲与 34-Job 三参考分权篇

| 预览 | 案例 | 简介 |
|:---:|---|---|
| <img src="case-studies/2027-01-yunshang-yao-guofeng-dance-mv-16-segment-34-job/images/picture-1-huoling-black-hair-redgold-gown.png" width="160"> | [042 · 云裳谣 · 古风宅舞 MV × 火桑林等归 (16 Segments / 34 Jobs)](./case-studies/2027-01-yunshang-yao-guofeng-dance-mv-16-segment-34-job/) | 《云裳谣》240.000s（5760 帧）单人古风宅舞 MV（139.5 BPM · 4:3 · 1408×1056 · 24fps · Tela Ref2VA · 16 段 / 34 Job）：三张火灵儿参考按景别切换——黑发红金全身权威 15 Job、黑发胸上面部参考 12 Job、白发腰上参考仅 SEG08-J01；五个室外空间从落花坡晨雾、树下午后、溪畔金色黄昏、月夜火桑林到云海山脊落日星夜；34 Job 各自绑定预切 `<Audio 1>` `fully_copy` 与 2.3–10.0s 参考切片 `<Video 1>`（房夫人原片躺卧五拍 + 四条福利片动作词），逐条写「拿走什么 / 不继承什么」，火系特效只用花瓣、余烬、焰丝与火焰弧；最终成片《云裳谣·云袖》按舞蹈落点重剪为 46 段 / 5760 帧。附 34 条完整提示词、5 张参考图、10 个输入参数文件与低清成片，并如实记录景别偏近、动作模板重复、6 个 Job 实际多绑白发图等实测问题。 🎬 [成片（低清晰度）](./case-studies/2027-01-yunshang-yao-guofeng-dance-mv-16-segment-34-job/result-video-lowres.mp4) |
### 摄影机语言工具箱 · 双系统标准 ＋ 舞蹈动链 H3 库（★ 第一顺位）

> 本节第一行就是本仓库的**核心资产**——[舞蹈动链 H3 库](./case-studies/2026-10-dance-motion-chain-library/)，先看它，再看摄影机双系统。

| 封面 | 标准库 | 简介 |
|:---:|---|---|
| <img src="case-studies/2026-10-dance-motion-chain-library/cover.png" width="160"> | ★★ [Dance Motion Chain Library · 舞蹈动链 H3 库（第一顺位）](./case-studies/2026-10-dance-motion-chain-library/) | **动作链标准件总库（Rev.1.14，K1-K518 封账）**：0 使用规则（三层结构/动作×运镜 1:1 同步六原则/动作链十要素/旋转预算/生成前自检十条/时间窗动作链完整性）/ A 宅舞 23 链 / B 抖舞 / C 古风 49 链 / D 多人纪律 / E 运镜纪律 / F 同曲异构 / G Hero 库 / H 13 支成品范本 / I 25 类视角库 / J 写真 9 范本 / **K 批量反推扩展库（121 支片+2 图、518 条链：BPM 全部 onset 实测+置信分层、AIGC 判定全帧证据化、变装机制五型归纳、器乐/新疆舞/京剧武戏等语汇首录；自 2026-11-17 起 K 章封账，新反推内容按整片档案制入报告库不再拆链存储，档案内动作按 `Dxxx-Ayy` 编号并登记动作索引表）** / **L 成品 T2VA 范本（Miniskirt 12 Jobs 两版 + 8s 卡点续写）** / **M 整片档案索引（batch7 起，档案内动作编号 `Dxxx-Ayy`）**（batch7 收官 57/57：首批30+D组10+E组7+F组10 全部入库，见报告库 BATCH7 单文件版与续产单文件版） / **报告库（双 skill 全量档案模板 v2 + D001–D015 逐片档案 + BATCH7 首批 D016–D066 30 片进行中 + 聊天信息回收 SUPPLEMENT）** / 拼舞模板——每条链带入态/出态与十要素描述，积木式拼舞；案例 025/028/029/031 即用本库直编。本仓库只读副本，正本在本地 git。 |
| <img src="case-studies/2026-10-physical-camera-position-library/cover.png" width="160"> | [System A · Physical Camera Position Library](./case-studies/2026-10-physical-camera-position-library/) | **机位视角系统（摄影机在哪里）**：25 类视角物理定义块全文（贴地仰视/虫眼/正上方90°/荷兰角/贴身广角/防简化锁/8要素结构）。核心原则：不要命名效果（`low angle`），要定义产生效果的现实条件——机位一旦是"场景里的一件实物"，就无法被 H3 平均掉。 |
| <img src="case-studies/2026-10-camera-movement-discipline-library/cover.png" width="160"> | [System B · Camera Movement Discipline Library](./case-studies/2026-10-camera-movement-discipline-library/) | **动态运镜系统（摄影机怎么动、为什么动）**：E 章十条实测运镜纪律 + 物理运镜十法则（POSITION/NO DEGREE/SUBJECT-TRIGGER…）+ 十三词物理词库 + 运镜块五件套 + 反目录。核心纪律："动作负责舞蹈，摄影机负责观看"——每段一个主运镜行为，镜头只为重大空间变化而动。 |
| <img src="case-studies/2026-10-advanced-camera-combinations/cover.png" width="160"> | [Advanced Camera Movement Combinations](./case-studies/2026-10-advanced-camera-combinations/) | **物理运镜组合库（NO DEGREE VERSION）**：14 条 SEGMENT RULES + 13 词词库 + 10 组即用运镜组合（前随→侧移→越肩→回正 / 推进→遮镜→暗侧移→揭示 / 贴地滑移→起身 / Hero Lock→微推→触发响应…）。彻底取消度数语言：`ARC 40°` 淘汰，改为 START POSITION → PHYSICAL PATH → SUBJECT TRIGGER → END POSITION → FINAL FRAMING。 |
| <img src="docs/images/020-motion-transfer.jpg" width="160"> | [020 · H3 Motion Transfer — Subject-First Reconstruction](./case-studies/2026-10-h3-motion-transfer/) | **动作迁移（图1人物×目标视频动作×音频时序）**：三参考严格分权（图1=人+世界，视频1首帧=镜头几何，视频1正文=动作机制，音频1=时序权威），SUBJECT-FIRST 不可逆初始化顺序 + 八项 FINAL VALIDATION 自检。⚠️ 硬约束：**单次迁移最长 8–9 秒**，长舞按乐句拆段。附案例成片与 ComfyUI 工作流要点。🎬 [成片](./case-studies/2026-10-h3-motion-transfer/result-video.mp4) |
| <img src="docs/images/021-formation-lock.jpg" width="160"> | [021 · Four-Subject Formation Choreography (Fourteen Segments)](./case-studies/2026-10-four-subject-formation-choreography/) | 十四段四人群舞：逐字锚定块（Universal Visual Anchor）×14 次粘贴 + 动作态接力（OUTGOING HOOK→INCOMING STATE）+ 舞蹈化队形转换（脚先转/限象限/切镜代替拉远）。第 10 段完整英文提示词 + 14 段终版整合表。🎬 [SEG 10 成片](./case-studies/2026-10-four-subject-formation-choreography/assets/demo_segment10.mp4) |
| — | [Dance MV Production Skill Rev.1.0](./case-studies/2026-11-dance-mv-production-skill/) | **舞蹈 MV 通用制作方法论**：制作总公式（音乐结构→MV 概念→视觉母题→舞种语法→动作链→摄影机→Shot 切分→段间钩子→提示词→检查修订）+ 十条最高优先级 + 动作描述三档密度；覆盖参考图锁定、12 类舞种语法、动作链十要素、物理机位、剪辑连续性、提示词工程与交付标准，16 章可反复执行的商业工作流。 |




---

## 拉片研究 · 《凡人修仙传》

[`lapian-research/`](./lapian-research/) 是对 B 站 46 期《凡人修仙传》动画拉片视频的逐帧拆解与再整理：把讲解内容变成可检索、可复用的镜头规则与案例库，用的仍是本仓库这套「看片 → 拆解 → 落成规则」的反推思路。

<p align="center">
  <img src="./lapian-research/screenshots/casebook-overview.png" width="640" alt="拉片案例书界面截图：133 个案例、11 类导演意图、9 类手法类型、128 张连续帧、18 场场景蓝图的统计条，导演意图分布带与手法类型筛选条，以及插入镜头／拉轨变焦／小动作对比三张案例卡">
</p>

<p align="center"><i>拉片案例书首页：133 案例 · 11 类导演意图 · 9 类手法类型 · 128 张连续帧 · 18 场场景蓝图；按导演意图与手法类型筛选，每张案例卡含 UP 论点 / 导演问题 / 做法 / IF-THEN 决策规则 / 效果 / H3 写法。</i></p>

| 内容 | 说明 |
|---|---|
| [拉片案例书](./lapian-research/05_拉片案例书.html) | 133 个案例的视听语法库，单文件 HTML，浏览器直接打开，按导演意图筛选、逐帧查看 |
| 分析报告 · 文案记录 | 42 份逐期分析报告、43 份原文案（`视频分析报告/`、`文案记录/`） |
| 规则 · 抽帧 | 558+ 条 IF-THEN 导演决策规则；364 张连续帧抽帧图，按 46 个场景归档 |
| 60 秒介绍片 | 先讲案例书怎么查（118 案例 / 114 帧 / 15 场蓝图），再讲焦距、运镜叠加、越轴三个手法 |

目录、分镜与版权说明见 [`lapian-research/README.md`](./lapian-research/README.md)——该目录只保留研究用的静态抽帧与页面截图，不收录原片片段。

拉片数据来源：B 站 UP 主 **王十二** — <https://space.bilibili.com/20762167>

---

## 反推工作流（本仓库案例的生产方式）

每个 2026-09 之后的案例都经过同一套双 skill 流水线：

1. **probe**：ffmpeg 提取时长/帧率/音频波形，onset 检测输出卡点网格；
2. **五遍逻辑通读 + 低阈值切镜检测**（scene 阈值 0.27 探不到的转场，≤0.08 现形）；
3. **全帧率逐帧核对**：确认每个切点真伪、每个服装状态边界；
4. **复述确认** → 产出 H3 提示词 → 回测 → 收入日记。

配套工具：[`video-to-h3-prompt`](https://github.com/LoveRain1997/video-to-h3-prompt)（可复用的 H3 反推 skill）· 上游规范：[`h3-prompt-writing`](https://github.com/MiniMax-AI/MiniMax-H3/tree/main/skills/h3-prompt-writing)

## License

MIT — see [LICENSE](./LICENSE).
