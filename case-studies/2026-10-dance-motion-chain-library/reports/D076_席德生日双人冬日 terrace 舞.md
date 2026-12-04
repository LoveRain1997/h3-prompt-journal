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

### 1. 内容复述与叙事确认（minimax-h3-video-reverse）

- **表达类型**：动作舞蹈 + 双人情感互动展示（混合，生日向纪念片段）。
- **复述**：冬日雪后滨水露台上，两名二次元少女并肩站立——左侧浅蓝麻花辫女生穿米白针织开衫、浅蓝高领与格纹围巾；右侧深蓝短发贝雷帽女生穿灰色开衫、白毛衣与黑丝格裙。全片是一段慢节奏双人互动舞：先是各自面向镜头做指镜、头顶比心、托腮捂嘴等可爱手势，随后两人面对面牵手小步呼应，再并肩牵手缓步，最后手臂在头顶相接成拱，转身背对镜头相拥收尾。背景是水面、城市天际线与超高层塔楼，天空飘雪。目标保留：双人左右身份不互换、手势链的呼应关系、面对面→并肩→背身拥抱的队形弧线、结尾非对称/相拥收势。
- **待确认点**：①对应角色 IP 名称（画面无字幕明示）②音轨是否为生日祝福向 BGM。
- **用户答复**：未逐条回复（批量授权）。
- **复述修订记录**：无。

### 2. 取证档案（video-to-h3-prompt）

#### 2.1 媒资建档
720×1280 竖屏 9:16，h264 + AAC，24.033s；容器时长=视觉时长，无旋转元数据，无变帧率迹象。

#### 2.2 抽帧与判读记录
- 1fps 总览 24 帧覆盖全片，建立「开场手势 → 手臂律动 → 面对面牵手 → 并肩行走 → 头顶合拱 → 背身拥抱」骨架；
- 2fps 密帧 48 帧复核手势交替与牵手移步过渡；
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

### 3. 画面分析（逐段·按时间）

- 色彩体系：冬日冷蓝主调（天空/水面 ≈#9ec6e8），米白 + 中灰服装双色对冲，格纹围巾黑白灰；地面暖橙反光（≈#d8a878）与冷蓝天光对冲；全片明度中高，飘雪点缀。右上角常驻水印「得神师傅 bilibili」。
- 逐段表：

| 时间码 | 画面内容 | 构图/景别 | 色调/光线 | 质感/特效 |
|---|---|---|---|---|
| 00:00.0–00:03.5 | 开场：左女生近侧指镜；右侧双臂头顶相接比心；两人并肩靠近、托腮含笑 | 全身居中双人，平视固定 | 蓝天冷调 + 地面暖反光 | 飘雪粒子 |
| 00:03.5–00:07.5 | 双人交替托腮/捂嘴闭眼；单双臂上举侧挥，重心左右转移 | 同构图 | 冷调 | 举手臂律动 |
| 00:07.5–00:11.5 | 两人面对面，手部在胸前/面颊前呼应，随后双手相牵小步互移 | 双人面对面，全身 | 冷调 | 牵手移步 |
| 00:11.5–00:15.5 | 牵手并肩，缓步侧移后站定；两人侧望彼此 | 并肩全身 | 冷调 | 行走律动 |
| 00:15.5–00:19.5 | 并肩近身互动，手部轻触、侧头呼应 | 并肩双人 | 冷调 | 小动作呼应 |
| 00:19.5–00:23.2 | 同侧手臂头顶相接成拱；转身背对镜头，双臂环腰背相拥 | 背身双人全景 | 冷调，结尾能量回落 | 拥抱收势 |
| 00:23.2–00:24.0 | 拥抱定格至结束 | 背身近全景 | 冷调 | — |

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

- 卡点结论：手臂主动作踩 2 拍强拍；行走段为 offbeat 连续律动；结尾拥抱落在 21.86s 句尾强拍后自然收势。

### 6. 动作链（库格式 · D076-A 编号）

### D076-A1 指镜开场 + 头顶合心链(2拍|双人开场 pose)
- 入态：两人并肩直立，双臂垂于体侧 → 出态：右侧双臂上举头顶、双手在头顶相接成心拱；左侧一手指向镜头
- 分解：拍1 左侧女生前臂抬起、食指指向镜头方向，重心微移前脚；右侧女生双肩打开、双臂经体侧上举；拍2 右侧双手在头顶弯成心形轮廓，左侧收指回胸侧，两人肩颈放松含笑
- H3:`side by side, the left girl points one finger toward the camera while the right girl raises both arms overhead and curves her hands into a heart arch above her head`
- 来源：00:00.0–00:03.5s

### D076-A2 托腮捂嘴双人呼应链(2拍|互动手势·交替)
- 入态：并肩直立 → 出态：双手抬至面颊/嘴前，闭眼含笑，待下一臂律动
- 分解：两人先后（非同步）将双手抬到面颊或嘴前，掌心轻贴脸侧，腕部放松，头微侧、闭眼含笑；肩随重心左右轻移半拍，围巾毛球随动作小幅滞后摆动
- H3:`taking turns, both girls raise their hands to their cheeks or mouth, palms resting softly beside the face, eyes closed with a smile, shoulders swaying lightly with the weight shift`
- 来源：00:03.5–00:05.0s、00:07.5–00:09.0s（两次呼应）

### D076-A3 交替举臂侧挥律动链(2拍|双人手臂律动)
- 入态：手臂回落体侧 → 出态：单/双臂上举侧挥后回落，重心完成一次左右转移
- 分解：一拍一臂（或双臂）经身前向上划弧举过头顶，掌心外翻向外展开，肘软、腕自然延伸；另一拍重心换到对侧脚，双膝随拍软屈，手臂回落；左右臂交替，头部跟随手臂方向微动
- H3:`alternating arm waves, one arm at a time sweeping up overhead and opening outward with a soft elbow and relaxed wrist, weight shifting to the opposite foot with softly bent knees on the return`
- 来源：00:05.0–00:07.5s、00:09.0–00:11.5s

### D076-A4 面对面牵手移步 → 并肩牵手行走链(2–4拍|双人走位)
- 入态：面对面站立，双手在胸前相牵 → 出态：并肩牵手缓步站定，侧望彼此
- 分解：先面对面，两人双手在胸前相握，小步互移靠近，手臂保持牵拉；随后其中一人侧转，两人转为并肩，相牵的手垂在身侧，缓步侧移几步后站定，头部侧望对方；脚步为小碎步，无大跳
- H3:`facing each other, clasping hands at chest height and taking small steps toward one another, then turning side by side, hands held low at their sides, walking a few slow steps before settling and glancing at each other`
- 来源：00:07.5–00:15.5s

### D076-A5 头顶合拱 → 背身拥抱收尾链(2拍|双人收势)
- 入态：并肩近身站立 → 出态：背对镜头相拥，双臂环住对方腰背，定格
- 分解：拍1 两人同侧手臂抬起在头顶相接成拱形，身体靠近；拍2 同步转身（背对镜头），双臂分别环上对方肩背与腰侧，收拢相拥，自由肩放松，浅蓝麻花辫从肩后露出，保持拥抱定格至结束
- H3:`raising matching arms overhead to meet in an arch, then turning together so their backs face the camera, wrapping both arms around each other's back and waist, settling into a held embrace`
- 来源：00:19.5–00:24.0s

### 7. 状态表（连续性守护）

| 实体 | 状态链 |
|---|---|
| 左女生（浅蓝辫） | 米白开衫/浅蓝高领/蓝白格纹围巾/浅格裙/白丝 全片无换装；发型辫尾黑绳扎束 |
| 右女生（深蓝短发贝雷帽） | 灰开衫/白毛衣/深格纹围巾双毛球/白灰格裙/黑丝/黑靴 全片无换装；贝雷帽白色缎带常驻 |
| 队形 | 并肩(0–7.5s) → 面对面(7.5–11.5s) → 并肩牵手(11.5–19.5s) → 背身相拥(19.5–24.0s) |
| 环境 | 雪景露台/水面/天际线全程不变；飘雪粒子持续 |
| 道具 | 无手持道具；围巾毛球、发夹为静态佩戴物 |

### 8. 完整复刻提示词（Ref2VA · 建议分 2 段，每段 ≤12s）

- 模式：`Ref2VA`（人物与场景由 `<Picture 1>` 锁定；`<Video 1>` 只取动作队形与镜头行为）。
- 时长纪律：源片 24.03s 超单段上限，建议切 SEG01 00:00–00:12.0 / SEG02 00:12.0–00:24.03 两段独立生成，段内时钟各自归零，段间以牵手/侧身动作为局部钩子衔接。

**SEG01（00:00–00:12.0）**

```text
subject_definitions:

<Subject 1>: The LEFT girl in <Picture 1> — light-blue side braid with a dark hair clip, cream knit cardigan over a light-blue turtleneck, blue-and-white plaid scarf with a pom-pom, light plaid skirt, white tights. Preserve her exact chibi/anime identity, face, hairstyle and outfit.

<Subject 2>: The RIGHT girl in <Picture 1> — dark-blue short hair under a dark beret with a white ribbon, grey knit cardigan over a white sweater, dark plaid scarf with white pom-poms, grey-white plaid skirt, black tights, black boots. Preserve her exact identity, face, hairstyle and outfit.

integrated_multimodal_description:

REFERENCE AUTHORITY: <Picture 1> locks both characters' identity, appearance, outfits and the complete snowy waterfront terrace environment (wooden railing and bench, water, city skyline, supertall tower, blue sky, falling snow). <Video 1> supplies only the choreography, timing, two-person formations and the fixed camera behavior; its character models and any background are not copied.

CHOREOGRAPHY — SOURCE TIMING 00:00–00:12.0:
[00:00.0-00:03.5] The two stand side by side. The left girl raises one hand and points a finger toward the camera. The right girl opens her shoulders and sweeps both arms overhead, curving her hands into a heart arch above her head; both smile softly.
[00:03.5-00:05.0] Taking turns, they raise their hands to cheek or mouth, palms resting softly beside the face, eyes closed with a gentle smile, shoulders swaying lightly.
[00:05.0-00:07.5] Alternating arm waves: one arm sweeps up overhead and opens outward with a soft elbow and relaxed wrist, weight shifting to the opposite foot with softly bent knees on the return; the other arm follows on the next beat.
[00:07.5-00:11.5] They turn to face each other, clasp hands at chest height, and take small steps toward one another in a responding gesture, hands near their cheeks between them.
[00:11.5-00:12.0] They begin to turn side by side, hands held low, continuing into the next segment.

CAMERA: Fixed full-body two-shot at eye level, tripod-locked, no zoom, no pan, no orbit; both characters remain fully visible including feet. Environment stays exactly as <Picture 1>.

CONTINUITY: No duplicate limbs, no face swap between the two girls, no outfit transfer, no extra people, no props added. The left/right identity stays attached to its performer through every turn and overlap.
```

**SEG02（00:12.0–00:24.03）**

```text
subject_definitions:

<Subject 1>: The LEFT girl in <Picture 1> — light-blue side braid, cream cardigan, light-blue turtleneck, blue-white plaid scarf, light plaid skirt, white tights. Exact identity and outfit lock.

<Subject 2>: The RIGHT girl in <Picture 1> — dark-blue short hair, dark beret, grey cardigan, white sweater, dark plaid scarf, grey-white plaid skirt, black tights, black boots. Exact identity and outfit lock.

integrated_multimodal_description:

REFERENCE AUTHORITY: <Picture 1> locks character identity, appearance, outfits and the snowy waterfront terrace; <Video 1> supplies choreography, formations and fixed camera only.

CHOREOGRAPHY — SOURCE TIMING 00:12.0–00:24.03:
[00:12.0-00:15.5] Facing sideways side by side, the two hold hands low at their sides and take a few slow small steps, settling into a standing position while glancing at each other.
[00:15.5-00:19.5] Close side-by-side interaction: light hand touches, head turns toward each other, small responsive gestures, weight shifting gently between the feet.
[00:19.5-00:21.9] They raise their matching arms overhead to meet in an arch, drawing close together.
[00:21.9-00:24.03] They turn together so their backs face the camera, wrap both arms around each other's back and waist, and hold the embrace as the segment ends; the light-blue braid hangs over the shoulder.

CAMERA: Same fixed full-body two-shot, eye level, locked off; no camera movement; environment unchanged.

ENDING: Hold the back-to-camera embrace naturally, both faces turned toward each other inside the hug; no freeze-frame jump, no extra gesture. Preserve the two distinct left/right identities to the final frame.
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
- 索引行：`v122 | 席德生日双人冬日 terrace 舞 | 24.03s | 3D 渲染·双人互动舞 | D076-A1–A5 | reports/D076`
