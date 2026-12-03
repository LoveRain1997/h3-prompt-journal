# 水晶洞窟蓝白幻想少女｜三段时尚写真 MV · H3 完整提示词

> 三段独立生成 · 9:16 竖屏 · 总时长 44.664 秒（14.719 + 14.945 + 15.000）· 后期按序拼接
>
> 参考图：[`picture-1-crystal-cave-blue-white-fantasy-girl.png`](./picture-1-crystal-cave-blue-white-fantasy-girl.png)（同一张图上传两次，分任 `<Picture 1>` / `<Picture 2>`）
>
> 音频：SEG01 / SEG02 使用 `12月2日.mp3` 的两段原始切片；SEG03 **无音频参考，不引用 `<Audio 1>`，不虚构 BPM 与音乐切点**。

---

## 0. 项目结构

| SEG | 原曲区间 | 时长 | 视觉结构 | 音频 |
|---|---|---|---|---|
| 01 | 00:00.000–00:14.719 | 14.719s | 五组回眸时尚写真（Pose 01–05），硬切落在乐句点 | `<Audio 1>` = `12月2日.mp3` 00:00.000–00:14.719 |
| 02 | 00:14.719–00:29.664 | 14.945s | 完整流光微距开场 + 四组时尚写真（Pose 06–10） | `<Audio 1>` = `12月2日.mp3` 00:14.719–00:29.664 |
| 03 | — | 15.000s | 十组时尚动作写真（Shot 01–10 + 终章定格） | 无；时间码仅为剪辑节奏 |

三段**各自独立生成**，各自从 local 0 开始计时；不要求模型跨段续接动作，不把十组 Pose 拆成十段音频，也不重新切割原始音频边界。

---

## 1. 参考图分权（一张图，两种职务）

本案例只提供一张图，但三段提示词沿用「双图分权」写法：**把同一张图上传两次**。

| 参考 | 职务 | 控制 | 不控制 |
|---|---|---|---|
| `<Picture 1>` | 身份 + 环境权威 | 面部身份、五官比例、金色短发与蓝色花朵发饰及淡蓝飘带、开场回眸状态、水晶洞窟背景、暖琥珀水晶光、原有曝光与色彩关系 | 机位、构图、姿势切换、微距焦点路径 |
| `<Picture 2>` | 全身外观权威 | 全身比例、体型轮廓、浅蓝/米白挂脖上衣与腰侧环绕飘带及圆形腰饰、浅色牛仔短裤、赤脚、完整身体轮廓与衣料结构 | 背景重设计、脸部重新绘制、动作编排 |

图中原始事实（必须原样保留）：金发少女；发侧有蓝色花朵与淡蓝长飘带；浅蓝与米白拼色挂脖上衣、露腰、腰间圆形饰件与长垂飘带；浅色短裤；赤脚；身后是粗糙岩壁与地面、左右两侧暖琥珀色发光水晶簇、右后方木箱与提灯、纵深暗色洞道；整体为暖琥珀洞窟光与冷蓝白服装的对比。**不新增鞋、袜、首饰、道具、家具、人物；不把水晶做成特效光源或粒子。**

三段通用参考纪律：

- 两张图必须始终表现同一个人；不得换脸、换发色、换装、换发饰、换鞋袜状态（原图赤脚）。
- 摄影机可以改变物理位置、距离、高度、朝向和景别，但不等于重建环境。
- 只使用图中已有的岩壁、地面与可见空间完成站立、下沉、侧坐、单膝支撑等动作；没有椅子、床、镜子或额外平台。
- 衣料动态只能来自图中原本存在的飘带与宽松衣料；不创造新服装开口，不使布料透明，不改变覆盖面积。
- 第一段仅以图片 + 音频作为 H3 输入：此前用于分析机位的回眸参考视频**不写入参考声明，也不迁移其中人物动作**。

---

## 2. 共用视觉与运镜纪律

- 写真段（SEG01 / SEG02）：**一镜一姿势**，姿势在切点已经稳定；身体与腿保持摄影造型，只保留眼神、微点头、指尖微动和自然呼吸。姿势切换必须改变身体朝向、肩线方向、头部角度、手臂位置、腿部支撑与真实机位，不能只换表情。
- 动作段（SEG03）：每组是真实、连贯、可执行的身体动作，有启动、传导、视觉峰值、制动与收势；镜头捕捉动作峰值，而不是对着局部随机推近。
- 运镜写物理事实：机位在场景中的实际位置、移动方向、路径、高度、与人物距离、焦点变化；**不用角度数值标签**，不用数字变焦冒充物理微距，不用广角扭曲脸、腰、胯、腿的比例。
- 每段内部自带全部禁止规则，不依赖前段记忆：无新增人物/道具/字幕/文字/水印；无动漫化、漫画特效、图形光带；无换装、无裸露、无服装 malfunction、无身体变形或多余肢体。
- 音频段严格使用对应切片一次，原速原调，不重启、不循环、不拉伸、不静音、不提前淡出；歌词只作时间参考，不逐字哑剧、不做口型。

---

# SEGMENT 01｜五组回眸时尚写真

**原曲区间：** 00:00.000–00:14.719 · **时长：** 14.719s · **BPM：** 169
**结构：** 后侧越肩 → 侧脸肩颈 → 正面四分之三 → 全身斜线 → 背身回望终章

### H3 Prompt

```text
For the target video, at 0.00 seconds into the target video, <Picture 1>, <Picture 2>, and <Audio 1> are fully referenced.

subject_definitions:

<Subject 1> is the same single adult female performer shown in <Picture 1> and <Picture 2>.

<Picture 1> defines her facial identity, facial proportions, eyes, blonde hairstyle with the blue flower hair accessory and pale blue ribbon, opening over-the-shoulder appearance, original crystal-cave environment, warm amber crystal light and original visual style.

<Picture 2> defines her full-body appearance, body proportions, the light blue and ivory halter outfit, the draped side sash with its circular ornament, the light shorts, bare feet and complete silhouette.

Both pictures show the exact same person.

Preserve her identity, face, hairstyle, hair accessory, costume, sash, bare feet and body proportions consistently.

integrated_multimodal_description:

Create an exact 14.719-second vertical 9:16 photorealistic fashion-editorial portrait video.

This segment contains five distinct fashion-photo compositions.

The central photographic theme is the over-the-shoulder portrait and its variations.

The five poses are separate editorial compositions, not a continuous dance or an imported action routine.

Each new pose is already settled at its shot opening. The body and legs maintain a stable photographic shape; only subtle eye movement, head inclination, small finger adjustments and natural breathing provide micro-activity.

The camera changes its physical position and framing to reveal each pose.

The original over-the-shoulder composition in <Picture 1> is the visual starting point.

PICTURE AUTHORITY:

<Picture 1> controls facial identity, the opening portrait, the crystal-cave environment, the warm amber crystal illumination, the existing rough cave floor and walls, the exposure and the original color relationship between the warm cave and the cool blue-white outfit.

<Picture 2> controls the full-body silhouette, body proportions, the original halter outfit, sash, shorts and bare feet.

The background is inherited from <Picture 1>. <Picture 2> must not replace or redesign the original environment.

The same cave space is preserved throughout; changing camera position never creates a new location.

No additional reference video is used in this generation. The earlier over-the-shoulder motion sample is not referenced and its actions are not transferred.

CAMERA LANGUAGE:

Use professional fashion-film photography built around the rear three-quarter view, the shoulder line, the side profile and the returning gaze.

The camera has a physically believable position in every shot.

Use:
- Rear-side camera placement.
- Eye-level side-profile photography.
- Short lateral slider movement.
- Shallow physical camera arcs around the outer shoulder.
- Close facial portraits.
- Full-body fashion compositions.
- Deliberate hard cuts between settled poses.

Camera movement is restrained and purposeful. It reveals the face, shoulder, body silhouette and pose geometry.

Do not turn the segment into a dance routine.

--------------------------------------------------
POSE 01 — REAR THREE-QUARTER OVER-THE-SHOULDER
00:00.000–00:03.003
--------------------------------------------------

Open directly from the recognizable over-the-shoulder appearance of <Picture 1>.

Her body is oriented away from the camera in a rear three-quarter position.

Her face is already visible over the near shoulder, with the blue flower hair accessory and pale blue ribbon reading naturally against the warm cave light.

The head, shoulders and body form a clear diagonal photographic silhouette.

Her eyes begin slightly away from the lens, then settle into direct eye contact.

The camera is physically placed behind and to one side of her, approximately at upper-torso height.

Start with a medium portrait composition.

Perform a short, smooth lateral arc around the outside of the near shoulder. The movement gradually reveals more of her cheek and eye without changing her body pose.

At the 00:00.163 musical accent, let the opening gaze become the first clear photographic highlight.

Keep the torso and legs settled. Only the eyes and a tiny head-angle adjustment remain active.

Cut at 00:03.003.

--------------------------------------------------
POSE 02 — SIDE PROFILE / SHOULDER AND NECK PORTRAIT
00:03.003–00:05.843
--------------------------------------------------

Hard cut to a side-profile fashion portrait.

The body is now arranged in a clean side-facing three-quarter silhouette.

The near shoulder is slightly closer to the lens. The chin is gently lowered, allowing the natural cheekbone and jawline to become readable.

One hand rests naturally near the waist over the existing sash. The opposite arm remains relaxed along the body's existing silhouette.

The gaze initially falls just beyond the camera, then returns toward the lens without a large head turn.

The camera is physically positioned beside the front-side of her face at natural eye height.

Make a short parallel lateral slide along the cheek and shoulder line.

Keep both the near eye and facial contour readable. Use natural portrait perspective and shallow optical depth of field.

The pose remains stable while a tiny head inclination and natural blink provide life.

Cut at 00:05.843.

--------------------------------------------------
POSE 03 — FRONT THREE-QUARTER BEAUTY PORTRAIT
00:05.843–00:08.684
--------------------------------------------------

Hard cut to a front three-quarter pose.

Her shoulders are turned slightly away from square frontal alignment, while the face returns toward the camera.

One hand lightly frames the side of her head near the existing hairline and flower accessory. The other arm stays relaxed near the waist.

The head inclines subtly toward the raised hand, forming an elegant opposing line between the head and shoulders.

The eyes first follow a point just outside the frame, then return directly to the lens.

The camera is placed near eye level in front of her, slightly offset from the central axis.

Make a very short physical arc from the side-front toward a more frontal portrait.

The focus transfers briefly from the fingertips to the eyes.

Keep the face natural and recognizable. The hand remains beside the face without covering the eye or distorting the cheek.

Cut at 00:08.684.

--------------------------------------------------
POSE 04 — FULL-BODY DIAGONAL FASHION POSE
00:08.684–00:11.524
--------------------------------------------------

Hard cut to a full-body fashion composition.

Use <Picture 2> as the complete body and outfit reference.

Her supporting bare foot carries the body weight.

The other bare foot crosses lightly in front, with its toe extended naturally along a diagonal line over the existing cave floor.

The hip and shoulder lines form opposing diagonals, creating a graceful asymmetrical silhouette.

One hand rests naturally at the waist. The opposite arm forms a relaxed elongated line beside or slightly away from the body. The existing sash tails follow the pose with natural inertia.

Her chin is gently lifted. She first looks just beyond the lens, then returns her gaze to the camera.

The camera is positioned several steps in front of the subject at a natural eye-level height.

Begin with a complete head-to-foot composition.

Move laterally in a short, smooth slider path, allowing natural parallax of the cave crystals and rough wall to reveal the full-body silhouette.

The camera remains far enough away to preserve natural body proportions and show both bare feet clearly.

Do not crop the pose into a close portrait.

Cut at 00:11.524.

--------------------------------------------------
POSE 05 — SIGNATURE REAR THREE-QUARTER GLANCE
00:11.524–00:14.719
--------------------------------------------------

Hard cut to the final rear three-quarter fashion composition.

Her body is turned away from the camera.

The near shoulder forms a foreground edge, while the face is clearly visible over that shoulder.

One hand rests naturally near the waist over the sash. The other remains relaxed and close to the body.

Her head is slightly inclined away from the lens.

Her eyes return toward the camera first, followed by a very small head adjustment.

The camera is physically positioned behind and slightly to one side of her, at a natural shoulder-to-eye-level height.

Perform a slow lateral slide toward the outside of her shoulder, revealing the final eye line and facial contour.

At 00:14.364, the final phrase accent arrives.

Let the eyes meet the camera clearly.

Hold the completed portrait with natural breathing and subtle residual movement of the hair ribbon.

End exactly at 14.719 seconds.

--------------------------------------------------
FASHION PORTRAIT PERFORMANCE RULES
--------------------------------------------------

Five distinct settled photographic poses.

The difference between poses must be visible in:
- Body orientation.
- Shoulder direction.
- Head angle.
- Arm placement.
- Leg support.
- Camera position.

Do not merely change the facial expression while retaining the same body silhouette.

Between hard cuts, keep the pose stable.

Allow subtle eye movement, natural blinking, tiny fingertip adjustments and quiet breathing.

Do not morph one pose continuously into another.

Do not use dance choreography, repeated spins, dramatic hair-whips or exaggerated hand gestures.

--------------------------------------------------
VISUAL CONSISTENCY
--------------------------------------------------

<Picture 1> and <Picture 2> define the same performer.

Preserve the exact facial identity, blonde hairstyle, blue flower accessory, pale blue ribbon, original halter outfit, sash, shorts, bare feet and body proportions.

Respect the original crystal-cave background, warm amber crystals, rough floor, wooden chest, lantern and visual appearance of <Picture 1>.

The camera may change physical position and framing while maintaining the same location.

Do not create a replacement background.

Do not add furniture, props, accessories, shoes, socks, additional people or unrelated objects.

Do not recolor the outfit or alter its material appearance.

Do not turn the crystals into graphic light ribbons, particles or a new colored lighting rig.

Keep the result photorealistic and consistent with the original references.

AUDIO 1 — EXACT SEGMENT AUTHORITY:

Use <Audio 1> as the sole soundtrack and timing authority.

Source: 12月2日.mp3
Original interval: 00:00.000–00:14.719
Exact duration: 14.719 seconds.

BPM: 169.
Beat: 0.355 seconds.
Bar: 1.4201 seconds.
Phrase: 2.8402 seconds.
First downbeat: 0.163 seconds.

Local phrase accents:
0.163s
3.003s
5.843s
8.684s
11.524s
14.364s

Lyric events:
0.250–2.458s — 石珀到底差几颗
3.666–6.083s — 我陪你把璃月跑遍
7.333–9.750s — 你说地图标得很准
11.166–13.375s — 怎么又绕回山门

The five pose changes are organized around the five major phrase entrances at 0.163, 3.003, 5.843, 8.684 and 11.524 seconds.

The final 14.364-second accent is the closing eye-contact highlight.

The lyrics are timing references only. Do not translate them into literal gestures or lip-sync.

overall_soundscape:

Use the supplied <Audio 1> as the complete soundtrack. No added dialogue, narration, ambient sounds or sound effects.

non_diegetic_music:

Use this exact 14.719-second <Audio 1> slice once, unchanged, at its original speed and pitch. Preserve the original vocals and instrumentation. Do not restart, loop, stretch, retime, remix, replace, insert silence or fade before the final source sample. End exactly at 14.719 seconds.
```

---

# SEGMENT 02｜流光微距开场 × 四组时尚写真

**原曲区间：** 00:14.719–00:29.664 · **时长：** 14.945s · **BPM：** 169
**结构：** 眼→眨眼→颧骨→鼻尖→唇的完整流光微距（Pose 06），后接四组独立写真（Pose 07–10）

### H3 Prompt

```text
For the target video, at 0.00 seconds into the target video, <Picture 1>, <Picture 2>, and <Audio 1> are fully referenced.

subject_definitions:

<Subject 1> is the exact same single adult female performer shown in <Picture 1> and <Picture 2>.

<Picture 1> is the sole authority for her facial identity, facial proportions, eyes, nose, lips, blonde hair, blue flower hair accessory, original crystal-cave environment, warm amber crystal light and original color palette.

<Picture 2> defines her full-body appearance, outfit, draped sash, shorts, bare feet, body proportions and complete silhouette.

Both pictures show exactly the same performer.

Preserve the same facial identity and appearance throughout the segment.

integrated_multimodal_description:

Create an exact 14.945-second vertical 9:16 photorealistic luxury fashion-editorial video.

This segment consists of five distinct photographic setups.

POSE 06 is an uninterrupted luminous macro beauty introduction.

POSES 07–10 are four different fashion-editorial compositions.

The overall mood is intimate, refined, visually vivid and naturally photorealistic.

Each new pose has a different body silhouette and a new physical camera position.

The subject is photographed as a fashion portrait model, not as a dancer.

--------------------------------------------------
POSE 06 — LUMINOUS MACRO BEAUTY INTRODUCTION
00:00.000–00:05.326
--------------------------------------------------

FIRST FRAME:

Begin already extremely close to one of her eyes.

The eye, iris, eyelashes, eyelid edge and surrounding facial plane dominate the frame.

No establishing shot and no full-body opening.

Use a genuine physical macro-capable camera position and precise optical focus travel.

Keep the selected facial detail sharply resolved while surrounding facial planes fall into natural optical softness.

Preserve the exact eye shape, iris appearance, facial proportions, eyelid structure and natural skin texture from <Picture 1>.

MACRO VISUAL PROGRESSION:

00:00.000–00:01.065 — EYE MACRO.

The iris and eyelashes are sharply resolved.

A delicate reflected highlight moves across the eye surface.

The camera makes a very small physical macro drift, keeping the eye as the main visual anchor.

00:01.065–00:02.485 — NATURAL BLINK / FOCUS RELEASE.

She completes one gentle natural blink.

The eyelashes close and reopen with believable timing.

The focus begins to travel from the eye toward the outer eye and cheek plane.

The camera remains extremely close.

00:02.485–00:03.906 — CHEEKBONE MACRO.

At the phrase accent, let the focus travel across the cheekbone.

The optical highlight follows the real facial contour.

Preserve natural skin texture, fine details and realistic surface reflections.

The head remains nearly still.

00:03.906–00:04.616 — NOSE BRIDGE TO NOSE TIP.

Continue the optical focus path along the nose bridge and toward the nose tip.

Maintain the natural shape and perspective of the nose.

The reflection moves with the actual facial contour.

00:04.616–00:05.326 — LIP MACRO.

The focus continues from the nose tip toward the upper lip and natural lip line.

The lips become the dominant facial detail.

Preserve the original lip shape and natural texture.

A delicate moving highlight follows the natural lip surface.

Her lips remain relaxed.

At 00:05.326, hard cut out of the macro sequence into the next settled fashion pose.

--------------------------------------------------
PALETTE-MATCHED FLOWING REFLECTIONS
--------------------------------------------------

The luminous effect must be designed entirely from the actual colors of <Picture 1>.

<Picture 1> is the only color authority: the warm amber crystal glow, the dark cave shadows, the skin tone relationship and the pale blue-white costume tones already visible in the image.

Use its existing main colors, secondary colors, shadow tones, skin-tone relationship and highlight colors.

The flowing reflection is a refined optical beauty effect, not a new lighting environment.

A narrow reflected highlight travels from the eye to the cheekbone, follows the nose bridge and reaches the lips.

Its color subtly changes according to the colors already present in <Picture 1>, shifting between the existing warm cave amber and the existing cool blue-white costume tones without becoming a new palette.

The reflected light is luminous and fluid, with smooth optical transitions and delicate surface highlights.

It should feel like a luxury beauty advertisement photographed through a close macro lens.

Preserve realistic skin texture, natural facial proportions and the original environmental color relationships.

Keep the background and ambient exposure consistent with <Picture 1>.

No generic rainbow colors, no preset neon colors, no independent colored light sources, no artificial glowing particles and no graphic light ribbons.

Do not impose an unrelated color palette on the face.

Do not recolor the background, skin or clothing.

--------------------------------------------------
POSE 07 — INTIMATE THREE-QUARTER FACE PORTRAIT
00:05.326–00:08.166
--------------------------------------------------

Hard cut from the macro sequence to an intimate three-quarter face portrait.

The camera is physically positioned near eye height, slightly to the front-side of the performer.

Her head is angled slightly away from the lens.

One hand gently frames the side of her face near the temple, with relaxed fingers.

The other arm remains naturally close to the body.

Her eyes initially look just past the camera.

She slowly returns her gaze to the lens.

Her head makes a very small inclination toward the hand, creating a clear diagonal between the cheek and shoulder line.

The camera makes a short lateral slide from the side-front toward the frontal three-quarter position.

Keep the face dominant in frame.

The light reflections remain subtle and fully consistent with the original color palette.

Her expression is composed and quietly confident.

Cut at 00:08.166.

--------------------------------------------------
POSE 08 — FULL-BODY FASHION EDITORIAL
00:08.166–00:11.006
--------------------------------------------------

Hard cut to a full-body fashion composition.

Use <Picture 2> as the complete body and outfit reference.

The performer is now posed in a graceful three-quarter front orientation.

One bare foot carries the body weight.

The opposite bare foot crosses lightly in front, with its toe extending naturally along a diagonal over the existing cave floor.

Her hips and shoulders form opposing diagonal lines.

One hand rests near the waist over the original sash.

The opposite arm extends upward beside the head in a soft, relaxed curve. The wrist and fingers remain natural.

Her head turns slightly toward the raised arm, then her gaze returns to the camera.

The camera is physically positioned in front of her at a natural eye-level height and far enough away to show the complete body, both bare feet and the original floor.

Make a short, controlled lateral slider move.

Keep the body proportions natural.

The camera arrives at the final framing as the full pose settles.

This is a composed fashion photograph brought to life by subtle eye and finger movement.

Cut at 00:11.006.

--------------------------------------------------
POSE 09 — REAR THREE-QUARTER SHOULDER PORTRAIT
00:11.006–00:13.846
--------------------------------------------------

Hard cut to a rear three-quarter portrait.

The performer's body is turned away from the camera.

The near shoulder forms a clear foreground edge.

Her face returns over that shoulder.

One hand remains relaxed near the waist, while the other is positioned naturally along the side of the body.

The head is slightly inclined away from the lens.

Her eyes return toward the camera first.

The camera is physically positioned behind and slightly to one side of the shoulder, around natural eye-to-shoulder height.

Move laterally around the outside of the shoulder for a short distance.

Reveal the eyes and cheek contour through natural perspective.

Allow the hair and its existing ribbon to rest naturally along the shoulder.

Keep this pose settled and elegant.

Do not turn it into a hair-whip or dance movement.

Cut at 00:13.846.

--------------------------------------------------
POSE 10 — FINAL CLOSE BEAUTY PORTRAIT
00:13.846–00:14.945
--------------------------------------------------

Hard cut to the final intimate frontal three-quarter portrait.

The camera is physically close to the face at natural eye level.

Her head and face dominate the composition.

One hand lightly frames the lower side of the jaw, with relaxed fingers beside the cheek.

The other hand stays outside the dominant portrait area.

Her gaze initially sits just below the lens, then rises to meet it.

A small natural blink and a subtle change in facial expression provide the final photographic highlight.

The face remains sharp.

The final reflected highlight is a very restrained continuation of the original palette-matched luminous effect.

The camera makes a tiny physical approach and then stabilizes.

End on direct eye contact and a naturally composed expression.

End exactly at 14.945 seconds.

--------------------------------------------------
FIVE-POSE PHOTO EDITORIAL SYSTEM
--------------------------------------------------

This segment contains five distinct pose stations:

POSE 06 — Eye-to-lip macro beauty sequence.
POSE 07 — Intimate three-quarter face portrait.
POSE 08 — Full-body diagonal fashion pose.
POSE 09 — Rear three-quarter shoulder portrait.
POSE 10 — Final frontal face portrait.

Each new pose must have a visibly different silhouette and photographic composition.

Do not reuse the same hand-near-cheek pose repeatedly.

Do not change only the facial expression while keeping the whole body in the same position.

The torso and legs remain settled during each editorial pose.

Only natural breathing, eye movement, tiny head adjustments, subtle finger movements and realistic hair response remain active.

Every cut starts with a clearly established pose.

No continuous body morphing between poses.

The physical camera position must change according to the new pose and its visual meaning.

The face macro sequence is achieved through actual close optical photography, not digital enlargement.

--------------------------------------------------
VISUAL IDENTITY AND ENVIRONMENT CONSISTENCY
--------------------------------------------------

<Picture 1> and <Picture 2> remain the only visual authorities.

Preserve the same performer's:
- Facial identity and proportions.
- Eyes, nose, lips and natural skin texture.
- Blonde hairstyle, blue flower accessory and pale blue ribbon.
- Original halter outfit, draped sash and shorts.
- Body proportions and apparent height.
- Bare feet and full-body silhouette.

Respect the original crystal-cave background, warm amber crystals, rough floor, wooden chest, lantern and visual world of <Picture 1>.

The environment remains the same throughout the segment.

The moving facial reflections must derive from the actual color palette of <Picture 1>.

Changing the camera position does not mean creating a new location.

Do not add props, furniture, beds, chairs, mirrors, jewelry, shoes, socks, accessories or additional people.

Do not change the outfit color, garment construction, background exposure or original environmental palette.

Keep the output photorealistic.

No anime, no comic-style effects, no decorative graphic effects, no subtitles, no typography and no watermarks.

AUDIO 1 — EXACT SEGMENT AUTHORITY:

Use <Audio 1> as the sole soundtrack and timing authority.

Source: 12月2日.mp3
Original interval: 00:14.719–00:29.664
Exact duration: 14.945 seconds.

BPM: 169.
Beat duration: 0.355 seconds.
Bar duration: 1.4201 seconds.
Phrase duration: 2.8402 seconds.

Local phrase accents:
2.485s
5.326s
8.166s
11.006s
13.846s

Local downbeats:
1.065s
3.906s
6.746s
9.586s
12.426s

Lyric events:
0.072–2.239s — 其实我也不算笨
3.697–5.906s — 偏偏矿点太会藏
7.364–9.989s — 你说最后只差一颗
10.947–13.406s — 这话我都听了三轮

The macro focus journey uses the instrumental and early vocal timing naturally.

The four remaining pose changes occur at:
5.326s
8.166s
11.006s
13.846s

The lyrics are used as musical timing references only.

Do not convert lyric content into literal gestures or props.

No unnecessary lip-sync.

overall_soundscape:

Use the supplied <Audio 1> as the complete soundtrack. No additional voice, dialogue, narration, ambience or artificial sound effects.

non_diegetic_music:

Use this exact 14.945-second <Audio 1> slice once, unchanged, at its original speed and pitch. Preserve the original vocal and instrumental arrangement. Do not restart, loop, stretch, retime, remix, replace, insert silence or fade before the final source sample. End exactly at 14.945 seconds.
```

---

# SEGMENT 03｜十组时尚福利动作写真 × 动态摄影

**时长：** 15.000s · **不使用 `<Audio 1>`** · **不虚构 BPM、拍点、歌词或音乐同步**
**结构：** 腿部与腰胯动作 → 交叉步 / 侧坐 / 低位跪姿 → 拢发回升与站立腿线终章

### H3 Prompt

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> and <Picture 2> are fully referenced.

subject_definitions:

<Subject 1> is the same adult female performer shown in <Picture 1> and <Picture 2>.

<Picture 1> is the primary authority for her exact facial identity, blonde hairstyle with the blue flower hair accessory and pale blue ribbon, skin tone, original crystal-cave environment, rough cave floor, warm amber crystals, wooden chest, lantern, lighting, exposure and color palette.

<Picture 2> defines her full-body proportions, natural silhouette, light blue and ivory halter outfit, draped sash with circular ornament, light shorts, bare feet and garment construction.

Both references depict exactly the same person.

PICTURE AUTHORITY AND CONTINUITY:

Preserve the exact same adult woman throughout the entire video.

Keep her face, facial structure, blonde hairstyle, blue flower accessory, pale blue ribbon, body proportions, skin appearance, halter outfit, sash, shorts, bare feet and any accessories already visible in the pictures consistent.

Preserve the original crystal-cave background and the existing physical environment of <Picture 1>.

The camera may move around the performer and change its physical viewing position, but the original environment remains unchanged.

Only the existing cave floor and already-visible rock surfaces may be used for standing, lowering, side-seated and kneeling poses.

Do not add furniture, chairs, cushions, mirrors, props, decorations, people, shoes, socks, new jewelry or new clothing.

Do not change the outfit, garment construction, garment color or original coverage.

Do not turn the amber crystals into graphic light effects or new light sources.

MASTER CONCEPT:

Create an exact 15-second vertical 9:16 premium live-action high-fashion editorial film.

This is the third chapter of an ongoing fashion-photo series.

The visual language is a sensual fashion-action photoshoot: ten distinct editorial action moments, strong body lines, elegant leg extensions, asymmetric waist and hip silhouettes, low-level fashion compositions, rear three-quarter poses and intimate portrait inserts.

This is not a dance routine.

It is not a static slideshow of ten unrelated poses.

Each pose is produced through a believable physical action with a clear initiation, movement path, visual peak and natural recovery.

The subject performs with confidence, composure and deliberate fashion attitude.

The visual sensuality is expressed through silhouette, posture, movement, body-line contrast, gaze and camera composition.

Keep the clothing fully worn and unchanged.

The existing sash and loose fabric may move only through real body motion and gravity.

==================================================
10-MOMENT FASHION ACTION EDITORIAL
==================================================

00:00.000–00:01.400 — SHOT 01 / DIAGONAL LEG-LINE OPENING

Open on a medium-full three-quarter fashion composition.

The subject is already standing in a relaxed but asymmetrical stance on the cave floor.

Her weight settles onto one supporting bare foot.

The opposite bare foot travels across the floor in a controlled cross-step, then extends diagonally with the toe pointed naturally.

The knee lengthens without locking.

The pelvis adjusts over the supporting foot while the shoulders remain relaxed, creating a long diagonal through the body.

One hand rests naturally near the waist over the sash; the other arm creates a restrained outward line.

The camera begins near the lower-leg level, tracking laterally beside the extended foot, then rises slightly to reveal the complete body silhouette.

The camera arrives at the visual peak of the pointed-leg extension.

Hold the completed fashion line briefly.

Hard cut.

00:01.400–00:02.800 — SHOT 02 / SIDE-SINK WAIST AND HIP LINE

Cut to a side three-quarter medium-full composition.

The subject transfers weight into the nearer leg.

The opposite knee bends softly as the pelvis travels sideways and slightly downward.

The ribcage counterbalances in the opposite direction, creating a defined waist-to-hip S-line.

The upper body remains elongated.

One hand travels naturally along the side of the waist and settles at the existing garment's natural waist area.

The other arm extends softly behind the body's line.

The movement is a controlled side-sink, not an exaggerated pelvic thrust.

The camera is positioned beside the subject around hip-to-waist height.

Track a short lateral path in the same direction as the body's weight transfer.

The shot should clearly reveal the relationship between the waist, hip, supporting leg and shoulder line.

Brake at the lowest completed position.

Hard cut.

00:02.800–00:04.200 — SHOT 03 / LOW SIDE LUNGE AND LEG EXTENSION

Cut to a low side three-quarter full-body composition.

The subject bends the supporting knee and lowers into a controlled side lunge on the existing cave floor.

The opposite leg extends outward along the floor with a natural pointed bare foot.

The pelvis lowers over the supporting side.

The torso inclines slightly in the opposite direction to maintain balance.

One hand briefly rests on the upper thigh for physical support.

The other arm extends along a clean diagonal, keeping the shoulder line open.

The action must show the complete mechanical sequence:

support foot stabilizes → knee bends → pelvis lowers → opposite leg extends → torso counterbalances → pose settles.

The camera tracks close to the extended-leg direction, then makes a short upward reveal toward the waist and face.

Keep the complete leg extension readable before tightening the framing.

Do not distort the leg with an extreme wide-angle perspective.

Hard cut.

00:04.200–00:05.600 — SHOT 04 / FORWARD FOLD AND SPINAL RISE

Cut to a side-front medium composition.

The subject begins from a stable standing position.

She inclines the upper body forward through a controlled hip hinge.

The knees remain softly bent.

Her hands travel naturally toward the upper thighs, following the movement without pulling or changing the clothing.

She then rises through a clear sequential recovery:

pelvis returns over the supporting feet → lower spine unfolds → ribcage lifts → shoulders settle → head arrives last.

The hair and its pale blue ribbon follow the head with a slight natural delay.

The camera begins around waist height and performs one smooth tilt upward, following the unfolding body line.

At the final upright position, her gaze turns toward the lens.

The action must be one continuous, physically supported movement.

No teleporting between the folded and upright poses.

Hard cut on the completed rise.

00:05.600–00:07.000 — SHOT 05 / REAR THREE-QUARTER HIP LINE AND LOOK-BACK

Cut to a rear three-quarter full-body composition.

The subject shifts her weight onto one leg.

The other bare foot rests lightly behind, creating a long offset leg line.

Her torso turns away from the camera while the pelvis remains naturally balanced.

The shoulder line follows with a small delay.

Her head turns back over the shoulder after the torso settles.

The eyes meet the camera last.

One hand rests naturally near the side waist over the sash, while the opposite arm remains relaxed.

The camera is physically placed behind and slightly to one side, around lower-chest height.

Make a short lateral arc around the outer shoulder, revealing the rear body silhouette and the returning face.

The face must remain clearly readable.

Hair and ribbon movement follows the head turn with realistic inertia.

Cut immediately after the gaze reaches the lens.

00:07.000–00:08.400 — SHOT 06 / CROSS-STEP AND SHOULDER COUNTER-TWIST

Cut to a medium-full front-side composition.

The subject releases the rear-facing pose through a clean cross-step.

One bare foot crosses in front of the supporting leg.

Weight transfers through the planted foot.

The pelvis rotates first, followed by the ribcage and shoulders.

The head follows last, creating a subtle delayed shoulder counter-twist.

One arm sweeps across the upper body and opens outward.

The other hand finishes beside the waist.

The crossed legs and opposing shoulder direction create a new asymmetrical silhouette.

The camera tracks laterally in the same direction as the cross-step, then makes a brief side-front arc as the torso opens.

The action ends in a stable three-quarter fashion pose.

Do not turn this into a full spin.

Hard cut.

00:08.400–00:09.800 — SHOT 07 / SIDE-SEATED DIAGONAL EDITORIAL

Cut to a wider side composition using only the existing cave floor or an already-visible rock surface.

The subject lowers into a controlled side-seated fashion pose.

One hand supports the descent briefly.

The pelvis settles onto the existing surface.

One leg extends diagonally with the toe naturally pointed.

The other leg remains bent and positioned comfortably to support the seated silhouette.

The torso turns slightly away from the camera.

One arm supports the body behind while the opposite hand rests naturally near the raised knee.

The head turns back toward the lens.

The camera lowers with the descent and settles at a readable side-front height.

The complete leg-and-torso diagonal must remain visible.

This is a deliberate editorial composition, not a casual sitting posture.

No chair, bench or cushion appears.

Hard cut.

00:09.800–00:11.200 — SHOT 08 / LOW KNEELING SHOULDER LINE

Cut to a low but readable three-quarter medium-full composition.

The subject transitions from the seated position into a compact kneeling fashion pose on the cave floor.

The supporting hand releases.

One knee receives the weight.

The pelvis shifts naturally over the supporting leg.

The torso rises and rotates slightly to one side.

The opposite leg forms a clean supporting line, with the bare foot positioned naturally.

One arm creates a soft diagonal beside the head.

The other hand rests lightly near the thigh.

The shoulders remain asymmetrical.

The camera makes a short lateral move at approximately torso height, showing the transition from the low pose into the completed kneeling silhouette.

Keep the face visible.

Do not use an extreme floor-level upward view.

Hard cut.

00:11.200–00:12.800 — SHOT 09 / HAIR FRAME, NECK LINE AND CLOSE PORTRAIT

Cut to an intimate side-front close-medium composition.

The subject rises from the kneeling pose into a higher torso position.

One hand travels through the existing blonde hair near the side of the head, close to the blue flower accessory.

The fingers gently gather a small section and release it naturally.

The neck lengthens as the chin turns slightly away from the lens.

The eyes remain off-camera for a brief instant, then return toward the lens.

The camera performs a short arc from the side of the face toward a three-quarter frontal portrait.

Begin with the hand and hair in focus, then transfer focus to the eyes.

The face remains recognizable and natural.

The gesture is elegant and controlled, not an exaggerated hair-whip.

Hard cut on eye contact.

00:12.800–00:14.000 — SHOT 10 / FINAL LEG EXTENSION AND BODY-LINE REVEAL

Cut to a lower three-quarter medium-full composition.

The subject returns to standing through a natural weight transfer.

One bare foot plants firmly.

The other leg extends diagonally with a pointed toe.

The pelvis and shoulders rotate in opposing directions.

The torso lengthens and the head turns toward the lens.

One hand rests naturally near the waist while the opposite arm opens outward to complete the silhouette.

The camera starts close to the extended-leg line and rises in a smooth diagonal movement, revealing the waist, shoulders and face.

The final framing shows the complete body line clearly.

The camera stops as the pose reaches its strongest shape.

00:14.000–00:15.000 — FINAL EDITORIAL HERO FRAME

The subject makes one small final weight adjustment.

The supporting foot remains grounded.

The extended leg stays long and relaxed.

The shoulders settle into an asymmetrical fashion line.

Her head turns slightly toward the camera and the eyes meet the lens.

Hair, pale blue ribbon and the existing sash finish their natural movement.

Hold a composed, confident full-body three-quarter fashion portrait.

The camera is fully locked for the final moment.

End exactly at 15.000 seconds.

==================================================
CAMERA AND EDITING GRAMMAR
==================================================

The camera responds to the body's actual movement.

Use:

- Low lateral tracking beside an extended leg.
- Hip-level side tracking during the side-sink.
- A short upward reveal from leg line to upper body.
- Controlled camera descent with a lunge or seated transition.
- Rear three-quarter shoulder arcs during look-back.
- Side-front tracking with cross-steps.
- Short tilt-up during spinal recovery.
- Rack focus from hands and hair to the eyes.
- Decisive editorial cuts between completed poses.

Use close, medium, medium-full and full-body framing with clear purpose.

A full-body movement must remain readable before any close-up insert.

The camera may move at the same time as the body when the movement motivates it.

The camera must stop when the pose reaches its visual peak.

No aimless orbit around a stationary subject.

No repeated generic push-ins.

No digital zoom pretending to be physical macro photography.

No wide-angle distortion of the face, waist, hips or legs.

No numeric camera-angle labels.

==================================================
PERFORMANCE AND PHYSICAL REALISM
==================================================

Every movement follows real body mechanics:

support foot → weight transfer → knee response → pelvis adjustment → torso counterbalance → shoulder articulation → arm pathway → hand finish.

Every action has a visible initiation, travel, accent, brake and release.

Leg extensions must be supported by the standing leg and pelvis.

Lunges must show a real bend and controlled lowering.

Seated and kneeling transitions must use the hands and supporting limbs naturally.

The head and eyes follow the body with realistic delay.

Hair, ribbon and loose fabric respond naturally to motion and settle under gravity.

Keep the wrists, hands, fingers, knees, hips and spine anatomically believable.

Avoid exaggerated joint bending, artificial body curves and impossible flexibility.

==================================================
FASHION / SENSUAL EDITORIAL FRAMING
==================================================

The visual emphasis is on the existing body silhouette and fashion styling.

Show the natural leg line through pointed extensions, cross-steps, controlled lunges and supported seated poses.

Show the waist-to-hip line through side-sinks, counter-rotations and rear three-quarter compositions.

Show the shoulder and back line through controlled turns and returning eye contact.

Use lower camera positions when the pose benefits from a longer leg silhouette.

Use rear-side camera positions when the shoulder and waist geometry are the visual subject.

Use intimate close compositions for hair, neck, face and gaze.

The camera must photograph the complete action and its body mechanics rather than isolate intimate body parts.

All clothing remains fully worn, opaque and unchanged.

The draped sash and any loose garment show only their natural movement caused by the action.

Preserve the exact original garment coverage throughout.

==================================================
IMAGE AND ENVIRONMENT CONSISTENCY
==================================================

One adult female performer only.

Preserve the exact identity, facial structure, blonde hairstyle, blue flower accessory, pale blue ribbon, body proportions, halter outfit, sash, shorts, bare feet and accessories from the picture references.

Preserve the original crystal-cave location and all visible environment details: rough rock walls and floor, amber crystal clusters, wooden chest, lantern, dark tunnel depth and warm low-key exposure.

Do not add furniture, chairs, cushions, mirrors, props, decorations, people or new background objects.

Do not change the background, lighting direction, exposure, shadow appearance, color temperature, color palette or image style.

Do not alter the garment, create new clothing openings, make fabric transparent or expose areas that are covered in the references.

No nudity, wardrobe removal, wardrobe malfunction, explicit sexual behavior, explicit intimate-area focus or fetishized framing.

No body morphing, duplicated limbs, extra fingers, malformed joints, identity drift or artificial body proportions.

No cartoon effects, comic effects, graphic overlays, subtitles, text or watermarks.

Maintain realistic photographic skin, natural hair movement and the original visual quality of the references.

==================================================
SOUND AND MUSIC
==================================================

No music reference is supplied for this segment.

Do not reference <Audio 1>.

Do not invent a soundtrack, BPM, beat grid, lyrics, phrase accents or music synchronization.

The visual timing above is an editorial shot plan only.

Keep the output focused on the visual performance and photographic sequence.
```

---

## 3. 三段执行与剪辑纪律

1. **不把二十五组姿势做成二十五段音频。** 全片只有三次 H3 生成任务；SEG01 / SEG02 的原始音频切片与 14.719 / 14.945 秒边界不动。
2. 第一段五组构图分别落在 0.163 / 3.003 / 5.843 / 8.684 / 11.524 秒乐句点；第二段先完成五秒多的完整流光微距，再在 5.326 / 8.166 / 11.006 / 13.846 秒切四组独立写真。
3. 第三段没有音乐文件：15 秒只用于组织镜头节奏，不写 BPM、拍点、歌词或任何虚构音频锚点。
4. 每组姿势是独立摄影构图；写真段不要求模型在同一镜头里把一个姿势连续扭成另一个姿势，动作段则必须有完整身体受力过程。
5. 姿势/动作变化必须改变身体轮廓，镜头变化必须改变真实机位；近脸、全身、侧面、后侧、肩颈与腿部线条各司其职。
6. 流光效果只从 `<Picture 1>` 已有的暖琥珀水晶光与冷蓝白服装色彩关系中提取，不规定固定色板、不新增独立光源。
7. 两段的 `<Audio 1>` 必须实际上传对应切片，local 时间都从 0 开始；第三段不上传任何音频。
8. 第一段只有参考图与音频进入 H3 输入；此前用于分析机位的回眸视频不作为参考、不迁移动作。
9. 三段独立生成后按 01 → 02 → 03 顺序拼接；不依赖模型跨段记忆，不做动作续接，只保持人物、服装、背景与摄影风格统一。

## 4. 生成前自检

- [ ] SEG01 / SEG02 时长是否严格为 14.719 / 14.945 秒，并在结尾精确结束？
- [ ] 每段 local 时间是否从 0 开始，上传的音频是否为对应原始切片？
- [ ] 十组写真姿势的身体朝向、肩线、手臂、腿部支撑与机位是否两两不同？
- [ ] 微距是否为真实近距离光学摄影，而非数字放大？
- [ ] 第三段是否完全没有 `<Audio 1>`、BPM、歌词或虚构节拍？
- [ ] 赤脚状态、蓝色花朵发饰、淡蓝飘带、腰间圆饰与浅色短裤是否全程保留？
- [ ] 洞窟背景、暖琥珀水晶、木箱与提灯是否未被重设计？
- [ ] 低位镜头是否服务腿线而不扭曲比例，服装覆盖是否始终与参考图一致？
