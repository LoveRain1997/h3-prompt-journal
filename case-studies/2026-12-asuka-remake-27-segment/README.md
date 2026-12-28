# 明日香 · 厚涂降世 × V02 逐镜翻拍（27 段 · Ref2VA · 9:16）

<p align="center">
  <img src="./images/picture-1-asuka-hangar-fullbody.png" width="300" alt="明日香 · 全片唯一身份、红色插入服、红色高跟踝靴与霓虹机库母场景参考图">
</p>

> 一支 **56.458 秒（1355 帧）、27 段独立生成、9:16 竖屏、ComfyUI Ref2VA** 的动作翻拍：V01 前 20.167 秒是纯黑虚空中湿厚涂红色颜料从红靴向上塑出完整人物的三段连续长镜；V02 后 36.309 秒是霓虹机库、红墙鱼眼、白青网格、红色设备箱、红礼盒白蝴蝶结、漫画对半插帧与红白黑图形快闪的逐镜舞蹈。全片用 `<Picture 1>` 锁定唯一成年女性明日香、橙色双马尾、红色 A10 发饰、完整亮面红色插入服与红色高跟踝靴；源片时间窗只作离线动作/机位证据，不绑定 `<Video>`；每段绑定自己的 `<Audio 1>` 预切器乐配乐。完整提示词见 [`prompt.md`](./prompt.md)，参考图见 [`images/`](./images/)，本次使用的输入参数文件见 [`parameters/`](./parameters/)。

## 项目概览

| 项目 | 说明 |
|---|---|
| 作品名 | 明日香 · 厚涂降临 × 霓虹机库翻拍（配乐标题 `ASUKA // SURFACE TENSION`） |
| 画幅 / 清晰度 | 9:16 竖屏；ComfyUI Ref2VA **1.0MP 档，768×1376**，24fps |
| 源片 / 成片时长 | 源片 V01 20.167s + V02 36.309s = 56.476s；成片 **1355 帧 = 56.458s** |
| 分段 | **27 段**：V01 连续长镜 3 段（SEG01–SEG03）+ V02 逐镜/逐阶段 24 段（SEG04–SEG27） |
| 人物与服装来源 | `<Picture 1>` 为唯一身份、发型、体态、完整服装、鞋履与霓虹机库母场景权威；`<Picture 2>`、`<Picture 3>` 仅在 SEG20 使用 |
| 动作与机位来源 | V01 / V02 源片对应时间窗；仅作离线证据，**不绑定 `<Video>` 槽** |
| 声音 | 每段独立预切 `<Audio 1>`，器乐 cover 配乐，自首帧至末帧 `fully_copy` |
| 生成方式 | ComfyUI Ref2VA（`cf_ref1.api.json`；SEG20 用 `cf_ref3.api.json`），27 段 `single_pass`、独立生成、不共享首帧，按 EDL 顺序拼接 |

## Inputs（输入）

| 文件 | 槽位 | 权责与使用范围 |
|---|---|---|
| [`images/picture-1-asuka-hangar-fullbody.png`](./images/picture-1-asuka-hangar-fullbody.png) | `<Picture 1>` | **全片唯一身份、服装、鞋履与母场景权威**（953×1650）：成年女性、橙色双马尾与红色 A10 发夹、完整亮面红色插入服（蓝色领环、橙色胸甲、绿色领口/胸前条纹、黑色袖片与侧片、胸前 `02` 标记、红手套与金色腕环）、亮面红色高跟踝靴，以及暗色霓虹机库。它只定义人物与造型，**不是视频首帧，也不是姿势表**。27 段全部使用。 |
| [`images/picture-2-asuka-mecha-mask-half.png`](./images/picture-2-asuka-mecha-mask-half.png) | `<Picture 2>` | **仅 SEG20**：左侧 500×1536 无脸红色机甲面具/头盔、肩甲与胸甲板片、少量橙色发丝，只提供红色机甲半侧与对半构图母题；**不是第二个人**，不提供明日香的脸、身份、服装或鞋履。 |
| [`images/picture-3-asuka-manga-texture.png`](./images/picture-3-asuka-manga-texture.png) | `<Picture 3>` | **仅 SEG20**：左侧 700×1036 无脸红黑白橙墨线、碎片/网点与半调纹理带，只提供对半构图的漫画墨线与纹理语言；不含眼睛、脸、完整头肩或场景，不复现文字、对白框或分格线。 |
| 每段预切 `<Audio 1>`（27 份） | `<Audio 1>` | **每段完整配乐与时间权威**：器乐 cover 统合曲 `ASUKA // SURFACE TENSION (V01+V02 combined score)` 按各段源时间窗预切；每段自首帧至末帧连续、不变速、不循环、不替换，不添加环境声、拟音、旁白或额外人声。 |

- 全片只使用一名表演者：`<Subject 1>`，只引用 `the face shown in <Picture 1>`，提示词正文不写五官、肤色或表情细节。
- 27 段各自独立完整，段内时间码全部从 `00:00.000` 重新起算；段间不共享首帧，不依赖跨段接力。
- V01 为连续长镜（0–6.500 / 6.500–15.500 / 15.500–20.167s）；V02 从 `00:00.000` 独立起算，覆盖 0–36.309s。

## 输入参数文件（parameters/）

| 文件 | 作用与关键内容 |
|---|---|
| [`parameters/build-config.json`](./parameters/build-config.json) | 最终编译配置：`mode=motion_transfer`、27 个场景的参考图/音频/工作流重写、Ref2VA 9:16 1.0MP、`postprocess.trim_to_target` 的逐段目标帧表（合计 1355 帧） |
| [`parameters/transfer-plan.json`](./parameters/transfer-plan.json) | 翻拍主计划：27 段的源片（V01/V02）、起止时间、标题/入出态、参考图槽位、提示词文件路径与 `ref2va` 单段策略 |
| [`parameters/motion-sequence.json`](./parameters/motion-sequence.json) | 音乐/动作序列设计：段落主题、关键动作链、镜头节奏与 V01→V02 衔接 |
| [`parameters/reference-map.json`](./parameters/reference-map.json) | 参考权威映射：`<Picture 1>` 全片身份/服装/场景范围；`<Picture 2>`、`<Picture 3>` 仅绑定 SEG20 及排除项 |
| [`parameters/shot-spec.json`](./parameters/shot-spec.json) | 镜头级源证据摘要：源片窗口、镜号与关键时间点，用于提示词重写与验收 |
| [`parameters/source-plan-lock.json`](./parameters/source-plan-lock.json) | 源计划锁：提示词/输入/执行计划及各段 `job_sha256`，用于判断分段产物是否仍对应当前提示词与参考 |
| [`parameters/execution-plan.json`](./parameters/execution-plan.json) | 27 段执行计划：每段输入、工作流、音频、参考图、目标帧数、输出与验收字段 |
| [`parameters/video-job-spec.json`](./parameters/video-job-spec.json) | 视频任务规格：引擎工作流、画幅/时长/帧率、参考图映射与输出约束 |
| [`parameters/reverse-v01.json`](./parameters/reverse-v01.json) | V01 反推证据：连续长镜阶段划分、厚涂实体化过程、机位与关键时刻 |
| [`parameters/reverse-v02.json`](./parameters/reverse-v02.json) | V02 反推证据：24 段逐镜切点、镜头长度、动作/道具/图形暗号 |
| [`parameters/music-plan.json`](./parameters/music-plan.json) | 配乐计划：cover 模式、目标 56.476s、V01 暗色合成器/工业脉冲（测得约 117.45 BPM）与 V02 电子流行快拍（测得约 143.55 BPM）、来源结构与预切边界 |

## 参考资料与画面设计

### 1. 单图身份锁定与正向外观锚点

全片 27 段都以 `<Picture 1>` 作为唯一身份与完整服装权威，并明确声明它不是视频首帧。提示词只允许通过 `the face shown in <Picture 1>` 引用脸部，不写五官；可核对的非五官锚点是橙色双马尾、红色 A10 发饰、亮面红色插入服（蓝色领环、橙色胸甲、绿色领口/胸前条纹、黑色袖片/侧片、胸前 `02` 标记、红手套金腕环）和亮面红色高跟踝靴。这样“换了人但像参考图本人”和“保留整套服装结构”同时成立。

### 2. 只写参考图真实存在的服装元素

最终版对参考服不存在的装饰做了明确清理：不再写腰带、腰环、髋部缝线或按压缝线动作，不把红色设备箱/红色礼盒的丝带写成人物颈部围巾或服装配饰。腰腹、侧髋、红靴等细节段只使用 `<Picture 1>` 上实际可见的黑色侧片、红色手套金腕环、红色高跟踝靴与服装自然褶皱。

### 3. V01：连续长镜按时间窗拆成三段，不压成多镜头

V01 的 20.167 秒是一条连续长镜：纯黑虚空中湿厚涂红颜料从地面红靴开始，向上塑出双腿、腰腹、胸甲与手臂，末段白漆抹镜后显形在霓虹机库。SEG01–SEG03 分别覆盖 `0–6.500`、`6.500–15.500`、`15.500–20.167`，每段都写 `single continuous take, no cut`，把物理摄影机的起始高度/距离/焦段、升降弧线与后拉终点写成连续运动；禁止把连续长镜伪造成多镜蒙太奇。

### 4. V02：逐镜翻拍，photo-cut 硬切写到镜头边界

V02 的 36.309 秒是高频快切舞蹈：鱼眼怼脸、白青网格高侧踢、过肩回望、腰背/侧髋/红靴细节快切、环形白光低机位全身、红墙比心/双拇指/指镜、白青灯墙框发饰、红礼盒白蝴蝶结、银箔/红影快闪、暗场红饰近景与纯黑收尾。24 段都按源片切点/阶段独立成段，最短的 SEG07/SEG20 只有 0.417s 也保留完整 H3 提示词与逐镜时间码；快切镜头用 `photo-cut hard cut` 明确分隔，而不是笼统写“快速剪辑”。

### 5. SEG20：三图分权的无脸机甲 × 漫画对半插帧

SEG20 只用 0.417s（10 帧），但需要画风/道具与身份分离：`<Picture 1>` 负责右半明日香的脸、上半身与红色插入服；`<Picture 2>` 只给左半无脸红色机甲面具/头盔与肩甲板片；`<Picture 3>` 只给红黑白橙墨线、碎片与半调纹理。两者都无脸、无第二表演者，避免机甲参考抢占明日香身份。

### 6. 剪辑故障特效要写成独立镜头与时间码

最终版把负片、电子损坏和半调图形写进具体段落：SEG12 在红箱白衬里开盖快闪后接负片闪帧、VHS 扫描线/横向撕裂、像素 datamosh、RGB 色散与红黑半调爆点；SEG23 从白蝴蝶结拉紧切到白心半调爆点与负片故障闪；SEG25 从银箔扫镜切到负片闪帧、扫描线、RGB 分裂和像素撕裂。写法不是“加故障滤镜”，而是每个时间段明确指定画面层、颜色分裂方向和切镜顺序。

### 7. 独立自包含与逐段帧预算

27 段提示词文件都完整包含 `subject_definitions / summary / retention_analysis / detailed_description / overall_soundscape / non_diegetic_music`，每段只绑定自己的 `<Audio 1>` 与参考图槽位。生成时按段保留少量头寸，再由 `build-config.json` 的 `postprocess` 裁到精确目标帧数：

| 范围 | 内容 | 合计 |
|---|---|---:|
| SEG01–SEG03 | V01 连续长镜三段（6.500 + 9.000 + 4.667s） | 484 帧 |
| SEG04–SEG15 | V02 前 12 镜（红墙/网格/白墙/设备箱/手势与贴脸） | 486 帧 |
| SEG16–SEG27 | V02 后 12 镜（细节/鱼眼/漫画/礼盒/图形/暗场/黑尾） | 385 帧 |
| **全片** | **27 段 EDL** | **1355 帧 / 56.458s @ 24fps** |

## 可复用经验

1. **把身份、服装、道具分开授权**：单张全身图负责人和服装，无脸机甲/纹理图只负责局部图形母题，禁止第二张图提供第二个脸或第二套衣服。
2. **连续长镜只拆时间窗、不拆镜头**：源片是一条连续长镜，就在每段正文里反复强调 `single continuous take / no cut`，用物理摄影机高度、距离、焦段和运动轨迹衔接，不用硬切拼凑。
3. **极短镜头也要完整自包含**：0.4s 的闪切同样需要独立的参考声明、时间码、动作/相机与声音字段，不能省略成一句“快速闪过”。
4. **道具状态必须先锁定**：设备箱写闭合就是闭合、角色坐箱顶就是坐箱顶；礼盒蝴蝶结在箱顶就只写在箱顶，禁止写成人物颈部丝带或服装腰带。
5. **故障感用镜头语法写**：负片闪帧、VHS 撕裂、datamosh 像素块、RGB 色散、半调爆点各自对应具体时间段、画面层和切点，比一句“电子故障风”可执行。
6. **声音切片与段内时钟对齐**：每段预切自己的器乐切片，段内从 `00:00.000` 重新计时；成片按 EDL 顺序拼接，不跨段共享首帧。

## 素材文件（Assets）

- [`prompt.md`](./prompt.md) — 27 段完整提示词合订：作品介绍、全片设定、参考分权、提示词结构说明、节奏与写法分析、27 段总览，以及 SEG01–SEG27 逐段可复制 H3 BODY 全文。
- [`images/`](./images/) — 实际使用的 3 张参考图：`<Picture 1>` 全片身份/服装/鞋履/机库，`<Picture 2>` 无脸机甲半侧，`<Picture 3>` 红黑白橙墨线纹理带。
- [`parameters/`](./parameters/) — 本次生成使用的 11 个输入参数文件：构建配置、执行计划、参考映射、翻拍计划、动作序列、镜头规格、源计划锁、视频任务规格、V01/V02 反推证据与配乐计划。

## Tags

`#H3` `#prompt-engineering` `#motion-transfer` `#remake` `#27-segment` `#reference-authority` `#single-pass` `#comfyui` `#local-audio-slice` `#editorial-glitch` `#fisheye` `#vertical-video`