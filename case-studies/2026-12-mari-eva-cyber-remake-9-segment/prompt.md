# 真希波 · EVA 赛博三幕翻拍 × V01/V02/V03 · 9 段提示词合订

## 作品介绍

一支 9:16 竖屏、9 段独立生成的 H3 Tela Ref2VA 动作翻拍：把三段风格完全不同的源视频按 **V01 → V02 → V03** 顺序串成一条 50.667 秒（1216 帧 / 24fps）的 EVA 赛博三幕成片。第一幕把 V01 的户外网球写真改写成第三新东京市 NERV 屋顶训练场：高位俯拍跪坐搭话、低机位逆光喝水、NERV 白墙前四连拍；第二幕把 V02 的黑棚长舞搬进 EVA 机库同步舞台：黑环幕、白色镜面反光地、紫/橙/荧光绿轮廓光与 A.T. 力场六边形；第三幕把 V03 的 23 个 Y2K 微镜重画成 A.T. 光纹、银色全息膜、薄荷绿 MAGI 代码雨、亮粉箔片、RGB 色散、故障色块与紫色驾驶舱，最后握拳逼近、张掌遮镜压黑。全片唯一表演者为 `<Subject 1>` 真希波，`<Picture 1>` 是全片唯一身份、脸、发型、眼镜、完整战损粉色“02”插入服与配色权威。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 真希波 · EVA 赛博三幕翻拍（MARI // NERV CYBER TRILOGY） |
| 画幅 / 清晰度 | 9:16 竖屏；Tela Ref2VA 1.2MP 档，832×1472，24fps |
| 源片 / 成片时长 | V01 18.158s + V02 17.485s + V03 15.042s = 50.685s；成片 1216 帧 = 50.667s |
| 分段 | 9 段：V01 第一幕 SEG01–SEG03 + V02 第二幕 SEG04–SEG05 + V03 第三幕 SEG06–SEG09 |
| 人物与服装来源 | `<Picture 1>` 唯一身份/脸/发型/眼镜/完整服装/配色权威；`<Picture 2>` 仅 SEG01 开场跪坐姿势与高位机位软参考 |
| 动作与机位来源 | V01/V03 源片只作离线反推证据，不绑定 `<Video 1>`；SEG04–SEG05 绑定 24fps V02 源片切片 `<Video 1>` 迁移动作与节拍 |
| 声音 | SEG01–SEG03 不绑 `<Audio 1>`，H3 原生生成中文对白/环境声/EVA 赛博配乐；SEG04–SEG09 各绑定预切源音轨 `<Audio 1>`，段内 `fully_copy` |
| 生成方式 | Tela Ref2VA `single_pass`；9 段独立生成、不共享首帧；当前低清合并版为 24fps 合并输出，提示词按最终修订稿收录 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的成年女性，全片唯一人类。棕红色长卷发带阳光高光、蓝色发箍/头部装置带角状蓝色 crest、红框矩形眼镜、战损反光粉色“02”插入服（橙胸甲、带胸口铭牌的蓝颈环、白肩臂甲、露腰开口、黑全指手套、蓝黑腿纹）与带红色宝石装饰的粉色装甲靴。脸部只写 `the face shown in <Picture 1>`，零五官描写；原图网球场背景、站姿与光线不继承。
- **三幕空间**：
  - **第一幕 · NERV 屋顶训练场**：蓝色光伏网格球场、发光接缝、白色设备外壳、黄黑警示斜纹、成排全息围栏柱投出淡六边形 A.T. 光纹，远处东京-3 楼群与硬蓝天空；阳光温暖明亮，浅景深手持写真感。
  - **第二幕 · EVA 机库同步舞台**：黑色环形幕布、白色镜面反光地面、紫色/橙色/荧光绿轮廓光、A.T. 力场六边形投在背景；动作来自 V02 原始长舞，舞台与灯光由提示词重写。
  - **第三幕 · EVA 赛博快剪棚**：紫粉 A.T. 六边形光纹、银色全息膜、薄荷绿 MAGI 代码雨、粉紫→蓝网格力场、纯色光卡、银色旋涡、亮粉全息箔片、紫色故障重影、青蓝 A.T. 翼形全息、RGB 色散、荧光绿/粉/黑故障色块、绿黑激光与紫色驾驶舱（MAGI 绿色代码屏、白紫机械舱壁与线缆）。
- **剪辑语言**：三幕内部按各自源片语法推进；独立 Job 边界只做干净硬切或图形匹配硬切；所有段内时间码从 `00:00.000` 重新起算。
- **声音边界**：SEG01 无音乐，只有两句中文对白与低屋顶环境声/机械臂伺服声；SEG02/SEG03 由 H3 原生生成 EVA 赛博配乐与屋顶环境声；SEG04–SEG09 只使用各自预切 `<Audio 1>`，不添加环境声、拟音、旁白或额外音乐。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>` | 全片 9 段唯一身份、脸、发型、头部装置、红框眼镜、身体比例、完整战损粉色 02 插入服、手套与装甲靴、配色母源 | 不是硬首帧、不是姿势表；不提供源片动作、机位、网球场背景或站姿 |
| `<Picture 2>` | 仅 SEG01：高位俯拍 POV、双膝并拢跪坐并坐回脚跟、躯干直立、双臂垂在身侧、头转向画面左看画外、右下角球拍构图（本地 Qwen2.1 图生图编辑语法派生） | 不定义身份、脸、发型、身体、服装、配色、材质或场景；不传播到 SEG02–SEG09；不作原生首帧 |
| `<Video 1>` | 仅 SEG04–SEG05：V02 源片 24fps 切片 `0.000–8.640s` / `8.640–17.485s`，迁移动作顺序、舞步、手势、甩发、重心切换、节拍与收尾姿态 | 不提供身份、脸、服装、黑棚背景、灯光或水印 |
| `<Audio 1>` | 仅 SEG04–SEG09：V02/V03 源片逐段预切，段内 `fully_copy`，原速连续 | 不重切、不变速、不循环、不替换，也不外加拟音或额外配乐 |
| 离线源视频 V01/V02/V03 | 只作反推与时间结构证据：V01 六镜写真、V02 长舞动作链、V03 23 个微镜顺序 | 不继承源人物、源服装、源场景、水印、字幕；V01 源口播与源歌曲不进入成片 |

## 提示词结构说明

9 段均为自包含 H3 BODY 六字段：`subject_definitions` → `summary` → `retention_analysis` → `detailed_description` → `overall_soundscape` → `non_diegetic_music`。每段独立完整、可单独复制；段内时间码从 `00:00.000` 重新起算；段间不共享首帧、不依赖跨段姿态继承。每段文件头标注时长、音频/图像/视频槽位与源片窗口，正文从 `subject_definitions` 开始。

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义唯一表演者 `<Subject 1>` 与各参考槽位边界；身份只引用 `<Picture 1>` |
| `summary` | 概括该段时长、镜头/机位数量、核心动作与硬切出口 |
| `retention_analysis` | 逐槽位声明保留/排除范围：`<Picture 1>` 身份服装、`<Picture 2>` 仅 SEG01 姿势构图、`<Video 1>` 仅 SEG04–05 动作、`<Audio 1>` `fully_copy` |
| `detailed_description` | `REFERENCE AUTHORITY`、`LOOK`、`PHYSICAL CAMERA BASELINE`、逐 `[Shot n]` 的 `TIME / ACTION / CAMERA / CUT` 与收尾/转场约束 |
| `overall_soundscape` | 该段环境声/对白/伺服声或“只来自 `<Audio 1>`”的声音边界 |
| `non_diegetic_music` | 该段配乐描述（SEG01 明确为无音乐；SEG04–09 明确全部来自 `<Audio 1>`） |

## 写法分析

- **SEG01：混合对白 + 静默吐舌要分三层写。** `00:00.500–00:01.300` 是她本人开口台词“前辈你在干嘛？”，明确要求嘴唇、下颌、脸颊随每个音节自然开合；`00:01.550–00:02.100` 是镜头外前辈男声画外音“拍照啊。”，她全程闭唇不动、不跟口型；两句在 `00:02.150` 前全部结束，之后才是 `00:02.150–00:02.750` 闭眼静默停顿、`00:02.800–00:03.450` 吐舌约 0.65s、`00:03.000` 睁眼看镜头、`00:03.480` 收舌闭唇微笑。吐舌与所有语音完全分开，不一边吐舌一边说话。
- **SEG01：用局部动作与道具锚定开场。** 首帧高位俯拍、双膝并拢跪坐并坐回脚跟，左手（画面右）从 `00:00.350` 抬起、`00:00.500–00:01.050` 别左耳侧碎发、`00:01.250` 停在左颈侧；右手始终垂在右腿侧；黄色 NERV 勤务机械臂 `00:00.900` 从画面左缘滑入、`00:01.700` 停在头左约 10cm 处夹爪开合一次并发出轻伺服声，不触碰人物。
- **SEG02：逆光写真用光与瓶子的物理动作撑起。** 低机位约 0.7–0.9m、距约 2.5m 的仰拍，逆光轮廓与镜头光晕；透明水瓶从胸口举高，头后仰到瓶底朝天，吞咽两次，再放下到右胯侧，风吹发丝向画面左；配乐为约 124 BPM 的 EVA 赛博合成器流行，不写任何额外环境声。
- **SEG03：单 Job 四连拍用精确时间码分段。** `00:00.000–00:02.533` 胸高持拍横腰正视镜头；`00:02.533–00:05.133` 侧身扛拍、回头闭眼笑；`00:05.133–00:07.500` 球拍搭右肩、风吹发丝；`00:07.500–00:09.325` 双手胸前抱拍、歪头微笑；四镜在提示词里写成同 Job 内四条 `[Shot]` 硬切，不拆成四个 Job。
- **SEG04 / SEG05：一段长舞内三机位，两段独立 Job。** V02 17.485s 连续舞沿 125 BPM 拍点在第 `8.640s` 切成 SEG04（207 帧）与 SEG05（212 帧），各绑定自己 24fps 源片切片 `<Video 1>` 与源音轨切片 `<Audio 1>`。每段内部的 `2.880s` / `5.760s` 机位硬切按拍点写；`8.640s` 独立 Job 边界只写干净硬切，SEG05 自足开新镜头，不继承 SEG04 末帧手位、发丝或衣摆。
- **SEG04：动作链按峰值分段。** `00:00.000` 起跳 → 连续弹跳 → 抬膝举手 → 前屈扶膝 → 长发前垂甩成高光运动模糊；`00:02.880` 贴地仰拍起身甩发、单臂指天、摆胯踢腿；`00:05.760` 前左三分之四双臂平展、交替踢腿、扶太阳穴拨发，停在扶发定格硬切。
- **SEG05：逆光、逼镜与收尾黑场。** `00:00.000` 正面稍近强逆光，手指从太阳穴发间捋下摆胯 → 双手抱头摇摆 → 过顶甩发 → 叉腰定点；`00:02.880` 正面略低，叉腰摆胯、斜伸臂、摆臂侧踢、双手十指张开直伸逼镜；`00:05.760` 略高更宽极慢推近，双臂上扫甩发、背身转身连甩、`00:08.610` 高踢腿峰值，`00:08.760` 硬切黑，黑场保持到 `00:08.845` 接源音频尾音。
- **SEG06：五连微切开场。** `00:00.000–00:00.833` 紫粉 A.T. 六边形光纹背景五个微镜各约 0.167s（脸旁比 V、食指指镜、坐姿外套滑落、前倾凑近比 V、比 V 吐舌）；`00:00.833–00:01.917` 银色全息膜贴脸大特写翻眼吐舌与手指戳镜；`00:01.917–00:03.000` 薄荷绿 MAGI 代码雨背景全身侧身回眸；`00:03.000–00:03.333` 快速横甩失焦，拖影中硬切到 SEG07。
- **SEG07：克隆拖影与转圈快切。** 前 0.12s 在自己的新镜头内完成甩镜落定；代码雨近景回眸 → 粉紫到蓝网格 A.T. 力场背景全身正面迈步，身侧等距延迟复制 4 个克隆；纯色光卡切换与原地转圈；银色旋涡；亮粉箔片近景手贴脸眨眼吐舌；紫色双曝光/故障重影收束。
- **SEG08：眼部极近与腰腹故障色块。** 银蓝 A.T. 翼形全息背景中景手势连拍 → 旋转甩镜 → 眼部极近 RGB 色散扫光 → 水晶碎片闪切 → 腰腹/手部局部特写，双手沿腰线滑到胯侧，荧光绿/粉/黑故障色块每 0.08–0.17s 换段 → 绿黑激光转场。
- **SEG09：拳头到手掌遮镜的透视收束。** 绿黑激光残影中硬切紫色驾驶舱坐姿中近景，真希波坐在弧形控制台后、绿色 MAGI 代码屏铺满前景，歪头、眨眼、前倾；`00:01.333` 右手从控制台后抬起握拳，`00:01.900–00:02.500` 指节朝镜头推近形成手近大远小；`00:02.667–00:02.900` 张掌铺满画面遮镜，`00:02.900–00:03.042` 全黑至末帧；本段源曲约 `00:01.067` 后收掉，余下为安静控制舱环境声。

## 分段总览

| 段 | 源片区间 | 成片时长 / 帧 | 参考槽位 | 内容主线 |
| --- | --- | ---:|---|---|
| SEG01 | V01 `00:00.000–00:04.500` | 4.500s / 108f | `<Picture 1>`、`<Picture 2>`；无 Audio/Video | 屋顶高位俯拍跪坐；本人开口台词 → 镜头外前辈画外音 → 静默停顿 → 静默吐舌 → 收舌微笑；无音乐 |
| SEG02 | V01 `00:04.500–00:08.833` | 4.333s / 104f | `<Picture 1>`；无 Audio/Video | 低机位逆光喝水、放下水瓶、看镜头，风吹发丝；H3 原生配乐 |
| SEG03 | V01 `00:08.833–00:18.158` | 9.325s / 224f | `<Picture 1>`；无 Audio/Video | NERV 白墙前四连拍：持拍、扛拍回眸笑、搭肩风发、抱拍歪头；H3 原生配乐 |
| SEG04 | V02 `00:00.000–00:08.640` | 8.640s / 207f | `<Picture 1>`、`<Video 1>`、`<Audio 1>` | 机库舞台（上）：起跳弹跳 → 前屈甩发 → 贴地仰拍腿天 → 前左平展踢腿 → 扶发定格 |
| SEG05 | V02 `00:08.640–00:17.485` | 8.845s / 212f | `<Picture 1>`、`<Video 1>`、`<Audio 1>` | 机库舞台（下）：扶发摆胯 → 叉腰侧踢逼镜 → 上扫甩发转身高踢 → 硬切黑 |
| SEG06 | V03 `00:00.000–00:03.333` | 3.333s / 80f | `<Picture 1>`、`<Audio 1>` | 赛博快剪开场：五连微切、全息膜贴脸、MAGI 代码雨回眸、横甩拖影 |
| SEG07 | V03 `00:03.333–00:07.000` | 3.667s / 88f | `<Picture 1>`、`<Audio 1>` | 回眸、力场网格克隆步、纯色转圈、旋涡、亮粉箔片眨眼吐舌、紫色重影 |
| SEG08 | V03 `00:07.000–00:11.333` | 4.333s / 104f | `<Picture 1>`、`<Audio 1>` | 力场翼手势连拍、旋转甩镜、眼部 RGB、水晶闪切、腰腹故障色块、激光转场 |
| SEG09 | V03 `00:11.333–00:15.042` | 3.709s / 89f | `<Picture 1>`、`<Audio 1>` | 紫色驾驶舱坐姿、握拳逼近、张掌遮镜压黑；尾段音乐收为安静环境声 |

## 提示词全文

### SEG01 · 4.500 s / 108f｜屋顶训练场：自己的台词、镜头外画外音与静默吐舌反差

- **源片窗口**：V01 `00:00.000–00:04.500`
- **参考槽位**：`<Picture 1>`、`<Picture 2>`；无 `<Audio 1>`；无 `<Video 1>`
- **片段说明**：高位俯拍跪坐开场。`00:00.500–00:01.300` 她本人开口说“前辈你在干嘛？”，嘴唇、下颌、脸颊随音节自然开合；`00:01.550–00:02.100` 镜头外前辈男声画外音“拍照啊。”，她全程闭唇不动；`00:02.150–00:02.750` 静默闭眼收下巴；`00:02.800–00:03.450` 静默吐舌约 0.65s，`00:03.000` 睁眼看镜头；`00:03.480` 收舌闭唇微笑至末帧。黄色勤务机械臂入画并响一次伺服声；全段无音乐。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. `<Picture 2>` is a soft derived opening-frame reference only: it controls the high-angle opening camera, upright kneeling on both knees, arms down at the sides, head turned screen-left and the framing with the racket lower right; it does not define identity, face, hair, costume or scene. The blue-sky tennis court, standing pose and lighting of <Picture 1> are not inherited.

summary:
[Shot 1 only — 4.500 s] A high-angle handheld POV on the NERV rooftop training court: <Subject 1> kneels upright on both knees, sitting back on her heels, torso straight, both gloved hands down beside her thighs, head turned three-quarter toward screen-left, cool and aloof. In the opening beat her left hand rises to tuck hair behind her left ear and rests at the left side of her neck. At 00:00.500–00:01.300 she speaks her own first line on camera — her lips and jaw visibly move in natural sync with her clear young-woman voice asking a dry teasing “前辈你在干嘛？” — and her lips close when the line ends. Then at 00:01.550–00:02.100 the unseen senior behind the camera answers in a separate off-screen male voice “拍照啊。” while <Subject 1> keeps her lips completely closed and still, eyes cool and half-lidded. Both lines are completely over by 00:02.150. She holds a silent cool pause, tips her chin down and lets her eyelids close; then at 00:02.800–00:03.450 she breaks into one sudden, silent, cheeky tongue-out flash — no speech, no vocal sound — opening her eyes to the lens at 00:03.000 while the tongue is still out; at 00:03.480 she snaps the tongue back in and closes her mouth into a small shy closed-lip smile, holding it to the last frame. A yellow NERV service mech arm hovers in from the left. One human on screen only; EVA cyber rooftop world; absolutely no music, no instrumental bed, no beat; hard cut out at 4.500 s.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves and black-and-blue leg panels, pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer, white tennis dress, white visor, blue tennis court and all on-screen text are not inherited.
<Picture 2> — opening pose and camera composition only: high-angle top-down camera, upright kneeling on both knees, hands down beside the thighs, head turned screen-left, full kneeling body with racket lower right. It does not define face, hair, body identity, costume design, color or material; `<Picture 1>` overrides any conflict.
Scene and props are original to this prompt: the NERV rooftop training court, the white-framed red-edged racket on the floor, and the yellow service mech arm are invented for the EVA cyber staging, not taken from <Picture 1>.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no reflection of another person. The yellow NERV service arm is a machine with a white two-finger gripper — never a human, never a second body. `<Picture 2>` supplies only the opening camera and body pose; `<Picture 1>` is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; face text is never described. No readable text, subtitles, logos, watermarks, UI labels or speech bubbles anywhere in the frame.

LOOK:
EVA cyber daylight: a NERV rooftop training court in Tokyo-3. The floor is a blue photovoltaic grid court with fine glowing seam lines; the far edge is lined with orange-and-black hazard chevrons, white equipment housings and a row of slim holographic fence pylons projecting faint hexagonal AT-field light hexagons. Beyond the parapet: sunlit Tokyo-3 towers in warm grey, orange and white, a hard blue sky with thin high cloud. High, crisp midday sun from camera right throws a soft shadow of the mech arm onto the court. Palette locked to court blue, NERV orange, the glossy pink-and-white of the plugsuit and the small acid-green flickers of the fence hexagons. Real lens optics, light bloom on the fence hexagons, fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
The entire shot is recorded by a real physical camera held by the person filming, positioned high above and slightly in front of <Subject 1> and kept completely outside the visible frame. No rig, grip, arm or second phone appears in frame. Perspective comes only from actual camera height, distance, lens and downward optical axis. The camera looks down at about 45–55 degrees: the blue grid floor fills most of the frame, her head and shoulders sit above the centre, both knees and the racket occupy the lower foreground. The operator's hand keeps a constant gentle breathing sway of a few centimetres; no zoom, no cut, no second angle.

[Shot 1]
TIME: 00:00.000–00:04.500.
ACTION: The very first visible frame already matches the high-angle opening composition: <Subject 1> kneels upright on both knees with her shins behind her and sits back on her heels, torso straight, shoulders relaxed, both arms hanging down along her sides with her black-gloved hands resting beside her thighs; her head is turned three-quarter toward screen-left, looking at something outside the frame on that side, lips closed, expression cool and aloof. She is not sitting sideways on one hip, not slouching, not looking down at the floor and not resting a hand in her lap. From 00:00.350 her left gloved hand (screen right) lifts from her thigh and reaches behind her left ear, elbows slightly out, and from 00:00.500–00:01.050 her fingers tuck the loose hair behind her left ear without covering her face. At 00:00.500 she starts speaking her own first line: her mouth opens and her lips, jaw and cheeks move naturally and visibly in clear sync with each Mandarin syllable through 00:01.300 (a normal speaking mouth, not a wide grin, not a frozen closed mouth), and her lips close as the line ends at 00:01.300. From 00:01.050 her left hand slides down the left side of her neck and her fingertips rest lightly against the left side of her neck/collarbone by 00:01.250; her right hand stays down by her right thigh. Her head stays turned slightly screen-left and her eyes stay cool and half-lidded; she does not stare into the lens during either line. During the unseen senior's off-screen line from 00:01.550 to 00:02.100 her lips remain completely closed and still, her jaw does not move and she shows no talking mouth shape — she only listens with a cool, unbothered half-lidded look. From 00:02.150 to 00:02.750, with both lines over, she keeps her lips completely closed and still for a cool silent pause; she tips her chin down slightly and lets her eyelids lower until her eyes are closed in a slow, aloof blink, not looking into the lens, holding that closed-mouth, closed-eyes pose without any sound. At 00:02.800, with her chin still slightly tucked and her eyes still lowered/closed, she breaks the aloof pose with one sudden, cheeky, silent tongue-out beat: her lips part, her pink tongue sticks straight out at the lens, fully extended but neat; she holds the tongue out only from 00:02.800 to 00:03.450 (about 0.65 s, one quick flash, never held long), and at 00:03.000 she opens her eyes and looks directly into the lens with the tongue still out, deadpan and unbothered, never speaking or vocalizing during it. At 00:03.480 she snaps her tongue back in and closes her mouth into a small shy closed-lip smile, eyes now on the camera, hand at her neck, and she holds that silent closed-lip smile without moving for the whole last second, staying upright on her knees; her hair settles and the frame stays still to 00:04.500. The yellow NERV service arm glides in from the left edge from 00:00.900 and hovers about 10 cm to the left of her head from 00:01.700 onward, gripper opening and closing once with a light servo click; it never touches her.
DIALOGUE AND PERFORMANCE: There are two distinct spoken lines and two distinct voice sources. The first line is <Subject 1>'s own on-screen speech: 00:00.500–00:01.300, in her own bright, lightly drawling young-woman voice, clear Mandarin, dry and deadpan with a teasing upward lift at the end: <d>[Chinese] 前辈你在干嘛？</d> During this first line her mouth MUST visibly articulate the words — lips, jaw and cheeks moving naturally in clear sync with every syllable — a normal, attractive speaking mouth, not a wide grin and not a frozen closed mouth; her lips close when she finishes at 00:01.300. The second line is an off-screen voice-over from the unseen senior behind the camera: 00:01.550–00:02.100, a young man (S2) who never appears in frame, his voice close, low, dry and casual, half-distracted: <d>[Chinese] 拍照啊。</d> During this second line and after 00:01.300 her lips remain completely closed and her jaw stays still — she does not lip-sync the senior's line and no teeth or tongue are visible. No other voice speaks in this segment. Both lines finish completely by 00:02.150. From 00:02.150 to the end she makes no speech, no laugh, no gasp, no giggle, no sigh, no hum, no breath sound and no vocal sound of any kind. The tongue-out beat at 00:02.800–00:03.450 is a silent visual gag only: mouth opens, tongue out for one quick flash about 0.65 s, no voice at all, never speaking with her tongue out; her eyes stay lowered or closed as the tongue first comes out, then open to the lens at 00:03.000 while the tongue is still out; at 00:03.480 she retracts the tongue and closes into a small shy closed-lip smile, holding it to 00:04.500.
HANDOFF: The shot holds the upright kneeling-sit, left hand at her neck and closed-lip shy smile to the final frame at 00:04.500, ending on a hard cut. No speech after 00:02.150; no tongue before 00:02.780 or after 00:03.480. TRANSITION OUT: a clean hard cut at 00:04.500 from this high-angle kneeling close composition to SEG02's low-angle backlit full-body standing shot at the same rooftop court; the cut is a deliberate camera-height and scale contrast, and SEG02 establishes its own standing pose from its own first frame — no pose, hand position or windblown strand is carried across the cut.

overall_soundscape:
A very soft, constant low rooftop air tone with a faint distant Tokyo-3 city rumble; no gusts, no whooshes, no wind swells and no sharp transients. A faint electrical hum from the holographic fence pylons remains at a constant low level; from 00:00.900 the yellow service arm adds one short soft electric whirr and a single light servo click at 00:01.700, then goes silent. The first line is <Subject 1>'s own on-screen spoken voice (hers, lips visibly moving) at 00:00.500–00:01.300; the second line is the unseen senior's separate off-screen male voice at 00:01.550–00:02.100 while her lips stay closed. Both lines are single, clean, dry voices sitting clearly in front of the constant ambience — one voice at a time, never doubled, never echoed, never overlapping each other, and no third voice anywhere; both lines are entirely finished by 00:02.150. There is NO music, NO synth, NO beat, NO bass, NO pad, NO tonal bed and NO instrumental note anywhere in this 4.5-second segment. From 00:02.150 onward only the flat quiet room-tone remains at exactly the same low level; no breath, no exhale, no sigh, no giggle, no hum, no lip sound, no gust, no whoosh, no fabric rustle, no new sound event of any kind before the cut.

non_diegetic_music:
None. This segment is scored with silence: absolutely no music, no non-diegetic score, no gated analog arpeggio, no synth pad, no sub pulse, no beat, no rhythm, no instrumental melody and no sound effect that resembles music. After the two dry spoken lines end at 00:02.150 the soundtrack is only the flat low rooftop air tone and faint fence hum all the way to the hard cut at 00:04.500 — no note, no hit, no swell, no fading chord, nothing tonal at the tail.
```

### SEG02 · 4.333 s / 104f｜屋顶逆光：仰头喝水，放下水瓶看镜头

- **源片窗口**：V01 `00:04.500–00:08.833`
- **参考槽位**：`<Picture 1>`；无 `<Audio 1>`；无 `<Video 1>`
- **片段说明**：低机位逆光全身仰拍。透明水瓶从胸口举起，仰头喝到瓶底朝天，放下水瓶垂在右胯侧后正面看镜头；风吹发丝向画面左；H3 原生生成 EVA 赛博合成器流行配乐。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its blue-sky tennis-court backdrop, standing pose and lighting are not inherited.

summary:
[Shot 1 only — 4.333 s] A low-angle backlit full-body shot on the NERV rooftop court: <Subject 1> stands with a clear water bottle in her right hand, tips her head back to drink deeply, lowers the bottle, then faces the lens as the wind pushes her hair across her shoulder. One human only; no dialogue; hard cut out at 4.333 s.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer, white tennis dress and visor, green tennis-court netting, the source bottle and all on-screen text are not inherited.
Scene and props are original to this prompt: the NERV rooftop court, the holographic fence line and the clear bottle with a pale-blue cap and thin orange band are invented for the EVA cyber staging.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; face text is never described. No readable text, subtitles, logos, watermarks or UI labels anywhere in the frame.

LOOK:
EVA cyber daylight, the same NERV rooftop training court as the opening, now seen against the sun. A blue photovoltaic grid court runs back from the bottom of frame; behind <Subject 1> a line of white equipment parapet housings, orange-and-black hazard chevrons and slim holographic fence pylons project faint hexagonal AT-field hexagons into the air. Beyond them rise sunlit Tokyo-3 towers in warm grey, orange and white under a hard blue sky. The sun sits low behind her right shoulder, so a bright rim light outlines her hair, headset and shoulders, lens flare ghosts drift across the upper frame, and the court grid glows where the light skims it. Palette locked to court blue, NERV orange, glossy pink-and-white plugsuit and acid-green fence flickers. Real lens optics, natural flare, fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
The entire shot is recorded by a real physical camera standing low on the court and kept completely outside the visible frame. No rig, tripod or camera body appears in frame. Perspective comes only from actual camera height, distance, lens and upward optical axis.

[Shot 1]
TIME: 00:00.000–00:04.333.
ACTION: Full body, <Subject 1> stands in the centre of the blue grid court facing the camera, feet apart and weight evenly set, pink armored boots planted on the glowing grid seams; her right hand holds a clear water bottle with a pale-blue cap and a thin orange band at chest height, left arm loose at her side. From 00:00.150 her right arm lifts the bottle up to her head, and by 00:00.550 her head is tipped back with the bottle rim at her head, the bottle tilting further up until its base points to the sky at 00:02.200; she swallows twice, her shoulders lifting slightly with the second swallow, and her left hand stays open at her side while the wind pushes the lower ends of her hair across the right side of frame. At 00:02.350 she lowers the bottle, her head comes back level by 00:02.800, and she sets her right arm down so the bottle hangs beside her right hip at 00:02.800 with a small wrist turn that catches a sun glint on the plastic. From 00:02.800 to 00:04.333 she faces the lens squarely, breathing out once at 00:03.000, shifting her weight onto her left leg at 00:03.400, her right shoulder relaxing; the rooftop wind keeps lifting her hair and blowing it toward screen-left, fingers of her free left hand curling loosely once at 00:03.900. She holds the look at the camera and the settled stance to the last frame.
CAMERA: A real physical camera rests on the court at about 0.75 m above the floor and about 2.1 m in front of her, optical axis tilted upward about 12 degrees, wide lens around 24 mm equivalent. Her full standing figure fills the frame from boots to just above the headset, sky and fence line behind her; the operator's hand gives a slow, soft handheld sway and a slight drift to the left between 00:02.000 and 00:03.000, then holds steady. No zoom, no cut.
HANDOFF: The shot ends on her looking into the lens with the bottle hanging at her right side and the wind in her hair at 00:04.333, on a hard cut. No new action begins after 00:04.000.
TRANSITION IN: Hard cut at 00:00.000 from SEG01's closing high-angle close framing on the rooftop to this low-angle backlit full-body shot. SEG02 is a new independent shot: it establishes its own standing pose, bottle position and camera placement from the first frame, with no body pose, hand position, hair or camera position inherited from SEG01.
TRANSITION OUT: At 00:04.333 the settled look into the lens ends on a clean hard cut to SEG03's fresh chest-high medium close-up in front of the NERV white wall. No pose, bottle, hair or camera position is carried across the cut.

overall_soundscape:
Open rooftop wind flowing across the court, holographic fence hexagons humming faintly and distant Tokyo-3 machinery rumbling low. At 00:00.550 the bottle cap clicks lightly as the bottle tips, water sloshes inside the plastic until 00:02.350, and her soft breath out lands at 00:03.000. Suit armor plates creak faintly as she shifts her weight, and all physical sound stays under the wind.

non_diegetic_music:
An EVA-cyber synth-pop instrumental at about 124 BPM: warm analog bass, a bright gated arpeggio and soft electronic claps from 00:00.000, a brief filtered dip around 00:01.800, then a lift at 00:03.000 as the bass opens up; instrumental only, no vocal performance.
```

### SEG03 · 9.325 s / 224f｜NERV 白墙前四连拍：持拍、扛拍回眸、风发、抱拍收尾

- **源片窗口**：V01 `00:08.833–00:18.158`
- **参考槽位**：`<Picture 1>`；无 `<Audio 1>`；无 `<Video 1>`
- **片段说明**：单 Job 内四镜硬切：`00:00.000` 胸高持拍横腰正视；`00:02.533` 侧身扛拍回头闭眼笑；`00:05.133` 球拍搭右肩、风吹发丝；`00:07.500` 双手胸前抱拍歪头微笑至末帧。H3 原生生成 EVA 舞曲流行配乐。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its blue-sky tennis-court backdrop, standing pose and lighting are not inherited.

summary:
Four photo-style shots cut hard in sequence on one rooftop, each 2.5 to 2.9 s: [Shot 1] a chest-high medium close-up holding the racket across her waist; [Shot 2] at 00:02.533 a three-quarter half-body turn, racket swung up behind her shoulder, head turning back to the lens; [Shot 3] at 00:05.133 the racket resting on her right shoulder as the wind blows her hair; [Shot 4] at 00:07.500 a close shot with the racket cradled against her chest and her head tilted to one side to the last frame. One human only; no dialogue.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer, white tennis dress, the branded wall text, green netting, real-city backdrop and all on-screen text are not inherited.
Scene and props are original to this prompt: the NERV white equipment wall with abstract chevron striping, the rooftop court, the holographic fence line and the white-framed red-edged racket are invented for the EVA cyber staging.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; face text is never described. No readable text, brand names, subtitles, logos, watermarks or UI labels anywhere in the frame — the wall panels carry only abstract light bars and chevrons.

LOOK:
EVA cyber daylight, late-morning sun on the NERV rooftop. The blue photovoltaic grid court continues underfoot with glowing seams; behind her stands a tall NERV white equipment wall panelled in matte white plates, banded with a broad orange-and-black hazard chevron stripe and dotted with slim vertical cyan status light bars; to one side the holographic fence pylons project faint hexagonal AT-field hexagons, and the sunlit Tokyo-3 skyline in warm grey, orange and white shows beyond the parapet under a hard blue sky. Sun from camera-left keys her hair, the pink suit and the racket, rim light glancing off the white armor plates; the pink-and-white plugsuit stays glossy and scuffed. Real lens optics, fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned in front of her on the rooftop and kept completely outside the visible frame. No rig, tripod, reflector or second camera appears in frame. Perspective comes only from actual camera height, distance, lens and optical axis; the four shots are four separate camera placements joined by hard cuts.

TRANSITION IN: Hard cut at 00:00.000 from SEG02's low-angle backlit full-body rooftop shot to a fresh chest-high medium close-up in front of the NERV white wall. SEG03 is an independent shot with its own framing and opening pose; no body pose, hand position, bottle, hair or camera position is inherited from SEG02.

[Shot 1]
TIME: 00:00.000–00:02.533.
ACTION: Chest-high medium close-up, framed from the top of the headset to below the hips. <Subject 1> stands facing the camera at a slight three-quarter angle with her torso turned a little to screen-left and her feet planted; both gloved hands grip the white-framed, red-edged racket at hip width so the racket spans horizontally across her waist, its head on screen-left. She holds the racket steady and looks straight into the lens, shoulders squared; at 00:00.900 the wind lifts loose ends of her hair across her right shoulder, and at 00:01.700 she rolls the racket a few degrees in her grip so a sun glint runs along the red rim. She stays in that hold to 00:02.533.
CAMERA: Real physical camera at about 1.35 m height (chest level), about 1.7 m in front of her, lens around 35 mm equivalent, optical axis level, framing head to upper thigh. The operator holds a light handheld breathing sway, drifting a centimetre or two to the right; no zoom.
CUT: At 00:02.533 a photo-cut hard cut to the three-quarter half-body placement.

[Shot 2] At 00:02.533, a photo-cut hard cut to a three-quarter half-body view from the other side.
TIME: 00:02.533–00:05.133.
ACTION: Framed from headset to hips. <Subject 1> has turned her body to face screen-left, seen in three-quarter side; the racket is in her right hand. From 00:02.700 she swings the racket up in one arc and rests it behind her right shoulder at 00:03.300, left hand settling on her hip, and the wind throws her hair forward. She holds the sideways stance until 00:04.100, then turns her head back toward the camera in one quick motion and tips her head back at 00:04.500 with her shoulders drawing in and shaking once in a short soundless laugh, the swing of the turn throwing loose hair across her shoulder; by 00:04.900 she is still looking into the lens over her shoulder with the racket resting behind her shoulder.
CAMERA: Real physical camera at about 1.35 m height, about 1.9 m from her, lens around 35 mm equivalent, level axis, framing head to hips with the white chevron wall filling the background. Handheld breathing sway only; no zoom.
CUT: At 00:05.133 a photo-cut hard cut to the shoulder-rest medium close-up.

[Shot 3] At 00:05.133, a photo-cut hard cut to a medium close-up facing the camera.
TIME: 00:05.133–00:07.500.
ACTION: Framed from the top of the headset to mid-thigh, the rooftop skyline and holographic fence now visible behind her over the white wall's end. <Subject 1> faces the camera squarely; the racket rests on her right shoulder, her right gloved hand holding the handle beside her head, left arm hanging relaxed at her side. The wind pushes her hair across her right shoulder in strands; at 00:06.300 she lets her shoulders sway once to screen-left and back, the racket tilting with the shoulder; at 00:06.900 she plants her feet again and holds the direct look into the lens to 00:07.500.
CAMERA: Real physical camera at about 1.30 m height, about 1.6 m in front of her, lens around 35 mm equivalent, optical axis tilted very slightly upward, framing head to mid-thigh. Light handheld sway; no zoom.
CUT: At 00:07.500 a photo-cut hard cut to the close shot.

[Shot 4] At 00:07.500, a photo-cut hard cut to a close shot with the racket cradled at her chest.
TIME: 00:07.500–00:09.325.
ACTION: Framed from the headset to below the bust, the blue sky, a strip of fence hexagons and the white wall edge behind her. <Subject 1> cradles the racket horizontally against her chest with both gloved hands, the racket head on screen-right; at 00:08.200 she tilts her head over toward screen-right while holding the racket, at 00:08.600 lifts her shoulders in a small bounce, and from 00:08.900 holds the head tilt and look at the lens with the wind lifting the hair ends; she stays in that pose through the final frame at 00:09.325.
CAMERA: Real physical camera at about 1.55 m height (eye level), about 1.05 m from her, lens around 50 mm equivalent, level axis, framing head to bust. Soft handheld sway; no zoom.
HANDOFF: The shot holds the cradled racket and tilted head to the final frame at 00:09.325 and ends on a hard cut out of the first act. No new action begins after 00:09.000.
TRANSITION OUT: At 00:09.325 the close shot ends on a clean hard cut to SEG04's dark hangar sync stage. The act change is a complete cut in location, lighting and camera setup; SEG04 begins its own independent shot with no racket, pose, hair or camera position carried across.

overall_soundscape:
Rooftop wind gusting over the white equipment wall, with the faint hum of the holographic fence and the distant murmur of Tokyo-3 machinery. The racket's frame gives a light hollow tick as her glove grips and rolls it at 00:00.200 and again when it settles on her shoulder at 00:03.300; glossed suit plates and hair rustle softly with each turn, and one short breath of a laugh sits under the wind at 00:04.500. All physical sound stays ambient behind the music.

non_diegetic_music:
An EVA-cyber dance-pop instrumental at about 124 BPM: a bright saw-pluck arpeggio, crisp electronic drums with handclaps on the backbeat and a round sub bass running from the first frame, a filtered build with a snare roll from 00:07.500 to 00:08.800, and a clean final button on the cut at 00:09.325; instrumental only, no vocal performance.
```

### SEG04 · 8.640 s / 207f｜机库同步舞台（上）：起跳、弹跳、前屈甩发 → 贴地仰拍起身踢腿

- **源片窗口**：V02 `00:00.000–00:08.640`
- **参考槽位**：`<Picture 1>`、`<Video 1>`、`<Audio 1>`
- **片段说明**：第二幕 V02 长舞前半段。单 Job 内三机位硬切：`00:00.000` 正面全身起跳、连续弹跳、前屈甩发成高光模糊；`00:02.880` 贴地仰拍起身甩发、单臂指天配摆胯踢腿；`00:05.760` 前左三分之四双臂平展、交替踢腿、扶太阳穴拨发，停在扶发定格。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
[Shots 1–3 — 8.640 s] The second act opens in the EVA hangar sync stage as one continuous three-shot dance take bound to `<Video 1>`. Shot 1 (00:00.000–00:02.880) is a locked-off front full-body view: <Subject 1> pushes off into a jump with one arm thrown up, lands into a springy bounce with swinging arms, lifts a knee with both hands high beside her head, folds forward over her knees so her hair pours down, then whips her head and hair forward and upward in one bright halo as she starts to rise. Shot 2 (00:02.880–00:05.760) cuts to a camera set on the floor near her boots: she snaps upright with her hair flying back over her shoulders, settles front-facing, steps to screen-left with one arm pointing at the ceiling while her hips sway and her legs kick, reverses the step and lifts the other arm overhead, then lets both arms drop to her sides on the beat. Shot 3 (00:05.760–00:08.640) cuts to a front-left three-quarter camera: she snaps both arms open wide at shoulder height, sways them side to side with alternating straight side kicks, drops her arms, then lifts her right hand into her hair at her temple and sways her hips, ending on that hair-play pose. One human only; every movement, gesture order, camera cut and weight shift is transferred from `<Video 1>` and rides `<Audio 1>` at about 125 BPM.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source dancer's long straight black hair, brown long-sleeve top, denim shorts, white loose socks, the plain black studio and all watermarks are not inherited.
<Video 1> — transferred motion only: full choreography, gesture paths, footwork, knee lifts, forward fold, hair whips, side steps, arm points, side kicks, hand-to-temple move, weight transfer, screen direction, beat timing and the two internal camera-cut timings of the bound 00:00.000–00:08.640 slice; its performer identity, black hair, brown top, denim shorts, socks and black studio are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
Stage and lighting are original to this prompt: the EVA hangar sync stage with its white reflective floor and violet, orange and acid-green lighting is invented for the EVA cyber staging.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. `<Video 1>` is the sole authority for choreography, gesture order, footwork, weight shifts, hair whips, side steps, kicks, turns, internal camera-cut timings and beat timing; `<Picture 1>` is the sole authority for who she is and what she wears. No second performer, no double, no background dancers, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; face text is never described. No readable text, subtitles, logos, watermarks or UI labels anywhere in the frame.

LOOK:
EVA cyber performance stage inside an EVA hangar. A seamless black cyclorama wraps the background; in the centre, a large circular white mirror-gloss floor catches her boots and throws a faint reflection. Around the floor's rim runs a thin violet light strip; behind her, dark steel gantry ribs and the shadowed lower hull of a parked purple Evangelion cage rise out of the dark, dotted with small amber status lamps and slow-pulsing hexagonal AT-field projections that shimmer across the far back wall. Lighting: a bright soft top-front white key, a violet rim from behind-left and a NERV-orange kicker from behind-right, with an acid-green kicker from behind-left during Shot 3, so the pink plugsuit picks up orange, violet and green edge glints and the white armor plates flash on every move; the overhead key turns the thrown hair into a bright halo. Palette locked to black, white floor, violet, acid green, NERV orange and the pink-and-white of the suit. Real lens optics, soft light haze, fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera on the hangar floor kept completely outside the visible frame. No rig, tripod, light stand or camera body appears in frame. Perspective comes only from actual camera height, distance, lens and optical axis.

TRANSITION IN: Hard cut at 00:00.000 from SEG03's sunlit rooftop close shot to this dark hangar sync-stage wide shot. The act change is a clean hard cut: SEG04 establishes its own opening standing pose and camera placement, with no pose, racket, hair or camera position inherited from SEG03.

[Shot 1]
TIME: 00:00.000–00:02.880.
ACTION: Front-facing full body, <Subject 1> stands in the centre of the white circular floor with her feet together, pink armored boots on the gloss, arms relaxed at her sides. `<Video 1>` drives the body throughout: every step, arm swing, knee lift, forward fold, hair whip and weight shift follows `<Video 1>` in the same order, direction and beat timing. At 00:00.000 she bends her knees and pushes off: her right leg drives up into a short jump, her right arm swings overhead and her hair lifts with the rise. She lands at 00:00.250 with a soft slap of boots on the floor and immediately starts a springy two-foot bounce in place, her arms swinging alternately, right then left, while her torso rocks gently with each beat. At 00:01.250 the bounce keeps going, both boots tapping the gloss on every beat. At 00:01.500 she lifts her left knee high and brings both gloved hands up in front of her chest; at 00:01.750 both arms shoot up high beside her head with the bounce still going. From 00:02.000 she folds forward at the hips, hands coming down to rest on her knees, all her long chestnut-brown hair spilling down toward the floor and swinging forward past her shoulders. At 00:02.600 she whips her head and hair forward: between 00:02.600 and 00:02.850 the whole mass of hair fans forward and upward in one fast arc through the overhead key light, catching a bright halo and motion blur at the tips, and at 00:02.850 her head snaps up as she starts to rise, the bright blurred hair arcing across the upper part of the frame — the last frame at 00:02.880 lands on the peak of that hair whip with her torso just beginning to lift.
CAMERA: A real physical camera stands directly in front of her at about 1.15 m above the floor and about 4.1 m away, lens around 35 mm equivalent, optical axis level, framing her full figure from a small margin above the headset to the boots and the floor reflection beneath them. Completely locked off: no pan, no tilt, no push, no shake.
TRANSITION OUT: At 00:02.880 a hard cut lands on the peak of the hair whip; Shot 2 picks up the same rising motion from a camera down on the floor.

[Shot 2]
TIME: 00:02.880–00:05.760.
ACTION: `<Video 1>` drives the body throughout: every rise, hair flip, side step, arm point, hip sway, kick and arm drop follows `<Video 1>` in the same order, direction and beat timing. Seen from the floor-level lens, <Subject 1> is already coming up out of the forward fold at 00:02.880, hair tossing forward and then flying back over her shoulders as she snaps upright between 00:02.880 and 00:03.250; her feet land shoulder-width apart, arms falling loose to her sides, and her chest lifts with the rebound. From 00:03.250 her weight shifts onto her right leg and she takes one long step to screen-left, her hair and shoulder plates settling one beat behind the step. From 00:03.600 her right arm lifts straight overhead with the index finger pointing at the ceiling above the lens while her hips push left and right and her legs alternate small lifts and kicks on each beat, boots tapping the gloss with soft reflections. From 00:04.800 she reverses the side step back toward centre, weight settling onto both feet while her left arm lifts straight overhead, finger pointing up, hips still swinging. From 00:05.500 both arms sweep down to her sides and she holds a half-beat pause at her hips, chin lifting to the lens, about to open wide.
CAMERA: The floor-level camera sits just above the gloss in front of her boots, lens about 15 cm above the floor and about 3.4 m away, tilted up about 20 degrees so the glossy floor fills the bottom edge and her full figure stands against the dark hangar; completely locked off: no pan, no tilt, no push, no shake.
TRANSITION IN: Match-on-action continuation of the hair whip from Shot 1 — the first frames catch her rising out of the fold with her hair flying back over her shoulders in the same forward-then-up arc, now seen from near floor level.
TRANSITION OUT: At 00:05.760 a hard cut lands as her arms sit at her sides on the beat; Shot 3 picks up the arms opening wide on the downbeat from a front-left three-quarter camera.

[Shot 3]
TIME: 00:05.760–00:08.640.
ACTION: `<Video 1>` drives the body throughout: every arm opening, arm sway, kick, arm drop, hand-to-hair move and hip sway follows `<Video 1>` in the same order, direction and beat timing. Seen from the front-left three-quarter view, <Subject 1> starts at 00:05.760 with her arms at her sides and snaps both gloved arms straight out wide to shoulder height on the downbeat, palms open, the pink suit's arm armor flashing. From 00:06.100 to 00:07.250 she holds both arms out wide and sways them side to side, her hips swinging opposite each sway, while her legs alternate strong straight kicks to the side, left then right, each boot snapping out and back on the beat with a faint reflection dragging across the gloss. From 00:07.250 she drops both arms down to her sides, weight returns to the centre and her chest bounces once in place. From 00:07.750 her right hand rises to the side of her head and slides into her hair at her temple, fingers combing through a loose strand above her ear, while her hips sway left and right, her head tilts with the hand and her weight rides one hip; she holds that hair-play pose, fingers in her hair at her temple, head tilted, hip pushed out, through 00:08.640.
CAMERA: A real physical camera stands at her front-left, about 1.30 m above the floor and about 3.9 m away, lens around 35 mm equivalent, optical axis level, framing her full figure from a small margin above the headset to the boots and the floor beneath them, so her body reads in three-quarter depth and a kick to screen-right comes slightly toward the lens. Completely locked off: no pan, no tilt, no push, no shake.
TRANSITION IN: Match-on-action — the first frames pick up the arms opening from her sides right where Shot 2's final beat left them, continuing the downward-to-outward sweep on the same downbeat.
TRANSITION OUT: At 00:08.640 the segment ends on the held hair-play pose — fingers in her hair at her temple, head tilted, hip pushed out — on a clean hard cut to SEG05. SEG05 is a separate job and opens its own independent shot; no hand position, hair strand, body pose or camera position is carried across the cut.
HANDOFF: The last visible state is the hair-play pose held on the beat, right hand in her hair at her temple, hip out to one side; hard cut at 00:08.640.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, footsteps, hair or cloth foley, hangar hum, breathing or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: an upbeat vocal dance-pop record at about 125 BPM with a steady kick, bright synth hook and sung vocal hook. Do not re-time, loop, cut, mute or replace it.
```

### SEG05 · 8.845 s / 212f｜机库同步舞台（下）：扶发摆胯 → 叉腰侧踢逼镜 → 上扫甩发、转身高踢、硬切黑

- **源片窗口**：V02 `00:08.640–00:17.485`
- **参考槽位**：`<Picture 1>`、`<Video 1>`、`<Audio 1>`
- **片段说明**：V02 长舞后半段。独立新镜头，单 Job 内三机位硬切：`00:00.000` 正面稍近强逆光、手指捋发摆胯、双手抱头摇摆、过顶甩发、叉腰定点；`00:02.880` 叉腰摆胯、摆臂侧踢、双手十指张开逼镜；`00:05.760` 略高更宽极慢推近、上扫甩发、转身连甩，`00:08.610` 高踢/跳跃峰值，`00:08.760` 硬切黑并保持到 `00:08.845` 接音频尾音。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
[Shots 1–3 — 8.845 s] The second act continues in the EVA hangar sync stage as one continuous three-shot dance take bound to `<Video 1>`. Shot 1 (00:00.000–00:02.880) is closer from dead front: <Subject 1> slides her hand down through the loose strand at her temple while her hips sway, brings both hands up to the sides of her head and sways left and right, throws one arm straight overhead while her head and long hair whip to one side and back, then drops both hands onto her hips and lands a hands-on-hips pose with a hip pop, chin lifted to the lens. Shot 2 (00:02.880–00:05.760) cuts to a slightly lower frontal camera: she pops her hips with both hands on her hips, reaches one arm diagonally forward, swings that arm through a sharp left side kick, then thrusts both open hands straight toward the lens until her spread fingers grow large in the foreground. Shot 3 (00:05.760–00:08.845) cuts to a higher, wider framing with a slow push-in: she sweeps both arms up overhead, whips her hair and throws both arms open wide, spins her back to the lens and whips her hair over her shoulders, turns back to face front with a second hair whip, then snaps a high kick at the lens on the last beat — at 00:08.760 the picture cuts hard to solid black and holds black to 00:08.845 while the audio tail rings out. One human only; every movement, gesture order, camera cut and weight shift is transferred from `<Video 1>` and rides `<Audio 1>` at about 125 BPM.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source dancer's long straight black hair, brown long-sleeve top, denim shorts, white loose socks, the plain black studio and all watermarks are not inherited.
<Video 1> — transferred motion only: full choreography, hand-in-hair slide, head framing, over-head arm with hair whip, hands-on-hips hip pop, diagonal reach, side kick, two-handed thrust toward lens, overhead arm sweep, back spin, second hair whip, high kick, weight transfer, screen direction, beat timing and the two internal camera-cut timings of the bound 00:08.640–00:17.485 slice; its performer identity, black hair, brown top, denim shorts, socks and black studio are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
Stage and lighting are original to this prompt: the EVA hangar sync stage with its white reflective floor and violet, orange and acid-green lighting is invented for the EVA cyber staging.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. `<Video 1>` is the sole authority for choreography, gesture order, footwork, weight shifts, hair whips, turns, kicks, internal camera-cut timings and beat timing; `<Picture 1>` is the sole authority for who she is and what she wears. No second performer, no double, no background dancers, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; face text is never described. No readable text, subtitles, logos, watermarks or UI labels anywhere in the frame.

LOOK:
EVA cyber performance stage inside an EVA hangar. A seamless black cyclorama wraps the background; in the centre, a large circular white mirror-gloss floor catches her boots and throws a faint reflection. Around the floor's rim runs a thin violet light strip; behind her, dark steel gantry ribs and the shadowed lower hull of a parked purple Evangelion cage rise out of the dark, dotted with small amber status lamps and slow-pulsing hexagonal AT-field projections that shimmer across the far back wall. Lighting grows brighter across the segment: in Shot 1 a violet-magenta key from front-left with a strong white backlight directly behind her head so the long hair glows at its edges during the head-and-hair whip; in Shot 2 a cool white key from front-right, a hot NERV-orange edge from behind-left and a violet fill from behind-right; in Shot 3 the brightest of the act — a hard white top key, an acid-green crash light from behind-left and a deep violet light from behind-right with orange kicker accents, so the pink plugsuit flashes green and violet on every turn and the thrown hair catches a bright backlit halo. Palette locked to black, white floor, violet, magenta, acid green, NERV orange and the pink-and-white of the suit. Real lens optics, soft light haze, fine film grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera kept completely outside the visible frame. No rig, tripod, light stand or camera body appears in frame. Perspective comes only from actual camera height, distance, lens and optical axis.

[Shot 1]
TIME: 00:00.000–00:02.880.
ACTION: `<Video 1>` drives the body throughout: every hand move, sway, hair whip, weight shift and pose follows `<Video 1>` in the same order, direction and beat timing. Seen in a fresh dead-front full-body shot, <Subject 1> begins at 00:00.000 with her right gloved hand raised at her temple, brushing a loose strand of hair back from her face while her hips sway left and right and her head tilts with the hand. From 00:00.610 she lifts both gloved hands to the sides of her head, elbows flaring out, and sways her upper body left and right in rhythm with her hands framing her headset. From 00:01.360 her right arm lifts straight overhead while her head and all her long chestnut-brown hair whip hard to one side and then back in a fast arc — the hair fans out into the backlight as a bright blurred sheet at the edge of the whip before falling back to her shoulders — and her hips counter-sway beneath the raised arm. From 00:02.610 both hands come down and land on her hips, elbows out; at 00:02.850 her chin lifts to the lens and she holds the hands-on-hips pose with a hip pop on the beat.
CAMERA: A real physical camera stands straight in front of her, about 1.05 m above the floor and about 3.5 m away, lens around 35 mm equivalent, optical axis level, framing her full figure from a small margin above the headset to the boots on the glossy floor. Completely locked off: no pan, no tilt, no push, no shake.
TRANSITION IN: Hard cut at 00:00.000 from SEG04's held hair-play pose to this fresh dead-front full-body shot with a new camera position. SEG05 is an independent job: <Subject 1> begins her own dance phrase from her own opening pose, and no hand position, hair strand, body pose or camera position is inherited from SEG04.
TRANSITION OUT: At 00:02.880 a hard cut lands on the hands-on-hips hip pop; Shot 2 continues from hands on hips on the same beat from a slightly lower frontal camera.

[Shot 2]
TIME: 00:02.880–00:05.760.
ACTION: `<Video 1>` drives the body throughout: every hip pop, arm reach, swing, kick and forward thrust follows `<Video 1>` in the same order, direction and beat timing. Seen from the slightly lower frontal camera, <Subject 1> starts at 00:02.880 with both gloved hands planted on her hips, elbows out, popping her hips left and right on each beat while her chin stays lifted to the lens. From 00:03.860 her right arm releases from her hip and reaches diagonally forward and up toward the camera side, fingers extended, elbow straightening. From 00:04.360 that arm swings across and down while her left leg lifts and snaps out in a sharp side kick, the pink boot cutting across the gloss and the arm sweeping with it as her hips counter-rotate; the kick lands back on the beat. From 00:05.360 both arms shoot straight forward toward the lens at chest height, palms open and fingers spread, elbows straightening; the hands grow large in the foreground purely from real perspective as they reach toward the lens, filling the foreground corners through 00:05.760.
CAMERA: A real physical camera stands straight in front of her, about 0.95 m above the floor and about 3.3 m away, lens around 35 mm equivalent, optical axis level, framing her full figure from a small margin above the headset to the boots on the glossy floor. Completely locked off — it does not push in; the choreography and her reaching hands come to the lens and grow in the frame. No pan, no tilt, no zoom, no shake.
TRANSITION IN: Match-on-action — the first frames pick up the hands-on-hips pose from Shot 1's final beat, now from a slightly lower frontal camera on the same downbeat, hips already popping.
TRANSITION OUT: At 00:05.760 a hard cut lands with both open hands filling the foreground; Shot 3 opens from behind that reach as her arms sweep upward, now from a higher, wider camera.

[Shot 3]
TIME: 00:05.760–00:08.845.
ACTION: `<Video 1>` drives the body throughout: every arm sweep, hair whip, turn and kick follows `<Video 1>` in the same order, direction and beat timing. Seen from the higher, wider framing, <Subject 1> starts at 00:05.760 with both arms already sweeping up from the forward reach, elbows rising past her shoulders until both gloved hands are overhead by 00:06.360. From 00:06.610 she whips her head and all her long chestnut-brown hair across and throws both arms open wide to the sides, chest lifting, the hair fanning out into a bright backlit sheet. At 00:07.610 she spins her back to the lens — the back of the pink plugsuit, white shoulder and hip armor plates now facing camera — and whips her hair over her shoulders so it flies out from the back of her head. From 00:07.860 to 00:08.110 she turns back to face the lens while whipping her hair around again, the hair tracing a full arc before settling onto her shoulders. From 00:08.360 she gathers her weight and at 00:08.610 snaps a high kick toward the lens, pink boot rising to chest height in the foreground on the beat; at 00:08.760 the picture cuts hard to solid black and holds solid black to 00:08.845 while `<Audio 1>` plays out its last tail.
CAMERA: A real physical camera stands straight in front of her with the lens about 1.45 m above the floor and about 4.8 m away, lens around 30 mm equivalent, optical axis level, framing her full figure from a generous margin above the headset to the boots and a wide sweep of glossy floor. The camera performs one continuous very slow push-in across the whole shot, moving only about 5 percent closer, ending on the high kick; no pan, no tilt, no shake.
TRANSITION IN: Match-on-action — the open hands that filled the foreground of Shot 2's last beat become the overhead arm sweep in the very first frames here, now seen from a higher, wider angle on the same downbeat.
HANDOFF: The last visible action is the high kick snapped toward the lens at 00:08.610–00:08.760, followed by a hard cut to solid black for the final 0.085 s (00:08.760–00:08.845) of audio tail; the second act ends there.
TRANSITION OUT: At 00:08.760 the high kick cuts hard to solid black and holds black for 0.085 s to 00:08.845. SEG06 then opens on a clean hard cut from black into its own independent purple-pink hexagonal selfie close-up; no pose, limb, hair or camera position is carried across the cut.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, footsteps, hair or cloth foley, hangar hum, breathing or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: an upbeat vocal dance-pop record at about 125 BPM with a steady kick, bright synth hook and sung vocal hook. Do not re-time, loop, cut, mute or replace it.
```

### SEG06 · 3.333 s / 80f｜赛博快剪开场：五连微切、全息膜贴脸与 MAGI 代码雨回眸

- **源片窗口**：V03 `00:00.000–00:03.333`
- **参考槽位**：`<Picture 1>`、`<Audio 1>`；无 `<Video 1>`
- **片段说明**：第三幕开场。`00:00.000–00:00.833` 紫粉 A.T. 六边形光纹背景五个微镜快切；`00:00.833–00:01.917` 银色全息膜贴脸大特写翻眼吐舌、手指戳镜；`00:01.917–00:03.000` 薄荷绿 MAGI 代码雨背景全身侧身回眸；`00:03.000–00:03.333` 快速横甩失焦拖影，硬切到 SEG07。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
[Shot 1 to Shot 8 — 3.333 s] The third act opens as a fast-cut EVA cyber montage. Five rapid micro shots in the first 0.83 s are all shot from the same arm's-length high-angle selfie camera as she reclines and plays to the lens: a V sign beside her headset, a hand flashing toward the lens, a seated shoulder turn, a lean-in V sign, then a taunting V sign with her tongue stuck out at the lens; at 00:00.833 a silver holographic membrane fills the frame for an extreme close-up where she rolls her eyes upward and sticks her tongue out in a drawn-out silly face from 00:00.950 to 00:01.600, then rams a fingertip into the lens at 00:01.850; at 00:01.917 a full-body side stance against a mint-green MAGI code-rain wall turns her head back to the lens with one hand on her hip, and at 00:03.000 a violent horizontal whip smears everything into drag. One human only; no readable text anywhere.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer's light-brown curly hair, white headband, white lace top, white coat, every Y2K backdrop (sequins, tinfoil, English newspaper print) and all watermarks and text are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
All backdrops and VJ graphics are original to this prompt: hexagonal AT-field bokeh, holographic membrane, MAGI code-rain wall.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no clone, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; static facial features are never described; the only facial performance text is the performed action named in ACTION (sticking her tongue out, rolling her eyes, winking, pouting). No readable text, numbers, subtitles, logos, watermarks or legible UI labels anywhere in the frame — every screen glyph is abstract.

LOOK:
EVA cyber fast-cut set built from flat graphic backdrops and projected light, shot like a handheld VJ toy camera with hard snap zooms and no continuity of place between cuts. The opening five micro shots are a high-angle selfie POV: the camera is her own outstretched arm holding the lens about 0.45 m above and in front of her face, aimed down at her as she reclines on the floor, so she looks up into the lens and her torso and raised V-sign hands sit below her face in a wide-angle close bust frame. (a) a wall of out-of-focus hexagonal AT-field light cells in saturated violet and hot pink; (b) crinkled silver holographic membrane with iridescent cyan-pink reflections; (c) a mint-green MAGI terminal wall of dense glowing abstract glyph columns and hexagonal scan cells. The pink-and-white plugsuit stays crisp against all three. Hard direct flash-style key light on her from just above the lens, saturated colour bounce from the backdrop, slight bloom, fine grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera held in the hand, close to her or a few paces back, and kept completely outside the visible frame. No rig, tripod or second phone appears in frame. Perspective comes only from actual camera height, distance, lens and axis; each cut is a new physical placement, usually wider or tighter by a snap.

TRANSITION IN: Hard cut from the 0.085 s of solid black at the end of SEG05 into this new self-contained cyber montage. The first frame opens directly on the violet-pink hexagonal bokeh selfie close-up: SEG06 begins at 00:00.000 with its own reclining selfie pose and camera placement, with no body pose, hand position, hair or camera position inherited from SEG05.

[Shot 1]
TIME: 00:00.000–00:00.167.
ACTION: High-angle selfie close shot against the violet-and-hot-pink hexagon bokeh wall: <Subject 1> reclines on her back, propped on one elbow, face turned up toward the lens, and raises her right gloved hand beside her headset with two fingers spread in a V sign close to the glass; her head gives a quick tilt and she puffs a playful kiss-pout at the lens.
CAMERA: The selfie camera is held out in her own outstretched arm about 0.5 m from her face and about 0.45 m above her, wide 24 mm equivalent, tilted steeply down at about 30 degrees: her head sits in the upper third, her white shoulder armor and V sign fill the lower foreground, a slight hand-held wobble with her arm.

[Shot 2] At 00:00.167, a hard cut to a hand flashing a sign at the lens.
TIME: 00:00.167–00:00.333.
ACTION: Same hexagon bokeh wall and same reclining high-angle selfie setup: her right gloved hand thrusts up toward the glass with fingers spread and a pink-white sleeve cuff slipping down her forearm, the hand large in the foreground while her face stays just behind it, looking up into the lens with her tongue tip poking out.
CAMERA: The same outstretched-arm selfie camera, now about 0.45 m from her hand and still about 0.45 m above her, 24 mm equivalent, tilted down about 30 degrees; the raised hand fills the lower centre with a tiny jolt as it comes toward the glass.

[Shot 3] At 00:00.333, a hard cut to a seated shoulder turn.
TIME: 00:00.333–00:00.500.
ACTION: Same hexagon bokeh wall and same arm's-length selfie setup: she sits up on one hip, and rolls her near shoulder toward the lens in one quick roll, one hand pushing the white shoulder armor plate outward and letting it slip off the shoulder; her head stays turned back to the lens over that shoulder, loose hair sliding across the plate.
CAMERA: The selfie camera stays at arm's length about 0.6 m from her and about 0.4 m above her, 24 mm equivalent, tilted down about 25 degrees onto her seated figure, medium-close framing from the top of her headset down to her waist.

[Shot 4] At 00:00.500, a hard cut to a lean-in V sign.
TIME: 00:00.500–00:00.667.
ACTION: Still reclining and filming herself from high above, she leans her upper body fast toward the lens so her headset and shoulder fill more of the frame, right hand snapping up beside her head into a V sign, hair swinging forward with the lean.
CAMERA: The same outstretched-arm selfie camera, about 0.5 m from her face and about 0.4 m above her, 24 mm equivalent, tilted down about 25 degrees, framing head and shoulders; the frame jolts slightly as she leans in.

[Shot 5] At 00:00.667, a hard cut to a taunting V sign with her tongue out.
TIME: 00:00.667–00:00.833.
ACTION: Tighter still on the same high-angle selfie: she holds the V sign right beside her glasses, sticks her tongue out at the lens in an exaggerated bratty taunt, tipping her head over to her right and pushing her face forward toward the glass, shoulders hunching as the V hand thrusts a little closer.
CAMERA: The same outstretched-arm selfie camera, now about 0.4 m from her face and about 0.35 m above her, 24 mm equivalent, tilted down about 25 degrees; her face fills the centre with the V sign large in the lower left.

[Shot 6] At 00:00.833, a hard cut to an extreme close-up against a silver holographic membrane.
TIME: 00:00.833–00:01.917.
ACTION: The background is now crinkled silver holographic membrane flashing cyan and pink; the selfie camera is pushed right in close to her face, hair, glasses and one shoulder filling the frame. At 00:00.880 she tips her head back and rolls her eyes upward, then at 00:00.950 sticks her tongue out toward the lens in a deliberately silly, cocky face, holding her tongue out while her head sways from side to side through 00:01.550, her hair swaying with it. At 00:01.600 her right hand enters from below frame and an index finger thrusts toward the lens; at 00:01.800 the fingertip presses right up against the glass and the whole frame darkens behind the blur of the finger pad at 00:01.880, holding the covered lens into the cut.
CAMERA: Same selfie arm now pushed in close, about 0.25 m from her face and about 0.15 m above her eye line, 24 mm equivalent, tilted down; her face fills the frame with the glasses large in the centre, tiny hand tremor, then the lens is physically covered by the fingertip.

[Shot 7] At 00:01.917, a hard cut to a full-body side stance in front of a mint-green MAGI code-rain wall.
TIME: 00:01.917–00:03.000.
ACTION: Mint-green MAGI terminal wall of glowing abstract glyph columns and hex scan cells behind her. Full body: <Subject 1> stands side-on facing screen-left with her weight on her right leg, right hand on her right hip and left arm hanging; the pink boots are planted on glossy dark floor tiles. Through 00:02.000–00:02.300 she stays side-on, then turns her head back over her right shoulder to look straight into the lens, her body still facing screen-left, chin lifted slightly, the turn sending hair across her shoulder; she holds that over-the-shoulder look until 00:03.000.
CAMERA: Handheld, about 2.2 m from her, around 28 mm equivalent, camera held low at about hip height (roughly 1.0 m) and tilted slightly up about 6 degrees so her full figure reads from head down to her knees, centred with the glyph wall filling the background.

[Shot 8] At 00:03.000, a hard cut to a violent horizontal whip pan.
TIME: 00:03.000–00:03.333.
ACTION: The same framing snaps right as the camera whips across her: the mint-green glyph wall smears into long horizontal green streaks and her figure drags into a motion-blurred pink-and-white ribbon as the whip accelerates; the motion starts to settle at 00:03.300 with the streaks half-resolved, not yet a clean image.
CAMERA: Handheld, about 2.0 m away, around 28 mm equivalent, chest height, the camera sweeping fast from screen-right to screen-left so the whole frame streaks; no digital warp, only physical pan blur.
TRANSITION OUT: At 00:03.333 the violent horizontal whip pan ends on a motion-blurred frame and cuts hard into SEG07's own opening whip-pan settle on the mint-green MAGI wall. This is a graphic match between the outgoing smear and the incoming settle; SEG07 opens its own independent over-the-shoulder close shot, with no pose, hand position, hair or camera position carried across.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, footsteps, cloth foley, whooshes, synth stabs or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: a fast, bright hyper-pop-styled vocal dance record with a driving electronic beat and punchy synth stabs. Do not re-time, loop, cut, mute or replace it.
```

### SEG07 · 3.667 s / 88f｜赛博快剪：回眸、力场网格分身、纯色转圈与亮粉全息箔

- **源片窗口**：V03 `00:03.333–00:07.000`
- **参考槽位**：`<Picture 1>`、`<Audio 1>`；无 `<Video 1>`
- **片段说明**：前 0.12s 在本镜头内完成甩镜落定。代码雨近景回眸；粉紫到蓝网格 A.T. 力场背景全身正面迈步带四个延迟克隆拖影；纯色光卡转圈；银色旋涡；亮粉箔片近景眨眼吐舌；紫色双曝光故障重影。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
Six hard-cut shots continuing the EVA cyber fast-cut montage: [Shot 1] the mint-green code-rain wall settles into a close over-the-shoulder look; [Shot 2] at 00:00.583 a full-body walk toward the lens on a pink-to-blue hexagonal AT-field grid wall, each step throwing up delayed duplicate trails of her at both sides; [Shot 3] at 00:01.250 flat pink-violet and teal colour cards alternating with the beat while she spins in place; [Shot 4] at 00:02.167 a silver holographic vortex transition; [Shot 5] at 00:02.333 a bright-pink foil backdrop for a close shot with her palm pressed to the side of her headset, winking and sticking her tongue out at the lens; [Shot 6] at 00:03.167 a purple double-exposure glitch ghost that tightens into the next cut. One human only; no readable text.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer's light-brown curly hair, white headband, white lace top, white coat, every Y2K backdrop (newspaper print, plain Y2K colour cards, bright foil as originally styled) and all watermarks and text are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
All backdrops and graphics are original to this prompt: MAGI code-rain wall, hexagonal AT-field grid wall, colour cards, holographic vortex and purple ghost overlay.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. The duplicate trails in Shot 2 and the ghost in Shot 6 are motion-and-exposure echoes of this same single woman, never a second performer, twin or separate clone character. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; static facial features are never described; the only facial performance text is the performed action named in ACTION (sticking her tongue out, rolling her eyes, winking, pouting). No readable text, numbers, subtitles, logos, watermarks or legible UI labels anywhere in the frame — every screen glyph is abstract.

LOOK:
EVA cyber graphic fast-cut set, each shot a new flat backdrop under hard direct key light from just above the lens and saturated colour bounce from the background: (a) mint-green MAGI code-rain wall of glowing abstract glyph columns; (b) a wall of large hexagonal AT-field cells glowing hot pink on the left blending into electric blue on the right, with bright edges; (c) flat seamless colour cards flipping between pink-violet and teal-green; (d) a swirling silver holographic vortex; (e) crinkled bright neon-pink foil; (f) purple strobing double-exposure ghost. The pink-and-white plugsuit stays crisp against all of them. Slight bloom, fine grain, 9:16 vertical.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera held in the hand and kept completely outside the visible frame. No rig or tripod appears in frame. Perspective comes only from actual camera height, distance, lens and axis; each cut is a new physical placement.

TRANSITION IN: Hard cut from SEG06's closing whip-pan smear to SEG07's own opening over-the-shoulder close shot on the mint-green MAGI wall. The first 0.12 s resolves from a self-contained whip-pan settle into a fresh pose held in this new shot; no body pose, hand position, hair or camera position is inherited from SEG06.

[Shot 1]
TIME: 00:00.000–00:00.583.
ACTION: Mint-green MAGI terminal wall behind her. Close shot: <Subject 1> stands with her body angled away toward screen-left while her head is turned back over her shoulder to look into the lens; the whip-pan blur of the incoming cut is still clearing from the frame edges, sharpening on her over the first 0.12 s. She holds the over-the-shoulder look, then at 00:00.40 she pushes her shoulder a little further round toward the lens and tilts her head as her hair settles across the shoulder plate.
CAMERA: Handheld, about 0.9 m from her, around 28 mm equivalent, camera slightly above her headset looking level, close framing from the headset down to the chest; a residual settle of the whip motion in the first tenth of a second, then fairly steady.

[Shot 2] At 00:00.583, a hard cut to a full-body walk with delayed duplicate trails.
TIME: 00:00.583–00:01.250.
ACTION: Backdrop is the hexagonal AT-field grid wall glowing pink at screen-left and blue at screen-right. Full body: <Subject 1> walks toward the camera in profile-turned-front strides, starting mid-step with her left boot forward; she takes one step at 00:00.72, a second at 00:00.92 and a third at 00:01.12, hips swinging, arms loose, the pink suit flashing under the hard key. With each step, earlier positions of her body are left behind as delayed duplicate trails at both sides — three to four overlapping echoes of her, evenly spaced to screen-left and screen-right of the central figure, each a step behind the live pose — so she appears to be a small row of identical dancing figures marching forward, the centre one always the sharpest. At 00:01.20 the live figure is largest in frame, shoulders forward, still walking on the last stride.
CAMERA: Handheld, about 2.6 m from her, around 28 mm equivalent, camera at waist-to-chest height, level axis, full figure centred with the hex wall filling the background and the duplicate echoes spreading toward both frame edges.

[Shot 3] At 00:01.250, a hard cut to a flat colour backdrop with her spinning in place.
TIME: 00:01.250–00:02.167.
ACTION: The background is now a flat seamless colour field: pink-violet for the first half-beat, switching to teal-green on the beat at 00:01.67, back to pink-violet at 00:01.95. Full body: <Subject 1> stands on the spot and turns a full pirouette on the balls of her boots, starting to spin toward screen-right at 00:01.25, arms drawing in to her chest then opening slightly, hair and the ends of her sleeves flying out around her; the spin passes her back to the lens at 00:01.55, comes round to the front at 00:01.90, and she completes the turn facing the camera at 00:02.05 with her hair still wrapping around her shoulders, one boot stepping out to stop the rotation at 00:02.12.
CAMERA: Handheld, about 3.0 m from her, around 28 mm equivalent, camera at chest height, level axis, full figure small and centred against the clean flat colour so her spinning silhouette reads clearly.

[Shot 4] At 00:02.167, a hard cut to a silver holographic vortex.
TIME: 00:02.167–00:02.333.
ACTION: The whole frame is filled by a fast-swirling silver holographic vortex — a spiral of chrome light and liquid-metal reflections spinning inward around a bright centre, edges tinted cyan and violet; no clearly readable figure in it, only a pink-white smear near the middle being pulled into the rotation.
CAMERA: Handheld, the frame itself is the graphic: a tight snap-rotation of the camera on its axis blurring the silver membrane backdrop into the spiral, around 24 mm equivalent.

[Shot 5] At 00:02.333, a hard cut to a close shot against bright neon-pink foil.
TIME: 00:02.333–00:03.167.
ACTION: Crinkled bright neon-pink holographic foil fills the background, flashing white-pink highlights. Close shot: <Subject 1> faces the lens with her right gloved palm pressed flat to the side of her headset and hair, her head tipped into the palm, shoulders lifted high; at 00:02.45 she lifts and drops one shoulder in a quick bounce, winks one eye and sticks her tongue out straight at the lens, holding the tongue-out face through 00:02.95, at 00:02.75 she pushes her head forward toward the lens with her head tipped over toward her hand and her tongue still out, then at 00:03.00 flicks her head sharply to the other side so her hair swings across her shoulder, her palm still on the headset; the final frames of the shot blur slightly as a purple fringe starts to creep in from frame edges.
CAMERA: Handheld, about 0.5 m from her, around 24 mm equivalent, slightly above eye level tilted down, framing the headset, her hand and the shoulders; light handheld bounce synced to hers.

[Shot 6] At 00:03.167, a hard cut to a purple double-exposure ghost.
TIME: 00:03.167–00:03.667.
ACTION: Purple strobing backdrop. <Subject 1> is shown in an extreme close-to-medium shot sitting or leaning forward toward the lens, and her image appears doubled: a second, offset exposure of the same woman hangs 10 to 15 cm to screen-right and slightly lower, translucent purple-tinted, so two mismatched silhouettes of one body overlap and slide against each other; both layers sway out of phase, the purple between them flickering brighter at 00:03.35 and 00:03.50. At 00:03.55 the two layers begin to pull back toward register, the ghost fading from the edges, leaving the single clean figure leaning toward the lens at 00:03.667.
CAMERA: Handheld, about 0.9 m from her, around 28 mm equivalent, level axis, framing head to chest; the double exposure is a light-and-opacity echo of the same frame, not a second person.
TRANSITION OUT: At 00:03.667 the purple double-exposure resolves to a single leaning figure and cuts cleanly to SEG08's high-angle selfie medium shot against the silver-blue AT-field wing wall. SEG08 opens its own independent gesture phrase; no pose, hand position, hair or camera position is carried across the cut.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, footsteps, cloth foley, whooshes, synth stabs or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: the continuing fast, bright hyper-pop-styled vocal dance record with driving electronic beat and punchy synth stabs. Do not re-time, loop, cut, mute or replace it.
```

### SEG08 · 4.333 s / 104f｜赛博快剪：力场翼手势连拍、RGB 扫光、腰腹故障色块

- **源片窗口**：V03 `00:07.000–00:11.333`
- **参考槽位**：`<Picture 1>`、`<Audio 1>`；无 `<Video 1>`
- **片段说明**：银蓝 A.T. 翼形全息背景中景手势连拍（比耶、眨眼吐舌、食指指镜、手贴脸）；旋转甩镜；眼部极近特写 RGB 色散扫光；水晶碎片闪切；腰腹/手部局部特写与荧光绿、粉、黑故障色块；绿黑激光转场。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
Five hard-cut shots in the EVA cyber montage: [Shot 1] a high-angle selfie medium shot against a wall of silver-blue AT-field wing holograms where she runs a fast series of cheeky hand gestures toward the lens, sticking her tongue out again and again between double V signs and pointing fingers; [Shot 2] at 00:02.375 a spinning zoom-whip blur; [Shot 3] at 00:02.583 an extreme close-up on her red-framed glasses with red, green and blue light bands sweeping across the frame; [Shot 4] at 00:02.917 a crystal-shard flash; [Shot 5] at 00:03.000 a tight close-up on her waist and hands as both palms slide from her waist down to her hips while fluorescent green, pink and black glitch blocks sweep over the frame in segments. One human only; no readable text.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer's light-brown curly hair, white headband, white lace top, the Y2K butterfly-wing backdrop with its original colour, the source crystal transition and all watermarks and text are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
All backdrops and graphics are original to this prompt: AT-field wing holograms, RGB bars, crystal shards, glitch colour blocks.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no clone, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; static facial features are never described; the only facial performance text is the performed action named in ACTION (sticking her tongue out, rolling her eyes, winking, pouting). No readable text, numbers, subtitles, logos, watermarks or legible UI labels anywhere in the frame.

LOOK:
EVA cyber fast-cut graphics against hard direct key light from above the lens, saturated colour bounce, slight bloom and fine grain, 9:16 vertical: (a) a deep blue-to-silver backdrop where two huge translucent AT-field wing projections made of stacked hexagonal light cells spread outward and upward behind her, edges shimmering silver; (b) full-frame red, green and blue light bands sweeping horizontally in offset passes; (c) a flash of faceted crystal shards with prismatic edges; (d) tight on the glossy pink 02 plugsuit waist and white hip plates, where blocky fluorescent-green, hot-pink and black glitch rectangles cut across the frame in slices like corrupted video scan-blocks, leaving the suit itself sharp between passes.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera held in the hand and kept completely outside the visible frame. No rig or tripod appears in frame. Perspective comes only from actual camera height, distance, lens and axis; each cut is a new physical placement.

TRANSITION IN: Hard cut at 00:00.000 from SEG07's purple double-exposure close shot to a fresh high-angle selfie medium shot against the silver-blue AT-field wing wall. SEG08 starts its own independent gesture phrase from its opening double-V pose; no body pose, hand position, hair or camera position is inherited from SEG07.

[Shot 1]
TIME: 00:00.000–00:02.375.
ACTION: The silver-blue AT-field wing backdrop fills the background, its two wing-shaped holograms opening behind her shoulders. Medium shot, waist-up: <Subject 1> stands facing the lens, weight easy, and runs a rapid series of cheeky gestures synced to the track: at 00:00.000 both gloved hands come up beside her head into double V signs, her head tipping toward screen-left; at 00:00.45 she throws her head forward and to the side with her shoulders lifting as the V signs flash closer to the lens and she sticks her tongue out toward the lens, holding it out through 00:00.85; at 00:00.90 her left hand drops and her right index finger points straight into the lens while her head tilts the other way and her tongue stays out; at 00:01.20 she pulls her tongue back in with a quick wink; at 00:01.35 both hands come up, index fingers of both hands pointing at the lens together, elbows in, head leaning forward over them as she sticks her tongue out again, holding it through 00:01.65; at 00:01.80 her right hand snaps back to a V sign beside her headset while her left palm presses flat against the side of her headset, her head tipping into the hand, her shoulders hunching up, and she sticks her tongue out once more, holding the tongue-out face through 00:02.10; at 00:02.15 she pushes her head slightly back, winks, and her right V hand turns a little as she holds the look at the lens to the cut. Loose chestnut-brown hair swings with each head movement and the wing holograms shimmer behind her.
CAMERA: Handheld wide-angle selfie camera held up at arm's length slightly above her headset and tilted down about 12 degrees, about 1.2 m from her, around 24 mm equivalent, framing headset to waist with slight wide-angle distortion, her figure centred with the wing holograms rising behind both shoulders; small handheld sways following her beats.

[Shot 2] At 00:02.375, a hard cut to a spinning zoom-whip blur.
TIME: 00:02.375–00:02.583.
ACTION: The frame snaps into a fast spinning blur: the wing-hologram blue and the pink of her suit smear into a rotating spiral of colour around the centre as the camera rolls and zooms in at the same time, a pink-white streak of her body spinning through the middle of it.
CAMERA: Handheld, around 24 mm equivalent snapping inward toward about 34 mm equivalent while the camera simultaneously twists on its optical axis, so the frame rotates and stretches into radial streaks; no digital warp, only physical motion blur.

[Shot 3] At 00:02.583, a hard cut to an extreme close-up on her red-framed glasses.
TIME: 00:02.583–00:02.917.
ACTION: The frame is filled by the red-framed rectangular glasses and the blue headset edge above them, the upper part of the face shown in <Picture 1> dimly behind the frames. She holds almost still with only a tiny head tilt toward screen-left. Three thin light bands sweep across the frame in offset passes — a red pass from screen-left at 00:02.600, a green pass from screen-right at 00:02.700 and a blue pass from screen-left at 00:02.800 — each leaving a brief colour-fringed echo along the rims of the glasses and the edges of the hair so the red frames flash crimson, acid green and cyan in turn.
CAMERA: Handheld, about 0.3 m from her, around 50 mm equivalent, level axis, extreme close-up with the glasses spanning the middle of the frame; almost no hand movement so the sweeping colour bars carry the motion.

[Shot 4] At 00:02.917, a hard cut to a crystal-shard flash.
TIME: 00:02.917–00:03.000.
ACTION: A two-frame flash of faceted crystal shards bursting outward from the centre of frame, each shard catching prismatic white, cyan and pink edges against a dark bed, the shards flying past the lens and filling the frame by the end of the flash.
CAMERA: Handheld, full-frame graphic: a sharp forward jolt of the camera into the crystal surface so the facets flash toward the glass, around 24 mm equivalent.

[Shot 5] At 00:03.000, a hard cut to a close-up on her waist and hands.
TIME: 00:03.000–00:04.333.
ACTION: Tight close-up on the midriff and waist of the pink 02 plugsuit: the bare midriff cutout above the white hip plates and the orange bust armor along the top of frame, her two black-gloved hands resting on her waist. From 00:03.000 both palms slide slowly down the sides of her waist, palms pressing along the hip plates to her hips at 00:03.700, fingers spreading over the white plates; at 00:03.900 her hips shift once to screen-right and her hands follow the line of the hip, then at 00:04.150 roll back to screen-left; her thumbs hook lightly on the hip armor rims at 00:04.250. Across the whole shot, blocky fluorescent-green, hot-pink and black glitch rectangles cut across the frame in horizontal slices — a green band slices the upper third at 00:03.20, pink blocks stagger across the left half at 00:03.55, black bars tear through the lower right at 00:03.85, all three strobe together at 00:04.10 — each pass lasting a fraction of a second and leaving colour-fringed edges on the suit before clearing, while the suit between passes stays glossy and sharp. The last visible frames still carry a green-and-pink block afterimage along the frame edges.
CAMERA: Handheld, about 0.6 m from her waist, around 50 mm equivalent, camera at about chest height tilted down slightly onto the waist, level frontal angle, framing the orange bust armor at the top edge down to the top of the hip plates; a slow drift downward of a few centimetres follows her hands to the hips.
TRANSITION OUT: At 00:04.333 the waist close-up with its green-and-pink glitch afterimage ends on a clean hard cut to SEG09's full-frame green-and-black laser glitch flash. The cut is a graphic match from the outgoing glitch blocks to the incoming green laser bars; no figure, hand position, pose or camera position is inherited from SEG08.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, cloth foley, glitch buzzes, whooshes, synth stabs or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: the continuing fast, bright hyper-pop-styled vocal dance record with driving electronic beat and punchy synth stabs. Do not re-time, loop, cut, mute or replace it.
```

### SEG09 · 3.709 s / 89f｜紫色驾驶舱收尾：握拳逼近，张掌遮镜压黑

- **源片窗口**：V03 `00:11.333–00:15.042`
- **参考槽位**：`<Picture 1>`、`<Audio 1>`；无 `<Video 1>`
- **片段说明**：绿黑激光残影中硬切紫色驾驶舱坐姿中近景，前景绿色 MAGI 代码屏；歪头、眨眼、前倾；右手握拳指节朝镜头推近形成手近大远小；张掌遮满镜头压黑至末帧；本段约 `00:01.067` 后源曲收掉为安静控制舱环境声。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>, the only human being in this film. <Picture 1> is her sole authority for identity, the face shown in <Picture 1>, body proportions, long windswept chestnut-brown wavy hair with sun-lit highlights, the blue padded headband/headset with its angular blue crest, the red-framed rectangular glasses, and her battle-damaged glossy pink 02 plugsuit (orange bust armor, blue ring collar with chest emblem plate, white shoulder, arm and hip armor plates, bare midriff cutout, black full-finger gloves, black-and-blue leg panels) with pink armored ankle boots with red gem accents. <Picture 1> is a soft reference only, never a hard first frame; its outdoor court backdrop, standing pose and lighting are not inherited.

summary:
The finale of the film: [Shot 1] a split-second green-and-black laser glitch; [Shot 2] at 00:00.083 the film cuts to a purple EVA cockpit where <Subject 1> sits behind a curved console of glowing green MAGI screens, tilting and bobbing her head with loose shoulders; [Shot 3] at 00:02.000 she lifts her right hand in a closed fist and pushes her knuckles toward the lens so the hand looms large while her figure recedes behind it, then at 00:03.350 the fingers open, the palm spreads across the lens and the picture goes to black, ending the film. One human only; no readable text.

retention_analysis:
<Picture 1> — fully_preserved: identity and the face shown in <Picture 1>, long windswept chestnut-brown wavy hair, blue padded headband/headset with blue crest, red-framed rectangular glasses, body proportions, the complete battle-damaged pink 02 plugsuit with orange bust armor, blue ring collar, white armor plates, bare midriff cutout, black gloves, black-and-blue leg panels and pink armored ankle boots with red gem accents. Identity, hair and costume authority only; never a hard first frame; the source performer's light-brown curly hair, white headband and white lace top, the source cockpit layout, its original green text and all watermarks are not inherited.
<Audio 1> — fully_copy: used continuously from first frame to last, unchanged; no re-timing, no looping, no added music, no added voice.
The EVA cockpit, MAGI screens and laser glitch are original to this prompt.

detailed_description:
REFERENCE AUTHORITY:
There is exactly one human being in every frame: <Subject 1>, defined only by <Picture 1>. No second performer, no double, no clone, no reflection of another person. <Picture 1> is the sole authority for identity, the face shown in <Picture 1>, hair, headset, glasses, body and full outfit; static facial features are never described; the only facial performance text is the performed action named in ACTION (sticking her tongue out, rolling her eyes, winking, pouting). No readable text, numbers, subtitles, logos, watermarks or legible UI labels anywhere in the frame — the console screens carry only abstract glowing glyph blocks.

LOOK:
A purple EVA entry-plug cockpit rendered in the same EVA cyber palette as the rest of the film: curved white-and-violet ribbed hatch walls with thick cable looms, small amber status lamps and thin rings of hexagonal AT-field light along the ceiling; an arc-shaped control console wraps around her at lower-chest height with a translucent green holographic display rising from it, filled with dense abstract glyph blocks and scan cells; violet and magenta light washes the cabin from behind her, a soft green uplight from the console touches the underside of her armor and hair, and a cool white key from above the lens models the pink suit. Slight haze, fine grain, 9:16 vertical. Shot 1 is a pure graphic flash: bright acid-green horizontal laser lines and black scan bars tearing across a black field.

PHYSICAL CAMERA BASELINE:
Every shot is recorded by a real physical camera positioned inside the cockpit in front of her and kept completely outside the visible frame. No rig, tripod, camera body or helmet appears in frame. Perspective comes only from actual camera height, distance, lens and axis.

TRANSITION IN: Hard cut at 00:00.000 from SEG08's waist close-up and glitch afterimage to this full-frame green-and-black laser glitch flash; the laser bars are a graphic match to the outgoing glitch blocks. After the 0.083 s flash, Shot 2 hard-cuts to its own independent seated cockpit pose; no body pose, hand position, hair or camera position is inherited from SEG08.

[Shot 1]
TIME: 00:00.000–00:00.083.
ACTION: A split-second laser-glitch flash: on a black field, three bright acid-green horizontal laser lines snap across the frame at different heights, tilting and slicing into blocky green bars that strobe for two frames, a dark afterimage of green scan blocks collapsing toward the centre at the end of the flash.
CAMERA: Full-frame graphic with no figure: a sharp sideways jolt of the camera across the green laser sources, around 24 mm equivalent, producing clean horizontal light streaks.

[Shot 2] At 00:00.083, a hard cut to the cockpit, seated.
TIME: 00:00.083–00:02.000.
ACTION: The green blocks snap into the glowing green holographic display that rises from the console in the foreground; behind it <Subject 1> sits centred in the purple cockpit, upper body framed from the waist up, forearms resting on the console's side rails, hair falling over the white shoulder plates. She holds the seated posture through the shot and plays with small, light movements: at 00:00.450 her head tilts over toward screen-left; at 00:00.800 she rolls her head across to screen-right, her shoulders rocking with it and one eye closing in a quick playful wink; at 00:01.150 she ducks her head down once quickly and lifts it again with a little bounce of her shoulders and a swing of her hair; at 00:01.450 she leans her upper body forward toward the console so the green glow from below brightens along her armor; at 00:01.700 she tilts her head back toward screen-left while straightening up again, and by 00:01.900 she has settled upright with her right arm beginning to lift off the console rail. The green display in the foreground flickers softly with moving glyph columns across the lower third of the frame.
CAMERA: A real physical camera sits just beyond the curved console, directly in front of her at about her seated eye height and about 1.2 m from her chest, lens around 35 mm equivalent, level optical axis, framing her from the headset down to the console rim with the green display filling the bottom third. The camera is completely locked off: no pan, no tilt, no push.

[Shot 3] At 00:02.000, a hard cut to a slightly tighter framing on her and the arm lifting off the console.
TIME: 00:02.000–00:03.709.
ACTION: Same cockpit and angle, slightly tighter on her. <Subject 1>'s right hand comes up from the console and closes into a tight fist by 00:02.350; at 00:02.500 she pushes the fist forward toward the camera, knuckles first, and keeps advancing it steadily through 00:02.900, so the closed hand grows quickly in perspective and looms over the left-of-centre foreground while her head and shoulders appear smaller and softer behind it; the knuckle row faces the lens squarely, the black glove creasing across each knuckle, and the hand casts a soft shadow across the console glow below. By 00:03.200 the fist fills roughly half the frame width just left of centre, close to the glass, and holds there for a beat, knuckles nearly at the lens. At 00:03.350 her fingers snap open and the palm spreads wide, flat toward the lens, and sweeps across the frame from left to right, covering the centre at 00:03.450 and the whole frame by 00:03.600. The black glove's creases and the pink-white armor of her forearm are the last things visible as the palm blots out the cockpit light; the frame darkens to complete black at 00:03.620 and stays black to the final frame at 00:03.709.
CAMERA: A real physical camera stays fixed at about her seated eye height and 1.2 m from her chest, around 35 mm equivalent, level axis; no camera movement — the hand itself travels toward the lens so perspective alone makes it grow, until the palm physically covers the lens.
TRANSITION OUT: This is the final shot of the film. At 00:03.709 the palm covers the lens and the frame holds complete black through the last frame; no further cut or next segment.

overall_soundscape:
All audible sound is the complete pre-cut `<Audio 1>`. Do not add room tone, cockpit hum, console beeps, glove or fist foley, laser zaps or any extra music; the supplied track is the sole sound and timing authority.

non_diegetic_music:
`<Audio 1>` is the complete soundtrack from first frame to last, unchanged: the final stretch of the fast hyper-pop-styled vocal dance record, whose music drops away near 00:01.067 into a quiet, nearly empty ambience through the last frame. Do not re-time, loop, cut, mute or replace it.
```

