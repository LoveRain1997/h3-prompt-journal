# 蓝天草地白衣舞 × 抖动剪辑翻拍 · 全段提示词合订

## 作品介绍

这是一支 9:16 竖屏、以源片 `<Video 1>` 的蓝天草地独舞为动作与空间依据的换装翻拍，并重新设计逐拍抖动剪辑：源片动作约 9.8 秒，130 BPM 普通话夏日流行歌；全片共 7 个镜头，分为两段独立生成，在 5.538 秒节拍边界拼接为 10.125 秒（243 帧）的成片。全片以一张角色参考图 `<Picture 1>` 锁定唯一表演者与完整白色国风造型，动作、走位、裙摆惯性与空间尺度来自 `<Video 1>`，剪辑则改为 `one-shake-one-shake` 的逐拍抖动语言。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 蓝天草地白衣舞 × 抖动剪辑翻拍 |
| 画幅 | 9:16 竖屏 |
| 源片 / 成片时长 | 动作约 9.8s；成片 10.125s（243 帧） |
| 分段 | 2 段，SEG01 4 个镜头块 + SEG02 3 个镜头块 |
| 音乐 | 130 BPM；普通话夏日流行歌（女声主唱、拨弦合成器、电钢琴、鼓组） |
| 人物与服装来源 | `<Picture 1>` 为唯一身份与服装权威 |
| 动作与空间来源 | `<Video 1>` 为动作词汇、身体力学、走位与机位高度依据 |
| 剪辑来源 | 新版 `one-shake-one-shake` 抖动剪辑；原片逐帧剪辑不沿用 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的成年女性，黑色长发半扎发髻与披散长发，金色与珍珠发饰，柔和鹅蛋脸、清澈深色眼睛与自然浅笑；白色国风立领短上衣配金色盘扣、白色毛绒肩饰与薄纱喇叭长袖，金色花卉绣边白色层叠短裙，珍珠金饰项链与腰饰、玉佩，赤脚配精致珍珠脚链。`<Picture 1>` 只定义身份、发型、身体与完整服装，**不是视频首帧，也不是姿势表**。
- **造型锁定**：全片只使用一张 `<Picture 1>`，并在每段正文写入 `SUBJECT APPEARANCE — MATCH <Picture 1>` 正向锚点；不新增袖子、不穿鞋、不改配色。
- **动作与场景**：`<Video 1>` 提供单人舞者的转身、迈步、裙摆、手臂线条、重心变化与草地空间尺度；原表演者、黑蓝服装、原背景人物与原剪辑全部弃用。
- **画面质感**：高端写实夏日时尚片 × 俏皮手摇式流行 MV；真实皮肤与薄纱质感、发光白布、自然草地与干净饱和蓝天；每个重拍像机械小顿挫，但脸、手与服装始终清晰、解剖干净。
- **声音边界**：`<Audio 1>` 是每段完整的预切歌曲，自首帧至末帧连续、不变速、不替换淡入淡出、不新增节拍或旁白；除 `<Audio 1>` 外不添加环境声、拟音或人声。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>` | 身份、脸、发型、身体与完整服装配饰的唯一权威；只作身份与造型锚点 | 不提供首帧、不提供动作、不提供机位或场景 |
| `<Video 1>` | 动作词汇、身体力学、重心转换、转身方向、裙摆物理、机位高度变化与草地空间尺度 | 不提供人物身份与服装，不提供原剪辑 |
| `<Audio 1>` | 原声与时间权威：130 BPM 普通话夏日流行歌，按 5.538s 同界预切，每段完整使用 | 不重新计时、不循环、不替换、不新增声音 |

## 提示词结构说明

两段提示词共用同一套自包含结构，均可单独复制执行：

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义 `<Subject 1>`：只来自 `<Picture 1>` 的成年女性，`<Picture 1>` 是身份、发型、身体与完整服装的唯一权威，且不是视频首帧 |
| `summary` | 用 `[Reference-guided remake — jitter-edit summer pop MV]` 标明翻拍性质、对应源片时间窗与总目标 |
| `retention_analysis` | 三路参考的保持方式：`<Picture 1>` `fully_preserved`、`<Video 1>` `partially_transferred`、`<Audio 1>` `fully_copy` |
| `detailed_description` | 参考权责声明 + `SUBJECT APPEARANCE` 正向外观锚点 + `ENVIRONMENT` + `STYLE` + `JITTER-EDIT LANGUAGE` + 分镜与摄影机 |
| `[Shot n / 起止时间 / 拍点]` | 带本地时间码的镜头块；画面事件与 `CAMERA` 分开写 |
| `overall_soundscape` | 声明无额外环境声或拟音，所有声音只来自 `<Audio 1>` |
| `non_diegetic_music` | 声明 `<Audio 1>` 为完整连续的 130 BPM 歌曲与时间驱动 |

## 节奏与写法分析

- **音乐网格**：130 BPM，beat = 0.4615s，bar = 1.846s，phrase = 3.692s；成片 10.125s（243 帧，约 21.9 拍）。
- **拆段边界**：`5.538s` 正好落在第 12 拍；SEG01 覆盖 `0.000–5.538s`，SEG02 从 `00:00.000` 重新计时覆盖 `5.538–10.125s`。两段原声在这一边界预切，成片按帧直接拼接。
- **抖动剪辑写法**：不写笼统“快速卡点”，而是定义四类可交替的拍点动作与幅度——1–2 帧垂直轻碰（6–10 px）、1–2 帧推到 104–108% 再回弹、2–4 帧同轴横移跳切（8–14 px）、2 帧停顿冻结；每两拍加 2 帧顿挫，乐句变化处加 1 帧白色弹闪，禁止叠加成糊。
- **翻拍语义**：`<Video 1>` 只提供动作与空间走位，新版抖动剪辑、镜头时长与摄影机脉冲优先于原剪辑；`<Picture 1>` 只负责人与服装。
- **镜头写法**：每个 `[Shot n]` 先给本地时间码与拍点，再把动作拆成带毫秒的事件；摄影机独立成段，写清镜头焦距、机位高度、物理运动路径与停止点。开场用贴草低机位的脚部与裙摆制造“照片式”进入，结尾在音乐收束后停止一切抖动并保持干净定格。
- **CF 分段生成**：SEG01 生成 141 帧后裁到 133 帧（0–5.538s），SEG02 生成 124 帧后裁到 110 帧（5.538–10.125s）；两段不共享首帧，只靠同一张 `<Picture 1>`、同一套外观锚点与准确的首尾画面描述衔接。

## 分段总览

| 段 | 源片区间 | 时长 | 镜头块 | 内容主线 | 结尾 / 交接 |
| --- | --- | --- | --- | --- | --- |
| SEG01 | 00:00.000–00:05.538 | 5.538s | 4 块 | 贴草低机位脚部与裙摆特写 → 开场旋转 → 正面迈步与定势 → 逆光后仰 | 从后仰顶点弹回紧凑站姿；直接硬切到 SEG02 面部与衣袖近景 |
| SEG02 | 00:05.538–00:10.125 | 4.587s | 3 块 | 面部与衣袖近景 → 全身跳跃转身 → 收尾定格 | `00:04.082` 起静止，`00:04.587` 定格结束；无片尾卡、无文字 |

## 提示词全文

### SEG01 · 5.538 s｜贴草开场 / 开场旋转 / 正面迈步 / 逆光后仰

**片段说明**：对应源片 `0.000–5.538s`，4 个镜头块，完整包含贴草脚部与裙摆特写、开场旋转与裙摆展开、正面迈步定势、逆光后仰；所有时间码从 `00:00.000` 重新起算，`<Audio 1>` 为本段预切歌曲。

```text
subject_definitions:
<Subject 1> is the single adult woman shown in <Picture 1>. <Picture 1> is her sole identity, hair, body and complete outfit authority; it is not the first frame of this video.
<Video 1> is the movement and camera base: the same lone dancer's turning, stepping, skirt work, arm lines and spatial scale come from it. Its 1990s-style outfit, original performer's face and original frame-by-frame edit are replaced by this remake's own jitter-edit design.
<Audio 1> is the complete new Mandarin pop song and timing authority for the whole clip.

summary:
This is Part 1 of 2 of the remake; it covers the original timeline 00:00.000-00:05.538. Every timecode in this prompt starts from 00:00.000 at the first frame of this segment, and <Audio 1> is this segment's audio slice.
[Reference-guided remake — jitter-edit summer pop MV] Re-stage the 5.538-second dance from <Video 1> on <Subject 1>, the single woman from <Picture 1>, in a sunlit blue-sky meadow. Keep her dance logic and physical weight legible, but direct a new "one-shake-one-shake" edit: every musical beat lands a crisp 1–2-frame bump, micro jump-cut, snap punch-in or tiny frame stall that makes the picture tremble on the beat, like a hand-cranked film running just off its sprockets. The result is a clean, joyful, fashion-film remake synced to <Audio 1>.

retention_analysis:
<Picture 1> — fully_preserved: face, identity, body, hairstyle, hair ornaments, white Chinese-style stand-collar cropped top with gold frog buttons, white fluffy shoulder trim, sheer long sleeves, layered flowing white short skirt with gold floral embroidery at the hem, pearl-and-gold necklace and waist ornaments, jade pendant, and barefoot pearl anklet. It defines the performer and the full outfit only; never a first frame and never a pose sheet.
<Video 1> — partially_transferred: movement vocabulary, body mechanics, weight shifts, turning directions, skirt physics, camera height changes and sunny-meadow spatial scale. The source performer, black-and-blue costume, original background people and original edit are discarded; the new jitter-pulse edit, new shot durations and new camera pulses below take precedence.
<Audio 1> — fully_copy: full stereo song from first video frame to last, no re-timing, no fade replacement, no added beat, no voice-over.

detailed_description:
REFERENCE AUTHORITY:
The only performer in every shot is <Subject 1> from <Picture 1>. Do not borrow any face, hair, body shape, black outfit or blue skirt from <Video 1>. <Video 1> supplies movement timing and spatial blocking only. <Audio 1> is the master clock.

SUBJECT APPEARANCE — MATCH <Picture 1>: The same East Asian young woman as <Picture 1> throughout. Long black hair with a half-up crown and loose back hair, delicate gold-and-pearl hair ornaments, a soft oval face, clear dark eyes and a natural light smile. She wears the exact white Chinese-style cropped stand-collar top with gold frog buttons, white plush shoulder trim and sheer white bell sleeves, the exact layered flowing white mini skirt with wide gold floral embroidery along the hem, a pearl-and-gold necklace, a fine gold waist ornament with a jade pendant, and bare feet with a delicate pearl anklet. Same face, hair and full outfit in every frame; no extra sleeves, no shoes, no color change.

ENVIRONMENT: A clean open meadow under a saturated cloudless blue sky, exactly the sunlit natural world suggested by <Picture 1>. Rolling green grass, a soft horizon, no trees close to camera, no buildings, no crowd, no props, no text. Sunlight comes from high frame-left as a warm key light; a soft sky fill keeps the face open; her white fabric catches a bright rim glow when she turns.

STYLE: High-end photoreal summer fashion film crossed with a playful hand-cranked pop music video. Crisp skin and sheer fabric texture, glowing white fabric, natural grass and sun, clean saturated blue sky. The edit is deliberately tactile: each beat hits like a tiny mechanical hitch, but faces, hands and costume stay sharp and anatomically clean. No blur masking, no cartoon look, no morphing.

JITTER-EDIT LANGUAGE — "ONE SHAKE, ONE SHAKE": This is a remake, so the old edit is not copied. Build a new visible beat-jitter rhythm timed to <Audio 1>. On every beat, make ONE crisp visual shake: either a 1–2-frame vertical bump (6–10 px), a 1–2-frame punch-in to 104–108% then back, a 2–4-frame jump-cut with the same camera axis shifted 8–14 px sideways, or a 2-frame frame-stall/freeze. Alternate these moves; never stack them into mush. On every second beat, accent with a 2-frame stutter; on phrase changes, add one 1-frame white bounce flash. A beat without a jitter feels wrong; a frame without a readable face or silhouette is also wrong. The rhythm is crisp, bouncy and a little mischievous — like the picture is dancing one frame ahead of the music.


SHOT DESIGN — LOCAL CLOCK (Part 1/2: 5.538 seconds, 130 BPM, local time starts at 00:00.000; originally 00:00.000-00:05.538):
[Shot 1 / 00:00.000–00:01.385 / beats 1–3] PHOTO-FRAME OPEN. Extreme low detail close to the grass: <Subject 1>'s bare feet with the pearl anklet and the embroidered white skirt hem sweep through the green blades at 00:00.000. At 00:00.462 (beat 1) the feet pivot and the sheer hem lifts; a 1-frame bump pops the frame. At 00:00.923 (beat 2) the camera whip-tilts up along the skirt as she turns; at 00:01.385 (beat 3) a 2-frame jump-cut lands on her full figure, arms opening, face bright.
CAMERA: starts 25 cm above the grass, 24 mm low wide, then a fast physical tilt-up; the bumps are edit hits, not camera shake in the subject.
[Shot 2 / 00:01.385–00:02.769 / beats 3–6] THE OPENING SPIN. Full-body low-angle circle: one hand gathers the skirt edge, the other arm reaches high, and she spins clockwise on the ball of one foot. At 00:01.846 (beat 4) the lens punches to 108% for 2 frames; at 00:02.308 (beat 5) a 3-frame sideways jump-cut shifts her from screen-left to screen-center while the spin continues. At 00:02.769 (beat 6) the skirt blooms into a wide white disc; a 1-frame white bounce flash marks the downbeat.
CAMERA: 28 mm low three-quarter view, one smooth half-orbit to her right; no full 360° camera spin.
[Shot 3 / 00:02.769–00:04.154 / beats 6–9] STEPPING INTO THE LENS. From the spin she lands face-front, steps forward twice and extends one leg to the side while lifting the opposite arm into a clean diagonal. At 00:03.231 (beat 7) and 00:03.692 (beat 8) the picture performs tiny 2-frame jump-cuts on the same axis, 10 px left then 10 px right, so her body pops closer each time. At 00:04.154 (beat 9) she snaps her chin toward camera and smiles.
CAMERA: front eye-level 35 mm, slightly below her hands, small push-in; framing stays full-body to three-quarter so the full costume reads.
[Shot 4 / 00:04.154–00:05.538 / beats 9–12] BACKLIT ARCH. Side low angle: she sweeps both arms overhead and arches gently back toward the sky, chest open, face turned up, skirt edges falling around her legs. At 00:04.615 (beat 10) the sun flares behind her shoulder in a 2-frame white rim flash; at 00:05.077 (beat 11) a 2-frame freeze holds the peak of the arch; at 00:05.538 (beat 12) she snaps upright into a compact pose.
CAMERA: 24 mm low side profile, 30 cm from the grass, slow 20° arc toward her front; keep the sky behind her clean.

CLEAN FRAME: No subtitles, captions, lyrics, titles, logos, watermarks, UI, handles, readable or pseudo text anywhere. No end card. Keep the picture edge-to-edge full-frame.

overall_soundscape: No separately added ambience, foley, wind, footsteps, crowd or voice. All audible sound comes only from <Audio 1>; the natural meadow is a silent visual environment. Never replace or bury the supplied song.

non_diegetic_music: <Audio 1> is the complete new 130 BPM Mandarin summer-pop song, unchanged from first frame to last: clear young female lead vocal, crisp plucked synth, warm electric piano, tight kick-and-clap groove with bouncy stop-start gaps, bright chorus lift, clean final resolve. Treat it as the audience-only soundtrack and the edit's master clock.
```

### SEG02 · 4.587 s｜面部近景 / 全身跳跃转身 / 收尾定格

**片段说明**：对应源片 `5.538–10.125s`，3 个镜头块，完整包含面部与衣袖近景、全身跳跃转身、音乐收束后的定格收尾；所有时间码从 `00:00.000` 重新起算，`<Audio 1>` 为本段预切歌曲。

```text
subject_definitions:
<Subject 1> is the single adult woman shown in <Picture 1>. <Picture 1> is her sole identity, hair, body and complete outfit authority; it is not the first frame of this video.
<Video 1> is the movement and camera base: the same lone dancer's turning, stepping, skirt work, arm lines and spatial scale come from it. Its 1990s-style outfit, original performer's face and original frame-by-frame edit are replaced by this remake's own jitter-edit design.
<Audio 1> is the complete new Mandarin pop song and timing authority for the whole clip.

summary:
This is Part 2 of 2 of the remake; it covers the original timeline 00:05.538-00:10.125. Every timecode in this prompt starts from 00:00.000 at the first frame of this segment, and <Audio 1> is this segment's audio slice.
[Reference-guided remake — jitter-edit summer pop MV] Re-stage the 4.587-second dance from <Video 1> on <Subject 1>, the single woman from <Picture 1>, in a sunlit blue-sky meadow. Keep her dance logic and physical weight legible, but direct a new "one-shake-one-shake" edit: every musical beat lands a crisp 1–2-frame bump, micro jump-cut, snap punch-in or tiny frame stall that makes the picture tremble on the beat, like a hand-cranked film running just off its sprockets. The result is a clean, joyful, fashion-film remake synced to <Audio 1>.

retention_analysis:
<Picture 1> — fully_preserved: face, identity, body, hairstyle, hair ornaments, white Chinese-style stand-collar cropped top with gold frog buttons, white fluffy shoulder trim, sheer long sleeves, layered flowing white short skirt with gold floral embroidery at the hem, pearl-and-gold necklace and waist ornaments, jade pendant, and barefoot pearl anklet. It defines the performer and the full outfit only; never a first frame and never a pose sheet.
<Video 1> — partially_transferred: movement vocabulary, body mechanics, weight shifts, turning directions, skirt physics, camera height changes and sunny-meadow spatial scale. The source performer, black-and-blue costume, original background people and original edit are discarded; the new jitter-pulse edit, new shot durations and new camera pulses below take precedence.
<Audio 1> — fully_copy: full stereo song from first video frame to last, no re-timing, no fade replacement, no added beat, no voice-over.

detailed_description:
REFERENCE AUTHORITY:
The only performer in every shot is <Subject 1> from <Picture 1>. Do not borrow any face, hair, body shape, black outfit or blue skirt from <Video 1>. <Video 1> supplies movement timing and spatial blocking only. <Audio 1> is the master clock.

SUBJECT APPEARANCE — MATCH <Picture 1>: The same East Asian young woman as <Picture 1> throughout. Long black hair with a half-up crown and loose back hair, delicate gold-and-pearl hair ornaments, a soft oval face, clear dark eyes and a natural light smile. She wears the exact white Chinese-style cropped stand-collar top with gold frog buttons, white plush shoulder trim and sheer white bell sleeves, the exact layered flowing white mini skirt with wide gold floral embroidery along the hem, a pearl-and-gold necklace, a fine gold waist ornament with a jade pendant, and bare feet with a delicate pearl anklet. Same face, hair and full outfit in every frame; no extra sleeves, no shoes, no color change.

ENVIRONMENT: A clean open meadow under a saturated cloudless blue sky, exactly the sunlit natural world suggested by <Picture 1>. Rolling green grass, a soft horizon, no trees close to camera, no buildings, no crowd, no props, no text. Sunlight comes from high frame-left as a warm key light; a soft sky fill keeps the face open; her white fabric catches a bright rim glow when she turns.

STYLE: High-end photoreal summer fashion film crossed with a playful hand-cranked pop music video. Crisp skin and sheer fabric texture, glowing white fabric, natural grass and sun, clean saturated blue sky. The edit is deliberately tactile: each beat hits like a tiny mechanical hitch, but faces, hands and costume stay sharp and anatomically clean. No blur masking, no cartoon look, no morphing.

JITTER-EDIT LANGUAGE — "ONE SHAKE, ONE SHAKE": This is a remake, so the old edit is not copied. Build a new visible beat-jitter rhythm timed to <Audio 1>. On every beat, make ONE crisp visual shake: either a 1–2-frame vertical bump (6–10 px), a 1–2-frame punch-in to 104–108% then back, a 2–4-frame jump-cut with the same camera axis shifted 8–14 px sideways, or a 2-frame frame-stall/freeze. Alternate these moves; never stack them into mush. On every second beat, accent with a 2-frame stutter; on phrase changes, add one 1-frame white bounce flash. A beat without a jitter feels wrong; a frame without a readable face or silhouette is also wrong. The rhythm is crisp, bouncy and a little mischievous — like the picture is dancing one frame ahead of the music.


SHOT DESIGN — LOCAL CLOCK (Part 2/2: 4.587 seconds, 130 BPM, local time starts at 00:00.000; originally 00:05.538-00:10.125):
[Shot 1 / 00:00.000–00:01.385 / beats 12–15] FACE & FABRIC CLOSE-UP. She spins the last quarter-turn into a close upper-body shot, loose black hair and gold ornaments sweeping across frame; at 00:00.462 (beat 13) she looks directly into the lens with a small, real smile, lips relaxed. At 00:00.924 (beat 14) one sheer sleeve crosses the foreground; a 2-frame jump-cut shifts the camera 12 px right and reveals her full face again.
CAMERA: 40 mm close three-quarter, eye-level, gentle handheld drift; face stays sharply readable on every beat.
[Shot 2 / 00:01.385–00:02.770 / beats 15–18] FULL-BODY HOP & TURN. Hard cut to a wide low angle on blue sky: she hops once, turns her shoulder, and opens both arms so the white skirt and sheer sleeves fan out like a flower. Every beat (00:01.385, 00:01.847, 00:02.308, 00:02.770) hits a 1–2-frame punch-in or stall; at 00:02.308 a 3-frame stutter repeats the widest skirt shape like a skipping magazine page.
CAMERA: 24 mm wide, tilted 8° left, low at hip height; the whole figure and a generous field of sky remain visible.
[Shot 3 / 00:02.770–00:04.587 / beats 18–end] CLEAN FINISH. She lands facing camera in a relaxed final pose: weight on one foot, one hand lightly lifted near her cheek, the other resting the flying skirt, chest rising once with a small breath. At 00:03.231 (beat 19) the last beat bump pushes in to 105%; at 00:03.693 (beat 20) a 2-frame stall holds her smile. From 00:04.082 her body settles and the edit becomes still; hold the clean final frame through 00:04.587 with only natural breathing and one tiny blink.
CAMERA: eye-level 35 mm, slow final push-in that stops at 00:04.082; no shake after the music ends.

CLEAN FRAME: No subtitles, captions, lyrics, titles, logos, watermarks, UI, handles, readable or pseudo text anywhere. No end card. Keep the picture edge-to-edge full-frame.

overall_soundscape: No separately added ambience, foley, wind, footsteps, crowd or voice. All audible sound comes only from <Audio 1>; the natural meadow is a silent visual environment. Never replace or bury the supplied song.

non_diegetic_music: <Audio 1> is the complete new 130 BPM Mandarin summer-pop song, unchanged from first frame to last: clear young female lead vocal, crisp plucked synth, warm electric piano, tight kick-and-clap groove with bouncy stop-start gaps, bright chorus lift, clean final resolve. Treat it as the audience-only soundtrack and the edit's master clock.
```