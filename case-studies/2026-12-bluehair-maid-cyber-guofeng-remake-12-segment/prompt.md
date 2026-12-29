# 蓝发女仆 · 赛博古风 × V02 单人侧身自拍 + V03 打底裤翻拍 · 12 段提示词合订

## 作品介绍

一支整合版 9:16 竖屏 H3 Ref2VA 翻拍，合计 **26.25 秒 / 630 帧 / 24fps**，由两套已跑通的提示词组成：**Part A 是 V02 的 3 段新版翻拍（0–11.233s，成片 11.25s / 270 帧）**，从侧身单手自拍开场，经过左手上举扫额，落到极近贴脸吐舌展示舌钉；**Part B 是此前已完成的 V03 / K5「白瓷打底裤」9 段翻拍（15.000s / 360 帧）**，使用同一张 `<Picture 1>`、同一套赛博古风美术与白色全包覆打底裤设定。新版工程中被放弃的 V03 8 段（SEG04–SEG11）不进入本合订；V03 直接沿用旧打底裤版的 9 段成片与提示词。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 蓝发女仆 · 赛博古风 × V02 侧身自拍 + V03 打底裤翻拍（12 段整合版） |
| 画幅 / 清晰度 | 9:16 竖屏；ComfyUI Ref2VA 1.0MP 档，768×1376，24fps |
| 源片 / 成片时长 | V02 源片 11.233s → Part A 11.25s / 270f；V03 源片 15.042s → Part B 15.000s / 360f；整合成片 **26.25s / 630f** |
| 分段 | **12 段**：Part A V02 3 段（SEG01–SEG03）+ Part B V03 9 段（SEG01–SEG09） |
| 人物与服装来源 | `<Picture 1>` 全片唯一身份/脸/发型发饰/服装/配色权威；不是视频首帧 |
| 动作与机位来源 | 每段绑定自己的前景隔离 `<Video 1>`；只迁移动作、姿态、景别、机位与运镜 |
| 声音 | 每段独立预切 `<Audio 1>`，源声 48kHz 双声道，段内 `fully_copy` |
| 生成方式 | ComfyUI Ref2VA；各段独立单次生成、不共享首帧；Part A 3 段裁到目标帧后合并，Part B 取旧版 15s 成片 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的成年女性，全片唯一人类。短蓝发齐刘海 BOB、白色花朵发饰、侧边粉红蝴蝶结、白色荷叶高领与蓝白蝴蝶结、白蓝荷叶边露肩袖、蓝色绣金腰封、白色与矢车菊蓝层叠短裙、裙下不透明白色全包覆棉质打底裤（短直裤腿，覆盖臀胯与大腿上段）、白色过膝菱格/缎带口长袜、无鞋。
- **赛博古风美术**：白瓷粉蓝棚、墨黑流光屏、月洞青花全息窗、白瓷庭院、青金宫灯霓虹廊、青花数据墙、白瓷墨屏、青花穹室、赤金符纹控室；白瓷/青花/墨漆/霓虹/赤金统一。
- **打底裤边界**：全程为不透明白色全包覆棉质打底裤，裙摆掀起/高抬腿时只露出完整裤腿，不变透明、不移位、不替换。
- **声音边界**：每段 `<Audio 1>` 完整保留，不变速、不循环、不替换，不加旁白/环境声/拟音。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>` | 唯一身份、脸、发型、身体比例、完整服装与配色；全片 12 段共用同一张图 | 不是视频首帧、不是姿势表；不提供源片动作或机位 |
| `<Video 1>` | 每段独立前景隔离源片；迁移动作、姿态、景别、机位、运镜与切点 | 不提供身份、脸、服装、场景或颜色 |
| `<Audio 1>` | 本段预切源声与时间权威，`fully_copy` | 不重新计时、不循环、不替换 |

## 提示词结构说明

12 段均为自包含 H3 BODY 六字段：`subject_definitions` → `summary` → `retention_analysis` → `detailed_description` → `overall_soundscape` → `non_diegetic_music`。每段独立完整、可单独复制；段内时间码从 `00:00.000` 重新起算，段间不共享首帧。

## 写法分析

- **V02 SEG01：先锁起始姿势，再写运动。** 开头用 `STARTING POSE — 00:00.000` 固定三分之二侧身体朝画面左、近侧右肩与上臂占左下前景、只有右手在画面左下画外单手握机、头部越过肩线看镜头；底部裁到锁骨，胸口/腰不入画；随后才写上下泵动、甩头与慵懒嘟唇，避免模型做成正面双肩胸像。
- **V02 SEG01：镜头由身体驱动。** 全程只有持机右手入画，手机随近肩和手臂上下泵动，画面整体上下弹、背景瓷格上下滑、脸在画面中上下移动；没有独立漂浮的摄影机。
- **V02 SEG02：左手路径固定。** 右手始终持机，左手从画面右上边缘入画、扫额、按头顶、顺发后滑向右额太阳穴，衔接 SEG03 的右上撤手；不是从下方抬手。
- **舌钉只在真正吐舌的镜头出现。** 仅 V02 SEG03 写舌钉：银色弯杆穿过舌体正中、银珠在舌面上、仅整舌前伸时可见；嘴唇始终保持干净无唇饰。V02 SEG01/SEG02 与 Part B 9 段全部删除 `tongue stud / curved-barbell` 等词，防止模型把金属画到嘴唇上。
- **目标帧裁切。** Part A 三段生成 90/107/90 帧，分别裁到 90/102/78 帧（270 帧 = 11.25s）；Part B 9 段已按 360 帧 = 15.00s 交付；整合后 630 帧 = 26.25s。

## 分段总览

### Part A · V02 新版 3 段（11.25s / 270 帧）

| 段 | 源片区间 (s) | 成片时长/帧 | 内容主线 |
| --- | --- | --- | --- |
| A-SEG01 | V02 0.000–3.750 | 3.750s / 90f | **侧身单手自拍 · 上下俯仰、镜头上下弹动、回眸与慵懒嘟唇**：三分之二侧身体朝画面左，仅画面左下的右手单手握机，近侧右肩与上臂占左下前景；头部回转越过肩线看镜头，画面裁到锁骨附近、胸口不入画；上下泵动与甩头。 |
| A-SEG02 | V02 3.750–8.000 | 4.250s / 102f | **侧身单手自拍 · 左手从右上入画扫额、按头顶、顺发**：沿用单手侧身自拍；右手全程持机在左下画外，左手约 1.7s 从画面右上入画，扫过刘海至头顶、向后梳发，再滑向右额与太阳穴，衔接下一段撤手。 |
| A-SEG03 | V02 8.000–11.233 | 3.233s / 78f | **极近贴脸 · 左手右上撤出、整舌前伸展示舌钉、亲吻嘟嘴与闭眼笑**：完整吐出整条舌头，舌面正中露出银色弯杆舌钉与银珠；明确穿在舌体而非唇部；嘴唇干净无唇饰；随后张嘴亲吻嘟嘴、抿唇笑、闭眼笑。 |

### Part B · V03 / K5 旧版打底裤 9 段（15.00s / 360 帧）

| 段 | 源片区间 (s) | 成片时长/帧 | 内容主线 |
| --- | --- | --- | --- |
| B-SEG01 | V03/K5 0.000–0.417 | 0.417s / 10f | **白瓷粉蓝棚 · 蹲姿贴脸斜身比耶**：蹲姿斜身、右手在脸旁举 V 手势后保持硬切。 |
| B-SEG02 | V03/K5 0.417–1.958 | 1.542s / 37f | **墨黑流光屏 · 侧身转正竖指噤声、镜头下俯上甩**：侧身转正竖食指噤声；机位下俯到腰胯再快速上甩回近景。 |
| B-SEG03 | V03/K5 1.958–3.958 | 2.000s / 48f | **月洞青花窗 · 贴脸指唇→侧脸→指镜**：极近贴脸，侧脸转正抬食指指镜，极缓推近。 |
| B-SEG04 | V03/K5 3.958–7.000 | 3.042s / 73f | **白瓷庭院 · 极低机位仰拍全身斜步→转身过肩回眸**：贴地起幅沿白袜双腿上摇半环绕，转成过肩回眸近景。 |
| B-SEG05 | V03/K5 7.000–9.500 | 2.500s / 60f | **青金宫灯霓虹廊 · 膝上中全景顶胯后仰甩袖**：膝上中全景，顶胯、后仰、双臂与袖口甩动。 |
| B-SEG06 | V03/K5 9.500–12.083 | 2.583s / 62f | **青花数据墙 · 胸上贴脸仰拍举臂后仰→侧脸→指镜**：低机位贴脸仰拍，举臂后仰，转侧脸再指镜。 |
| B-SEG07 | V03/K5 12.083–12.958 | 0.875s / 21f | **白瓷墨屏 · 腰胯斜顶特写、手按裙侧**：腰胯局部特写，斜顶胯并用手按裙侧，裙下白色全包覆打底裤在掀裙时可见。 |
| B-SEG08 | V03/K5 12.958–13.375 | 0.417s / 10f | **青花穹室 · 俯角鱼眼自拍仰脸回看**：高机位超广角鱼眼，小脸、身体后缩、仰脸回看。 |
| B-SEG09 | V03/K5 13.375–15.000 | 1.625s / 39f | **赤金符纹控室 · 俯角贴脸自拍歪头甜笑→手掌遮镜**：高机位贴脸，歪头甜笑后手掌盖镜收尾。 |

## 提示词全文

### Part A · V02 三段

#### A-SEG01 · 3.750s / 90f｜侧身单手自拍 · 上下俯仰、镜头上下弹动、回眸与慵懒嘟唇

**片段说明**：对应源片 V02 `0.000–3.750s`；三分之二侧身体朝画面左，仅画面左下的右手单手握机，近侧右肩与上臂占左下前景；头部回转越过肩线看镜头，画面裁到锁骨附近、胸口不入画；上下泵动与甩头。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white off-shoulder ruffled sleeves tied with blue ribbons; her complete outfit is exactly as shown in <Picture 1>, including the white-and-blue ruffled dress, blue waist corset with gold cloud embroidery, opaque white full-coverage hot pants under the skirt, and white thigh-high stockings with no shoes. Her lips are naturally soft, bare and clean with a light glossy pink tint. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, three-quarter side-body torso orientation, near-shoulder foreground placement, single-hand selfie-arm position, hand-held camera bounce, vertical camera pump, body-axis lean, shoulder-hip tilt, spine arch, neck arch, head tilt, cheek turn, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, side-body geometry, single-arm reach, tilt, gaze and camera relationship frame for frame. Never widen the shot, never recenter her, never square her shoulders or torso to the lens, never bring a second hand into frame, never level the camera, never stabilize the camera, never straighten her body, and never convert the shot into a full-body, waist-up or square frontal bust-up portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text, source color strobe or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 3.750-second one-handed selfie in arm's-length close-up, held in her own right hand from a clear three-quarter side-body angle. Her torso stays turned sideways toward screen-left with the near right shoulder and upper arm large in the lower-left foreground while her head turns back over the shoulder toward the lens; she pumps her shoulder and upper body in short springy selfie bounces that lift and drop the phone so the whole frame bobs vertically, rolls her chin up into heavy-lidded sidelong looks, pushes lazy open-mouthed pouts, whips her cheek and near shoulder side to side with her bob and ribbons flying, and settles cheek-tilted, chin down, eyes up, lips pursed while the frame still bobs softly from her settling shoulder.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white ruffled high collar with blue bow, white-and-blue ruffled outfit and sleeves, blue waist corset, opaque white full-coverage hot pants under the skirt, white thigh-high stockings with no shoes; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact extreme selfie shot size and crop, face scale and placement, wide-angle lens distortion, camera height and roll, three-quarter side-body stance, near-shoulder foreground geometry, single-arm phone reach, rhythmic vertical camera bob and handheld jitter, head-up/head-down chin bobs, cheek and shoulder side turns, neck arch, shoulder roll, body-axis lean, gaze timing, lip-pout timing and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room, source backdrop and source color strobes are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
STARTING POSE — 00:00.000 (one-hand selfie, side-body stance and crop):
The shot opens at arm's length in a one-handed selfie. Her right arm reaches forward from the lower-left foreground, her right hand alone holding the phone just below the bottom-left frame edge, and this is the only arm in frame. Her torso is in a clear three-quarter side-body stance turned toward screen-left: the right shoulder and upper arm in its off-shoulder ruffled sleeve sit closest to the lens and large in the lower-left foreground, while the left shoulder and chest angle away and stay hidden behind her torso. Her head turns back over the near shoulder toward the lens, chin tucked low, eyes half-lidded looking up from under her bangs, lips relaxed in a soft pout. The crop runs from the top of her blue bob down to the high ruffled collar and the top of the near off-shoulder sleeve; the bottom edge cuts off just below the collarbone, so the bodice, bust, cleavage, waist and skirt remain out of frame; the porcelain lattice fills the right background behind her.

LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white-and-blue ruffled outfit and off-shoulder sleeves tied with blue ribbons; opaque white full-coverage hot pants under the skirt; white thigh-high stockings with no shoes; her lips are naturally soft, bare and glossy pink; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her expression and upper-body attitude follow <Video 1>: half-lidded, teasing, softly sensual and flirtatious — sidelong glances up through her bangs, lazy pouts, parted lips, slow chin dips and lifts, cheek turned to profile and back, neck arched, one shoulder lifted and rolled, upper torso twisting slightly while staying side-on to the lens; never a blank doll stare, never a bright smile. Her body axis, side-body stance, shoulders, neck, head tilt, silhouette and crop follow <Video 1> exactly; all hair, ribbon and fabric motion follows the momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A quiet white-glazed porcelain dressing room in cyber-guofeng style: a warm ivory porcelain lattice screen with cobalt cloud-scroll inlays sits close behind her, thin rose-pink neon lines trace the shelf edges, and soft warm gold seams blur in the shallow background; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:03.750. One-handed arm's-length selfie close-up held from a three-quarter side-body angle that stays side-on for the whole shot: her right arm is the only arm in frame, entering from the lower-left foreground with her right hand gripping the phone below the bottom-left edge; the near right shoulder and upper arm fill the lower-left quarter, the head and hair fill the upper-center, and the porcelain lattice stays visible on the right background. Top of hair near the top edge, bottom edge cut just below the collarbone; the bodice, bust, cleavage, waist and skirt stay out of frame. The camera moves only because her body moves: her near shoulder and right arm pump the phone up and down in springy selfie bounces, so the whole frame pumps vertically, the background lattice slides up and down, and her face bounces higher and lower and briefly nearer/farther in the lens. At 00:00.000–00:00.300 she holds the opening three-quarter side-body stance, chin tucked low, eyes half-closed looking down at the phone, the phone drooping slightly low in her right hand. From 00:00.300 to 00:00.550 she bounces her right shoulder and phone arm up, rolling her chin up and turning her face back into the lens, eyes lifting from under her lashes in a heavy-lidded sidelong look while the phone rises with her arm and the frame lifts. From 00:00.550 to 00:00.950 she drops and bounces twice in short springy pumps — near shoulder down then up, phone dropping then rising with her right hand — tilting her head toward the lens and pushing her lips into a lazy pout on each bounce. From 00:00.950 to 00:01.450 she keeps bouncing shallowly up and down with her right hand jittering on the phone, chin dipping and lifting inside the pumping frame, head tilting side to side, hair and ribbon tails swinging, torso still angled side-on. From 00:01.450 to 00:01.900 she lifts her near shoulder and phone arm slightly on an upward bounce, parts her lips into a soft open-mouthed pout, pushes her lower lip forward and closes back into a lazy pout, chin lifted toward the lens. From 00:01.900 to 00:02.450 she turns her cheek and near shoulder rapidly side to side in a playful blurred head whip, bob and ribbon tails flying, neck and upper torso twisting toward profile and back while staying side-on, the phone arm swinging with the side whip so the frame dips and shakes. From 00:02.450 to 00:02.900 she drives one bigger bounce of her near shoulder and right arm — dropping then springing up — which pushes her face slightly closer and makes the frame drop-then-rise, then settles into a tilted head with chin dipped low, eyes looking up through her bangs into the lens, lips in a soft pout. From 00:02.900 to 00:03.300 she gives one more slow side turn of cheek and near shoulder with two smaller bounces of her shoulder and right hand, eyes sliding sideways then drifting back to the lens. From 00:03.300 to 00:03.750 she holds the tilted close-up, chin down, eyes up and lips pursed, her near shoulder and right arm still giving tiny settling bobs to the phone. No cut inside the shot.

CAMERA:
The camera is the phone held in her right hand only, at the end of her right arm entering from the lower-left edge, hand just below the bottom-left frame edge; her left hand and left arm never enter the frame, and the camera never floats independently of her body. Her near shoulder and right arm work like a spring — quick springy up-and-down pumps of her upper body and right hand (roughly one to two bounces per second, with small jitters between) lift and drop the phone, so the frame pumps vertically, her face slides up and down in frame and grows slightly nearer/farther, and the background shelves shift up and down behind her. Arm's-length wide-angle selfie lens just below eye line, almost touching her face, with visible close-range lens distortion; her face and hair fill about 60% of frame height, top of hair near the top edge, chin in the lower-middle, near right shoulder and the single selfie arm filling the lower-left quarter, lattice on the right; crop ends just below the collarbone with bodice, bust, cleavage, waist and skirt out of frame. Add the slight clockwise camera roll and tiny wrist rotational shake from <Video 1>. Never stabilize or gimbal the camera, never pull back to a bust-up, waist-up or full-body view, never square her torso to the lens, never bring a second hand into frame, never level the tilt or straighten her neck. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the tilted side-body close-up with her chin dipped, eyes up through her bangs and lips pursed on the final frame; clean hard-cut exit to the next Job (internal selfie continuation at V02 00:03.750).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### A-SEG02 · 4.250s / 102f｜侧身单手自拍 · 左手从右上入画扫额、按头顶、顺发

**片段说明**：对应源片 V02 `3.750–8.000s`；沿用单手侧身自拍；右手全程持机在左下画外，左手约 1.7s 从画面右上入画，扫过刘海至头顶、向后梳发，再滑向右额与太阳穴，衔接下一段撤手。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; her lips are naturally soft, bare and clean with a light glossy pink tint; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, three-quarter side-body torso orientation, near-shoulder foreground placement, right-hand phone arm position, left-hand entry path from the upper-right edge across the forehead to the crown, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, side-body geometry, single right-hand phone reach, left-hand hair gesture, tilt, gaze and camera relationship frame for frame. Never widen the shot, never recenter her, never square her shoulders or torso to the lens, never move the phone to a second hand, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text, source color strobe or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 4.250-second one-handed selfie close-up continuing from the same room, held in her right hand from a clear three-quarter side-body angle. Her torso stays turned sideways toward screen-left with the near right shoulder and upper arm in the lower-left foreground while her left hand enters from the upper-right edge, sweeps across her forehead and bangs to the crown of her head, combs through her bob as she tilts her head side to side with a pout, then slides down the right side of her forehead toward the upper-right edge while the right hand keeps holding the phone.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, three-quarter side-body stance, near-shoulder foreground geometry, right-hand phone arm position, left-hand entry path and hair-sweep timing, head tilt, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room, source backdrop and source color strobes are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
STARTING POSE — 00:00.000 (one-hand selfie, side-body stance and crop):
The shot opens in the same one-handed arm's-length selfie: her right arm enters from the lower-left foreground and her right hand alone holds the phone just below the bottom-left frame edge; her left arm is out of frame at the start. Her torso is in a clear three-quarter side-body stance turned toward screen-left, the right shoulder and upper arm in its off-shoulder ruffled sleeve large and close in the lower-left foreground, the left shoulder and chest angled away behind her torso. Her head turns to the lens with a slight tilt, chin softly lifted, lips in a soft closed-mouth pout, eyes on the lens. The crop runs from the top of her blue bob down to the high ruffled collar and near off-shoulder sleeve; the bottom edge cuts just below the collarbone, so the bodice, bust, cleavage, waist and skirt stay out of frame; the porcelain lattice fills the right background behind her.

LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; her lips are naturally soft, bare and clean with a light glossy pink tint; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, side-body stance, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
The same white-glazed porcelain dressing room as the opening: warm ivory porcelain lattice with cobalt cloud-scroll inlays behind her, thin rose-pink neon rim light on the screen edge and soft warm gold highlights; the lattice is slightly defocused and tilted with the selfie camera; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:04.458. One-handed arm's-length selfie close-up held from a three-quarter side-body angle that stays side-on for the whole shot: her right hand keeps the phone below the bottom-left edge throughout, the near right shoulder and upper arm fill the lower-left quarter, her face and hair fill the upper-center, and the porcelain lattice stays visible on the right background. Top of hair near the top edge, bottom edge cut just below the collarbone; bodice, bust, cleavage, waist and skirt stay out of frame. From 00:00.000 to 00:00.900 she holds the opening side-body selfie with her head tilted toward the lens, chin softly lifted, lips in a soft pout, eyes on the lens, small natural selfie sway. From 00:00.900 to 00:01.700 her eyes half-lower, her chin dips and lifts, her head rolls slowly to one side and back with a deeper pout while the right hand keeps the phone steady in the lower-left foreground. From 00:01.700 to 00:02.300 her left hand enters from the upper-right edge, wrist first with fingers spread, then her palm sweeps across her forehead and under her bangs toward the crown of her head; her left elbow arcs up at screen-right; her head tilts slightly toward the raised arm and her eyes stay on the lens. From 00:02.300 to 00:03.400 her left palm rests on the crown of her head, fingers combing back through her blue bob; she tilts her head to one side, then the other with a lazy pout and small shoulder shift, half-lidded eyes watching the lens. From 00:03.400 to 00:04.000 her left hand slides down from the crown along the right side of her forehead and bangs toward the upper-right edge, lifting the hair with it as her head tilts with the pull. From 00:04.000 to 00:04.250 her left hand reaches the upper-right edge near her temple while her gaze returns to the lens. From 00:04.250 to 00:04.458 the guide holds the exact final frame: keep the hand at the upper-right temple/hairline and the same head tilt with no new motion or drift. No cut inside the shot.

CAMERA:
The camera is the phone held in her right hand only, at the end of her right arm entering from the lower-left edge just below the bottom-left frame edge; her right hand never leaves the phone, and the phone never passes to the left hand or floats independently of her body. Arm's-length wide-angle selfie lens just below eye line, close lens distance, slight clockwise roll, handheld micro-sway that increases slightly when the left hand crosses the frame; her face and hair fill about 60% of frame height, top of hair near the top edge, chin in the lower-middle, near right shoulder and single phone arm filling the lower-left quarter, lattice on the right; crop ends just below the collarbone with bodice, bust, cleavage, waist and skirt out of frame. Never pull back, never square her torso to the lens, never level the tilt, never recenter her away from the right-hand side-body composition. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the side-body close-up with her left hand at the upper-right temple/hairline and her gaze on the lens; clean hard-cut exit to the next Job (internal selfie continuation at V02 00:08.000, where the same raised hand finishes tidying the hair and withdraws out to the upper right).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### A-SEG03 · 3.233s / 78f｜极近贴脸 · 左手右上撤出、整舌前伸展示舌钉、亲吻嘟嘴与闭眼笑

**片段说明**：对应源片 V02 `8.000–11.233s`；完整吐出整条舌头，舌面正中露出银色弯杆舌钉与银珠；明确穿在舌体而非唇部；嘴唇干净无唇饰；随后张嘴亲吻嘟嘴、抿唇笑、闭眼笑。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; a small polished silver curved-barbell tongue stud pierced through the center of the tongue body itself (the silver bead sits on the tongue surface, never on the lips; visible only when her tongue is actually stuck out, and hidden inside the closed mouth otherwise); her lips are completely bare and clean with zero lip jewelry; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit, tongue stud and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text, source color strobe or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 3.233-second extreme arm's-length selfie close-up: her raised left hand finishes arranging her hair at the upper-right edge and withdraws out of frame to the upper right while her right hand keeps holding the selfie phone below the bottom-left edge and she leans even closer to the lens; she tilts her head, pouts, then opens her mouth and sticks her entire tongue straight out, clearly showing a small polished silver curved-barbell tongue stud pierced through the center of the tongue body (bead on the tongue, lips completely clean with no lip jewelry); she retracts the tongue into an open-mouthed kissing pout, closes into a puckered smile, then softens into a closed-eye smile held close to the camera.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, small silver curved-barbell tongue stud pierced through the tongue center only when her tongue is stuck out (lips clean), slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room, source backdrop and source color strobes are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; a small polished silver curved-barbell tongue stud pierced through the center of the tongue body itself (the silver bead sits on the tongue surface, never on the lips; visible only when her tongue is actually stuck out, and hidden inside the closed mouth otherwise); her lips are completely bare and clean with zero lip jewelry; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
The same white-glazed porcelain dressing room as the opening, now almost entirely filled by her close-up: only a sliver of warm ivory porcelain lattice with cobalt cloud-scroll edge and a soft rose-pink neon rim shows behind her hair; shallow defocus, warm porcelain bounce light; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:03.750. Extreme selfie close-up with her face filling nearly the whole vertical frame, top of hair and side hair cropped, chest below the collarbone out of frame. From 00:00.000 to 00:00.350 her raised left hand at the top-right edge finishes tidying her hair and withdraws out of the frame to the upper right while her right hand keeps holding the selfie phone below the bottom-left edge and she leans closer to the lens. From 00:00.350 to 00:01.000 hand gone; she tilts her head to one side, half-lidded eyes glance into the lens, lips press into a playful pout and she sways slightly closer. From 00:01.000 to 00:01.600 she holds the pout, chin slightly lifted, tiny head tilt to the other side, gaze still on the lens. From 00:01.600 to 00:02.150 she opens her mouth and sticks her whole tongue straight out toward the lens: the full tongue extends past her lips and a small polished silver curved-barbell tongue stud pierced through the center of the tongue body is clearly visible (silver bead resting on the tongue itself; her lips remain completely clean with no lip ring, lip stud or lip jewelry); eyes half-lidded looking down into the lens. From 00:02.150 to 00:02.550 she retracts her tongue and pushes her lips into an exaggerated open-mouthed kissing pout, head tipping back a touch, face even closer. From 00:02.550 to 00:02.900 she closes her lips into a puckered closed-mouth smile with a tiny nod. From 00:02.900 to 00:03.233 she brings her face closer, eyes softening shut into a gentle closed-eye smile and holds it. From 00:03.233 to 00:03.750 the guide holds the exact final closed-eye smile frame with no new motion or drift. No cut inside the shot.

CAMERA:
Copy the extreme arm's-length wide-angle selfie distance, slightly below-eye-line height, faint clockwise roll and handheld micro-shake of <Video 1>; her face stays very large and nearly centered with only shoulders at the bottom edge; never pull back to show the outfit, never level the tilt. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the extreme close-up soft smile near the lens on the final frame; clean hard-cut exit to the next Job (first shot of V03 at 00:00.000, different location — lavender porcelain studio).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

### Part B · V03 / K5 旧版打底裤九段

#### B-SEG01 · 0.417s / 10f｜白瓷粉蓝棚 · 蹲姿贴脸斜身比耶

**片段说明**：对应源片 V03/K5 `0.000–0.417s`（旧工程内部记作 V01）；蹲姿斜身、右手在脸旁举 V 手势后保持硬切。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 0.416667-second tight arm's-length medium close-up opening: her torso leans on a strong diagonal, hips toward screen-left and head toward screen-right, one knee lifted, and she flashes a crisp V sign beside her right eye while looking into the lens.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A small white-glazed porcelain corner with pale blue cloud-scroll tiles, thin rose-pink geometric neon inlays and warm gold seams glow softly close behind her; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:00.917. Tight arm's-length medium close-up cropped from the lifted knee / mid-thigh up to just above her hair, wide-angle selfie lens close to her face with a subtle clockwise camera roll and tilted background lines. Her body holds a pronounced diagonal S-curve: hips pushed toward screen-left, waist curved, shoulders sloped and head leaning toward screen-right, chin slightly tucked; her left knee is lifted diagonally toward lower-right, while her right hand is raised beside her right eye with two fingers spread in a crisp V sign and her left arm stays low. The lifted skirt hem reveals only opaque white fitted hot pants with a full-coverage seat and short straight legs, fully covering her hip, buttocks and upper thigh. Her eyes look straight into the lens with a confident, lively expression. Keep the same close distance, tight crop, diagonal lean and tilted shoulders in every frame; no full-body stance. The guide's source action occupies 00:00.000–00:00.417; hold the final V-sign pose and same lean exactly through 00:00.417–00:00.917 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the tight selfie distance, slightly wide-angle close perspective, subtle dutch roll, diagonal composition and tight knee-to-hair crop of <Video 1> in the same local time; never pull back to full body, never center or level. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the V sign beside her eye on the same diagonal lean on the final frame; clean hard-cut exit to the next Job (next source shot at 00:00.417).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG02 · 1.542s / 37f｜墨黑流光屏 · 侧身转正竖指噤声、镜头下俯上甩

**片段说明**：对应源片 V03/K5 `0.417–1.958s`（旧工程内部记作 V01）；侧身转正竖食指噤声；机位下俯到腰胯再快速上甩回近景。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 1.541667-second tight arm's-length close-up: right arm arched above her brow, she leans back with chest lifted and hips pushed forward in a strong diagonal, brings her index finger to her lips in a hush gesture and turns her tilted waist toward the lens at the end.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A tall black lacquer screen stands immediately behind her, filling the narrow close-up background with cyan-gold holographic ink streams and abstract cobalt cloud inlays; no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:01.625. Tight arm's-length close-up cropped from high waist / upper thigh to just above her hair, wide-angle lens at chest height tilted slightly upward with a subtle dutch roll. Her body leans backward on a strong diagonal from lower-left hips to upper-right head: spine arched, chest lifted, shoulders sloped, hip pushed toward screen-left. Her right arm is bent high above her brow with the hand near her temple, head tipped back in a three-quarter profile facing screen-right and lips slightly parted. At about 00:00.330 she lowers the same hand and touches her lower lip with the index finger in a hush gesture while her eyes half close and her back arches further; at about 00:01.000 she rotates her tilted torso toward the lens and brings the fingertip to her chin / lower lip, shoulders slanted and head tilted to screen-left. Keep the close crop, the lean-back diagonal and the tilted shoulders throughout; no full-body stance, no wide studio view, no downward pitch to the skirt. The guide's source action occupies 00:00.000–00:01.542; hold the last tilted finger-to-chin pose through 00:01.542–00:01.625 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the tight chest-to-head close framing, close wide-angle lens, slight upward tilt, dutch roll and the body's backward diagonal lean of <Video 1>; no camera pull-back, no full-body reveal, no added cuts. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the tilted finger-to-chin pose on the final frame; clean hard-cut exit to the next Job (next source shot at 00:01.958).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG03 · 2.000s / 48f｜月洞青花窗 · 贴脸指唇→侧脸→指镜

**片段说明**：对应源片 V03/K5 `1.958–3.958s`（旧工程内部记作 V01）；极近贴脸，侧脸转正抬食指指镜，极缓推近。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 2.0-second extreme face close-up: her tilted face and bare collarbones fill the frame, index finger touching her lips; she looks down, lifts her eyes to the lens, turns into a tilted left profile, then turns back and pushes her fingertip straight into the lens.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
Only a soft blurred slice of the white-porcelain and cyan moon-gate frame with glowing cobalt cloud scrolls and thin gold rim light is visible close behind her head, wrapping the tight portrait; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:02.333. Extreme arm's-length close-up: her face, chin, neck and bare collarbones fill the 9:16 frame from just below the collarbones to above her hair, wide-angle selfie lens slightly above eye level with a subtle clockwise roll. Her head is tilted about 12 degrees toward screen-left, eyes first lowered, then lifting through her lashes to look straight into the lens; her right index finger rises and rests on her lower lip while the other fingers curl. Around 00:00.500 she faces the lens with a soft pout and tilted head; around 00:01.000 she turns her head into a strict left profile facing screen-left while the index fingertip stays on her lips and her eyes close, the tilted cheek line filling the frame. From about 00:01.600 she turns back to lens and pushes her right index fingertip straight toward the camera until it is large and foreshortened at lower center; at about 00:01.880–00:01.960 a brief crimson-white strobe flash washes across the frame while the pointing pose holds. The guide's source action occupies 00:00.000–00:02.000; hold the pointing fingertip pose and same close tilt through 00:02.000–00:02.333 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the extreme face-and-collarbone close crop, slightly high selfie angle, subtle roll, tilted head axis and fingertip-into-lens perspective of <Video 1> in the same local time; never pull back to show the torso or full body, never level the head. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds her right index fingertip pointing into the lens with the tilted head on the final frame; clean hard-cut exit to the next Job (next source shot at 00:03.958).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG04 · 3.042s / 73f｜白瓷庭院 · 极低机位仰拍全身斜步→转身过肩回眸

**片段说明**：对应源片 V03/K5 `3.958–7.000s`（旧工程内部记作 V01）；贴地起幅沿白袜双腿上摇半环绕，转成过肩回眸近景。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 3.041667-second extreme low-angle wide shot from near the floor looking steeply up: she holds a dynamic diagonal stride with one leg reaching toward lower-left and torso leaning screen-right, spins away and looks back at the lens over her shoulder.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A pale celadon-courtyard floor of glossy white porcelain tiles with cobalt lotus inlays stretches behind her feet; ink-black lacquer screens, layered white porcelain eaves and thin mist sit high behind her at the top edge; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:03.042. Extreme low-angle wide-angle shot with the camera near the floor at shin height, pitched steeply upward, so her legs are exaggerated and long while her head reaches near the top edge of the frame. The full figure runs edge to edge in a strong diagonal: her left leg strides forward toward lower-left, right leg planted toward screen-right, torso leaning to screen-right, left arm flung out toward screen-left and right hand at the slipping jacket. Her shoulders and hips are tilted, weight driving from one leg to the other. Around 00:00.200–00:00.900 she steps and pivots through the low camera with a swinging hip; around 00:01.000 she turns her back to the lens and her hair swings across; from about 00:01.400 she looks back over her shoulder at the lens with a poised smile while her back stays three-quarter to camera; she holds the over-the-shoulder gaze through the end while the low camera drifts slightly around her side. Keep the extreme upward angle, tall elongated legs and slanted full-figure diagonal throughout; no eye-level view, no flat symmetrical standing pose. No cut inside the shot.

CAMERA:
Copy the floor-level camera height, steep upward wide-angle perspective, close wide lens distortion, edge-to-edge full-figure diagonal framing, slight half-orbit and over-the-shoulder settle of <Video 1> in the same local time; never rise to eye level, never center or flatten the stride. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the over-the-shoulder look back to the lens with her back three-quarter to camera on the final frame; clean hard-cut exit to the next Job (next source shot at 00:07.000).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG05 · 2.500s / 60f｜青金宫灯霓虹廊 · 膝上中全景顶胯后仰甩袖

**片段说明**：对应源片 V03/K5 `7.000–9.500s`（旧工程内部记作 V01）；膝上中全景，顶胯、后仰、双臂与袖口甩动。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 2.5-second knee-up medium-full shot with a slight dutch tilt: she stands in profile with hips thrust forward and back arched, slides the jacket off her shoulder, swings her hips to the front and then turns into a deep head-back arch.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A cyan-and-gold palace-lantern corridor with close lacquer arches, warm glowing hanging lanterns, abstract holographic cloud-scroll light panels and a reflective dark porcelain floor visible only at the bottom edge; no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:03.042. Knee-up medium-full shot cropped just below the knees to above her hair, close wide-angle lens at chest height with a slight dutch roll. She starts in a near-left profile: back arched, chest lifted, hip thrust forward toward screen-left, right hand pushing the jacket off her shoulder and arm extended toward screen-right, left arm low behind. Around 00:00.300–00:00.800 she turns to face the lens with knees softly bent, hips swinging side to side and both arms opening the jacket so sleeves and skirt tails flare. Around 00:00.900–00:01.300 she turns into right profile, arches her spine deeply backward, throws her head back and pushes her chest forward with arms sweeping back. From 00:01.300 to 00:02.500 she keeps this pronounced back arch and hip-forward S-curve, swaying her shoulders and tilted head with the beat; the last quarter-second (about 00:02.250–00:02.500) carries a brief crimson/cyan/white strobe flicker while the arched pose holds. Keep the knee-up crop, hip-thrust profile and deep back arch in every frame; no wide full-length shot, no upright neutral stance. The guide's source action occupies 00:00.000–00:02.500; hold the final arched pose through 00:02.500–00:03.042 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the knee-up medium-full framing, close chest-height wide lens, slight dutch roll and gentle tracking drift around her profile of <Video 1> in the same local time; keep her large in frame and never pull back to show her feet; no added cuts. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the deep head-back arched pose in the lantern corridor on the final frame; clean hard-cut exit to the next Job (next source shot at 00:09.500).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG06 · 2.583s / 62f｜青花数据墙 · 胸上贴脸仰拍举臂后仰→侧脸→指镜

**片段说明**：对应源片 V03/K5 `9.500–12.083s`（旧工程内部记作 V01）；低机位贴脸仰拍，举臂后仰，转侧脸再指镜。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 2.583333-second tight chest-up close-up shot from slightly below her chin: both arms curve in an arch above her head, she tips her head back, rolls into a left profile, faces the lens and thrusts her index finger straight into it, then strobes into the waist close-up.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A blue-and-white porcelain data-brick wall fills the close background edge to edge with glowing cobalt cloud-circuit tiles and cyan inner glow; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:03.042. Tight chest-up close-up cropped from just under the bust to above her raised hands, arm's-length wide-angle selfie lens set slightly below her chin looking up, with gentle low-angle foreshortening. Both arms are already raised overhead with elbows bent into a rounded arch and hands meeting above her head; her head is tipped back, eyes closed, neck stretched, upper body leaning very slightly backward with shoulders lifted. Around 00:00.750–00:01.000 she rolls her head and tilted shoulders into a left profile facing screen-left; around 00:01.250 she faces the lens, lowers her left arm and begins extending her right index finger toward the camera; by 00:01.400–00:01.950 the fingertip pushes straight into the lens and grows large at lower center, shoulders slanted and head tilted. From about 00:02.000–00:02.583 the image is overtaken by rapid white, crimson and magenta strobe flashes as the view drops down into an extreme waist close-up, matching the guide exactly. Keep the close chest-up crop and low selfie angle; no medium or full-body stance, no wide wall view. The guide's source action occupies 00:00.000–00:02.583; hold the final strobing waist-transition frame through 00:02.583–00:03.042 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the tight chest-up framing, slightly low selfie lens, close wide-angle perspective, subtle roll and the final drop to waist with strobe flashes of <Video 1> in the same local time; never widen or pull back to a standing portrait; no added cuts. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
The final frame is the strobing waist-close transition exactly as in <Video 1>; clean hard-cut exit to the next Job (next source shot at 00:12.083).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG07 · 0.875s / 21f｜白瓷墨屏 · 腰胯斜顶特写、手按裙侧

**片段说明**：对应源片 V03/K5 `12.083–12.958s`（旧工程内部记作 V01）；腰胯局部特写，斜顶胯并用手按裙侧，裙下白色全包覆打底裤在掀裙时可见。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 0.875-second extreme close-up of her waist, hips and ruffled skirt: pelvis tilted and pushed toward screen-left, one hand resting on the hip, tiny controlled hip sway; no face and no full body.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
White-glazed porcelain tiles with pale blue cloud inlays and a close ink-black lacquer screen edge with thin gold seams sit immediately behind her, crossed by a few abstract cyan and rose light accents; no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:00.917. Extreme close-up at only 0.4–0.5 meters, cropped from just below the bust to the upper thighs, camera at navel height with a wide-angle close lens and slight clockwise roll. Her pelvis is tilted and pushed toward screen-left while her waist curves toward screen-right, forming a clear diagonal; the blue-and-gold corset, layered white-and-blue ruffled skirt hem, ribbon tails and white thigh-high stocking tops fill the frame. Her right hand rests on her hip with fingers on the skirt waistband, wrist bent; she makes one or two slow, controlled hip sways while the ruffles and ribbon tails swing with the motion. The first 0.2 seconds carry a brief cyan/crimson strobe flicker that settles into clean porcelain white and warm gold. Keep only the waist-to-upper-thigh crop with the tilted pelvis; no face, no chest-up, no full-body standing stance. The guide's source action occupies 00:00.000–00:00.875; hold the tilted hand-on-hip pose through 00:00.875–00:00.917 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the extreme 0.4–0.5 m close distance, navel-height wide-angle view, slight roll, diagonal pelvis tilt and tight waist-to-upper-thigh crop of <Video 1>; never pull back, never show the face or full body, never center upright. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the tilted pelvis and hand-on-hip pose in the tight waist crop on the final frame; clean hard-cut exit to the next Job (next source shot at 00:12.958).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG08 · 0.417s / 10f｜青花穹室 · 俯角鱼眼自拍仰脸回看

**片段说明**：对应源片 V03/K5 `12.958–13.375s`（旧工程内部记作 V01）；高机位超广角鱼眼，小脸、身体后缩、仰脸回看。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 0.416667-second high-angle ultra-wide fisheye selfie: the camera is held high above her and pitched steeply down; her tilted face looks up from lower-center, her body recedes downward in foreshortened perspective while the porcelain-blue room curls in a bubble around her.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A porcelain-blue vaulted chamber with cyan and gold cloud-scroll neon ribs and glossy tile surfaces warps into a spherical bubble around her under the fisheye lens; all patterns abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:00.917. Ultra-wide fisheye selfie shot from above her head at arm's length, camera pitched steeply downward about 70 degrees and rolled so the horizon curls. Her face sits small and slightly left of center in the lower-middle of the frame, chin lifted, shoulders tilted, eyes looking straight up into the lens; her torso, white-and-blue dress and skirt recede downward beneath her face, strongly foreshortened and leaning back. The barrel distortion bends the porcelain-blue architecture into a swirling bubble around her and stretches the foreground arm along the left edge. The camera shifts slightly with her hand as she leans back and holds the upward gaze. Keep the tiny face, high downward angle, fisheye curvature and receding body; no flat straight-down bird's-eye of a lying figure, no centered upright full-body stance. The guide's source action occupies 00:00.000–00:00.375; hold the final upward-looking pose and fisheye warp through 00:00.375–00:00.917 as the guide repeats its last frame. No cut inside the shot.

CAMERA:
Copy the arm's-length overhead selfie position, steep downward pitch, extreme fisheye barrel distortion, curled horizons, small face lower-center and receding foreshortened body of <Video 1>; never convert to a centered overhead medallion or standing full-body shot; no added cuts. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
She holds the upward look into the fisheye lens on the final frame; clean hard-cut exit to the next Job (next source shot at 00:13.375).

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```

#### B-SEG09 · 1.625s / 39f｜赤金符纹控室 · 俯角贴脸自拍歪头甜笑→手掌遮镜

**片段说明**：对应源片 V03/K5 `13.375–15.000s`（旧工程内部记作 V01）；高机位贴脸，歪头甜笑后手掌盖镜收尾。

```text
subject_definitions:

<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. <Picture 1> is the sole authority for her identity, face, hair, ornaments, complete outfit and palette, and NOTHING else. Its full-body standing pose, centered symmetrical framing, upright posture, neutral eye-level camera, full-length scale and warm wooden room are discarded; shot size, crop, camera height, camera roll, lens perspective, body lean and background come only from <Video 1> and the cyber-guofeng world below.

<Video 1> is a foreground-isolated motion and camera reference recorded on a plain dark indigo-teal studio plate. It is the absolute authority for shot size, crop line, subject scale and screen placement, lens distance and perspective, camera height, camera roll / dutch tilt, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gaze direction, gesture timing and every weight shift in every frame. <Subject 1> replaces the guide performer and copies her exact silhouette, pose, tilt and camera relationship frame for frame. Never widen the shot, never recenter her, never level the camera, never straighten her body, and never convert the shot into a full-body standing portrait; never show any body part that <Video 1> crops out. <Video 1> never supplies identity, face, hair, costume, body shape, source room, source backdrop, source text or color grade.

<Audio 1> is the complete pre-cut soundtrack for this segment; it is used in full and unchanged.

summary:
A 1.625-second high-angle arm's-length selfie close-up: her head sits upper-left on a canted tilt, she looks up into the lens with a sweet smile, raises a finger beside her cheek, then opens her palm and pushes it into the lens until the frame goes black.

retention_analysis:
<Picture 1> — fully_preserved (identity/costume/palette only): the face shown in <Picture 1>, short blue bob and hair ornaments, white-and-blue ruffled outfit, blue waist corset, opaque white full-coverage hot pants under the skirt (normally hidden, visible only when the skirt lifts), white thigh-high stockings, slim tall proportions; its standing pose, full-body scale, centered framing, upright camera and warm wooden room are discarded.
<Video 1> — transferred: exact shot size and crop, subject scale and placement, lens perspective and distortion, camera height and roll, body-axis lean, shoulder-hip tilt, spine arch, head tilt, gesture timing, weight shifts and framing rhythm are transferred from the isolated guide performer to <Subject 1>; identity, face, hair, costume, body shape, source room and source backdrop are not transferred.
<Audio 1> — fully_copy: the supplied pre-cut audio content, music, rhythm and timing are kept exactly, with every beat and transient.

detailed_description:
LOOK AND APPEARANCE LOCK:
<Subject 1> is the sole adult woman shown in <Picture 1>: short light cornflower-blue bob with full straight bangs, a small white flower hairpiece on top, and a pink-red ribbon bow with trailing ribbons at the side; white ruffled high collar with a blue-and-white bow at the throat; white strapless ruffled bodice with gold cloud embroidery; sheer white off-shoulder puff sleeves tied with blue bows; blue waist corset with gold frog closure and cloud embroidery; layered white-and-cornflower-blue short asymmetric ruffled skirt with long ribbon tails; under the skirt, opaque white fitted cotton hot pants with a solid full-coverage seat and short straight legs covering the hips, buttocks, crotch and upper thighs completely; the skirt hem normally hides them completely, and they become visible only when the skirt lifts in high-knee or low-angle poses; white thigh-high stockings with ruffled blue-ribbon garter tops and no shoes; slim tall adult proportions. Her face is exactly the face shown in <Picture 1>. Her body axis, shoulders, hips, head tilt, silhouette and crop follow <Video 1> exactly; all fabric, hair and ribbon motion follows the pose and momentum shown by <Video 1>.
CYBER-GUOFENG WORLD:
A crimson-gold talisman control room glows close behind her with abstract cinnabar and orange glyph panels, thin cyan circuit accents and warm red-orange light bands sweeping across her face; all glyphs abstract, no readable text or logos.

SHOT TIMELINE — follow <Video 1> local time exactly:
[Shot 1] 00:00.000–00:01.625. High-angle arm's-length selfie close-up cropped from about the waist / upper thighs to above her hair, camera raised above eye level and pitched down about 20 degrees with a canted roll of about 10 degrees. Her head sits upper-left of center, tilted toward screen-left, chin lifted as she looks up into the lens; her torso and blue-white ruffled dress recede below her face and the room tilts behind her. A warm orange-red light band sweeps across the left side of her face early in the shot and settles. Around 00:00.600–00:01.000 she tips her head further with a soft playful smile; around 00:01.000–00:01.300 she lifts her right hand beside her cheek with the index finger pointing up near her face, wrist bent, shoulders tilted. From about 00:01.350 she opens that hand palm-out and reaches up toward the camera until her open palm fills the entire frame; the final frames from about 00:01.570 fall to complete black exactly as in <Video 1>. Keep the close high-angle selfie distance, canted head, tilted shoulders and tight torso crop throughout; no wide full-body stage view. No cut inside the shot.

CAMERA:
Copy the high-angle arm's-length selfie perspective, downward pitch, canted roll, upper-left face placement, tight waist-to-hair crop and the final palm-into-lens push to black of <Video 1> in the same local time; never pull back or recenter upright; no added cuts. 9:16 vertical.

SEGMENT ENDING / TRANSITION:
Her open palm covers the entire lens and the final frames are complete black as in <Video 1>; end of film.

overall_soundscape:
Fully preserve the audio track of <Audio 1>; copy <Audio 1> exactly with no added ambience, foley, dialogue or extra room tone.

non_diegetic_music:
All music and rhythm come from <Audio 1> and are fully preserved; do not add, replace or remix any music.
```
