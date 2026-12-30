# 《月夜圣诞舞厅》双人舞 · 25 段 / 36 Job 整曲编舞（100 BPM · 292.16s）

<p align="center">
  <img src="./images/picture-1-misaka-rose-gown.png" width="320" alt="美琴金橙玫瑰礼服与圣诞舞厅参考">
</p>

> 一支 **292.16 秒（7012 帧 / 292.167s）、25 段、36 个独立 Job、9:16 竖屏、100 BPM** 的圣诞舞厅双人舞：美琴是发起者与稳定轴，黑子是半拍回应者。全曲按序曲、两段主歌、两遍副歌、间奏、桥段、终副歌与回礼推进；开灯为两张角色参考图的全彩盛装，关灯切掉正面主光，用左侧圣诞树灯与右侧烛台做暖金逆光，把两人压成真实背光下的深暗人体轮廓。完整提示词见 [`prompt.md`](./prompt.md)，参考图见 [`images/`](./images/)，输入参数见 [`parameters/`](./parameters/)。

## 项目概览

| 项目 | 说明 |
|---|---|
| 作品名 | 月夜圣诞舞厅 · 双人舞（Misaka × Kuroko） |
| 画幅 / 清晰度 | 9:16 竖屏；成片实际 **768×1376**，24fps |
| 音乐 | `master.mp3`，292.160s，100 BPM，4/4；0.6s 一拍，反拍提脚，落跟让膝头继续呼吸 |
| 分段 | **25 段 / 36 个 Job**：16 个单 Job 段 + 9 个双 Job 段（SEG24 为三 Job），按舞句与真实段落边界拆分 |
| 表演者 | `<Picture 1>` 美琴：短棕发、侧玫瑰、金橙层叠玫瑰礼服、金鞋；`<Picture 2>` 黑子：双马尾、兔耳、红白金格裙、红鞋、格纹蝴蝶结腕套 |
| 场景与光色 | 左树灯 / 右烛墙 / 上方圆月窗 / 抛光地板暖反射；全彩为中性暖白高调，暗场为暖金边黑色胴体轮廓 |
| 生成方式 | ComfyUI Ref2VA，`court_max_2.api.json`；36 个 Job 独立生成、不共享首帧，各自绑定预切 `<Audio 1>` |
| 声音与对齐 | Job 级音频 DTW 对齐 36/36 `aligned`，速度范围 0.9936–1.0116×，无回退；原始音乐连续母带 292.160s |
| 成片 | 7012 帧 / 292.167s / 24fps / 768×1376，36/36 Job 用于交付 |

## Inputs（输入）

| 文件 | 槽位 | 权责与使用范围 |
|---|---|---|
| [`images/picture-1-misaka-rose-gown.png`](./images/picture-1-misaka-rose-gown.png) | `<Picture 1>` | **美琴身份、发型、完整服装、鞋履与光色参照**（941×1672）：短棕发、侧边玫瑰、金橙层叠礼服（短前摆 / 拖尾后摆）、金鞋。只锁身份与造型，不锁参考站姿、裁切与背景。用于 29 个 Job。 |
| [`images/picture-2-kuroko-bunny-dress.png`](./images/picture-2-kuroko-bunny-dress.png) | `<Picture 2>` | **黑子身份、发型、完整服装、鞋履与光色参照**（941×1671）：双马尾、成对兔耳、红白金格裙、红蝴蝶结、格纹蝴蝶结腕套、红鞋。参考图手腕只有格纹腕套，没有手表；用于 27 个 Job。 |
| 每段预切 `<Audio 1>`（36 份） | `<Audio 1>` | 母带 `master.mp3` 按各 Job 时间窗预切的成片混音 / H3 独立驱动双版本 WAV；每段自首帧至末帧 `fully_copy`，不变速、不循环、不重切 |
| 离线参考视频（仅分析，不绑定） | — | 6 段圣诞换装、独舞重心、近景视线、暖光上扬、开灯 / 关灯剪影、换装亮相参考；只用于机制与氛围分析，不传入 `<Video>` 槽 |

- 全片只使用两名表演者，`<Subject 1>` 对应美琴、`<Subject 2>` 对应黑子；脸部一律只引用目标参考图，不写五官与脸型。
- 场景不绑定 `<Picture 3>`，全部由提示词中的固定空间描述锁定：左侧亮树、右侧烛墙、正上方圆月窗、抛光地板反射。
- 全片不绑定 `<Video>`，翻拍参考只保留可辨识的动作动机、构图或灯光机制，所有动作重新编舞。

## 输入参数文件（parameters/）

| 文件 | 作用与关键内容 |
|---|---|
| [`parameters/creative_context.json`](./parameters/creative_context.json) | 创作意图与用户约束：整曲 4 分 52 秒原创双人舞为第一主轴；开灯全彩 / 关灯真实逆光轮廓；6 段参考视频只作第二层叠加 |
| [`parameters/art-direction.json`](./parameters/art-direction.json) | 导演构思：100 BPM 四拍重心、美琴长弧与黑子半拍回应、近身全身构图、暗场逆光规则、8 个明暗切换 Job 与全片情绪弧线 |
| [`parameters/reference-map.json`](./parameters/reference-map.json) | 两张身份图的槽位、权责、保留 / 禁止项与逐 Job 作用域 |
| [`parameters/music-analysis.json`](./parameters/music-analysis.json) | 全曲音乐分析：100 BPM（置信 0.93）、4/4、0.6s 一拍、11 个段落解读、乐句与切段依据 |
| [`parameters/dance-composition.json`](./parameters/dance-composition.json) | 编舞母稿：各段舞句、动作机制、入态 / 出态、动作来源与音乐落点 |
| [`parameters/storyboard.json`](./parameters/storyboard.json) | 25 段 / 36 Job 的分镜时间轴、Shot 边界、衔接状态与逐 Job 时长 |
| [`parameters/segment-plan.json`](./parameters/segment-plan.json) | 段落计划：音乐段、音频切片边界、Job 切分与持续时长 |
| [`parameters/build-config.json`](./parameters/build-config.json) | 构建配置：参考槽、音频切片、每 Job 目标时长与 36 个独立 Ref2VA 场景 |
| [`parameters/creative_decisions.json`](./parameters/creative_decisions.json) | 关键创作决策：明暗动机、手势与道具边界、构图与镜头约束、回礼与脚边金环位置 |

## 25 段 / 36 Job 结构

| 段 | 总时长 | Job | 标题 |
|---|---:|---|---|
| SEG01 | 12.320s | `SEG01-J01` / `SEG01-J02` | Invitation / Echo |
| SEG02 | 11.402s | `SEG02-J01` / `SEG02-J02` | The space between / First light |
| SEG03 | 10.340s | `SEG03` | Rose on the turn |
| SEG04 | 11.261s | `SEG04` | A reply from the right |
| SEG05 | 10.501s | `SEG05` | Two rebounds |
| SEG06 | 13.041s | `SEG06-J01` / `SEG06-J02` | Room for an answer / First shared step |
| SEG07 | 14.001s | `SEG07-J01` / `SEG07-J02` | Folded wings / Unfurl |
| SEG08 | 10.600s | `SEG08-J01` / `SEG08-J02` | Suspended / Gold wings |
| SEG09 | 10.729s | `SEG09` | Crossed sweep |
| SEG10 | 13.773s | `SEG10` | Two axes |
| SEG11 | 13.761s | `SEG11` | Figure eight |
| SEG12 | 11.541s | `SEG12` | Winter portrait |
| SEG13 | 12.581s | `SEG13` | The red knot |
| SEG14 | 11.420s | `SEG14` | Against the beat |
| SEG15 | 11.861s | `SEG15-J01` / `SEG15-J02` | Return signal / Counterpoint |
| SEG16 | 10.201s | `SEG16` | A moving axis |
| SEG17 | 9.741s | `SEG17` | A quiet glance |
| SEG18 | 10.660s | `SEG18` | Passing the turn |
| SEG19 | 11.521s | `SEG19` | One traveling turn |
| SEG20 | 12.801s | `SEG20-J01` / `SEG20-J02` | Waiting / The question |
| SEG21 | 12.901s | `SEG21-J01` / `SEG21-J02` | The answer / Full bloom |
| SEG22 | 12.561s | `SEG22` | The ceiling opens |
| SEG23 | 9.102s | `SEG23-J01` / `SEG23-J02` | Follow the glance / Catch the glance |
| SEG24 | 11.900s | `SEG24-J01` / `SEG24-J02` / `SEG24-J03` | Remember / One silent bar / Together |
| SEG25 | 11.640s | `SEG25` | Curtain call |

## 核心方法

### 1. 全曲 292 秒的完整编舞弧线

以整首 100 BPM 长歌为唯一主轴，按 11 个音乐段落推进：

1. **序曲**：月窗像舞池另一边的观众；先见脚下重量，再看邀舞的手。
2. **Verse 1**：腕从胸前解开到指尖，错拍展开如蒲公英，脚向光走。
3. **Verse 2**：斜线追逐风的方向，跨过门槛才敢伸手。
4. **Chorus I**：第一次副歌只走半圈，伸向观众的手给摄影机留出回应的空位。
5. **间奏**：音头交给脚跟，独舞轨迹织出八字，空间代替舞伴。
6. **Verse 3**：相同种子手势换成逆行交叉步，从柔软变成有主见。
7. **Verse 4**：借失衡蹬地回弹，已能逆风行进。
8. **Chorus II**：第二遍换黑子牵着镜头，脚底重音上行到肩胛，逆向追拍打开整个圆。
9. **Bridge**：把舞圈收至脚尖那么小，目光避开后再抬起，先憋住欲飞的力量。
10. **Final Chorus**：回到最初轴线，先走大圆再让手掌靠近月亮，最后一转把裙摆铺成月轮。
11. **回礼**：把邀舞的手收回裙边，向观众行完整回礼。

美琴承担长弧、发起与稳定轴；黑子用半拍回应、提前发动脚跟或反向拧转；独舞段用腕线与眼神隔镜对答，双人段从错半拍走向同起同落。

### 2. 开灯全彩 / 关灯真实逆光影调

暗场不是后期剪影，也不是蓝白过曝，而是同一个圣诞舞厅里真实改变照明条件：

- 切掉正面主光，全部实用光留在人物身后；曝光锁在明亮窗格，树灯与烛焰只照亮后景。
- 人物挡住窗户，身体在逆光中形成深暗剪影；轮廓沿真实头、颈、肩、躯干、腰、髋、手臂、腿与脚连续走，没有服装体积外轮廓。
- 头发融入阴影，只保留兔耳、玫瑰、鞋型与鞋跟的可辨轮廓；内部无五官、材质纹理、描边或装饰高光。
- 暗场由独立 Job 承担：`SEG01-J02`、`SEG02-J02`、`SEG07-J02`、`SEG08-J02`、`SEG20-J02`、`SEG21-J02`、`SEG24-J02`、`SEG24-J03`；明暗之间只做同轴姿态、同受力方向的零帧硬切。
- 全彩段统一锁定中性暖白高调曝光：肤色自然、红格裙与金橙裙颜色饱满，树灯烛火只做背景层次，不加琥珀滤镜、不压暗、不做负片 / 换装溶解。

### 3. 近身全身构图与物理机位

- 以胸高 50mm 的近身满幅全身为主：头到脚约占画面 90%，头顶含头饰留约 5%，脚底留约 3%，只留一线地面。
- 正面回到近身近景；摇臂只在转背后短暂展宽；大环绕以支撑脚为轴，双人同侧回位。
- 动作与摄影机共用一条局部时钟：脚下触地、手臂制动、视线与织物遮挡决定景别和镜头落点；镜头不替身体完成动作。
- 金环只在 `SEG24–SEG25` 脚边最下缘出现，作为终段与回礼的光线回应，不扩展为全片特效。

### 4. 25 段 / 36 Job：每段独立自包含

- 全片 36 个 Job 都完整包含 `subject_definitions / summary / retention_analysis / detailed_description / overall_soundscape / non_diegetic_music` 六个字段。
- 每个 Job 的段内时间码从 `00:00.000` 重新起算，只绑定自己的 `<Audio 1>` 与两张角色图的对应槽位。
- Job 切分服从舞句与段落边界，而不是按固定 15 秒机械切：最短 `SEG24-J01` 为 0.917s，最长单 Job 约 14.4s；跨暗场 / 亮场切换、转背展宽与副歌重音处优先拆 Job。
- 不共享首帧、不依赖 AddGuide 跨段接力；跨段动势靠入态 / 出态、边界姿态和动作方向在提示词中接住。

### 5. Job 级音频对齐与连续母带

- 采用 Native Duration First：设计时长是目标而不是硬裁切帧数；每个 Job 生成后，用 H3 原生音轨与该 Job 的原始音乐切片做带约束 DTW / 事件匹配。
- 得到单调、连续、平滑的时间映射后，只对局部视频做小幅变速；最终全片 36/36 `aligned`，速度范围 **0.9936–1.0116×**，无 `fallback`、无人工复核挂起。
- 对齐后的 36 段按时间轴拼接，音轨统一换成原始音乐母带连续封装，避免逐段重新编码造成节拍漂移；成片 7012 帧 / 292.167s，母带 292.160s。

### 6. 只写参考图真实存在的配饰与动作宾语

- 全片身份只来自两张参考图：美琴的短棕发、侧玫瑰、金橙礼服、金鞋；黑子的双马尾、兔耳、红白金格裙、格纹蝴蝶结腕套、红鞋。
- 黑子的手腕在参考图里只有格纹蝴蝶结腕套，没有手表。`SEG23-J02` 初版提示词写了 `points her left index finger to her left wrist as if checking the time`，把不存在的“手表”作为动作宾语，模型据此生成了黑色腕表，并把 5.1 秒写成接腕、拍肩、掸手、看表、点地、小转圈、后仰、摊掌的孤立手势清单。
- 修正方式是三层一起做：删掉全部“看表 / 指腕”动作；在 Subject 1 写清 `bare wrists with only her red-and-white plaid bow cuffs` 的正向锚定；把整段重写为一条连续重心路径（右脚承重起势 → 左脚开步 → 左前掌半转 → 右脚承重定势 → 左臂扫开摊掌），以摊掌线接住下一段的暗场剪影起势。
- 重生成后，对 263.50–268.50s 做每 0.25 秒密帧复核：腕部无黑色腕表，动作连续，摊掌线与下一段双人剪影接缝成立。

### 7. 视觉验收必须按 Job 看密帧

- 最终验收不能只看每 3 秒一格的概览或只看几个接缝：概览会漏掉 5 秒左右的配饰漂移与碎动作。
- 舞蹈成片至少看全片 1fps 概览，并对每个 Job 的高动作密度、手 / 腕 / 脸特写、剪影转亮场与接缝补看 4fps 密帧，核对参考图没有却进入画面的配饰、道具与手部畸形。
- 技术门禁只证明文件、哈希、时长与合同成立，不能替代实际看片；最终回执写 `visual_verification=verified` 之前必须先完成上述密帧检查。

## 可复用经验

1. **长歌不要按固定秒数硬切，按舞句与段落切。** 292.16 秒拆成 25 段 / 36 Job 后，每个 Job 只承载一个清晰的支撑转移或回应动作；短至 0.9s 的段落也保留完整提示词与独立音频。
2. **剪影是灯光状态，不是后期滤镜。** 先把暗场写成真实曝光、逆光、遮挡与轮廓条件，再单独拆 Job；明暗切点锁同一轴线、同一姿态和同一受力方向，硬切才像同一支舞。
3. **动作的宾语必须有参考权威。** 看表、扶帽、整理腕饰、摸项链都需要真实存在的物件；参考没有该物时，删掉动作语义，再用正向特征锚定，不要只靠否定清单。
4. **手势清单不是连续舞句。** 5 秒单人段里每 0.7 秒换一个孤立手部目标，会让模型把每个手势放大成碎动；先定一条支撑 / 重心路径，手臂只为这条路径服务。
5. **每段独立生成 + Job 级音频对齐。** 独立 Job 让配饰、动作和暗场问题只影响单段；生成后用原始音乐做逐 Job DTW，不靠全片统一变速或补帧掩盖节奏差。
6. **参考图有腕套不等于可以补手表。** 特写与手部动作会把提示词里的隐含物件放大；配饰检查要在写词时做，不要等成片后再用否定词补救。

## Tags

`#H3` `#prompt-engineering` `#multi-segment-mv` `#dance-choreography` `#duet-dance` `#christmas-ballroom` `#backlit-silhouette` `#reference-authority` `#job-level-audio-alignment` `#vertical-video`
