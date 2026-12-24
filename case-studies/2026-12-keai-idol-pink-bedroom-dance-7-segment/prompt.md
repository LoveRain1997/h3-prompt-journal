# 《这么可爱真是抱歉》舞蹈 MV · 全段提示词合订（keai-dance-v01）

## 作品介绍

《这么可爱真是抱歉》是一支 9:16 竖屏、真实摄影质感的日系偶像风舞蹈 MV：一位金发少女在阳光照进的粉色卧室里，跟随 139.5 BPM 的歌曲完成整支高甜度编舞。全片采用“预切原声 + 分段生成 + 顺序拼接”的方式制作——歌曲被切成 7 段 10～13 秒的音轨，每段配一份独立、完整的 H3 提示词（SEG01～SEG07），逐段生成后再合成 1 分 19 秒的完整成片。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 《这么可爱真是抱歉》舞蹈 MV |
| 版本 | keai-dance-v01 |
| 画幅 | 9:16 竖屏 |
| 成片时长 | 1:19.20（79.20 秒） |
| 分段 | 7 段，共 29 个镜头 |
| 音乐 | 139.5 BPM；每段的 `<Audio 1>` 为该段完整预切原声 |
| 人物与场景来源 | `<Picture 1>` 为唯一视觉权威 |

## 全片设定

- **主体 `<Subject 1>`**：`<Picture 1>` 中的年轻女性，金色长发、粉色长袖上衣、黑色短裤及配饰；`<Picture 1>` 是她身份、五官、发型、身材比例、服装与配饰的唯一权威，全片只有她一个人。
- **场景**：`<Picture 1>` 的阳光粉色卧室（粉色床与床品、摆着手办与海报的白色置物架、挂着浅色窗帘的采光窗、木地板、粉色地毯、毛绒玩偶）。每个镜头保持同一卧室，不新增场景。
- **画面质感**：真实年轻女性的实拍影像，不做 2D 赛璐璐、不做插画、不做扁平动漫脸。整体能量是甜美超可爱的日系偶像 MV：清脆的急推变焦、干净的卡点切换、带弹簧感的屈膝弹跳、快速的手腕甩动、暖粉色的闪光与爱心叠层，配柔和粉彩高调胶片调色；在拍点需要时对身体弹性略作风格化夸张。
- **声音边界**：`<Audio 1>` 是每段完整的预切音轨，自首帧至末帧连续、不剪辑地使用；日语人声是画外音，属于 `<Audio 1>`，`<Subject 1>` 不演唱、不对口型，嘴唇始终闭合或微笑。环境声只有安静卧室的房间底噪、棉质衣料摩擦、球鞋轻踏木地板、发丝甩动，最多加一声轻轻的鼻息笑。全片无文字、无其他人物或动物。

## 提示词结构说明

每段提示词都按同一套结构书写，自成一体，可单独复制执行：

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义 `<Subject 1>` 与 `<Picture 1>`：人物身份、服装、配件与粉色卧室场景的唯一权威 |
| `summary` | 一段式概括：画幅、场景、该段的情绪主线与镜头意象，并声明无演唱、无口型、无文字、无他人 |
| `retention_analysis` | 声明参考保持方式：`<Picture 1>` 为 `fully_preserved`（人物与卧室完全保持），`<Audio 1>` 为 `fully_copy`（整段原声完整使用） |
| `detailed_description.reference_authority` | 参考素材分工：`<Picture 1>` 只提供身份、场景与光线，不提供姿势；`<Audio 1>` 以 139.5 BPM 脉冲驱动每个弹跳、转头、转圈与手势 |
| `detailed_description.CHOREOGRAPHY STYLE` | 编舞风格层：只约束时间与动作语法，不决定外观与服装 |
| `[Shot n]` | 镜头段落：起始时间、景别、机位距离、人物初始状态，以及 2 个 Major event，每个事件按“准备 → 拍点命中 → 回弹/保持”给出毫秒级时间戳 |
| `overall_soundscape` | 该段环境声与动作拟音，声明人声不参与演唱 |
| `non_diegetic_music` | 声明整段原声不间断使用，由 139.5 BPM 脉冲驱动全部动作与切镜 |

## 节奏与写法分析

- **拍点网格**：139.5 BPM 约合每拍 0.430 秒。每个镜头 2.1～4.2 秒（5～10 拍），切镜点落在拍点或乐句交界处。
- **动作三段式**：每个 Major event 都给出三段时间戳——准备（preparation）、拍点命中（on the beat）、回弹或保持（rebound / hold）；镜头内几乎每一拍都有可见动作，没有空拍站桩。
- **景别交替**：全身广角与胸上/面部特写轮换，形成“舞蹈展示 ↔ 表情互动”的呼吸节奏。广角承担转圈、弹跳、送胯等全身线条；特写承担眨眼、比心、嘟嘴、鼓腮等近景表情冲击。
- **表演梯度**：SEG01 明亮入场 → SEG02 俏皮摊手 → SEG03 造型展示 → SEG04 副歌“抱歉”合掌 → SEG05 假赌气 → SEG06 真心告白 → SEG07 欢快收尾，并把心形框脸定格到最后一帧。
- **跨段一致性**：7 段复用同一套 `subject_definitions`、`reference_authority`、`retention_analysis` 模板，锁定同一张脸、同一套服装、同一间卧室、同一种画风与同一种声音处理；段与段之间只变化镜头内容与编舞。

## 分段总览

| 段 | 时长 | 音频区间 | 镜头 | 镜数 | 内容主线 |
| --- | --- | --- | --- | --- | --- |
| SEG01 | 10.80 s | 00:00.00–00:10.80 | Shot 1–4 | 4 | 开场入场：全身弹跳、歪头好奇特写、交叉步双手望远镜、双比心收尾 |
| SEG02 | 13.04 s | 00:10.80–00:23.84 | Shot 3–7 | 5 | 嘟嘴摊手、送胯“无所谓”、甩发快速转圈、眨眼比心特写 |
| SEG03 | 11.44 s | 00:23.84–00:35.28 | Shot 1–4 | 4 | 造型展示：双手框腰、轻快转圈、轻触发饰、自信叉腰定格、眨眼特写 |
| SEG04 | 10.88 s | 00:35.28–00:46.16 | Shot 1–4 | 4 | 副歌“抱歉”动作：合掌鞠躬、偷瞄嘟嘴、单脚弹跳、双剪刀手眨眼 |
| SEG05 | 11.06 s | 00:46.16–00:57.22 | Shot 1–4 | 4 | 假装赌气：抱臂扭头、鼓腮偷看、轻跺脚、破功大笑并胸前比心 |
| SEG06 | 10.60 s | 00:57.22–01:07.82 | Shot 1–4 | 4 | 转为真挚告白：手抚心口、摊掌靠近、双臂框心、双指比心特写 |
| SEG07 | 11.38 s | 01:07.82–01:19.20 | Shot 1–4 | 4 | 收尾：张臂欢跳、举手望星、嘟嘴转圈、心形框脸眨眼定格至最后一帧 |

各段镜头切点（段内时间）：

- SEG01：0.000 / 2.720 / 5.300 / 8.660，段长 10.800
- SEG02：0.000 / 2.672 / 5.683 / 8.693 / 11.713，段长 13.040
- SEG03：0.000 / 2.965 / 5.546 / 8.126，段长 11.440
- SEG04：0.000 / 2.278 / 4.858 / 7.500，段长 10.880
- SEG05：0.000 / 2.150 / 4.731 / 6.880，段长 11.060
- SEG06：0.000 / 2.273 / 5.283 / 8.293，段长 10.600
- SEG07：0.000 / 2.855 / 5.436 / 8.016，段长 11.380

## 提示词全文
### seg01

```text
# SEG01 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 10.8
audio_file: task/audio_cuts/seg01_00m00p00s-00m10p80s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action cosplay dance video in the sunlit pink bedroom from <Picture 1>, opening the song with a bright playful entrance: full-body bounce, curious head-tilt close-up, travel-step hand binoculars and a double finger-heart finish. Every shot is driven by beat-locked major body events with preparation, hit and rebound. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, springy knee bounces, quick wrist flicks and playful warm-pink sparkle and heart overlays on a soft pastel high-key film grade. Physical realism is lightly stylised: bounces are springier and hand gestures loom larger toward the lens when the beat asks for it.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every bounce, head tilt, turn and gesture. The Japanese vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, snappy head tilts, quick finger hearts, deep knee bounces, tiny side steps and quick full spins. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical full-body wide shot opens in the pink bedroom from <Picture 1>, camera at chest height about three and a half metres away, soft window light from screen-left. <Subject 1> stands centre, feet together, hands loose at her sides. Major event 1: at 00:00.139 she dips both knees as preparation; at 00:00.569 she pops up onto her toes, opens both arms wide and lifts her chin on the beat, then rebounds at 00:00.999 with a small hip sway. Major event 2: at 00:01.429 she shifts weight to screen-left and lifts her right hand beside her cheek as preparation; at 00:01.859 she snaps a right-hand finger heart toward the lens on the beat and pops her hip screen-right, holding to 00:02.290 while the camera pushes in slightly.

[Shot 2] At 00:02.720 the camera cuts to a chest-up close-up about one and a half metres from her face, pink bed softly blurred behind her. Major event 1: at 00:03.150 she tilts her head toward screen-left and raises one eyebrow as a curious preparation; at 00:03.580 she snaps her head upright and opens her eyes wide on the beat, shoulders lifting in a playful shrug. Major event 2: at 00:04.010 she brings both hands under her chin like little paws; at 00:04.440 she flicks both wrists outward on the beat and winks her right eye, then rebounds to centre at 00:04.870 with a bright closed-mouth smile.

[Shot 3] At 00:05.300 the camera cuts to a full-body wide shot about three metres away, showing her from head to sneakers on the pink rug. Major event 1: at 00:05.680 she steps screen-left and lifts both hands to her eyes as hand binoculars; at 00:06.080 she peeks through them and bounces once on the beat, then lowers them and sways right at 00:06.520. Major event 2: at 00:06.930 she crosses her right foot behind her left as preparation; at 00:07.360 she spins a fast half-turn on the beat, her long blonde hair and pink top flaring, and finishes facing the lens with a small knee pop at 00:07.790. The camera tracks a few steps right with her and settles at 00:08.220.

[Shot 4] At 00:08.660 the camera cuts to a tight chest-up close-up, her face filling the upper half of the vertical frame. Major event 1: at 00:09.080 she lifts both hands beside her cheeks as preparation; at 00:09.500 she presses two finger hearts toward the lens on the beat and pops her shoulders up, holding the pose with sparkling eyes. Major event 2: at 00:09.930 she leans forward toward the lens with a tiny wink; at 00:10.360 she rebounds back upright with a cheeky smile, holding eye contact to the cut at 00:10.800.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes with each arm flick and spin; soft sneaker taps on the wooden floor at each bounce and step; one faint hair swish on the turn. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut, snap zoom and hand gesture.
```

---

### seg02

```text
# SEG02 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 13.04
audio_file: task/audio_cuts/seg02_00m10p80s-00m23p84s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, continuing the sweet idol choreography through four beat-locked shots: a pouty shrug, a bouncy "whatever" hip-pop, a fast hair-flinging spin and a winking finger-heart close-up. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, springy knee bounces, quick wrist flicks and playful warm-pink sparkle overlays on a soft pastel high-key film grade. Physical realism is lightly stylised when the beat asks for it.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every bounce, head tilt, hip pop and turn. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, snappy head tilts, quick finger hearts, deep knee bounces, tiny side steps and quick full spins. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 3] At 00:00.000 a 9:16 vertical chest-up medium close-up opens in the pink bedroom from <Picture 1>, camera about one and a half metres away. <Subject 1> faces the lens with her arms loose, chin slightly lowered. Major event 1: at 00:00.091 she sinks her shoulders and pulls her elbows back as a pouty preparation; at 00:00.522 she thrusts both palms out to the sides on the beat in a "what can I do?" shrug and puffs one cheek, then rebounds at 00:00.952 with a tiny head shake. Major event 2: at 00:01.382 she tilts her head hard toward screen-right; at 00:01.812 she snaps it upright on the beat with a bright wide-eyed look, and at 00:02.242 she softens into a closed-mouth smile.

[Shot 4] At 00:02.672 the camera cuts to a full-body wide shot about three metres away, both feet and the pink rug visible. Major event 1: at 00:03.102 she steps screen-right and lifts her right hand to shoulder height as preparation; at 00:03.532 she snaps her right hip out and flips her palm upward on the beat like a cheeky "whatever", then rebounds to centre at 00:03.962. Major event 2: at 00:04.392 she bends both knees and crosses her wrists in front of her chest; at 00:04.823 she flings both arms wide on the beat and pops her chest upward, holding the open pose through 00:05.253 as the camera pushes in.

[Shot 5] At 00:05.683 the camera cuts to a medium close-up, framing her from the waist up. Major event 1: at 00:06.113 she gathers her arms across her chest and shifts weight onto her left foot as preparation; at 00:06.543 she spins a fast full turn on the beat, her long blonde hair and pink sleeves whipping around, and lands facing the lens at 00:06.973. Major event 2: at 00:07.403 she flicks her hair over one shoulder with a sharp head turn; at 00:07.833 she pops both shoulders in a quick playful shimmy on the beat, then settles at 00:08.263 with a small hip sway.

[Shot 6] At 00:08.693 the camera cuts to a full-body shot, slightly low angle, the pink bed and shelves behind her. Major event 1: at 00:09.123 she steps forward toward the lens with a light bounce; at 00:09.553 she swings her right arm across her body on the beat and turns her waist, then recoils at 00:09.983. Major event 2: at 00:10.413 she lifts both hands beside her face as preparation; at 00:10.843 she throws two finger hearts toward the lens on the beat and pops onto her toes, holding to 00:11.283 while the camera snap-zooms closer.

[Shot 7] At 00:11.713 the camera cuts to a tight face-and-shoulders close-up. Major event 1: at 00:12.143 she tilts her chin down and lifts her eyes to the lens; at 00:12.573 she winks her right eye on the beat and presses one finger heart beside her cheek. Major event 2: at 00:12.994 she leans a fraction closer, her smile brightening, and holds the wink and finger heart to the cut at 00:13.040.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the shrug, arm swings and spin; soft sneaker taps and sole squeaks on the wooden floor at each step; one fine hair swish on the turn. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut, snap zoom and hand gesture.
```

---

### seg03

```text
# SEG03 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 11.44
audio_file: task/audio_cuts/seg03_00m23p84s-00m35p28s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, a cute outfit-showcase sequence: hands framing the waist, a quick twirl, a hair-accessory touch, a confident hip pose and a sparkling close-up wink. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, springy knee bounces, light hair flips and playful warm-pink sparkle overlays on a soft pastel high-key film grade.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every pose, step and gesture. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, snappy head tilts, light wrist flicks, small side steps and quick twirls. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical full-body wide shot opens in the pink bedroom from <Picture 1>, camera at chest height about three metres away. <Subject 1> stands centred with a light smile. Major event 1: at 00:00.385 she draws both hands to her waist as preparation; at 00:00.815 she frames her waist with both palms and pops one knee in on the beat, then tilts her hips screen-left at 00:01.245. Major event 2: at 00:01.675 she crosses one foot behind the other and opens her arms; at 00:02.105 she spins a quick full twirl on the beat, her pink sleeves and long blonde hair flaring, and lands facing the lens at 00:02.535 with a small bounce.

[Shot 2] At 00:02.965 the camera cuts to a chest-up close-up about one and a half metres away. Major event 1: at 00:03.395 she lifts her right hand to her hair as preparation; at 00:03.825 she touches the accessory near her temple and tilts her head toward screen-right on the beat, smiling. Major event 2: at 00:04.255 she slides her hand down the side of her hair; at 00:04.686 she flicks the ends of her hair outward on the beat and pops her shoulders, then settles at 00:05.116 with a tiny head sway.

[Shot 3] At 00:05.546 the camera cuts to a full-body shot slightly low angle, showing the pink rug and her full silhouette. Major event 1: at 00:05.976 she plants both hands on her hips and lifts her chin as preparation; at 00:06.406 she pops her chest upward and kicks one foot back on the beat, arching her back in a confident model pose. Major event 2: at 00:06.836 she snaps her hips to screen-left; at 00:07.266 she snaps back to screen-right on the beat and flicks her hair with a bright smile, holding the pose to 00:07.696 while the camera pushes in.

[Shot 4] At 00:08.126 the camera cuts to a medium close-up from the waist up. Major event 1: at 00:08.556 she bounces both knees and swings her elbows; at 00:08.986 she jumps a small hop on the beat, landing with both hands up beside her face. Major event 2: at 00:09.416 she draws one hand slowly down beside her cheek; at 00:09.847 she winks and gives a tiny fingertip wave on the beat, then holds at 00:10.277. At 00:10.707 she leans toward the lens and brightens her smile to the cut at 00:11.440.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the twirl and arm moves; soft sneaker taps and one quiet hop landing on the wooden floor; a small hair swish on the flip. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut and gesture.
```

---

### seg04

```text
# SEG04 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 10.88
audio_file: task/audio_cuts/seg04_00m35p28s-00m46p16s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, entering the chorus with a cute apology: clasped hands and a small bow, a peeking pout, a childish one-foot bounce and a double peace-sign wink. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, springy knee bounces, shy chest-level hand gestures and playful warm-pink heart overlays on a soft pastel high-key film grade.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every bow, sway, bounce and gesture. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, snappy head tilts, shy apologetic hands, springy knee bounces and quick peace signs. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical medium close-up opens in the pink bedroom from <Picture 1>, camera about one and a half metres away. <Subject 1> faces the lens with her feet together. Major event 1: at 00:00.127 she lifts both hands to her chest and lowers her chin as preparation; at 00:00.557 she presses her palms together in a cute apology and bows her head on the beat, shoulders lifting. Major event 2: at 00:00.987 she peeks up through her lashes with a tiny pout; at 00:01.417 she rises upright and sways her clasped hands to screen-right on the beat, then back to centre at 00:01.848.

[Shot 2] At 00:02.278 the camera cuts to a full-body wide shot about three metres away, pink rug and bed visible. Major event 1: at 00:02.708 she bends both knees and pulls her elbows back; at 00:03.138 she pops up onto one foot and lifts the other knee in a childish little bounce, hands near her chest. Major event 2: at 00:03.568 she lands softly and swings her hips screen-left; at 00:03.998 she swings back screen-right on the beat, her pink sleeves swinging, and holds with one hand on her chest to 00:04.428.

[Shot 3] At 00:04.858 the camera cuts to a chest-up close-up. Major event 1: at 00:05.300 she tilts her head and brings one hand to her cheek; at 00:05.740 she puffs her cheek and looks up toward the ceiling on the beat in an exaggerated childish pout. Major event 2: at 00:06.180 she snaps her eyes back to the lens; at 00:06.620 she breaks into a bright smile and drops both hands to her sides as the rebound, then bounces her shoulders once at 00:07.060.

[Shot 4] At 00:07.500 the camera cuts to a full-body shot slightly low angle. Major event 1: at 00:07.940 she lifts both hands beside her cheeks as preparation; at 00:08.380 she pops both index and middle fingers into double peace signs on the beat and tilts her head, lifting one foot slightly behind her. Major event 2: at 00:08.820 she winks and snaps the peace signs toward the lens; at 00:09.260 she rebounds upright and holds the double peace signs with a bright smile. At 00:09.700 she bounces once more and holds eye contact to the cut at 00:10.880.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the apology and arm moves; soft sneaker taps and a gentle one-foot landing on the wooden floor; a tiny hair swish on the head turns. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut and gesture.
```

---

### seg05

```text
# SEG05 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 11.06
audio_file: task/audio_cuts/seg05_00m46p16s-00m57p22s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, playing a cute fake sulk: crossed arms and turned head, a peeking cheek-puff, a soft little foot stomp and a sudden bright smile with open arms. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, springy knee bounces, playful sulky poses and warm-pink sparkle overlays on a soft pastel high-key film grade.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every crossed-arm hit, hip pop, turn and smile. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, snappy head turns, playful crossed arms, cheeky hip pops and springy knee bounces. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical chest-up close-up opens in the pink bedroom from <Picture 1>, camera about one and a half metres away. <Subject 1> faces the lens with a mock-serious expression. Major event 1: at 00:00.430 she crosses both arms over her chest and turns her head toward screen-left as preparation; at 00:00.860 she snaps her nose slightly upward with a pout on the beat, then holds the sulk. Major event 2: at 00:01.290 she peeks back toward the lens with one eye; at 00:01.720 she puffs one cheek on the beat and rebounds her shoulders with a tiny huff.

[Shot 2] At 00:02.150 the camera cuts to a full-body wide shot about three metres away, pink rug and bed behind her. Major event 1: at 00:02.580 she keeps her arms crossed and shifts her weight onto one leg; at 00:03.010 she pops her hip hard to screen-right on the beat. Major event 2: at 00:03.441 she pops the hip back to screen-left; at 00:03.871 she drops her arms and turns her body away from the lens with a little spin, then peeks over her shoulder at 00:04.301.

[Shot 3] At 00:04.731 the camera cuts to a slightly low full-body shot. Major event 1: at 00:05.161 she lifts one foot as if about to stomp; at 00:05.590 she taps the floor softly with the ball of her foot on the beat and folds her arms again, holding a fake pout. Major event 2: at 00:06.020 she turns back to face the lens and swings her hair over her shoulder; at 00:06.450 she pops both fists down by her hips on the beat, then bounces her knees twice.

[Shot 4] At 00:06.880 the camera cuts to a chest-up close-up. Major event 1: at 00:07.310 she looks down and tucks her hair behind one ear; at 00:07.740 she lifts her eyes to the lens on the beat and breaks into a bright, forgiving smile. Major event 2: at 00:08.170 she opens both arms wide toward the camera; at 00:08.600 she steps in and wraps her arms around herself in a playful self-hug on the beat, then rebounds. At 00:09.030 she lifts both hands into a heart frame over her chest; at 00:09.462 she pulls the heart toward the lens on the beat and holds it to 00:10.322, finishing with a wink at 00:10.752 to the cut at 00:11.060.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the crossed arms and quick turns; soft sneaker taps and one gentle foot tap on the wooden floor; a small hair swish on the turn. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut and gesture.
```

---

### seg06

```text
# SEG06 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 10.6
audio_file: task/audio_cuts/seg06_00m57p22s-01m07p82s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, shifting from playful sulk to sincere affection: hand over heart, open palms stepping forward, an arm-framed heart and a shy double finger-heart close-up. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, sincere heart gestures and playful warm-pink sparkle overlays on a soft pastel high-key film grade.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every step, hand gesture and turn. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, sincere chest-level hand gestures, springy knee bounces, light steps and quick turns. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical chest-up close-up opens in the pink bedroom from <Picture 1>, camera about one and a half metres away. <Subject 1> looks directly into the lens with a soft, earnest expression. Major event 1: at 00:00.122 she lifts her right hand and places it over her heart while lowering her gaze slightly as preparation; at 00:00.552 she presses her palm gently to her chest on the beat and lifts her eyes back to the lens, holding. Major event 2: at 00:00.983 she tilts her head toward screen-right; at 00:01.413 she gives one slow, sincere nod on the beat, then rebounds upright at 00:01.843 with a soft smile.

[Shot 2] At 00:02.273 the camera cuts to a full-body shot about three metres away. Major event 1: at 00:02.703 she opens both palms at waist height and takes a small step toward the camera; at 00:03.133 she opens her arms a little wider on the beat and pops one knee, then sways at 00:03.563. Major event 2: at 00:03.993 she takes another small step forward and turns her palms upward; at 00:04.423 she brings both hands to her chest on the beat and bounces gently, holding the closed hand pose to 00:04.853 as the camera pushes in.

[Shot 3] At 00:05.283 the camera cuts to a medium shot from the waist up. Major event 1: at 00:05.713 she lifts both arms overhead in a wide arc as preparation; at 00:06.143 she brings her fingertips together above her head on the beat, then curves her arms down to form a large heart shape around her face at 00:06.573 while she smiles. Major event 2: at 00:07.003 she spins a quick half-turn inside the heart frame, hair swinging; at 00:07.433 she finishes facing the lens and snaps the heart frame toward the camera on the beat, holding to 00:07.863.

[Shot 4] At 00:08.293 the camera cuts to a tight face-and-shoulders close-up. Major event 1: at 00:08.723 she lifts both hands beside her cheeks as preparation; at 00:09.154 she makes two small finger hearts and brings them close to her chin on the beat, tilting her head. Major event 2: at 00:09.584 she pushes both finger hearts toward the lens, her eyes brightening; at 00:10.015 she winks and holds the double finger-heart pose to the cut at 00:10.600.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the open arms and turn; soft sneaker taps on the wooden floor with each small step; a soft hair swish on the spin. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut and gesture.
```

---

### seg07

```text
# SEG07 — 这么可爱真是抱歉

version: keai-dance-v01
seconds: 11.38
audio_file: task/audio_cuts/seg07_01m07p82s-01m19p20s.mp3

## H3 BODY

subject_definitions:
<Subject 1>: the young woman shown in <Picture 1>; <Picture 1> is the sole visual authority for her identity, face, hairstyle, body proportions, costume and accessories, and her appearance is preserved exactly as shown. She is the only human in the film.
<Picture 1>: authority for <Subject 1>'s identity, face, long blonde hair, pink long-sleeve top, black shorts, body proportions and accessories, and for the pink bedroom setting: the same soft pink bedroom from <Picture 1> (pink bed and bedding, white shelves with figures and posters, sunlit window with pale curtains, wooden floor, pink rug, plush toys) is preserved consistently in every shot with no added locations.

summary:
A 9:16 vertical live-action dance video in the pink bedroom from <Picture 1>, closing the song with joyful open-arm bounces, a hands-frame-the-sky star-gaze gesture, a playful pout-to-spin and a final heart-frame wink held to the last frame. No singing, no lip-sync, no text, no other people or animals.

retention_analysis:
<Picture 1>: fully_preserved — the identity, face, hairstyle, body proportions, costume and accessories of <Subject 1>, and the entire pink bedroom background and room objects, are preserved exactly as shown in <Picture 1>; the same bedroom remains the setting in every shot.
<Audio 1>: fully_copy — the complete pre-cut soundtrack for this segment, used continuously and unchanged from the first frame to the last.

detailed_description:
reference_authority:
<Picture 1> — photographic authority for <Subject 1>'s identity, face, blonde hair, pink long-sleeve top, black shorts and accessories, and for the pink bedroom environment, furniture and natural daylight; it supplies no pose. The entire film is live-action photography of a real young woman in that actual bedroom; no 2D cel drawing, no illustration and no flat anime face. Its energy is a sweet, hyper-cute Japanese idol dance MV: crisp snap zooms, clean beat cuts, joyful jumps, star-gaze gestures and a warm-pink glowing heart frame on a soft pastel high-key film grade.
<Audio 1> — the complete pre-cut soundtrack for this segment; its 139.5-BPM pulse drives every bounce, step and gesture. The vocal is off-screen and belongs to <Audio 1>; <Subject 1> does not sing, mouth or lip-sync any word.

CHOREOGRAPHY STYLE:
High-cuteness Japanese idol dance with sharp beat accents, joyful arm swings, springy knee bounces, quick spins and glowing heart gestures. Every beat hit has a visible preparation, an accented hit and a rebound or deliberate hold. This style governs timing and movement only; appearance and costume come from <Picture 1>.

[Shot 1] At 00:00.000 a 9:16 vertical full-body wide shot opens in the pink bedroom from <Picture 1>, camera at chest height about three metres away. <Subject 1> stands centred with a bright smile. Major event 1: at 00:00.275 she bends her knees and swings both arms back as preparation; at 00:00.705 she jumps a small joyful hop on the beat and throws both arms open wide, then lands softly at 00:01.135 with a knee bounce. Major event 2: at 00:01.565 she steps screen-right and swings both arms across her body; at 00:01.995 she pops her chest and lifts her chin on the beat, opening her arms again, then sways back to centre at 00:02.425.

[Shot 2] At 00:02.855 the camera cuts to a chest-up close-up about one and a half metres away, the bright window behind her. Major event 1: at 00:03.285 she raises both hands in front of her eyes and looks upward through them as preparation; at 00:03.716 she opens her fingers like star-gazing hands framing the sky on the beat, eyes wide and sparkling. Major event 2: at 00:04.146 she sways her hands toward screen-left; at 00:04.576 she sways them toward screen-right on the beat and rises slightly onto her toes, holding the star-gaze pose to 00:05.006.

[Shot 3] At 00:05.436 the camera cuts to a full-body shot slightly low angle. Major event 1: at 00:05.866 she plants one hand on her hip and lifts the other finger in a mock-sulky warning; at 00:06.296 she puffs her cheek and snaps her hips screen-left on the beat. Major event 2: at 00:06.726 she breaks into a smile and steps into a quick spin; at 00:07.156 she completes the turn on the beat with her long blonde hair and pink sleeves flaring, then rebounds to centre at 00:07.586 with a hand on her chest.

[Shot 4] At 00:08.016 the camera cuts to a tight chest-up close-up. Major event 1: at 00:08.446 she lifts both hands beside her face as preparation; at 00:08.876 she curves her arms into a heart frame around her face on the beat and a soft warm-pink heart glow blooms around her, with two thin echo rings. Major event 2: at 00:09.306 she winks her right eye inside the heart frame; at 00:09.737 she pushes the heart frame toward the lens on the beat and holds, smiling, while the camera pushes in slowly. At 00:10.597 she keeps the heart frame and bright eye contact, and the warm-pink glow pulses softly to the last frame at 00:11.380.

overall_soundscape:
A quiet sunlit bedroom with a soft domestic room tone. Light cotton swishes on the jump and arm swings; soft sneaker taps and one gentle hop landing on the wooden floor; a soft hair swish on the spin. <Subject 1> makes no vocal sound beyond a quiet breathy giggle; her lips stay closed or smiling. All singing belongs to <Audio 1>.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this segment and is used in full, unchanged and unbroken from the first frame to the last. Its 139.5-BPM pulse drives every bounce, cut and gesture.
```

---
