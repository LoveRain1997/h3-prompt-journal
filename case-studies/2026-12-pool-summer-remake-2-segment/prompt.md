# 泳池夏日礼裙 × V01 单源换装翻拍 · 全段提示词合订

## 作品介绍

这是一支 9:16 竖屏、以源片 V01 的图形棚 hyperpop 快剪为动作与剪辑蓝本的换装翻拍：源片约 15.042 秒，160 BPM 纯器乐，镜头包含鱼眼怼脸、金属银棚全身互动、黑白放射网格俯拍、白底近景、深紫手势段、8 个 1–4 帧高潮闪切，以及纯黑背景的手掌遮镜收尾。全片以一张角色参考图 `<Picture 1>` 替换表演者，动作、机位、切点、闪切与场景色块均按源片保留。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 泳池夏日礼裙 × V01 单源换装翻拍 |
| 画幅 | 9:16 竖屏 |
| 源片 / 成片时长 | 15.042s（成片容器 15.06s） |
| 分段 | 2 段，SEG01 4 个镜头块 + SEG02 12 个镜头块 |
| 音乐 | 160 BPM；实验电子 / hyperpop / glitch-hop / industrial-bass / breakbeat 纯器乐 |
| 人物与服装来源 | `<Picture 1>` 为唯一身份与服装权威 |
| 动作与剪辑来源 | `<Video 1>` 为动作、机位、切点与闪切权威 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的成年女性，银蓝长发、高半扎马尾与长散发，海军蓝配金饰蝴蝶结头饰（顶部金色饰件），双耳粉色花饰，浅灰紫大眼，以及蓝白花饰薄纱荷叶边挂脖泳装礼裙（海军蓝领结、金色流苏、海军蓝腰结、粉色流苏、蓝色腕饰）。`<Picture 1>` 只定义身份、发型、体态与完整服装，**不是视频首帧**。
- **造型锁定**：全片只使用一张 `<Picture 1>`，并在每段正文写入 `SUBJECT APPEARANCE — MATCH <Picture 1>` 正向锚点；不做第二张人物参考，不换装、不新增配饰。
- **动作与场景**：`<Video 1>` 提供动作顺序、身体力学、时间、机位、鱼眼与急推、硬切、1–4 帧闪切、构图，以及荧光黄、拉丝金属银、黑白放射网格、白底、深紫和纯黑图形棚的灯光与色块。
- **画面质感**：高端写实时尚片 × 超快剪 hyperpop MV；真实皮肤与布料质感、真实镜头畸变、硬棚高光、图形色块与刻意的印刷/颗粒/负片效果；不做插画或扁平动漫脸。
- **声音边界**：`<Audio 1>` 是每段完整的预切原声，自首帧至末帧连续、不变速、不剪辑使用；纯器乐，无演唱、对白、旁白或新增音乐。除 `<Audio 1>` 外不添加环境声或拟音。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>` | 身份、脸、发型、体态、完整服装与配饰的唯一权威；只作身份与造型锚点 | 不提供首帧、不提供动作、不提供机位或源片场景 |
| `<Video 1>` | 动作顺序、身体力学、时间、机位、鱼眼与急推、硬切与闪切、构图、图形棚环境与灯光色块 | 不提供人物身份与服装 |
| `<Audio 1>` | 原声与时间权威：160 BPM 纯器乐，按 7.750s 同一边界预切，每段完整使用 | 不重新计时、不循环、不替换、不新增声音 |

## 提示词结构说明

两段提示词共用同一套自包含结构，均可单独复制执行：

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义 `<Subject 1>`：只来自 `<Picture 1>` 的成年女性，`<Picture 1>` 是身份、发型、体态与完整服装的唯一权威，且不是视频首帧 |
| `summary` | 用 `[Reference-guided motion transfer]` 标明任务性质、对应源片时间窗与总目标 |
| `retention_analysis` | 三路参考的保持方式：`<Picture 1>` `fully_preserved`、`<Video 1>` `transferred`、`<Audio 1>` `fully_copy` |
| `detailed_description` | 参考权责声明 + `SUBJECT APPEARANCE` 正向外观锚点 + `ENVIRONMENT SOURCE` + `STYLE` + `CHARACTER MAPPING` + `CLEAN FRAME` |
| `[Shot n]` | 按源片时间码拆分的镜头块；包含 `CHOREOGRAPHY — SOURCE TIMING [起–止]` 与 `CAMERA [起–止]` |
| `SEGMENT ENDING / TRANSITION` | 明确该段最后一帧/最后一个镜头如何结束，以及与下一段的硬切关系 |
| `overall_soundscape` | 声明无额外环境声或拟音，所有声音只来自 `<Audio 1>` |
| `non_diegetic_music` | 声明 `<Audio 1>` 为完整连续的原声与时间驱动，纯器乐 |

## 节奏与写法分析

- **音乐网格**：160 BPM，beat = 0.375s，bar = 1.500s，phrase = 3.000s；源片总长 15.042s（约 40.1 拍）。
- **拆段边界**：`7.750s` 是源片的硬切边界，不是拍点；两段原声在这一边界预切，成片在硬切处直接拼接，保持 1:1 原声连续。
- **镜头写法**：每个 `[Shot n]` 先给源片时间码与画面状态，再把动作拆成带毫秒/百分秒的时间事件；摄影机独立成段，写清镜头类型、畸变、机位运动与切点反应。全片不使用笼统的“快速剪辑”概括，1–4 帧闪切也逐一拆成独立镜头块。
- **动作迁移语义**：每段都保留 `Do not add, remove, advance or delay any action, camera move, flash insert or cut.`，并声明 `<Video 1>` 负责动作与镜头、`<Picture 1>` 只负责人与服装。
- **身份锁定写法**：单张 `<Picture 1>` + `SUBJECT APPEARANCE — MATCH <Picture 1>` 正向外观锚点；环境与风格各自独立成段，避免“换人”时连带改掉图形棚设计或画面质感。
- **SEG02 闪切结构**：`3.250–5.250s` 以每 0.250s 一个镜头块写满 8 个闪切：黑白印刷脸肩肘 → 洋红/深紫负片脸 → 黄紫海报化躯干与抬臂 → 黄底比耶手势微距 → 负片腰部与衣料扭转 → 黄紫剪影躯干胯与手臂 → 自然全彩回眸脸 → 白粉一帧闪后黄紫全身定格；随后落到纯黑背景手掌遮镜收束。

## 分段总览

| 段 | 源片区间 | 时长 | 镜头块 | 内容主线 | 结尾 / 交接 |
| --- | --- | --- | --- | --- | --- |
| SEG01 | 00:00.000–00:07.750 | 7.750s | 4 块 | 荧光黄鱼眼怼脸与手指贴镜 → 拉丝金属银棚扭身抬腿、点镜震动与回眸 → 黑白放射网格鱼眼俯拍双脚逼近 → 白色无缝棚手移开露脸、勾手、眨眼、弹推与挑眉 | 1 帧深紫负片脸部闪切切出，直接硬切到 SEG02 的紫色负片/深紫棚开场 |
| SEG02 | 00:07.750–00:15.042 | 7.292s | 12 块 | 深紫棚比心捏碎与连续手势 → 贴脸环绕、吐舌挑眉、抬手勾指 → 00:03.250 起 8 个 1–4 帧闪切蒙太奇 → 纯黑背景正面脸部近景与缓慢歪头微笑 | 手掌遮镜，00:07.000 起收黑并保持纯黑至 00:07.292；无片尾卡、无文字 |

## 提示词全文

### SEG01 · 7.750 s｜荧光黄 / 金属银 / 黑白鱼眼 / 白底脸部

**片段说明**：对应源片 0.000–7.750 s，4 个镜头块，完整包含荧光黄鱼眼怼脸、金属银棚全身互动、黑白俯拍双脚逼近与白底近景收尾；1–3 帧强调闪切、弹镜头、急推和荷兰角均按源片时间码写入。结尾的紫色负片脸部闪切是 SEG01→SEG02 的硬切边界。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>. <Picture 1> is her sole identity, hair, body and complete outfit authority; it is not the first frame of this video.

summary:
[Reference-guided motion transfer] Map the first 7.750 seconds of <Video 1> onto <Subject 1>, the single woman defined only by <Picture 1>, with <Audio 1> as the complete original soundtrack; reproduce every source action, body mechanic, camera behavior, cut, flash insert and graphic studio transition in exact timing, with no added, removed, advanced or delayed motion.

retention_analysis:
<Picture 1> — fully_preserved: identity, face, hair, body proportions, complete outfit and accessories exactly as depicted in <Picture 1>; identity and costume anchor ONLY, never the video's first frame.
<Video 1> — transferred: complete action sequence, body mechanics, timing, camera positions, fisheye and snap-zoom behavior, cut timestamps, flash inserts, framing, graphic studio sets, lighting and color blocks ONLY.
<Audio 1> — fully_copy: the supplied 160 BPM instrumental track is used continuously and unchanged from first frame to last; no re-timing, looping, added vocals or new music.

detailed_description:
[Shot 1]
REFERENCE AUTHORITY:
The only performer in every shot is <Subject 1>, exactly the woman shown in <Picture 1>. <Picture 1> defines her complete identity, face, hair, body, outfit and accessories; it is not the video's first frame.
<Video 1> supplies choreography, timing, body mechanics, camera positions, cuts, flash inserts, framing and graphic studio environment ONLY. Do not add, remove, advance or delay any action, camera move, flash insert or cut.
<Audio 1> is the complete soundtrack and timing authority.

SUBJECT APPEARANCE — MATCH <Picture 1>: The performer is the same woman as <Picture 1>: long silver-blue hair with a high half-up ponytail and long loose strands, a navy-and-gold bow headpiece with a gold ornament on top, pink flower ornaments beside both ears, a delicate pale face with large light grey-violet eyes, a slender body, and the exact blue-and-white floral sheer ruffled halter swimsuit dress with navy collar bow, gold tassel, navy waist bow, pink tassel and blue wrist cuffs shown in <Picture 1>. Same face, hair and outfit in every frame.

ENVIRONMENT SOURCE: Keep source environment [A]. Inherit the non-character graphic studio design shown in <Video 1>: fluorescent-yellow, brushed-metal silver, black-and-white fish-eye grid, seamless white, deep-purple graphic and pure-black spaces, with their graphic lighting and color blocks.

STYLE: High-end photoreal fashion film crossed with an ultra-fast cutting-edge hyperpop music video; crisp physical skin and fabric texture, real lens distortion, hard studio highlights, graphic color blocks, deliberate print/grain/negative effects; anatomically natural face, consistent identity and one unchanged outfit across every shot.

CHARACTER MAPPING: The only performer in every shot is <Subject 1> from <Picture 1>; one performer only; the same face, hair and outfit remain in every shot.

CLEAN FRAME: No subtitles, captions, titles, logos, watermarks, UI, progress bars, readable or pseudo text anywhere in frame. Any player UI, platform logo or watermark is visual noise: erase it and repaint matching background material; output is a clean rendered image with no screen-recording look.

CHOREOGRAPHY — SOURCE TIMING [00:00.000–00:02.000]: Fluorescent-yellow graphic background. At 00:00.000, <Subject 1> begins in an upper-body close shot facing the lens, then drives her face toward the camera; by 00:00.500 her face fills the frame through a super-wide fisheye lens. At 00:00.750 she sticks her tongue out, lifts one eyebrow and settles into a teasing smile; at 00:01.500 she raises both hands and spreads her fingers; at 00:01.650–00:01.875 she pushes the open hand and fingertips into the lens, the fingers looming huge and slightly smearing the edges. Insert two 1–2-frame accent flashes during 00:01.500–00:01.875: a fingertip close-up and a sideways eye glance. At 00:01.875 a two-frame neon-pink/yellow flash wipes across the frame and hard-cuts to silver.
CAMERA [00:00.000–00:02.000]: Frontal super-wide fisheye close-up; continuous rapid push-in from upper body to extreme facial close-up; slight Dutch tilt that increases as she reaches the lens; camera remains physically close, never static and never a distant shot.

[Shot 2] At 00:02.000, the edit hard-cuts to a brushed-metal silver studio with distorted reflective folds.
CHOREOGRAPHY — SOURCE TIMING [00:02.000–00:04.792]: <Subject 1> starts side-on with weight on the screen-left leg, then twists her torso sharply and raises the other leg high toward the lens at 00:02.750–00:03.250 so the bent knee and foot dominate the center of frame; she lowers the leg while turning her shoulders. At 00:03.500 she points two fingers at the lens and flicks/taps it; at 00:03.600 the frame jolts, tilts and snaps closer. At 00:03.900–00:04.250 she rotates her shoulder toward the camera and looks back over it with a challenging smirk; keep her face, hair and outfit consistent with <Picture 1>. At 00:04.500–00:04.750 a three-frame neon-pink backlight flash catches her shoulder line and back as she turns away; the camera whips sideways.
CAMERA [00:02.000–00:04.792]: Close low-angle super-wide lens; aggressive Dutch tilt; quick handheld whip and a snap-zoom punch-in when the fingers hit the lens; at 00:04.500 the camera swings behind her shoulder into a tight backlight close-up. No static framing.

[Shot 3] At 00:04.792, the edit hard-cuts to a high-contrast black-and-white fish-eye overhead space: a distorted white ceiling wrapped in black radial grid lines and warped speed-line graphics.
CHOREOGRAPHY — SOURCE TIMING [00:04.792–00:05.583]: <Subject 1> appears small near the center of the fish-eye field; at 00:04.950 the screen-left foot steps toward the lens, at 00:05.150 the screen-right foot follows; each step enlarges under the fisheye until at 00:05.400 both feet press close to the lens and the feet occlude the whole frame. The body remains upright above the camera; no lying down and no change of clothing.
CAMERA [00:04.792–00:05.583]: Locked extreme top-down fisheye view looking straight down past her body to the floor; the subject advances toward the lens rather than the camera moving; harsh black-and-white contrast with radial distortion. No cut inside this block.

[Shot 4] At 00:05.583, the edit hard-cuts from the feet to a seamless white studio extreme close-up.
CHOREOGRAPHY — SOURCE TIMING [00:05.583–00:07.750]: A hand pulls away from the lens and reveals <Subject 1>'s face at 00:05.650. At 00:06.200 she curls two fingers in a beckoning "come here" gesture, tilts her head and gives a single-eyed wink; keep the facial action natural and human. At 00:06.700 the lens punches in toward her face; at 00:07.000 she points two fingers toward the lens, then at 00:07.350 lifts one eyebrow into a confident smirk. From 00:07.680 to 00:07.750 her face flashes into a one-frame deep-purple negative image as the outgoing edge.
CAMERA [00:05.583–00:07.750]: Frontal extreme close-up on white seamless; a snap push-in at 00:06.700 followed by a small jitter when the fingers approach the lens; shallow but readable focus on the face and hand; no wide shot, no static distance.

SEGMENT ENDING / TRANSITION: Ends at 00:07.750 on the one-frame deep-purple negative face flash; hard-cut boundary only, no fade to black. The cut leads directly into SEG02's opening purple negative flash and purple graphic studio.

overall_soundscape: No separately added ambience, foley, voice or room tone. All audible sound comes from <Audio 1>, whose existing electronic transients and beat accents stay locked to the visual cuts; never bury or replace the supplied track.

non_diegetic_music: <Audio 1> is the complete soundtrack from first frame to last, unchanged: original 160 BPM experimental electronic / hyperpop / glitch-hop / industrial-bass / breakbeat instrumental with distorted sub-bass, sharp synth stabs and crisp drum hits. Pure instrumental; no singing, dialogue, narration or added music.

[End of file.]
```

### SEG02 · 7.292 s｜深紫手势 / 高潮闪切蒙太奇 / 黑底收束

**片段说明**：对应源片 7.750–15.042 s，12 个镜头块，本地时钟从 00:00 开始。前 3.25 秒为紫底手势连发；3.25–5.25 秒把原高潮段拆成 8 个明确时间码的 1–4 帧图形/负片/印刷闪切；5.25 秒后落到纯黑背景脸部近景，以手掌遮镜收黑，留出原音静音尾。

```text
subject_definitions:
<Subject 1>: the single adult woman shown in <Picture 1>. <Picture 1> is her sole identity, hair, body and complete outfit authority; it is not the first frame of this video.

summary:
[Reference-guided motion transfer] Map the complete 7.292-second <Video 1> excerpt onto <Subject 1>, the single woman defined only by <Picture 1>, with <Audio 1> as the continuing original soundtrack; reproduce the purple gesture burst, the 1–4 frame flash-cut montage, and the black-background palm-cover ending in exact timing, with no added, removed, advanced or delayed motion.

retention_analysis:
<Picture 1> — fully_preserved: identity, face, hair, body proportions, complete outfit and accessories exactly as depicted in <Picture 1>; identity and costume anchor ONLY, never the video's first frame.
<Video 1> — transferred: complete action sequence, body mechanics, timing, camera positions, snap zooms, orbit moves, Dutch tilts, every cut and flash insert, framing, graphic studio sets, lighting and color blocks ONLY.
<Audio 1> — fully_copy: the supplied 160 BPM instrumental track is used continuously and unchanged from first frame to last; no re-timing, looping, added vocals or new music.

detailed_description:
[Shot 1]
REFERENCE AUTHORITY:
The only performer in every shot is <Subject 1>, exactly the woman shown in <Picture 1>. <Picture 1> defines her complete identity, face, hair, body, outfit and accessories; it is not the video's first frame.
<Video 1> supplies choreography, timing, body mechanics, camera positions, cuts, flash inserts, framing and graphic studio environment ONLY. Do not add, remove, advance or delay any action, camera move, flash insert or cut.
<Audio 1> is the complete soundtrack and timing authority.

SUBJECT APPEARANCE — MATCH <Picture 1>: The performer is the same woman as <Picture 1>: long silver-blue hair with a high half-up ponytail and long loose strands, a navy-and-gold bow headpiece with a gold ornament on top, pink flower ornaments beside both ears, a delicate pale face with large light grey-violet eyes, a slender body, and the exact blue-and-white floral sheer ruffled halter swimsuit dress with navy collar bow, gold tassel, navy waist bow, pink tassel and blue wrist cuffs shown in <Picture 1>. Same face, hair and outfit in every frame.

ENVIRONMENT SOURCE: Keep source environment [A]. Inherit the non-character graphic studio design shown in <Video 1>: the deep-purple graphic studio, fluorescent-yellow/purple posterized backdrops, black-and-white print and negative treatments, and the final pure-black background, with their lighting and graphic overlays.

STYLE: High-end photoreal fashion film crossed with an ultra-fast cutting-edge hyperpop music video; crisp physical skin and fabric texture, real lens distortion, hard studio highlights, graphic color blocks, deliberate print/halftone/negative/glitch effects; anatomically natural face, consistent identity and one unchanged outfit across every shot.

CHARACTER MAPPING: The only performer in every shot is <Subject 1> from <Picture 1>; one performer only; the same face, hair and outfit remain in every shot.

CLEAN FRAME: No subtitles, captions, titles, logos, watermarks, UI, progress bars, readable or pseudo text anywhere in frame. Any player UI, platform logo or watermark is visual noise: erase it and repaint matching background material; output is a clean rendered image with no screen-recording look.

CHOREOGRAPHY — SOURCE TIMING [00:00.000–00:00.750]: The outgoing first frame is a one-frame deep-purple negative face flash, then lands on a saturated deep-purple graphic background. At 00:00.250 <Subject 1> is centered in a half-body close-up facing the lens; she brings both hands together into a heart shape at chest height, holds it for a beat, then at 00:00.500 sharply pulls the two hands apart to break the heart. The camera orbits tightly around her face and shoulders while tilting in the opposite direction.
CAMERA [00:00.000–00:00.750]: Close frontal half-body; fast lateral orbit; Dutch tilt flips direction across the heart break; snap-zoom toward the hands when they part.

[Shot 2] At 00:00.750, a hard cut lands on a slightly wider purple graphic frame.
CHOREOGRAPHY — SOURCE TIMING [00:00.750–00:02.000]: <Subject 1> points her index finger straight into the lens, then snaps the same hand at 00:01.000 while tilting her head toward the pointing hand. At 00:01.150 she flashes a two-finger peace sign beside her cheek; at 00:01.350 she throws both hands up into a bold open-palm gesture; at 00:01.550 she sticks her tongue out and immediately retracts it; at 00:01.750 she lifts one eyebrow and gives a reckless grin. Each gesture starts on a sharp beat and is held just long enough to read.
CAMERA [00:00.750–00:02.000]: Rapid orbit around the head; consecutive snap zooms that alternate between half-body and face-close scale; Dutch angle rotates by roughly 15–20 degrees between gestures; camera always close, never static or distant.

[Shot 3] At 00:02.000, a hard jump-cut lands on a tilted face-and-hands close-up.
CHOREOGRAPHY — SOURCE TIMING [00:02.000–00:03.250]: <Subject 1> leans toward the lens, sticks her tongue out at 00:02.100, retracts it and lifts one eyebrow at 00:02.300; she flashes a quick one-eye squint, then at 00:02.600 lifts both hands beside her head and tilts her head far to one side, hovering closer with a teasing grin; at 00:02.950 she drops one shoulder and curls her fingers toward the lens; at 00:03.150 the hair and upper body whip away as the camera swings. Keep her facial features and outfit consistent with <Picture 1> across every angle.
CAMERA [00:02.000–00:03.250]: Handheld extreme close-up; fast 180-degree orbit from one cheek to the other; snap zoom on the tongue-out beat; whip tilt into the montage.

[Shot 4] At 00:03.250, the edit slams into a high-contrast black-and-white print silhouette.
CHOREOGRAPHY — SOURCE TIMING [00:03.250–00:03.500]: One or two frames of <Subject 1>'s sharply posterized face, shoulder and raised elbow as a black-and-white printed cutout against white.
CAMERA [00:03.250–00:03.500]: Locked off-axis close-up; heavy halftone grain; cut on the first beat.

[Shot 5] At 00:03.500, a two-frame hard cut to a magenta/deep-purple negative extreme close-up of her face.
CHOREOGRAPHY — SOURCE TIMING [00:03.500–00:03.750]: Direct eye contact, head slightly tilted, lips parted, the negative image turning skin into violet/magenta and the eyes into pale glowing shapes.
CAMERA [00:03.500–00:03.750]: Front extreme close-up; slight Dutch tilt; no movement except a micro push-in.

[Shot 6] At 00:03.750, a two-frame hard cut to a fluorescent yellow-and-purple posterized graphic of her torso and lifted arm.
CHOREOGRAPHY — SOURCE TIMING [00:03.750–00:04.000]: <Subject 1> twists her waist and lifts one arm over her head; the fabric of her outfit swings outward as high-contrast purple/yellow shapes.
CAMERA [00:03.750–00:04.000]: Low side close-up; snap zoom; jagged posterized edge; one-beat hold.

[Shot 7] At 00:04.000, a two-frame hard cut to a macro close-up of her hand making a peace sign against fluorescent yellow.
CHOREOGRAPHY — SOURCE TIMING [00:04.000–00:04.250]: Two fingers snap apart into a V at 00:04.050, wrist twisting quickly; the rest of her face is cropped out.
CAMERA [00:04.000–00:04.250]: Macro lens; high shine; hard cut on the second beat.

[Shot 8] At 00:04.250, a two-frame hard cut to a negative close-up of her waist and outfit as her torso twists.
CHOREOGRAPHY — SOURCE TIMING [00:04.250–00:04.500]: <Subject 1> rotates her hips sharply; the fabric of her outfit sweeps sideways in a violet-black negative image; the frame remains a clean graphic silhouette.
CAMERA [00:04.250–00:04.500]: Tight low-angle close-up; locked; high-contrast negative; no added exposure or invented garment.

[Shot 9] At 00:04.500, a two-frame hard cut to a yellow-and-purple silhouette of her torso, hip and raised arm.
CHOREOGRAPHY — SOURCE TIMING [00:04.500–00:04.750]: She arches to one side and throws the same arm diagonally upward, hips shifted; her outfit and silhouette snap to a sharp graphic edge.
CAMERA [00:04.500–00:04.750]: Full-body or three-quarter graphic cutout, centered; zero camera drift; one-beat hold.

[Shot 10] At 00:04.750, a two-frame hard cut to a vivid full-color face close-up.
CHOREOGRAPHY — SOURCE TIMING [00:04.750–00:05.000]: Natural full color returns; <Subject 1>, the silver-blue-haired woman from <Picture 1> with pink flower ornaments and the blue-and-white floral halter dress, locks eyes with the lens, chin slightly down and one eyebrow lifted; a tiny head tilt at 00:04.900.
CAMERA [00:04.750–00:05.000]: Front close-up; crisp highlight; locked; the calm face contrasts with the flashing treatment around it.

[Shot 11] At 00:05.000, a one-frame white-pink flash then a two-frame hard cut to a fluorescent yellow-and-purple full-body graphic.
CHOREOGRAPHY — SOURCE TIMING [00:05.000–00:05.250]: <Subject 1> strikes a sharp off-axis pose with one arm angled up and one hip pushed out; her outfit and silhouette freeze into the graphic shape.
CAMERA [00:05.000–00:05.250]: Graphic full-body cutout; locked; cut to pure black on the final flash.

[Shot 12] At 00:05.250, the edit hard-cuts to a pure black background.
CHOREOGRAPHY — SOURCE TIMING [00:05.250–00:07.292]: Against solid black, the single woman is <Subject 1> exactly as shown in <Picture 1>: long silver-blue hair with a high half-up ponytail, a navy-and-gold bow headpiece, pink flower ornaments beside both ears, a pale delicate face with large light grey-violet eyes, and the blue-and-white floral sheer ruffled halter dress with navy collar bow, gold tassel and blue wrist cuffs visible at the neckline and shoulders. A clean frontal face close-up of this same silver-blue-haired woman holds direct eye contact (00:05.250–00:05.800), then slowly tilts her head about ten degrees to one side and lets a calm, proud smirk arrive at 00:06.100–00:06.500. At 00:06.750 she lifts one open palm toward the lens; by 00:06.950 the palm fully covers the frame; the picture goes to solid black by 00:07.000 and holds black to the end at 00:07.292, leaving the last musical silence clean. Her silver-blue hair, pale face and blue-and-white floral neckline stay consistent with <Picture 1> through the palm-cover and into the black hold.
CAMERA [00:05.250–00:07.292]: Frontal locked close-up; only her hand grows toward the lens; when the palm covers the frame it becomes a natural black occlusion, not a digital wipe; hold black to the end; no text, no logo.

SEGMENT ENDING / TRANSITION: The final black-background close-up and palm-cover belong to the same silver-blue-haired <Subject 1> from <Picture 1>; no other performer or outfit enters. Hand occludes the lens and the frame resolves to pure black at 00:07.000, holding black through 00:07.292. No fade image, no end card, no text.

overall_soundscape: No separately added ambience, foley, voice or room tone. All audible sound comes from <Audio 1>; its existing electronic transients stay locked to the visual cuts, including the sparse final beat and the silent tail in the last seconds. Never bury, loop or replace the supplied track.

non_diegetic_music: <Audio 1> is the complete continuing soundtrack from first frame to last, unchanged: original 160 BPM experimental electronic / hyperpop / glitch-hop / industrial-bass / breakbeat instrumental with distorted sub-bass, jagged synth stabs and tight drum hits. Pure instrumental; no singing, dialogue, narration or added music.

[End of file.]
```
