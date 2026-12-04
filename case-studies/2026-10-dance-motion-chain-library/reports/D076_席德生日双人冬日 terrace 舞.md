# D076 《席德宝宝生日快乐呀》（上传者：得神师傅 bilibili）

### 0. 元数据与能力门控

| 项 | 值 |
|---|---|
| 源文件 | `d:\Users\Administrator\Downloads\席德宝宝生日快乐呀.mp4` |
| SHA-256 | `F105AC619262247749DCB57306F382C0B7FAA0D42E3C6B2109A186653D37B3E5` |
| 时长 / 画幅 / 帧率 | 24.03s / 720×1280 / 30fps（avg ≈29.99，近恒定） |
| 音轨 | AAC 48kHz 立体声，mean -10.5 dB / max -0.2 dB；onset 88 个 |
| 抽帧清单 | 总览 24 帧@1fps + 密帧 48 帧@2fps 整片 + 终核 2 张原分辨率（1.0s 开场 / 23.2s 收尾拥抱），工作副本 `work/duo-dance/v1/` |
| 工具链 | ffprobe / volumedetect / onset_probe.py / ffmpeg tile 抽帧 |
| 能力门控 | `analysis_status: COMPLETE(visual)`；`scope: visual+audio`；`audio_status: unavailable`（音轨存在，未核听歌词/曲种） |
| 确认状态 | `interaction_status: waived`（批量归档授权；复述要点随 §1 交付） |
| AIGC 总判定 | **3D 动漫渲染（MMD/UE 风格，非实拍真人）**；角色为建模二次元形象，场景为渲染雪景露台 |
| 双人车道 | **B 呼应/交替为主**，牵手段转 **C 接触锁合**，收尾拥抱 **C**；无长段领舞—候场（A） |

### 1. 内容复述与叙事确认（minimax-h3-video-reverse）

- **表达类型**：动作舞蹈 + 双人情感互动展示（混合，生日向纪念片段）。
- **复述**：冬日雪后滨水露台上，两名二次元少女并肩而立——左侧浅蓝麻花辫女生穿米白针织开衫、浅蓝高领与格纹围巾；右侧深蓝短发贝雷帽女生穿灰色开衫、白毛衣与黑丝格裙。全片慢节奏双人互动舞：开场两人交替做指镜、头顶比心、托腮捂嘴等可爱手势；随后面对面牵手小步呼应，再并肩牵手缓步；最后手臂在头顶相接成拱，转身背对镜头相拥收尾。背景为水面、城市天际线与超高层塔楼，天空飘雪。目标保留：双人左右身份不互换、手势交替的先后关系、面对面→并肩→背身拥抱的队形弧线、结尾相拥收势。
- **待确认点**：①对应角色 IP 名称（画面无字幕明示）②音轨是否为生日祝福向 BGM。
- **用户答复**：未逐条回复（批量授权）。
- **复述修订记录**：v2 车道复核后修订——开场非一人独舞一人候场，而是两人交替起手；中段牵手属接触锁合，非独立上身 routine。

### 2. 取证档案（video-to-h3-prompt）

#### 2.1 媒资建档
720×1280 竖屏 9:16，h264 + AAC，24.033s；容器时长=视觉时长，无旋转元数据，无变帧率迹象。

#### 2.2 抽帧与判读记录
- 1fps 总览 24 帧建立「开场交替手势 → 交替挥臂 → 面对面牵手 → 并肩行走 → 近身互动 → 头顶合拱 → 背身拥抱」骨架；
- 2fps 密帧 48 帧复核手势交替先后与牵手移步过渡；
- 终核帧 1.0s（双人站姿+右侧 overhead heart）、23.2s（背身拥抱，浅蓝麻花辫过肩、双臂环腰背）；
- 总览与密帧时间码一致，无帧漂移。

#### 2.3 音频取证
- ref_tempo：99.4 BPM（autocorr，仅参考）
- 强拍表：0.27S 1.46S 2.67H 3.87S 4.17S 4.47S 5.06H 6.27H 7.47H 8.66S 9.87H 11.06S 12.26S 13.47S 14.37H 14.66S 14.97H 15.27H 15.86H 16.46H 17.07S 17.67H 18.26S 18.87H 19.46H 20.67S 21.86S
- 二分判别：强拍中位间距 ≈1.20s → 读法 A 100 BPM（强拍=2 拍，beat 0.60s）/ 读法 B 50 BPM（强拍=4 拍）→ 采纳 **≈100 BPM [中置信]**，动作链以 2 拍为单元
- 格拟合：手臂举高、牵手移步等主动作与 1.2s 强拍簇基本吻合；结尾拥抱段（21.86s 后）能量回落，对应收势
- BPM 最终结论：≈100 BPM [中]；未核听旋律，提示词以时间码锚点为主、不写曲种

#### 2.4 AIGC 判定（帧证据链）
- 结论：**3D 渲染动漫片**（非真人实拍，亦非 AI 视频生成）。
- 证据：①人物为统一二次元建模比例，面部/发饰跨帧一致，无真人皮肤纹理与毛孔 ②针织面料、围巾毛球、裙摆格纹为材质渲染质感，雪粒为粒子层 ③露台木板、栏杆、水面倒影与天际线为静态渲染布景，光影柔和统一 ④无 morph 鬼影、纹理熔融、肢体断裂等 AI 生成伪影；动作连续平滑符合骨骼绑定动画特征。反证排查：未发现实拍噪点、自然皮肤高光与真实衣物褶皱随机性。

### 3. 画面分析（逐段·按时间·含车道）

- 色彩体系：冬日冷蓝主调（天空/水面 ≈#9ec6e8），米白 + 中灰服装双色对冲，格纹围巾黑白灰；地面暖橙反光（≈#d8a878）与冷蓝天光对冲；全片明度中高，飘雪点缀。右上角常驻水印「得神师傅 bilibili」。
- 双人车道时间轴（L=浅蓝辫 Subject 1，R=贝雷帽 Subject 2）：

| 时间码 | 车道 | L（浅蓝辫·米白开衫） | R（贝雷帽·灰开衫） | 队形/朝向 | 光线/质感 |
|---|---|---|---|---|---|
| 00:00.0–00:01.0 | B 交替 | 前臂抬起、食指指向镜头，重心前脚，另一手回落 | 双肩打开，双臂上举头顶相接成心拱，立定 | 并排正面，L 略靠前 | 冷蓝 + 地面暖反光，飘雪 |
| 00:01.0–00:03.0 | B 呼应 | 手收胸侧，侧头看 R，闭眼含笑 | 手收至胸前/脸侧，头微侧回应 | 并排→靠近 | 冷蓝 |
| 00:03.0–00:05.0 | B 交替 | 一手抬至嘴前，另一手交叠胸前 | 双手合拢捂在嘴前，闭眼笑 | 面对面靠近 | 冷蓝 |
| 00:05.0–00:07.0 | B 交替挥臂 | 单臂低抬跟随，重心左右转移，膝软屈 | 双臂上举侧挥展开，重心换到对侧脚 | 并排正面 | 冷蓝 |
| 00:07.0–00:09.0 | B 呼应 | 手抬至脸侧，头转向 R | 手近颊，转肩向 L 回应 | 面对面 | 冷蓝 |
| 00:09.0–00:12.0 | C 牵手 | 胸前伸手与 R 相牵，小步互移 | 牵住 L 手，小步靠近 | 面对面 | 冷蓝 |
| 00:12.0–00:15.0 | C 牵持有互动 | 相牵的手在胸前轻抬，侧头 | 呼应抬手，身体微倾 | 面对面→并排过渡 | 冷蓝 |
| 00:15.0–00:18.0 | C 牵手行走 | 牵手垂于身侧，缓步侧移，侧望 R | 牵手同行，步点跟随 | 并肩 | 冷蓝 |
| 00:18.0–00:20.0 | B 近身互动 | 手抬向 R 肩胸侧，头靠近 | 侧身承接，手近 L 臂 | 并肩近身 | 冷蓝 |
| 00:20.0–00:21.5 | B 合拱 | 同侧手臂上举与 R 头顶相接成拱，一腿后抬 | 同侧手臂上举合拱，重心立定 | 并排正面 | 冷蓝 |
| 00:21.5–00:23.2 | C 拥抱收尾 | 转身背对镜头，双臂环 R 腰背，辫尾过肩 | 同步转身，双臂环 L 肩背腰侧 | 背身相拥 | 冷蓝，能量回落 |
| 00:23.2–00:24.0 | C 定格 | 保持拥抱 | 保持拥抱 | 背身相拥 | — |

### 4. 运镜流程时间轴（相机状态机）

- 分流结论：**A 一镜到底**。固定机位全身双人全景，全程无推拉摇移、无切点；人物在画面内自行完成面对面/并肩/背身的队形变化。
- 逐镜表：`00:00–24.03s | 全身双人全景 | 机位锁定，平视，距离覆盖头顶到脚面 | 无运镜 | 队形变化全部由人物走位完成 | 转场机制：无剪辑转场，段内连续`
- 转场机制归类：镜内连续走位（面对面→并肩→背身），无硬切/甩镜/morph。

### 5. 节奏分析

- BPM 网格：**≈100 BPM [中]**，beat 0.60s，强拍（2 拍）1.20s；锚点行 0.27 / 1.46 / 2.67 / 3.87 / 5.06 / 6.27 / 7.47 / 8.66 / 9.87 / 11.06 / 12.26 / 13.47 / 14.66 / 15.86 / 17.07 / 18.26 / 19.46 / 20.67 / 21.86s。
- onset↔画面对账表：

| 动作锚点 | 最近 onset | 偏差 | 判定 |
|---|---|---|---|
| 开场比心/指镜（0.3–2.7s） | 0.27S / 1.46S / 2.67H | <0.2s | 踩拍 ✓ |
| 举臂挥手簇（5.0–8.7s） | 5.06H / 6.27H / 7.47H / 8.66S | <0.2s | 踩拍 ✓ |
| 面对面牵手移步（9.9–13.5s） | 9.87H / 11.06S / 12.26S / 13.47S | <0.2s | 踩拍 ✓ |
| 并肩行走（14.4–17.1s） | 14.66S / 15.86H / 17.07S | <0.3s | 边缘踩拍（行走为连续律动，非重拍动作） |
| 头顶合拱+拥抱（18.3–21.9s） | 18.26S / 19.46H / 20.67S / 21.86S | <0.3s | 收尾动作挂句尾强拍 ✓ |

- 卡点结论：手臂主动作踩 2 拍强拍；交替呼应段两人错半拍；行走段为 offbeat 连续律动；结尾拥抱落在 21.86s 句尾强拍后自然收势。

### 6. 动作链（库格式 · D076-A 编号 · 分 Subject 车道）

### D076-A1 指镜开场 + 头顶合心交替链(2拍|B 交替·双人开场 pose)
- 入态：两人并肩直立，双臂垂于体侧 → 出态：R 双臂上举头顶成心拱；L 一指指向镜头后回落胸侧
- 分解（L）：拍1 前臂抬起、食指指向镜头方向，重心微移前脚；拍2 收指回胸侧，侧头含笑。
- 分解（R）：拍1 双肩打开、双臂经体侧上举；拍2 双手在头顶弯成心形轮廓，立定。
- H3:`Subject 1 (left) raises one forearm and points a finger toward the camera with weight on the front foot, then draws the hand back to her chest and turns her head aside with a soft smile. Subject 2 (right) opens her shoulders and sweeps both arms overhead, curving her hands into a heart arch above her head, holding steady.`
- 来源：00:00.0–00:01.0s

### D076-A2 托腮捂嘴双人呼应链(2拍|B 呼应·交替)
- 入态：并肩直立 → 出态：两人双手抬至面颊/嘴前，闭眼含笑，待下一臂律动
- 分解（L）：手抬至嘴前，另一手交叠胸前，头微侧、闭眼含笑；肩随重心左右轻移半拍。
- 分解（R）：双手合拢捂在嘴前，闭眼笑，头向 L 微倾；围巾毛球随动作小幅滞后摆动。
- H3:`Subject 1 rests one hand near her mouth with the other arm folded across her chest, head tilted aside, eyes closed in a smile. Subject 2 cups both hands over her mouth, eyes closed, leaning her head slightly toward Subject 1; scarf pom-poms lag softly behind the arm movement.`
- 来源：00:01.0–00:05.0s

### D076-A3 交替举臂侧挥律动链(2拍|B 交替)
- 入态：手臂回落体侧 → 出态：单/双臂上举侧挥后回落，重心完成一次左右转移
- 分解（R 先发起）：一拍一臂（或双臂）经身前向上划弧举过头顶，掌心外翻向外展开，肘软、腕自然延伸；另一拍重心换到对侧脚，双膝软屈，手臂回落。
- 分解（L 错半拍跟随）：R 挥臂后半拍，L 单臂低抬跟随，重心同侧转移，膝随拍软屈；头部跟随手臂方向微动。
- H3:`Subject 2 initiates: one arm at a time sweeps up overhead and opens outward with a soft elbow and relaxed wrist, then weight shifts to the opposite foot with softly bent knees on the return. Half a beat behind, Subject 1 follows with a lower single-arm lift, matching the same weight shift and knee softening, her head turning after the arm direction.`
- 来源：00:05.0–00:07.0s、00:07.0–00:09.0s

### D076-A4 面对面牵手移步 → 并肩牵手行走链(2–4拍|C 接触锁合·牵手)
- 入态：面对面站立，双手在胸前相牵 → 出态：并肩牵手缓步站定，侧望彼此
- 分解（共享接触）：两人双手在胸前相握，手臂保持牵拉；先面对面小步互移靠近，随后其中一人侧转，两人转为并肩，相牵的手垂在身侧，缓步侧移几步后站定。
- 分解（L）：伸手牵住 R，小步靠近后随 R 转向并肩，行走时侧头望 R。
- 分解（R）：牵住 L 手承接靠近，转身领出并肩方向，步点与 L 对齐。
- H3:`Locked in clasped hands: Subject 1 reaches out and takes Subject 2's hands at chest height; the two take small steps toward each other while holding the clasp, then turn side by side, hands held low at their sides, walking a few slow steps before settling; Subject 1 glances sideways at Subject 2, Subject 2 leads the turn into the shared side-by-side line.`
- 来源：00:09.0–00:18.0s

### D076-A5 头顶合拱 → 背身拥抱收尾链(2拍|C 拥抱收尾)
- 入态：并肩近身站立 → 出态：背对镜头相拥，双臂环住对方腰背，定格
- 分解（L）：同侧手臂抬起在头顶与 R 相接成拱，一腿后抬；随后转身背对镜头，双臂环上 R 腰背，麻花辫从肩后露出，保持拥抱定格。
- 分解（R）：同侧手臂抬起合拱，重心立定；同步转身，双臂分别环上 L 肩背与腰侧，收拢相拥，自由肩放松。
- H3:`Both raise their matching arms overhead to meet in an arch; Subject 1 lifts one leg back, Subject 2 holds her weight steady. They turn together so their backs face the camera: Subject 1 wraps both arms around Subject 2's back and waist, her braid hanging over the shoulder; Subject 2 wraps an arm over Subject 1's shoulder and back and one around her waist. The embrace holds to the final frame.`
- 来源：00:18.0–00:24.0s

### 7. 状态表（连续性守护）

| 实体 | 状态链 |
|---|---|
| Subject 1（浅蓝辫） | 米白开衫/浅蓝高领/蓝白格纹围巾/浅格裙/白丝 全片无换装；发型辫尾黑绳扎束 |
| Subject 2（深蓝短发贝雷帽） | 灰开衫/白毛衣/深格纹围巾双毛球/白灰格裙/黑丝/黑靴 全片无换装；贝雷帽白色缎带常驻 |
| 队形 | 并肩(0–3s) → 面对面靠近(3–9s) → 面对面牵手(9–12s) → 并肩牵手(12–18s) → 并肩近身(18–20s) → 背身相拥(20–24.0s) |
| 环境 | 雪景露台/水面/天际线全程不变；飘雪粒子持续 |
| 道具 | 无手持道具；围巾毛球、发夹为静态佩戴物 |

### 8. 完整复刻提示词（Ref2VA · 建议分 2 段，每段 ≤12s）

- 模式：`Ref2VA`（人物与场景由 `<Picture 1>` 锁定；`<Video 1>` 只取动作队形与镜头行为）。
- 时长纪律：源片 24.03s 超单段上限，建议切 SEG01 00:00–00:12.0 / SEG02 00:12.0–00:24.03 两段独立生成，段内时钟各自归零，段间以牵手/侧身动作为局部钩子衔接。

**SEG01（00:00–00:12.0）**

```text
subject_definitions:

<Subject 1>:
The LEFT girl in <Picture 1> — light-blue side braid with a dark hair clip, cream knit cardigan over a light-blue turtleneck, blue-and-white plaid scarf with a pom-pom, light plaid skirt, white tights. Preserve her exact chibi/anime identity, face, hairstyle and outfit.

<Subject 2>:
The RIGHT girl in <Picture 1> — dark-blue short hair under a dark beret with a white ribbon, grey knit cardigan over a white sweater, dark plaid scarf with white pom-poms, grey-white plaid skirt, black tights, black boots. Preserve her exact identity, face, hairstyle and outfit.

integrated_multimodal_description:

REFERENCE AUTHORITY:
<Picture 1> locks both characters' identity, appearance, outfits and the complete snowy waterfront terrace environment (wooden railing and bench, water, city skyline, supertall tower, blue sky, falling snow). <Video 1> supplies only the choreography, timing, two-person formations and the fixed camera behavior; its character models and any background are not copied.

CHARACTER MAPPING:
Subject 1 stays the left braided girl, Subject 2 stays the right beret girl. Identity never swaps, including during face-to-face turns and overlap.

CHOREOGRAPHY — SOURCE TIMING 00:00–00:12.0:

[00:00.0-00:01.0] Alternating opening. Subject 1 raises one forearm and points a finger toward the camera, weight on the front foot, then draws the hand back to her chest. Subject 2 opens her shoulders and sweeps both arms overhead, curving her hands into a heart arch above her head, holding steady.
[00:01.0-00:03.0] Responsive exchange. Subject 1 draws her hand to her chest and turns her head toward Subject 2, eyes closed with a soft smile. Subject 2 brings her hands near her own chest/face and tilts her head in reply.
[00:03.0-00:05.0] Alternating face gestures. Subject 1 rests one hand near her mouth, the other arm folded across her chest, head tilted aside. Subject 2 cups both hands over her mouth, eyes closed in a smile, leaning slightly toward Subject 1.
[00:05.0-00:07.0] Alternating arm waves, Subject 2 leads half a beat first: she sweeps an arm up overhead and opens outward with a soft elbow and relaxed wrist, weight shifting to the opposite foot with bent knees; half a beat behind, Subject 1 follows with a lower single-arm lift and matching weight shift, her head turning after the arm.
[00:07.0-00:09.0] Face-to-face response. Subject 1 raises a hand to her cheek and turns her torso toward Subject 2; Subject 2 answers with a hand near her cheek and a shoulder turn toward Subject 1.
[00:09.0-00:12.0] Clasped hands, approach: Subject 1 reaches out and takes Subject 2's hands at chest height; the two take small steps toward each other while holding the clasp, remaining face to face.

MOVEMENT QUALITY:
Fluid, playful, elegant. Movements originate from shoulders, flow through elbows and wrists, finish with naturally relaxed hands. Scarf pom-poms lag softly behind arm movement.

CAMERA:
Fixed full-body two-shot at eye level, tripod-locked, no zoom, no pan, no orbit; both characters remain fully visible including feet. Environment stays exactly as <Picture 1>.

DUET GUARDRAIL:
Do not force the two into mirrored synchronized unison; preserve the call-and-response offsets and who leads each gesture. No extra dancer, no duplicated limbs, no face swap, no costume transfer.

SEGMENT ENDING:
End holding clasped hands face to face, mid small step, flowing into the next segment.
```

**SEG02（00:12.0–00:24.03）**

```text
subject_definitions:

<Subject 1>:
The LEFT braided girl in <Picture 1> — light-blue side braid, cream cardigan, light-blue turtleneck, blue-white plaid scarf, light plaid skirt, white tights. Exact identity and outfit lock.

<Subject 2>:
The RIGHT beret girl in <Picture 1> — dark-blue short hair, dark beret, grey cardigan, white sweater, dark plaid scarf, grey-white plaid skirt, black tights, black boots. Exact identity and outfit lock.

integrated_multimodal_description:

REFERENCE AUTHORITY:
<Picture 1> locks character identity, appearance, outfits and the snowy waterfront terrace; <Video 1> supplies choreography, formations and fixed camera only.

CHARACTER MAPPING:
Subject 1 remains the braided girl, Subject 2 remains the beret girl; no identity swap through the turn and back-view embrace.

CHOREOGRAPHY — SOURCE TIMING 00:12.0–00:24.03:

[00:12.0-00:15.0] From clasped hands, the held hands lift lightly between their chests; Subject 1 turns her head sideways, Subject 2 raises a hand in reply with a slight torso lean, turning together toward a side-by-side line.
[00:15.0-00:18.0] Side-by-side walk while holding hands low at their sides; both take slow small side steps, Subject 1 glancing sideways at Subject 2, Subject 2 matching the step pace.
[00:18.0-00:20.0] Close side-by-side interaction: Subject 1 raises a hand toward Subject 2's shoulder/chest and leans her head close; Subject 2 turns sideways to receive, her hand near Subject 1's arm.
[00:20.0-00:21.5] Both raise their matching arms overhead to meet in an arch; Subject 1 lifts one leg back, Subject 2 holds her weight steady.
[00:21.5-00:24.03] They turn together so their backs face the camera. Subject 1 wraps both arms around Subject 2's back and waist, braid hanging over the shoulder; Subject 2 wraps an arm over Subject 1's shoulder/back and one around her waist. The embrace holds to the final frame.

CAMERA:
Same fixed full-body two-shot, eye level, locked off; no camera movement; environment unchanged.

DUET GUARDRAIL:
Keep the clasped-hand contact as one shared hold; do not invent independent torso routines for either girl inside the embrace. Preserve the original back-view closed embrace; do not resolve it into a shared front-facing generic pose. No extra people, no duplicated or fused limbs.

ENDING:
Hold the back-to-camera embrace naturally; both faces turned toward each other inside the hug; no freeze-frame jump, no extra gesture. Preserve the two distinct left/right identities to the final frame.
```

### 9. 声音结论与原声交接

```yaml
audio_status: unavailable   # 音轨存在，未核听内容/曲种
method: postproduction_copy
route_maps:
  - {source_range: [0.0, 24.03], assembly_range: [0.0, 24.03], copies: 1}
sync_risks:
  - BPM ≈100 为 onset 中置信估计，复刻时以动作时间码为准，不强行写死节拍数
  - 口型未核听，不写 lip-sync；生日祝福类台词是否存在待听音确认
  - 交替呼应段两人错半拍，分段提示词已按 Subject 分块，生成后需核对谁先动
```

### 10. 推测项与缺口清单

| 推测/缺口 | 证据通道缺失 | 补齐方法 |
|---|---|---|
| 角色对应 IP / 姓名 | 画面无字幕、无角色名标注 | 用户提供或按图鉴识图 |
| 音轨曲种与歌词 | 未核听 | 听音 ASR 或用户说明 |
| BPM 100 格拟合未二次手核 | 强拍 27 个、未做网格残差复算 | onset_probe 二次跑 + 手核拍间距 |
| 露台具体地点 | 背景为渲染场景，无地标可读 | 不影响复刻 |

### 11. 库引用登记

- 动链：D076-A1 – D076-A5（已入本档案动作索引；旧 K 号体系不再新拆）
- 片编号：片 v122
- 报告文件：`reports/D076_席德生日双人冬日 terrace 舞.md`
- 索引行：`v122 | 席德生日双人冬日 terrace 舞 | 24.03s | 3D 渲染·双人交替/牵手舞 | D076-A1–A5 | reports/D076`
