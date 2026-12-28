# 明日香 · 厚涂降世 × V02 逐镜翻拍 · 27 段提示词合订

## 作品介绍

一支 9:16 竖屏、27 段独立生成的 H3 Ref2VA 动作翻拍：源片 V01 的前 20.167 秒是一段从黑场厚涂颜料逐步塑出红靴、双腿、腰腹直到完整人物的连续长镜；V02 的后 36.309 秒是霓虹机库、红墙鱼眼、白青网格、红色设备箱、红礼盒白蝴蝶结、漫画对半插帧与红白黑图形快闪的逐镜舞蹈。全片以成年女性明日香为唯一表演者，`<Picture 1>` 是全片唯一身份、橙色双马尾、红色 A10 发饰、完整红色插入服、红手套金腕环与红色高跟踝靴权威；`<Picture 2>`、`<Picture 3>` 只在 SEG20 的平面漫画对半插帧中提供无脸机甲面具与红黑橙墨线/半调纹理。源片时间窗只作离线动作与机位证据，不绑定 `<Video>`；每段绑定各自预切的 `<Audio 1>`。成片 27 段按 EDL 顺序拼接，共 1355 帧 / 24fps / 56.458 秒。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 明日香 · 厚涂降临 × 霓虹机库翻拍（ASUKA // SURFACE TENSION） |
| 画幅 / 清晰度 | 9:16 竖屏；ComfyUI Ref2VA 1.0MP 档，768×1376，24fps |
| 源片 / 成片时长 | 源片 V01 20.167s + V02 36.309s = 56.476s；成片 1355 帧 = 56.458s |
| 分段 | 27 段：V01 连续长镜 3 段（SEG01–SEG03）+ V02 逐镜/逐阶段 24 段（SEG04–SEG27） |
| 人物与服装来源 | `<Picture 1>` 唯一身份与完整服装/鞋履/机库母场景权威；SEG20 另用 `<Picture 2>`、`<Picture 3>` |
| 动作与机位来源 | V01 / V02 源片对应时间窗；仅离线证据，不绑定 `<Video>` |
| 声音 | 每段独立预切 `<Audio 1>`（器乐 cover 配乐，段内 `fully_copy`） |
| 生成方式 | ComfyUI Ref2VA；27 段 `single_pass`、独立生成、不共享首帧，按 EDL 顺序拼接 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的成年女性，全片唯一人类。身份、脸、身材比例、橙色双马尾与红色 A10 发饰、完整亮面红色插入服（蓝色领环、橙色胸甲、绿色领口与胸前条纹、黑色袖片/侧片、胸前 `02` 标记、红手套与金色腕环）以及亮面红色高跟踝靴均以 `<Picture 1>` 为准。提示词只写 `the face shown in <Picture 1>`，不描写五官；`<Picture 1>` 不是视频首帧。
- **服装与道具边界**：只使用 `<Picture 1>` 可见的服装结构，不添加参考图不存在的腰带、腰环、髋部缝线、颈部丝带或额外发饰；设备箱是闭合的红色箱体加白丝带条纹，红色礼盒是白缎带蝴蝶结；不把箱盖/蝴蝶结写成人物身上的配饰。
- **场景与视觉**：V01 是纯黑虚空中的湿厚涂红色颜料（从脚部向上实体化，末段白漆抹镜、霓虹机库显形）；V02 在深红墙、白青网格墙、白墙、黑色反光地面、红色设备箱、红色礼盒与红/白/黑图形棚之间切换，穿插圆形鱼眼近景、低机位全身、局部细节快切和 SEG20 的平面漫画对半插帧。
- **剪辑与故障语言**：V02 大量使用 `photo-cut hard cut` 的硬切/闪切；SEG12、SEG23、SEG25 等图形段把负片闪帧、VHS 扫描线/横向撕裂、像素排序 datamosh、RGB 色散、红黑半调爆点和银箔扫镜写成具体时间码内的独立镜头块。
- **声音边界**：`<Audio 1>` 是每段各自预切的完整配乐，自首帧至末帧连续、不变速、不循环、不替换；全片不新增环境声、拟音、旁白或额外人声。配乐为器乐 cover 统合曲：V01 段为暗色合成器/工业脉冲，V02 段转为高能电子流行快拍。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>` | 唯一身份、脸、发型、身体比例、完整红色插入服、红手套金腕环、红色高跟踝靴与霓虹机库母场景；全片所有段均使用 | 不是首帧、不是姿势表；不提供源片动作或机位 |
| `<Picture 2>` | 仅 SEG20：左侧无脸红色机甲面具/头盔、肩甲与胸甲板片、少量橙色发丝的对半构图母题 | 不是第二个人；不提供明日香的脸、身份、服装或鞋履 |
| `<Picture 3>` | 仅 SEG20：红黑白高对比墨线、碎片/网点与半调纹理带 | 不提供完整头肩、脸、眼睛、服装或场景；不复现文字、对白框或分格线 |
| `<Audio 1>` | 本段预切器乐配乐与时间权威；`fully_copy` | 不重新计时、不循环、不替换，也不加入额外声效 |

## 提示词结构说明

27 段共用自包含的 H3 BODY 结构，每段均可单独复制；文件头标注本段时长、音频、图片槽位与源片窗口，正文从 `subject_definitions` 开始：

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义唯一表演者 `<Subject 1>` 与各参考槽位边界；身份只引用 `<Picture 1>` |
| `summary` | 用 `[Remake — direct source-shot-faithful re-authoring]` 标明翻拍性质、本段源片窗口与总时长 |
| `retention_analysis` | 逐槽位声明保留/排除：`<Picture 1>` `fully_preserved`，`<Audio 1>` `fully_copy`；SEG20 另写 `<Picture 2>`/`<Picture 3>` 的局部保留 |
| `detailed_description` | `REFERENCE AUTHORITY`、`LOOK`、`PHYSICAL CAMERA BASELINE`、逐 `[Shot n]` 的 `TIME / ACTION / CAMERA` 与清洁画面约束 |
| `overall_soundscape` | 声明所有声音只来自 `<Audio 1>`，不添加环境声、拟音、呼吸或人声 |
| `non_diegetic_music` | 声明 `<Audio 1>` 为完整连续的器乐配乐，不变速、不循环、不剪辑 |

## 节奏与写法分析

- **两段源片结构**：V01 20.167s → SEG01–SEG03 三个连续长镜窗口（0–6.500 / 6.500–15.500 / 15.500–20.167）；V02 36.309s → SEG04–SEG27 二十四个逐镜窗口，最短 0.416s/0.417s（SEG07/SEG20），最长 5.083s（SEG04）。
- **连续长镜不拆多镜**：SEG01–SEG03 明确写 `single continuous take / no cut`，把摄影机物理位置、镜头焦段、升降与后拉路径写成一条连续运动；不把 20.167 秒 V01 压缩成多镜头蒙太奇。
- **极短镜也要独立成段**：SEG07、SEG20、SEG21、SEG24、SEG25 等 0.4–0.7 秒段落仍保留完整自包含提示词、明确时间码、逐镜动作与相机；photo-cut 硬切写成镜头边界而不是一句“快速剪辑”。
- **参考不越权**：SEG20 把红色机甲面具从原对半肖像裁成无脸侧（`<Picture 2>`），把漫画参考裁成无脸纹理带（`<Picture 3>`），只服务平面插帧；其余 26 段只用 `<Picture 1>`。
- **只写参考图真实存在的元素**：最终版将参考服不存在的腰带/腰环/髋部缝线等服装词从相关段落删除；SEG11 改成角色坐在闭合红箱上、手放膝上；SEG22/SEG23 改成礼盒白蝴蝶结拉紧，避免把红丝带误写成颈部配饰。
- **图形故障写成可执行镜头**：SEG12（红箱开盖→负片/扫描线/datamosh/RGB 撕裂）、SEG23（白蝴蝶结→红黑半调爆点→负片故障）、SEG25（银箔→负片闪帧/扫描线/RGB 分裂/像素撕裂）都把特效绑定到具体时间段和画面层。
- **段内本地时钟**：每段时间码从 `00:00.000` 重新起算，段间用对应源片切点直接拼接；每段独立预切 `<Audio 1>`，不依赖跨段共享帧或全局偏移。
- **逐段帧预算**：27 段生成时保留少量余量并按目标帧裁切，最终 EDL 合计 **1355 帧 / 24fps = 56.458s**；具体帧数见下表及 `parameters/build-config.json` 的 `postprocess`。

## 分段总览

| 段 | 源片 | 源片区间 (s) | 成片时长 | 帧数 | 参考 | 内容主线 |
| --- | --- | --- | --- | --- | --- | --- |
| SEG01 | V01 | 0.000–6.500 | 6.500s | 156 | `<Picture 1>` | 厚涂降世 · 红靴→双腿→腰腹（连续上摇长镜） |
| SEG02 | V01 | 6.500–15.500 | 9.000s | 216 | `<Picture 1>` | 厚涂上身→白漆抹镜→颈部头部显形（连续长镜） |
| SEG03 | V01 | 15.500–20.167 | 4.667s | 112 | `<Picture 1>` | 后拉全身→霓虹机库显形→英雄定格（连续长镜） |
| SEG04 | V02 | 0.000–5.083 | 5.083s | 122 | `<Picture 1>` | 怼脸鱼眼近景 · 双指触镜 |
| SEG05 | V02 | 5.083–7.617 | 2.542s | 61 | `<Picture 1>` | 白光网格墙 · 高侧踢 |
| SEG06 | V02 | 7.617–8.467 | 0.833s | 20 | `<Picture 1>` | 肩后近景 · 过肩回望 |
| SEG07 | V02 | 8.467–8.883 | 0.417s | 10 | `<Picture 1>` | 背部腰封细节 · 双快切 |
| SEG08 | V02 | 8.883–9.733 | 0.875s | 21 | `<Picture 1>` | 腰腹/侧髋/红靴 · 三细节快切 |
| SEG09 | V02 | 9.733–10.983 | 1.250s | 30 | `<Picture 1>` | 环形白光地面 · 低机位鱼眼全身 |
| SEG10 | V02 | 10.983–11.833 | 0.833s | 20 | `<Picture 1>` | 鱼眼脸近景 · 逼近镜头 |
| SEG11 | V02 | 11.833–14.133 | 2.292s | 55 | `<Picture 1>` | 红色设备箱 · 落座 |
| SEG12 | V02 | 14.133–15.200 | 1.083s | 26 | `<Picture 1>` | 设备箱开盖 · 红白快闪 |
| SEG13 | V02 | 15.200–17.717 | 2.500s | 60 | `<Picture 1>` | 红墙全身 · 比心/双拇指/指镜 |
| SEG14 | V02 | 17.717–18.983 | 1.292s | 31 | `<Picture 1>` | 白青灯墙 · 双手框发饰 |
| SEG15 | V02 | 18.983–20.250 | 1.250s | 30 | `<Picture 1>` | 白墙贴脸 · 凑近收尾 |
| SEG16 | V02 | 20.250–21.283 | 1.042s | 25 | `<Picture 1>` | 腰胯转身 · 红手套贴髋 |
| SEG17 | V02 | 21.283–21.917 | 0.625s | 15 | `<Picture 1>` | 腰腹正面 · 挺直 |
| SEG18 | V02 | 21.917–22.767 | 0.833s | 20 | `<Picture 1>` | 红靴双腿 · 迈步抬起 |
| SEG19 | V02 | 22.767–24.850 | 2.083s | 50 | `<Picture 1>` | 鱼眼怼脸 · 缓推近 |
| SEG20 | V02 | 24.850–25.267 | 0.417s | 10 | `<Picture 1>` + `<Picture 2>` + `<Picture 3>` | 漫画对半插帧 · 无脸机甲/明日香 |
| SEG21 | V02 | 25.267–25.883 | 0.625s | 15 | `<Picture 1>` | 红手套剪影 → 鱼眼红光贴脸 |
| SEG22 | V02 | 25.883–26.750 | 0.875s | 21 | `<Picture 1>` | 红礼盒白蝴蝶结 · 布料快闪 |
| SEG23 | V02 | 26.750–27.467 | 0.708s | 17 | `<Picture 1>` | 红礼盒蝴蝶结 → 负片/半调故障 |
| SEG24 | V02 | 27.467–28.067 | 0.625s | 15 | `<Picture 1>` | 红靴剪影 → 手套比小爱心 |
| SEG25 | V02 | 28.067–28.633 | 0.542s | 13 | `<Picture 1>` | 银箔/红影快闪 |
| SEG26 | V02 | 28.633–33.633 | 5.000s | 120 | `<Picture 1>` | 暗场红饰近景 · 抬手遮镜 |
| SEG27 | V02 | 33.633–36.309 | 2.667s | 64 | `<Picture 1>` | 纯黑场尾 |

## 提示词全文

以下 27 段按 SEG01–SEG27 顺序排列，每段代码块即该段的 H3 BODY 最终完整版本，可单独复制；段内时间码均从 `00:00.000` 起算。

### SEG01 · 6.500 s / 156 帧 — 厚涂降世 · 红靴→双腿→腰腹（连续上摇长镜）

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V01 0.000–6.500（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 6.500-second single continuous take in a pure black void: wet crimson impasto paint sculpts <Subject 1> from the floor upward — first her glossy red high-heeled ankle boots from <Picture 1>, then her glossy red plugsuit legs, knees, thighs, hips and waist; by the end the paint reaches her upper torso as her arms begin to lift. No cut, no face in frame, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Hyper-real high-fashion cinematography, ARRI Alexa 35 large-format look. Pure black void; in-progress zones are thick wet three-dimensional crimson impasto with palette-knife ridges, glossy wet highlights and physical shadow; completed zones become photoreal glossy red fabric, black panels, orange armor and acid-green trim. Palette deep black, crimson, EVA orange, acid green, cold cyan-white rim light. 9:16 vertical, 24 fps motion feel, fine film grain.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the dark studio/hangar space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching.

[Shot 1 — single continuous take, no cut]
TIME: 00:00.000–00:06.500.
ACTION: 00:00.000–00:01.700: on black void floor, a deep wet crimson paint pool breathes; thick palette-knife strokes push out the block heel, sole, toe and ankle shaft of one glossy red high-heeled ankle boot from <Picture 1>, then a matching second boot forms beside it; both boots settle on the black floor. 00:01.700–00:03.800: paint climbs from both boots up the shins and knees, turning thick wet ridges into the glossy red plugsuit legs with sharp black side panels; she crosses one leg slightly, plants both boots, and the camera rises with the paint. 00:03.800–00:05.800: paint sweeps over hips and waist into the glossy red plugsuit, gold waist ring and orange hip accent; she sways her hips once and the wet paint peels cleanly off the fabric. 00:05.800–00:06.500: paint climbs the lower torso, orange chest armor and acid-green chest stripe begin to bloom from thick strokes while both arms lift slightly out to her sides; her head and face stay above the frame. No cut, no second person, no source costume.
CAMERA: One continuous physical camera take, no hard cut, no dissolve, no jump. A real physical camera starts at floor level, lens 0.08 m above ground, 0.45 m from the paint pool, 85 mm lens, optical axis level, drifting on a smooth 25-degree arc from screen-left to center; from 00:01.700 the camera physically cranes straight upward along her body to waist/chest height at 1.1 m distance, keeping the red boots in the lower frame and the forming torso centered, with a slow 0.10 m push-in; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, paint sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: dark cinematic electronic build with low sub pulses, metallic scrapes and rising tension, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG02 · 9.000 s / 216 帧 — 厚涂上身→白漆抹镜→颈部头部显形（连续长镜）

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V01 6.500–15.500（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 9.000-second single continuous take: chest-up in the dark void, thick crimson impasto finishes her shoulders, arms and orange chest armor as she opens an asymmetric T-line; a thick white paint stroke sweeps physically across the lens at 00:01.800–00:02.300 and clears to reveal wet paint sculpting her neck, jaw, ear, orange twin tails and red A10 ornaments until the exact face shown in <Picture 1> resolves and turns to the camera. No cut, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Same hyper-real high-fashion look: pure black void resolving into glossy red plugsuit, orange chest armor, green trim, black sleeves, red gloves with gold cuffs; thick wet crimson, orange and warm skin-tone impasto turning into photoreal material; one physical white paint wipe across the lens; cold cyan-white rim light, 9:16 vertical, 24 fps motion feel, fine film grain.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the dark studio/hangar space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching.

[Shot 1 — single continuous take, no cut]
TIME: 00:00.000–00:09.000.
ACTION: 00:00.000–00:01.800: chest-up, thick crimson paint coats both shoulders and arms into black sleeves and red gloves with gold wrist cuffs; orange chest armor and green collar/chest stripes finish; she lifts both arms into a sharp asymmetric T-line, one arm higher, holds one beat, rolls one controlled wave from ribcage through waist, and two red paint ribbons loop around her shoulders and snap away. 00:01.800–00:02.300: a thick wet white impasto stroke sweeps physically across the lens from screen-left to screen-right, filling the frame briefly with soft white texture at 00:02.050, then peels away. 00:02.300–00:06.300: the wipe clears to reveal her shoulders and neck; thick wet warm paint climbs from the collar up the jaw and ear while orange pigment coils into the first twin-tail roots and red A10 ornaments form at the sides of her head; the facial surface resolves gradually into the exact face shown in <Picture 1>, with no facial feature text; she turns her head slowly from three-quarter to front. 00:06.300–00:09.000: her head is front-facing, the exact face shown in <Picture 1> holds on the lens, orange twin tails settle over her shoulders and the last paint mist lifts; no pullback yet, frame stays chest-up. One continuous shot, no cut, no second person.
CAMERA: One continuous physical camera take, no hard cut. A real physical camera at chest height, 1.1 m in front of her, 50 mm lens, optical axis level; it makes a slow 20-degree arc from screen-left to center while pushing physically 0.25 m closer during the neck-to-face reveal; at 00:01.800–00:02.300 thick white paint crosses in front of the lens while the camera keeps its smooth drift behind it; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, paint sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: dark cinematic electronic build with low sub pulses, metallic scrapes and rising tension, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG03 · 4.667 s / 112 帧 — 后拉全身→霓虹机库显形→英雄定格（连续长镜）

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V01 15.500–20.167（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 4.667-second single continuous pullback: starting chest-up on the exact face shown in <Picture 1>, the real camera dollies back to a full-body hero shot as wet paint peels away into the dark neon hangar of <Picture 1>; she completes a light half-turn, her orange twin tails and glossy red plugsuit swing, then she settles into a confident front three-quarter stance on her red high-heeled ankle boots and holds to the last frame. No cut, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Hyper-real high-fashion cinematography; wet dark-red and black impasto peels into a photoreal dark neon hangar with wet concrete reflections, steel gantries, cold cyan-white strip lights and thin red neon; glossy red plugsuit, orange armor and red high-heeled ankle boots clean and sharp; 9:16 vertical, 24 fps motion feel, fine film grain.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the dark studio/hangar space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching.

[Shot 1 — single continuous take, no cut]
TIME: 00:00.000–00:04.667.
ACTION: 00:00.000–00:02.000: chest-up on the exact face shown in <Picture 1>, she lowers her arms and turns slightly as the camera pulls back; wet dark-red and black paint sheets peel off the floor and walls, uncovering wet dark concrete, steel gantry shadows, cold cyan-white strip lights and thin red neon tubes of the <Picture 1> hangar; both glossy red high-heeled ankle boots plant apart on the floor. 00:02.000–00:03.600: full-body, she completes one relaxed half-turn, orange twin tails, red gloves and glossy red plugsuit swinging with the turn; residual crimson paint wisps dissolve off her shoulders; the 02 chest marking and orange chest armor catch cold rim light. 00:03.600–00:04.667: she settles into a confident front three-quarter hero stance, weight on one leg, chin level, one red-gloved hand relaxed near her hip, both boots grounded; the camera eases a final 0.20 m closer and holds clean on the pose to the last frame. No black frame, no wipe, no cut.
CAMERA: One continuous physical camera take, no hard cut. A real physical camera starts chest-up 0.65 m in front of her at eye height, 50 mm lens, level optical axis, then dollies smoothly backward along the optical axis to 3.2 m while lowering to waist height and tilting up 8 degrees, keeping her centered as the hangar is revealed; it finishes with a slow 0.20 m push-in on the hero stance; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, paint sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: dark cinematic electronic build with low sub pulses, metallic scrapes and rising tension, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG04 · 5.083 s / 122 帧 — 怼脸鱼眼近景 · 双指触镜

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 0.000–5.083（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 5.083-second single-shot remake of V02 00:00–00:05.083: in front of a flat crimson wall, <Subject 1> leans toward the lens, then the exact face shown in <Picture 1> fills a circular fisheye frame; she tilts her head with the beat, raises her right red glove, extends two fingers toward the lens and covers the lens with crimson fingertips at the end. One human only, no second person, no source costume, no on-screen text. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Flat saturated crimson wall; hard crimson key, soft warm fill on red leather, glossy highlights, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:05.083.
ACTION: At 00:00.000 <Subject 1> is centered chest-up in front of a flat crimson wall, shoulders leaning toward the camera, orange twin tails falling on both sides and the 02 chest marking at the lower edge; her gaze stays locked on the lens. From 00:00.250 the exact face shown in <Picture 1> fills a circular fisheye frame pressed very close to the lens; she leans progressively closer, tilts her head a little to screen-right and back to screen-left, rolls one shoulder with the beat, and keeps her gaze on the lens. At 00:03.400 her right red glove rises from lower right, index and middle fingers extending toward the lens; the fingertips grow larger, touch the glass at 00:04.500, then spread across and cover the lens at 00:04.750; glossy crimson glove fills the frame to 00:05.083. The face stays the exact face shown in <Picture 1>, never duplicated.
CAMERA: At 00:00.000 a real physical camera is at eye height, 0.7 m in front of her, 28 mm lens, level optical axis. At 00:00.250 a photo-cut hard cut to an 8 mm circular fisheye lens at eye height, front element 0.12–0.25 m from her face, optical axis level and centered; the camera stays almost fixed with a faint handheld drift while she advances into it; the camera stays outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG05 · 2.542 s / 61 帧 — 白光网格墙 · 高侧踢

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 5.083–7.617（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 2.534-second single-shot remake of V02 00:05.083–00:07.617: against a white-cyan grid wall and glossy grid floor, <Subject 1> shifts weight onto her left leg and drives her right red high-heeled boot into a high side kick diagonally across the frame, holds the kick for a beat, then snaps the boot down into a wide stance and begins turning away. One human only, no on-screen text. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Cold white-cyan illuminated tile grid wall and glossy grid floor; bright clinical key, red rim on glossy red suit and boots, sharp floor reflections, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:02.534.
ACTION: Full-body <Subject 1> stands centered in a wide stance before a bright white-cyan illuminated grid wall, both glossy red high-heeled ankle boots planted. At 00:00.250 she shifts weight onto her left leg and leans her upper body to screen-right; from 00:00.350 to 00:01.900 she drives her right leg into a high side kick diagonally toward upper right, the red high-heeled boot reaching head height with toe pointed; she holds the kick at 00:01.200–00:01.800, then snaps the leg down and plants both boots wide by 00:02.200 while turning her shoulders toward screen-right. Twin tails swing behind her.
CAMERA: A real physical camera sits on the floor, lens 0.35 m above ground, 2.6 m from her, 18 mm wide-angle lens, optical axis tilted upward 25 degrees; it holds a low full-body composition with a small handheld follow as the kick rises; both boots and the full red silhouette stay inside frame; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG06 · 0.833 s / 20 帧 — 肩后近景 · 过肩回望

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 7.617–8.467（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.850-second single-shot remake of V02 00:07.617–00:08.467: seen from close behind, <Subject 1>'s head and shoulders fill the frame, orange twin tails hanging down the back of the red plugsuit; she turns her head over her right shoulder and looks back toward the lens in a three-quarter over-the-shoulder view. One human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar with a soft crimson back rim and cool edge light; shallow depth of field, glossy red plugsuit, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.850.
ACTION: Seen from close behind, the back of <Subject 1>'s head and her shoulders fill the frame, orange twin tails hanging down the back of the glossy red plugsuit. At 00:00.150 she begins turning her head over her right shoulder; by 00:00.450 the exact face shown in <Picture 1> is visible in a three-quarter over-the-shoulder look; her gaze finds the lens and holds to 00:00.850. Only one person is visible.
CAMERA: A real physical camera is 0.55 m directly behind her at shoulder height, 35 mm lens, level optical axis; it holds still as she turns her head; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG07 · 0.417 s / 10 帧 — 背部腰封细节 · 双快切

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 8.467–8.883（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.416-second two-shot close-up: tight behind her upper back, a thin red harness ribbon is tied in a loose bow at the lower back of the red plugsuit and her red glove adjusts the knot; a photo-cut hard cut lands on the bow against a pale white-cyan grid with shifting window shadows. No face, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar with crimson rim light; pale white-cyan backlit grid behind the bow in the second sub-shot; glossy red fabric and ribbon, crisp shadow pattern, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame, except explicitly flat 2D graphic planes. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.416.
ACTION: 00:00.000–00:00.200: tight on <Subject 1>'s upper back in the glossy red plugsuit, a thin crimson harness ribbon tied in a loose bow at the lower back; her red glove tightens the knot once and the tails sway. At 00:00.200 a photo-cut hard cut to extreme close-up of the same bow centered against a pale white-cyan illuminated grid; she rolls one shoulder, sending a soft grid shadow across the red fabric while the ribbon tails sway to 00:00.416. No face, no second person.
CAMERA: Sub-shot 1: real physical camera 0.60 m behind her at waist height, 50 mm, level axis, slight 0.05 m push. Sub-shot 2 at 00:00.200: photo-cut hard cut to 0.40 m behind at waist height, 85 mm, locked off. Camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG08 · 0.875 s / 21 帧 — 腰腹/侧髋/红靴 · 三细节快切

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 8.883–9.733（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.850-second three-shot body-detail montage on the glossy red plugsuit as it actually appears in <Picture 1>: the front waist and torso flex as she straightens, both red gloves resting naturally at her sides; a photo-cut hard cut to macro on the side hip and black side panel with one red glove resting flat on the outer hip; a photo-cut hard cut to low close-up of red legs and red high-heeled boots stepping apart. No face, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar, crimson key and cool white rim glint on glossy red fabric and boots, wet floor reflections, shallow depth of field, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame, except explicitly flat 2D graphic planes. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.850.
ACTION: 00:00.000–00:00.217: tight front on the glossy red plugsuit waist and torso, plain smooth red fabric with its existing black side panels; she breathes in and straightens, both red gloves resting naturally at her sides, fingers relaxing. At 00:00.217 a photo-cut hard cut to macro on the side hip and black side panel of the glossy red plugsuit; her red glove rests flat on the outer hip and slides lightly down the smooth red fabric once. At 00:00.434 a photo-cut hard cut to low close-up of her glossy red legs and red high-heeled ankle boots; she steps both boots apart and lifts the right boot toe by 00:00.650, then plants it by 00:00.850. No face, no second person.
CAMERA: Sub-shot 1: 0.65 m front waist height, 85 mm, locked off. Sub-shot 2: 0.40 m side hip height, 85 mm, locked off. Sub-shot 3: floor lens 0.25 m, 1.2 m away, 50 mm tilted up 15 degrees, locked off. Hard cuts between sub-shots; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG09 · 1.250 s / 30 帧 — 环形白光地面 · 低机位鱼眼全身

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 9.733–10.983（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 1.250-second single-shot remake of V02 00:09.733–00:10.983: inside a circular pool of white light on a black void floor, <Subject 1> stands full-body in low-angle fisheye; she lifts her right knee, plants the red boot, then swings the leg across the lower frame; one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Black void with a circular white floor light and glossy black floor; cold white top light, crimson rim on glossy red suit and boots, wide fisheye perspective, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:01.250.
ACTION: Inside a circular pool of cold white light on a black reflective floor, <Subject 1> stands full-body centered in a wide stance, both red high-heeled ankle boots planted. At 00:00.100 she lifts her right knee toward the lens; at 00:00.500 she plants the red boot down hard and squares her shoulders; from 00:00.900 to 00:01.250 she swings the same leg across the lower foreground so the glossy red boot blurs near the lens. Twin tails swing behind her; full body remains in frame.
CAMERA: A real physical camera rests on the floor, lens 0.25 m above ground, 1.7 m from her, 14 mm fisheye lens, optical axis tilted upward 30 degrees; it pushes in physically 0.15 m as the knee rises; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG10 · 0.833 s / 20 帧 — 鱼眼脸近景 · 逼近镜头

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 10.983–11.833（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.850-second single-shot remake of V02 00:10.983–00:11.833: against a flat crimson wall, the exact face shown in <Picture 1> fills a fisheye close-up; she leans forward until the face nearly presses into the lens and holds her gaze on it. No hand. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Flat saturated crimson wall, hard crimson key, soft warm fill, glossy highlights and fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.850.
ACTION: Against a flat crimson wall, the exact face shown in <Picture 1> fills a circular fisheye frame; from 00:00.000 to 00:00.500 she leans steadily closer, tilting her head slightly right, and from 00:00.500 to 00:00.850 holds extremely close to the lens with her gaze on it. Twin tails and red A10 ornaments edge the frame; no hand enters.
CAMERA: A real physical camera with an 8 mm circular fisheye lens is at eye height, front element 0.20–0.35 m from her face, optical axis level and centered; it moves physically forward 0.10 m with the lean; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG11 · 2.292 s / 55 帧 — 红色设备箱 · 落座

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 11.833–14.133（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 2.300-second single-shot remake of V02 00:11.833–00:14.133: on a black reflective floor, a large closed crimson flight case with a white ribbon stripe stands centered; <Subject 1>'s red boots step in front of it, she lowers herself to sit on its closed top, rests her red gloves lightly on her knees, and settles her gaze toward the lens. No lid motion, no reaching behind her. One continuous shot, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Black void studio floor, hard white key on the white ribbon stripe, crimson rim on the glossy red suit, reflective floor, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:02.300.
ACTION: A large closed crimson flight case with steel edge trim and a white ribbon stripe sits centered on a black reflective floor. At 00:00.000 <Subject 1>'s red high-heeled boots step in front of the closed case; from 00:00.300 to 00:01.000 she lowers herself to sit on its closed top, knees together, glossy red plugsuit and twin tails centered above it. At 00:01.100 both red gloves settle lightly on her knees, shoulders relaxing; she looks toward the lens and holds steady, shoulders settling by 00:02.300. The case stays closed; no reaching behind, no lifting or opening.
CAMERA: A real physical camera is at knee height, 1.8 m in front of the case, 35 mm lens, level optical axis; it holds a centered frontal framing and pushes in physically 0.10 m; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG12 · 1.083 s / 26 帧 — 设备箱开盖 · 红白快闪

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 14.133–15.200（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 1.067-second post-production graphic-transition remake of V02 00:14.133–00:15.200: rapid photo-cut flashes of the crimson flight-case lid opening, its white lining, then aggressive editorial damage — photographic negative frames, VHS horizontal tearing, blocky pixel-sort datamosh, RGB chromatic split, red-black halftone dot glitch, and a crimson cloth wipe. No people. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Crimson red, white lining, black shadows, inverted negative cyan-white flashes, raw electronic glitch texture, clear horizontal scanlines, blocky pixel corruption, hard flash highlights, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:01.067.
ACTION: A rapid photo-cut flash sequence of the crimson flight case opening, visibly built as aggressive editorial post-production damage: at 00:00.000 the white-lined lid swings up in normal colour; at 00:00.220 the entire frame snaps to a photographic negative (glowing cyan-white lid against black-red inverted shadows); at 00:00.400 the negative frame tears into horizontal VHS scanlines and blocky pixel-sort datamosh with RGB chromatic fringing; at 00:00.580 the picture breaks into a high-contrast red-black halftone dot glitch with jagged horizontal displacement; at 00:00.760 a negative flash of the crimson interior strobes with cyan edge trails and electronic noise; at 00:00.920 a crimson cloth close-up sweeps across the lens and wipes the glitch away, settling to full crimson by 00:01.067. No person, no text, no readable UI or subtitles.
CAMERA: Each flash is a real physical camera close to the case at chest height, 0.6 m away, 50 mm lens, level optical axis, with a small physical push on each cut; hard cuts between sub-shots; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG13 · 2.500 s / 60 帧 — 红墙全身 · 比心/双拇指/指镜

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 15.200–17.717（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 2.517-second single-shot remake of V02 00:15.200–00:17.717: against a flat crimson wall, <Subject 1> spins in full-body, then hits heart hands, double thumbs-up and two index fingers pointing into the lens, finally pushing her right red glove toward the camera. One human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Flat crimson wall, saturated red key and warm fill, glossy red plugsuit highlights, crisp full-body silhouette, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:02.517.
ACTION: Full-body <Subject 1> stands against a flat crimson wall, both red high-heeled ankle boots planted. At 00:00.000 she is turning in from her back, orange twin tails swinging around; by 00:00.350 she squares to camera; at 00:00.450 both red gloves meet at her chest in a heart shape; at 00:00.950 both gloves flip into a double thumbs-up at chest height; at 00:01.400 both index fingers point straight into the lens; at 00:01.900 her right red glove pushes forward and grows large at the lower frame, sweeping toward the lens by 00:02.517. Shoulders bounce once on each accent.
CAMERA: A real physical camera is at eye height, 2.4 m in front of her, 35 mm lens, level optical axis; it holds full-body framing with a tiny physical push-in on each accent; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG14 · 1.292 s / 31 帧 — 白青灯墙 · 双手框发饰

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 17.717–18.983（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 1.266-second single-shot remake of V02 00:17.717–00:18.983: against a white-cyan illuminated wall, chest-up, <Subject 1> raises both red gloves beside her head to frame her orange twin-tail roots and red A10 ornaments, fingers spread; she bounces her shoulders and tilts her head. One human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Bright white-cyan illuminated wall, soft cool key and red rim on glossy red suit, clean high-key background, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:01.266.
ACTION: Chest-up <Subject 1> stands before a bright white-cyan illuminated wall. At 00:00.050 both red gloves rise from her shoulders to the sides of her head, fingers spread, framing her orange twin-tail roots and red A10 hair ornaments without forming any animal headpiece; at 00:00.450 she bounces her shoulders once; at 00:00.800 she tilts her head slightly and fans her fingers; holds to 00:01.266. Her gaze stays on the lens.
CAMERA: A real physical camera is at eye height, 0.95 m in front of her, 50 mm lens, level optical axis; it holds with a slight handheld drift; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG15 · 1.250 s / 30 帧 — 白墙贴脸 · 凑近收尾

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 18.983–20.250（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 1.267-second single-shot remake of V02 00:18.983–00:20.250: against a white-cyan wall, the exact face shown in <Picture 1> fills a close view; she leans in, tilts her head, bounces her shoulders, and at the end brings a red glove toward the lens edge. No tongue, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Bright white-cyan wall, soft cool key, red suit edge in lower frame, clean high-key light, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:01.267.
ACTION: Against a white-cyan illuminated wall, the exact face shown in <Picture 1> fills a close frame. From 00:00.000 to 00:00.600 she leans steadily toward the lens, tilting her head to screen-left; from 00:00.600 to 00:00.950 she bounces her shoulders once and tilts her head back; at 00:01.000 her right red glove rises at lower right and extends fingertips toward the lens edge by 00:01.267. Her gaze stays on the lens; no other person.
CAMERA: A real physical camera is at eye height, starting 0.55 m from her and moving physically forward to 0.35 m, 28 mm lens, level optical axis; it advances with her lean; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG16 · 1.042 s / 25 帧 — 腰胯转身 · 红手套贴髋

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 20.250–21.283（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 1.033-second single-shot remake of V02 00:20.250–00:21.283: dark hangar, tight on <Subject 1>'s waist and hips in the plain glossy red plugsuit from <Picture 1>; she turns her hips away from camera and back in one slow natural arc, both red gloves resting lightly on the outer hips. Face not visible. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar, hard crimson rim light, cool cyan edge on glossy red fabric, shallow depth of field, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:01.033.
ACTION: Tight on <Subject 1>'s waist, hips and upper thighs in the plain glossy red plugsuit from <Picture 1>, smooth red fabric with its existing black side panels; she turns her hips away from the lens and back in one slow natural arc, both red gloves resting lightly on the outer hips and following the turn, fingers relaxed. At 00:00.550 she sways hips toward screen-right and then back by 00:01.033. Orange twin-tail tips appear at the top edge; no face, no second person.
CAMERA: A real physical camera is at waist height, 1.1 m from her, 50 mm lens, level optical axis; it makes a small physical arc from left side to front-left as she turns; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG17 · 0.625 s / 15 帧 — 腰腹正面 · 挺直

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 21.283–21.917（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.634-second single-shot remake of V02 00:21.283–00:21.917: tight front detail of the plain glossy red plugsuit waist and abdomen from <Picture 1> as <Subject 1> straightens her posture, both red gloves resting lightly at her sides. No face. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar, crimson key and cool white glint on the glossy red fabric, plain plugsuit waistline, shallow depth of field, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.634.
ACTION: Tight front detail on the plain glossy red plugsuit waist and abdomen from <Picture 1>, smooth red fabric with its existing black side panels. At 00:00.100 <Subject 1> straightens her posture, the red fabric flexing naturally; at 00:00.300 her red gloves rest lightly at her sides, fingers relaxing; by 00:00.634 she settles and holds. No face, no second person.
CAMERA: A real physical camera is 0.65 m in front at waist height, 85 mm lens, level optical axis; locked off; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG18 · 0.833 s / 20 帧 — 红靴双腿 · 迈步抬起

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 21.917–22.767（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.850-second single-shot remake of V02 00:21.917–00:22.767: low close-up on the glossy red legs and red high-heeled ankle boots; one boot lifts and plants forward on the reflective black floor. No face. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Dark hangar, crimson key and cold cyan rim on glossy red boots, wet floor reflections, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.850.
ACTION: Low close-up on <Subject 1>'s glossy red legs and red high-heeled ankle boots on a dark reflective floor. At 00:00.100 she lifts her right knee, the red boot rising into frame; at 00:00.450 she plants it forward; at 00:00.750 she shifts weight onto it and settles by 00:00.850. Both boots match <Picture 1>; no face.
CAMERA: A real physical camera sits at floor level, lens 0.25 m above ground, 1.3 m from her, 50 mm lens, optical axis tilted upward 15 degrees; locked off; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG19 · 2.083 s / 50 帧 — 鱼眼怼脸 · 缓推近

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 22.767–24.850（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 2.083-second single-shot remake of V02 00:22.767–00:24.850: against a flat crimson wall, the exact face shown in <Picture 1> fills a circular fisheye frame; she slowly presses closer with tiny head tilts and holds her gaze on the lens. No hand, no second person. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Flat saturated crimson wall, hard crimson key, soft warm fill, glossy highlights and fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:02.083.
ACTION: Against a flat crimson wall, the exact face shown in <Picture 1> fills the center of a circular fisheye frame. Over the full 2.083 seconds she leans slowly closer in small increments, tilts her head a fraction toward screen-right then back, and keeps her gaze fixed into the lens; orange twin tails and red A10 ornaments edge the frame; no hand enters. The face is never replaced or duplicated.
CAMERA: A real physical camera with an 8 mm circular fisheye lens is at eye height, front element 0.20–0.28 m from her face, optical axis level and centered; it stays almost fixed with a faint handheld drift while she advances; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG20 · 0.417 s / 10 帧 — 漫画对半插帧 · 无脸机甲/明日香

**参考**：`<Picture 1>` + `<Picture 2>` + `<Picture 3>` + `<Audio 1>`｜**源片窗口**：V02 24.850–25.267（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.
<Picture 2>: reference only for the red faceless mecha mask/helmet and armored shoulder/chest plates in this single flat manga insert; it contains no face, is not a person and never supplies identity, hair, outfit or footwear.
<Picture 3>: reference only for red-black-white-orange ink lines, shard/halftone texture and vertical split composition style; never identity, face, hairstyle, outfit, footwear, scene or text.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.417-second flat 2D manga split-portrait insert replacing V02 00:24.850–00:25.267: left half is the red faceless mecha mask/helmet and armored shoulder plates from <Picture 2> with no human face; right half is <Subject 1>'s upper body and the exact face shown in <Picture 1>; rendered in the red-black-white-orange ink and halftone/shard style of <Picture 3>. One human only, no text, no bubbles, no borders. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and hangar palette; identity/costume/footwear only, never a hard first frame.
<Picture 2> — weak_reference: faceless red mecha mask/helmet and armor plates only in this 0.417s manga insert; non-human, no face, not an identity source.
<Picture 3> — weak_reference: red-black-white-orange ink and halftone/shard texture only; never face, identity, hairstyle, outfit, footwear, scene or text.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. The faceless red mecha mask/helmet from <Picture 2> is non-human hardware with no pilot, no face and no second body. <Picture 3> contributes ink and halftone texture only. Face text is never described; use only the reference. Footwear: glossy red high-heeled ankle boots from <Picture 1>, both boots consistent. No text, subtitles, logos, watermarks, UI, speech bubbles or borders.

LOOK:
Flat red-black-white-orange manga ink and halftone print texture from <Picture 3>; clean graphic image with no page furniture, fine print grain, 9:16 vertical graphic frame.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.417.
ACTION: A flat graphic composition fills the frame for 0.417 seconds: the left half shows the red faceless mecha mask/helmet and armored shoulder/chest plates from <Picture 2>, with no eye, no skin and no human face inside it; the right half shows <Subject 1>'s upper body, orange twin tails, red A10 ornaments and the exact face shown in <Picture 1>. The whole image uses the high-contrast red, black, white and orange ink lines, shard/halftone texture and vertical split composition style of <Picture 3>. The two halves meet on a clean central axis; the left is non-human hardware with no pilot, the right is the only human; ink grain shivers slightly across the full 0.417 seconds.
CAMERA: This is a flat 2D print plane. A fast 4 percent push-in is applied as a pure plane scale; no camera, rig, page edge, border, speech bubble or text appears.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG21 · 0.625 s / 15 帧 — 红手套剪影 → 鱼眼红光贴脸

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 25.267–25.883（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.616-second two-shot: on a bright white panel, a flat crimson silhouette of her open right red glove rises palm-forward, fingers spread; a photo-cut hard cut lands on an extreme fisheye face close-up against a crimson wall as a small round crimson light disc drifts across the lower foreground. One human only, no face description. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Sub-shot 1 high-contrast white panel with flat crimson glove silhouette and soft red edge glow. Sub-shot 2 flat crimson wall with hard crimson key and a warm red foreground light disc. Fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame, except explicitly flat 2D graphic planes. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.616.
ACTION: 00:00.000–00:00.300: on a bright white illuminated panel, a flat crimson silhouette of <Subject 1>'s open right red glove rises palm-forward, fingers spread wide; the fingers spread a little further and the palm presses toward the viewer. At 00:00.300 a photo-cut hard cut to an extreme fisheye close-up of the exact face shown in <Picture 1> against a flat crimson wall; a small round glowing crimson light disc drifts from lower left across the lower foreground to 00:00.616, casting a soft red rim; her gaze stays on the lens. No second hand, no second person.
CAMERA: Sub-shot 1: real physical camera 0.8 m directly in front of the white panel, 50 mm, level axis, locked off. Sub-shot 2 at 00:00.300: photo-cut hard cut to 8 mm circular fisheye at eye height, front element 0.18 m from her face, level and centered, faint handheld drift. Camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG22 · 0.875 s / 21 帧 — 红礼盒白蝴蝶结 · 布料快闪

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 25.883–26.750（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.867-second graphic detail remake of V02 00:25.883–00:26.750: rapid photo-cut flashes of two red-gloved hands pulling and tightening a white satin ribbon bow on a crimson gift box, a macro of glossy red fabric and gold wrist cuff, and a red cloth blur; no face, no person's neck. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Glossy crimson gift box, crisp white satin ribbon bow with clear loops and tails, red gloves with gold wrist cuffs, high-contrast red flash highlights, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.867.
ACTION: A rapid photo-cut flash sequence on a crimson gift box: at 00:00.000 a close-up of the top of the glossy crimson gift box with a white satin ribbon bow; both red-gloved hands grip the bow loops and pull them tight, cinching the white knot firm by 00:00.280. At 00:00.300 a photo-cut hard cut to a macro of glossy red fabric, the white ribbon edge and gold wrist cuff sliding past; at 00:00.550 a red cloth sweeps diagonally across the lens, becoming a soft red blur by 00:00.867. No face, no second person, no text.
CAMERA: Each flash is a real physical camera close to the gift box at waist height, 0.45 m away, 85 mm lens on the bow and fabric macro and 50 mm on the cloth wipe, level optical axis; hard cuts between flashes; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG23 · 0.708 s / 17 帧 — 红礼盒蝴蝶结 → 负片/半调故障

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 26.750–27.467（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.717-second two-shot: close on the top of a crimson gift box as both red-gloved hands give the white satin ribbon bow a final tug; a photo-cut hard cut lands on a red halftone dot burst from a white-hot center, then breaks into a brief photographic-negative/electronic glitch flash. No face, no person in the second sub-shot. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Crimson gift box with a crisp white satin ribbon bow, glossy highlights; flat red-and-white halftone print with sharp dot pattern, brief inverted negative flash and electronic scanline corruption; fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame, except explicitly flat 2D graphic planes. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.717.
ACTION: 00:00.000–00:00.300: close on the top of the crimson gift box; both red-gloved hands grip the loops of the white satin ribbon bow and pull them taut upward, the bow knot cinching tight. At 00:00.300 a photo-cut hard cut to a flat crimson halftone dot burst radiating outward from a white-hot center on a red field; the dots expand, split into RGB fringes and tear into short horizontal scanline glitches from 00:00.560; at 00:00.660 a single photographic-negative flash inverts the field to cyan-white and black-red, then snaps back to red by 00:00.717. No face, no character in the second sub-shot, no text.
CAMERA: Sub-shot 1: real physical camera 0.55 m from the gift box at waist height, 50 mm, level axis, locked off. Sub-shot 2: flat 2D graphic plane with a rapid 5 percent plane push-in; no camera apparatus appears.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG24 · 0.625 s / 15 帧 — 红靴剪影 → 手套比小爱心

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 27.467–28.067（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.600-second two-shot: on a pure white field, a flat crimson silhouette of her legs in red high-heeled boots steps across the frame; a photo-cut hard cut lands on a close-up of her red glove making a small finger-heart around a glowing crimson point against a red background. No face, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Pure white field with flat crimson boot silhouette followed by flat crimson background with glossy red glove and a warm red point glow; crisp graphic contrast, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame, except explicitly flat 2D graphic planes. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.600.
ACTION: 00:00.000–00:00.316: on a pure bright white field, a flat crimson silhouette of <Subject 1>'s lower body and both red high-heeled ankle boots steps from screen-right toward screen-left, the block heel and ankle shaft profile matching <Picture 1>. At 00:00.316 a photo-cut hard cut to a close-up against flat crimson: her red-gloved thumb and index finger pinch together to form a small finger-heart around a glowing crimson point, the hand holding then drifting slightly toward the lens by 00:00.600. No face, no second hand.
CAMERA: Sub-shot 1: flat 2D graphic plane, silhouette translates laterally, no camera apparatus. Sub-shot 2 at 00:00.316: photo-cut hard cut to a real physical camera 0.35 m from the hand, 85 mm, level axis, locked off; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG25 · 0.542 s / 13 帧 — 银箔/红影快闪

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 28.067–28.633（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 0.566-second graphic flash sequence for V02 00:28.067–00:28.633: silver foil sweeps across the lens, a photographic-negative flash and red halftone glitch tear through the frame, then a crimson silhouette of a red booted leg crosses a white field; no people. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Liquid-silver highlights, inverted negative cyan-black flashes, red halftone print with horizontal scanline tearing and blocky pixel glitch, white field with crimson boot silhouette; flash cuts, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:00.566.
ACTION: A rapid photo-cut flash sequence: at 00:00.000 crumpled liquid-silver foil sweeps diagonally across the lens from left to right; at 00:00.230 a flat crimson halftone dot frame flashes, immediately inverting to a photographic negative with cyan-white highlights and black-red shadows, while horizontal VHS scanlines tear across it; at 00:00.360 the picture snaps back to a crimson silhouette of a red high-heeled booted leg striding across a pure white field with a brief RGB split and pixel tear along the leg edge; by 00:00.566 the white field exits into black. No face, no second person, no text.
CAMERA: The foil is shot with a real physical camera 0.4 m from a crumpled silver sheet, 50 mm lens, as the foil crosses the lens; the halftone and silhouette frames are flat 2D graphic planes; no camera apparatus appears in the graphic frames.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG26 · 5.000 s / 120 帧 — 暗场红饰近景 · 抬手遮镜

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 28.633–33.633（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 5.000-second single-shot remake of V02 00:28.633–00:33.633: in a black hangar edged by thin red neon, <Subject 1> is framed chest-up, red A10 hair ornaments and exact face from <Picture 1> centered; she sways her shoulders and tilts her head, then raises her right red glove until it covers the lens completely. No antlers, no red nose, one human only. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Pure black hangar with thin red neon lines; crimson key, soft red rim on glossy red suit and glove, dark background, fine film grain, 9:16 vertical, 24 fps motion feel.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:05.000.
ACTION: In a pure black hangar crossed by thin red neon lines, <Subject 1> is framed chest-up, orange twin tails and red A10 ornaments centered above the glossy red plugsuit. From 00:00.000 to 00:02.000 she sways her shoulders left and right with the beat and tilts her head slightly, her gaze fixed on the lens; at 00:02.100 she raises her right red glove beside her face, palm toward the lens; from 00:02.700 to 00:04.300 the open glove grows steadily larger until it fills most of the frame; by 00:05.000 the glossy crimson palm completely covers the lens and the frame turns dark red. Only one person is visible.
CAMERA: A real physical camera is at eye height, 1.5 m in front of her, 50 mm lens, level optical axis; it pushes in physically 0.30 m during the shoulder sway, then holds as her glove approaches and covers the lens; camera outside the frame.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

### SEG27 · 2.667 s / 64 帧 — 纯黑场尾

**参考**：`<Picture 1>` + `<Audio 1>`｜**源片窗口**：V02 33.633–36.309（仅作离线证据，不绑定 `<Video>`）

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, orange twin-tail hair with red A10-style hair ornaments, her complete glossy red plugsuit (blue collar ring, orange chest armor, green collar and chest stripes, black sleeves and side panels, the 02 chest marking, red gloves with gold wrist cuffs) and her glossy red high-heeled ankle boots. <Picture 1> is not the video's first frame.

summary:
[Remake — direct source-shot-faithful re-authoring] A 2.676-second black-tail remake of V02 00:33.633–00:36.309: the frame is pure black from the first frame to the last, with no person, object, text, logo, red line or graphic; only the audio continues. <Audio 1> is the complete soundtrack and timing authority.

retention_analysis:
<Picture 1> — fully_preserved: identity, the face shown in <Picture 1>, orange twin tails and red ornaments, body proportions, complete glossy red plugsuit, red gloves with gold cuffs, glossy red high-heeled ankle boots and the dark neon hangar palette; identity/costume/footwear authority only, never a hard first frame.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no voice.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in the frame: <Subject 1>, defined only by <Picture 1>. No second performer, double, clone, mirror duplicate or reflection of another person. Face text is never described; use only the reference. Footwear in every visible moment: the glossy red high-heeled ankle boots from <Picture 1>, same block heel, ankle shaft, material and colour. No text, subtitles, logos, watermarks, UI or speech bubbles anywhere.

LOOK:
Pure black frame with no visible texture or graphic beyond fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the hangar/studio space and kept completely outside the visible frame. No recording equipment, support, rig or filming apparatus is visible. Perspective comes only from actual camera height, distance, lens and optical axis — never from cropping, warping or digital stretching. Fisheye views use real physical fisheye lenses.

[Shot 1]
TIME: 00:00.000–00:02.676.
ACTION: Pure black frame for the full 2.676 seconds. No person, no glove, no red glow, no line, no object, no text, no logo and no graphic appears at any moment; the black holds unchanged from 00:00.000 to 00:02.676 while the audio continues.
CAMERA: No physical camera move is required; the frame is a pure black plane and no camera apparatus, rig or text is visible.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, foley, footsteps, fabric rustle, glove sounds, breathing or voice; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: driving dark electro-pop with a fast cutting pulse, instrumental. Do not re-time, loop, cut, mute or replace it.
```

