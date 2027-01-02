# 云裳谣 · 古风宅舞 MV · 16 段 34 Job 提示词合订

## 作品介绍

《云裳谣》是一支 **240.0 秒（5760 帧 / 24fps）、4:3 画幅、16 段 34 Job** 的写实真人质感单人古风宅舞 MV：在罪州火桑林里，火灵儿在等石昊归来的漫长岁月里，把卖萌、淡淡的忧伤与甜蜜跳成一支守着落花的等待。全曲 **139.5 BPM、4/4、拍长 0.430s、小节 1.721s**，原唱作为画外配乐，全片不对口型、不唱演。

34 个 Job 全部由 H3 Tela Ref2VA 以 `single_pass` 独立生成（Tela 1.2MP 档，**1408×1056 / 24fps**），每个 Job 绑定自己预切的 `<Audio 1>` 与一段参考切片 `<Video 1>`，再按舞蹈落点重剪为最终成片《云裳谣·云袖》：46 个剪辑段（34 段派生 HQ/变速切片 + 12 段直取原生成段）精确铺满 5760 帧。

| 项目 | 说明 |
| --- | --- |
| 作品名 | 云裳谣 · 古风宅舞 MV（16 段 / 34 Job） |
| 画幅 / 清晰度 | 4:3；Tela Ref2VA 1.2MP 档，1408×1056，24fps |
| 时长 / 节拍 | 240.000s / 5760 帧；139.5 BPM，拍长 0.430s，小节 1.721s |
| 分段 | 16 段 34 Job：SEG01（3）／SEG02–04（2+2+2）／SEG05（3）／SEG06–07（2+3）／SEG08（1）／SEG09（3）／SEG10–11（2+2）／SEG12（2）／SEG13（2）／SEG14（2）／SEG15（2）／SEG16（1） |
| 表演者 | `<Subject 1>` 火灵儿，全片唯一人物；黑发状态＝红金流焰礼服全身权威，胸上近景＝同源面部参考，白发状态仅 SEG08-J01 腰上近景 |
| 空间 | 落花坡（SEG01–03）→ 树下空场（SEG04–05）→ 溪畔石滩（SEG06–07）→ 月夜火桑林（SEG08–13）→ 云海山脊（SEG14–16） |
| 参考分权 | `<Picture 1>` 逐 Job 切换身份权威（黑发全身／黑发胸上／白发腰上）；`<Video 1>` 提供参考片的动作、步法与运镜节奏，不提供外观；`<Audio 1>` 原曲逐段预切 `fully_copy` |
| 生成方式 | Tela Ref2VA `single_pass`；34 Job 独立生成、不共享首帧、不跨段继承姿态；段内与段间均为硬切 |
| 成片 | 《云裳谣·云袖》240.000s / 5760 帧 / 1408×1056 / 24fps；低清预览 640×480 |

## 全片设定

- **身份（三套参考，分镜分别切换）**：
  - **黑发全身权威**：半挽长发＋火焰形红金发饰、红金流苏耳坠、金线绣纹红金抹胸高开衩长裙、层叠半透裙摆、火焰形袖纱、金镯、红色指甲、金饰凉鞋与脚踝金环。所有露腰以下、腿、鞋、裙摆的镜头都用它作 `<Picture 1>`。
  - **黑发胸上面部权威**：同源头部至腰线的面部参考，只锁脸、发饰、耳坠、颈肩金绣与礼服上半身；不用于推断裙摆、鞋履或下半身。
  - **白发腰上权威**：银白长发、半扎发髻与火焰形红金发饰、层叠金饰、红金抹胸上半身与红纱袖；**只出现在 SEG08-J01 一个 Job，且全程腰上近景**，不露腿、不补裙摆、不补鞋。
- **空间与光**：全部室外——落花坡（晨雾贴地，远山冷蓝，晨光金从画左勾边）、树下空场（午后树影压住正面光，光柱里飘红叶）、溪畔石滩（湿石反光补下颌，水面映火色）、月夜火桑林（冷蓝月光＋暖红冠，发丝勾边）、云海山脊（落日金→入夜星天，风大、侧逆光）。没有室内、没有床架、没有墙、没有白底棚。
- **表演**：古风宅舞；卖萌靠节奏与肩线，不靠嘟嘴瞪眼；甜蜜靠视线停留与指尖；忧伤只允许眼睑下垂半格、呼吸变浅、视线偏开、手指收紧一次——不落泪、不皱眉、不抽泣；全片表情轻，嘴角抬一点、眼睑软一点、视线偏一点。
- **舞蹈母题**：拂花（腕自下向上翻、指尖带落花）、守灯（双手胸前收拢再轻推）、回望（腰肩对拉＋四分之三回眸，发丝耳坠延迟半拍）、开臂接光（双臂对角打开、胸口向上、下巴接光）；步法底层为交叉步、点跳、脚尖点地、脚踝外翻、侧移两步＋急停，每个 Job 至少两次重心变化。
- **火系特效语汇**：火桑花瓣（随动作离地的红叶环／螺旋／悬停后释放）、流焰光丝（手腕、指尖、袖口拉出的细如丝线的赤金火光）、余烬微尘（贴身近景缓慢上升的极小亮点，不遮脸）、火焰弧（旋身开臂时 0.3–0.5s 的半透明赤金弧线）。明确排除参考片的冰晶、冰爆、水花、青绿风带、彩色闪光球、屏幕字、贴纸、光斑雪花与源 BGM。
- **摄影**：4:3、24fps、浅景深但人物全清晰、细颗粒、不高对比 HDR；景别只用四档——紧全身（发饰到脚，脚下仅一条窄落花）、七分身（实际极少）、胸上（发饰到腰上）、面部极近（约 40cm）；物理摄影机视角，低位贴地／腰高侧移／胸高近景／面部微俯；每条 Job 最多一次明显运镜变化。
- **剪辑**：段内相邻 Job 硬切，相邻 Job 换景别或换机位高度；段间也是硬切；每条 Job 收在重心落定、头发与袖纱刚好摆完的定格上。
- **声音**：目标曲《云裳谣》为唯一音乐，原唱作画外配乐，不对口型；`<Audio 1>` 为已切好的逐 Job 音频段，段内从 0 起算、`fully_copy`、不重切、不变速、不循环；环境层只写风穿火桑叶、纱料摩擦、凉鞋踩落花、金饰轻响，不出现水滴、冰块声与参考片 BGM。

## 参考分权

| 槽位 | 权责 | 不负责 |
| --- | --- | --- |
| `<Picture 1>`（黑发全身） | 黑发火灵儿身份、脸、半挽长发与火焰形红金发饰、耳坠、完整红金礼服（抹胸、高开衩、层叠裙摆、袖纱、金镯、红指甲、金饰凉鞋与脚踝金环）、全身比例 | 不继承原图白底、正面站姿、竖幅画幅；不是硬首帧 |
| `<Picture 1>`（黑发胸上） | 同源面部参考：脸、眼神、发饰、耳坠、颈肩金绣与礼服上半身；用于不露腰以下的 12 个胸上／面部近景 | 不设定场景、摄影机与动作；不推断裙摆、鞋履、下半身；不重绘五官 |
| `<Picture 1>`（白发腰上） | 仅 SEG08-J01：银白长发、发髻与红金发饰、层叠金饰、红金抹胸上半身与红纱袖；白发是同一人物的时间／记忆状态，不画成衰老、第二人物 | 不继承灰底、半身裁切与竖幅；不补裙摆、腿、鞋；不出现全身 |
| `<Picture 2>` | 仅 SEG01-J01：作为同一张脸与上半身的近距确认，补足极近镜头里的脸部细节 | 不定义服装下装；不扩散到其他 Job |
| `<Video 1>` | 每个 Job 各绑一段 2.3–10.0s 参考切片：只提供动作顺序、步法、手势、甩发、重心切换、肩线、机位距离与节奏（房夫人原片还提供躺卧五拍镜序） | 不提供脸、发色、服装、白底棚、二次元／CG 画风、冰水与青绿风特效、屏幕字、内部切镜与音轨 |
| `<Audio 1>` | 每个 Job 一段预切原曲，段内 `fully_copy`，配乐与尾音连续 | 不重切、不变速、不循环、不替换；不叠加参考片 BGM |

参考视频与切片（34 Job 全部绑定，无自由编排段）：

| 参考源 | 切片数 | 绑定 Job |
| --- | ---: | --- |
| 房夫人原片 SRC_OPEN（躺卧五拍镜序） | 2 | SEG01-J01、SEG01-J02 |
| SRC_POSE01（全身舞姿／点跳／旋身／急停能量） | 11 | SEG01-J03、02-J01、03-J02、04-J01、04-J02、06-J01、06-J02、09-J01、11-J01、12-J01、14-J01 |
| SRC_POSE02（胸上／面部近景：摸发、指尖近唇、抬眸、浅笑） | 5 | SEG05-J02、05-J03、09-J03、14-J02、16-J01 |
| SRC_POSE03（胸上近景：掩口、点唇、掌心向镜、侧眼） | 10 | SEG02-J02、03-J01、05-J01、07-J02、08-J01、09-J02、10-J01、11-J02、13-J01、15-J02 |
| SRC_POSE04（踝部步法、背身甩发、腰肩对拉、四分之三回眸） | 6 | SEG07-J01、07-J03、10-J02、12-J02、13-J02、15-J01 |

## 提示词结构说明

34 条提示词均为自包含的 H3 BODY 六字段，可单条复制直接粘贴；每条从自己的 `00:00.000` 起算，段间不共享首帧、不写跨段姿态继承：

| 字段 | 作用 |
| --- | --- |
| `subject_definitions` | 定义唯一人物 `<Subject 1>` 与各参考槽位边界；身份只引用 `<Picture 1>`，不写五官 |
| `summary` | 概括时长、景别、空间、动作主线、特效与收尾状态 |
| `retention_analysis` | 逐槽位写明保留／排除：`<Picture 1>` 身份服装、`<Video 1>` 只转移动作与拍法、`<Audio 1>` `fully_copy` |
| `detailed_description` | 影片规格（4:3、24fps、写实、皮肤／丝绸／纱料质感）→ 场景与光 → 摄影机物理位置 → 火系特效 → `[Shot 1]` 逐时间码动作（`From 00:xx.xxx to 00:xx.xxx`） |
| `overall_soundscape` | 环境声边界：风、叶、纱料、落花、金饰、呼吸；无台词、无水声 |
| `non_diegetic_music` | 说明音乐全部来自 `<Audio 1>`，原样播完，并标注该段速度／情绪（主歌俏皮、副歌、桥段、终副歌、收束） |

槽位标注：每条提示词文件头按 `<Picture 1>` / `<Video 1>` / `<Audio 1>` 顺序列出本 Job 实际使用的槽位；`<Picture 1>` 所绑定的具体参考图随景别切换（见「参考分权」），提示词正文只以槽位名指代。

## 写法分析

- **SEG01：把「躺卧休息」写成五拍镜序，而不是剧情。** SEG01-J01 明确「no dance yet」：极近低角从赤足与金踝环起幅 → 沿小腿膝盖缓升 → 胸口双手交叠按胸 → 面部微启唇 → 头侧转，六段时间码各 0.6–1.4s；全程 `never sits up, never startles, never widens her eyes`。SEG01-J02 只写脸颊与太阳穴填满画面、浅呼吸、嘴唇微启、垂睫、侧头至闭眼，40cm 微俯机位几乎不漂移。SEG01-J03 用同一个连续镜头完成「撑肘→坐起→提裙→站起→点脚进拍」，摄影机随起身从贴地上摇至腰高再跟一个小弧线——机位运动就是起身动作本身。
- **空间与光写在 `detailed_description` 开头的一段，而不是散落全篇。** 每条都先写「Setting: 哪片火桑林、什么时间、树冠与地面、远山、光从哪边来、哪些东西不存在（no bed frame / no room / no wall / no studio）」；月夜段统一写冷蓝月光＋暖红冠轮廓光，云海段写落日金／星夜侧逆光，保证同一空间跨 Job 的光向一致。
- **参考片写成「transferred / not inherited」两句对照。** 每条 `retention_analysis` 先写从 `<Video 1>` 具体拿走了哪几个动作词（如 `crossing footwork, point jump, hip pop, reverse spin, wrist circles, quick stop`），再写不继承什么（白底棚、二次元画风、蓝白服装短裤、冰水爆、气泡、屏幕字、内部切镜、源音轨），并补一句「源片的爆裂特效只转译为火桑花瓣与余烬丝线」。
- **火系特效按动作触发点写，不写常驻光效。** 全身段以「脚踝与手腕的细焰丝＋旋转时的花瓣螺旋／在重音处亮起的低位余烬环」为主；胸上段只留「指尖拉出的一根细丝、被托起的一片花瓣、月光勾边」；SEG04-J01 写了「第二句时花瓣环完全悬停，重音落点才释放」的时间控制；SEG05-J03、SEG06-J01、SEG14-J01 等把焰丝／火光落到掌心、水面与云海，作为动作的因果结果。
- **胸上近景靠「手—唇—锁骨—掌心—视线」五点顺序撑起。** 12 个胸上 Job 都用 3–4 个微动作连成一句：手到锁骨 → 指尖点下唇 → 掌心向镜 → 侧眼／抬眼／垂眸 → 小肩弹或歪头收住；每条都写 `Frame stays chest-up only; never show waist below, feet or lower skirt`，并用「嘴角只抬一点、眼睑软一点」限定表情强度。
- **白发只用一条：SEG08-J01。** 腰上近景、8.4s、单 Job 独立生成。`subject_definitions` 直接改成 `the white-haired state of Huo Ling'er` 并写死「本镜永不低于腰线，赤足、凉鞋、腿线与完整裙摆按设计出画」；动作不缩小（肩摆、腕圈、长斜线开臂、原地缓转），重量放在肩的沉与抬下巴接红光，前后全靠硬切进出，不做渐变。
- **终段收在「轻」上。** SEG16-J01 指尖点唇 → 手覆心口 → 掌心向镜 → 望星天再回头，最后一句写 `Her last look is soft, tender and faintly bittersweet`，焰丝从指间卷出后熄灭、花瓣随风散入夜色，给全片留一个可停住的尾帧。
- **每条 Job 的结尾都写「收住」。** 几乎每条末尾都有 `crisp settle / soft settle / calm return / final settle` 并交代头发、耳坠、袖纱延迟半拍落定，方便段间硬切与最终重剪时找切点。

## 分段总览

| 段 | 成片时间 | Job / 时长 | 空间 | 参考源 | 内容主线 |
| --- | --- | --- | --- | --- | --- |
| SEG01 | 0.0–13.0 | J01 4.43 ／ J02 2.33 ／ J03 6.24 | 落花坡·晨 | SRC_OPEN ×2；POSE01 | 躺卧五拍翻拍 → 面部极近续躺 → 撑肘起身进舞 |
| SEG02 | 13.0–28.4 | J01 7.40 ／ J02 8.00 | 落花坡·晨 | POSE01；POSE03 | 紧全身晨舞（交叉步／点跳／反转）→ 胸上掩口点唇 |
| SEG03 | 28.4–42.0 | J01 6.50 ／ J02 7.10 | 落花坡·晨 | POSE03；POSE01 | 胸上侧眼点唇 → 紧全身旋身落胯 |
| SEG04 | 42.0–58.9 | J01 8.20 ／ J02 8.70 | 树下空场·午后 | POSE01 ×2 | 侧移开臂（花瓣悬停）→ 背身旋＋对角开臂＋焰丝尾迹 |
| SEG05 | 58.9–77.0 | J01 4.80 ／ J02 6.80 ／ J03 6.50 | 树下空场·傍晚 | POSE03；POSE02 ×2 | 三个胸上近景：锁骨点唇 → 耳后别发抬眼 → 托腮掌心焰丝 |
| SEG06 | 77.0–95.0 | J01 10.00 ／ J02 8.00 | 溪畔石滩·金色 | POSE01 ×2 | 沿溪开臂转（水面火光）→ 腕交叉弹胯、转一圈落正 |
| SEG07 | 95.0–116.5 | J01 7.40 ／ J02 6.60 ／ J03 7.50 | 溪畔石滩·金色 | POSE04；POSE03；POSE04 | 低贴足踝步法 → 胸上望水 → 背身起旋、斜线起身 |
| SEG08 | 116.5–124.9 | J01 8.40 | 月夜火桑林 | POSE03 | 唯一白发腰上近景：肩摆、腕圈、长斜线开臂、原地缓转 |
| SEG09 | 124.9–143.6 | J01 8.30 ／ J02 7.90 ／ J03 2.50 | 月夜火桑林 | POSE01；POSE03；POSE02 | 紧全身月下舞 → 胸上掌近唇 → 2.5s 点唇抬眼短镜 |
| SEG10 | 143.6–159.5 | J01 7.80 ／ J02 8.10 | 月夜火桑林 | POSE03；POSE04 | 胸上掩唇滑锁骨 → 紧全身交叉步开臂转 |
| SEG11 | 159.5–173.2 | J01 7.30 ／ J02 6.40 | 月夜火桑林 | POSE01；POSE03 | 紧全身侧步跳转单膝 → 胸上点唇肩弹 |
| SEG12 | 173.2–189.3 | J01 7.80 ／ J02 8.30 | 月夜火桑林 | POSE01；POSE04 | 紧全身单臂过顶半转 → 踝交叉步弹胯转四分之一 |
| SEG13 | 189.3–200.55 | J01 6.00 ／ J02 5.25 | 月夜火桑林 | POSE03；POSE04 | 胸上耳后别发垂眸 → 腰肩对拉回眸 |
| SEG14 | 200.55–215.0 | J01 10.00 ／ J02 4.45 | 云海山脊·落日 | POSE01；POSE02 | 紧全身向云海开臂举向落日 → 胸上托腮歪头 |
| SEG15 | 215.0–232.5 | J01 9.00 ／ J02 8.50 | 云海山脊·入夜 | POSE04；POSE03 | 紧全身回望、单臂伸向天际 → 胸上触唇望星天 |
| SEG16 | 232.5–240.0 | J01 7.50 | 云海山脊·夜 | POSE02 | 胸上收尾：点唇、手覆心口、掌心向镜、望星天再回头 |

## 提示词全文

### SEG01-J01 · 4.430 s｜落花坡·躺卧开场翻拍：足踝→小腿裙裾→双手按胸→面部微启唇→侧头

- **景别 / 机位**：极近低角贴地（足踝到面部）
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 红金全身权威 ＋ `<Picture 2>` 面部确认
- **动作参考切片**：房夫人原片 SRC_OPEN 前 4.43s：躺卧五拍镜序
- **参考槽位**：`<Picture 1>` ＋ `<Picture 2>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：全程躺卧休息不惊醒、不起身；晨雾、落花、余烬微尘；结尾头侧转停住。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG01-J01 — 4.430 seconds.
<Picture 1>
<Picture 2>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the same woman shown in <Picture 1> and <Picture 2>, the dark-haired state of Huo Ling'er, the fire-ling girl who waits in the fire-mulberry forest. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals with gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Picture 2> confirms the same face and upper body at closer range. <Video 1> supplies only the lying-rest camera survey of the opening source: extreme low close on bare feet and ankles, rise along the legs, chest with both hands pressed together, face with lips slightly parted, head turned aside. Its dark bed, indoor room, other face, hairstyle, teal costume, veil, 3D render look, source text and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 4.43-second live-action opening in 4:3, no dance yet: Huo Ling'er lies on a bed of fallen fire-mulberry petals under the ancient crimson tree at first light, resting, not waking. The camera is physically very close and very low: it starts on her bare feet and gold ankle rings, rises slowly along her shins and knees while her legs stay relaxed and crossed at the ankle, reaches her chest where both hands rest folded one over the other above the gold collar, then settles on her face with lips slightly parted and quiet open eyes, and finally she turns her head slowly aside. Real skin, real silk, morning mist and a few drifting crimson petals. She never sits up, never startles, never widens her eyes.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>, with the face confirmed by <Picture 2>.
<Video 1> is transferred: the five-beat lying survey — foot-and-ankle extreme close, legs and skirt hem, hands pressed on the chest, face close with parted lips, slow head turn aside — including its close physical camera distance and its slow unhurried rise.
<Video 1> is not inherited: the dark bed, the indoor room, its character's face, hair, teal costume and veil, its 3D/CG rendering, its source text and its audio track.
<Audio 1> is fully_copy: the complete pre-cut soundtrack for this shot, played continuously and unchanged from the first frame to the last.

detailed_description:
A live-action cinematic fantasy film, 4:3, 24fps, natural film grain, real skin pores, real silk and gauze texture, real hair strands. Huo Ling'er is the only person. Setting: a bed of fallen crimson fire-mulberry petals on the southern slope of the ancient fire-mulberry tree, outdoors, before sunrise turning to first gold light; the tree's burning-red canopy fills the upper background out of focus, thin ground mist lies over the petals, grass shows between them, far mountain ridges sit in cool blue haze. Light: cool pre-dawn ambient in the shadows, a warm gold rim rising from screen left, soft amber bounce from the petals onto her skin. No bed frame, no room, no wall, no curtain, no ceiling, no studio.
Camera: physically close, low, at petal level, a slow rising slider from her front-right; the whole shot stays on her body, the frame filled by skin, silk and petals; no wide shot, no empty ground.
Visual effects, fire-ling vocabulary only: a few crimson petals drifting down through the light, faint ember motes rising near the petals, one soft warm glow bloom as the gold light reaches her collar; nothing covers her face, nothing flashes, no ice, no water, no green wind.

[Shot 1] The first frame is already the resting body: her bare feet and gold-strapped sandals at the lower edge, gold ankle rings, the red-gold skirt hem fallen open over the petals; the camera extremely close and low.

From 00:00.000 to 00:00.600 Her right foot flexes once and settles, toes curling slightly against the petals; the gold ankle ring catches the first warm light; the camera begins to rise, very slowly, along her shin.

From 00:00.600 to 00:01.200 The camera passes her knees; her legs are relaxed and crossed at the ankle, one knee leaning against the other, the layered sheer skirt falling open along the thigh line, petals caught in the gauze; her breathing lifts the silk a little.

From 00:01.200 to 00:01.800 The camera rises to her chest: both hands rest folded one over the other above the gold collar, red-painted fingers slack, the sheer flame-shaped sleeves pooled on the petals; her chest rises and falls once, slowly.

From 00:01.800 to 00:03.200 The camera settles on her face at close range: lips slightly parted, eyes open and quiet, lashes barely moving, one crimson petal drifting past her temple; her expression stays calm, only the faintest lift at the corner of her mouth, no surprise, no alarm.

From 00:03.200 to 00:04.100 Her head turns slowly aside, chin toward her shoulder, eyes lowering; the flame-shaped hair ornament and the red-gold tassel earring shift and settle a beat later; strands of hair slide across her cheek.

From 00:04.100 to 00:04.430 The camera holds at her temple and ear, the tassel earring swaying to rest, her breath settling; petals keep drifting; the frame stays tight on skin, gold and crimson.

overall_soundscape:
Soft dawn wind through red mulberry leaves, a faint rustle of silk and gauze against petals, one small gold chime from the ankle ring and bracelets, her quiet breathing; no voice, no dialogue, no magic sound, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from the first frame to the last. Instrumental opening, slow and warm; no lip-sync, no spoken performance.
~~~

### SEG01-J02 · 2.330 s｜落花坡·面部极近续躺：浅呼吸、微启唇、垂睫、侧头至闭眼

- **景别 / 机位**：面部极近（约 40cm 微俯）
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：房夫人原片 SRC_OPEN 面部段：启唇与侧头闭眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：只写脸颊与太阳穴、一缕落花落在发间；镜头几乎静止；不坐起、不惊醒。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG01-J02 — 2.330 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show the waist below, the feet or the lower skirt. <Video 1> supplies only the face-close segment of the opening source: lips slightly parted, quiet open eyes, slow head turn aside. Its dark room, other face, hairstyle, teal costume, veil, 3D render look, source text and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 2.33-second live-action chest-and-face close shot in 4:3, still resting: lying on the fire-mulberry petal bed, Huo Ling'er's cheek and temple fill the frame, one crimson petal resting in her hair; she draws a shallow breath, her lips part a little, her lashes lower, and she turns her head slowly aside until her eyes close. No sitting up, no waking, no startle.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the face-close framing, the parted lips, the quiet eye line and the slow head turn aside, at the same unhurried tempo.
<Video 1> is not inherited: its room, bed, other face, teal costume, veil, CG rendering, source text, internal cuts and audio.
<Audio 1> is fully_copy: the complete pre-cut soundtrack for this shot, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy film, 4:3, 24fps, natural film grain, real skin, real silk, real hair. Huo Ling'er is the only person. Setting: the outdoor fire-mulberry petal bed at first light, the crimson canopy far above out of focus, thin mist, petals layered around her shoulders and hair. Light: cool blue in the shadow side of her face, a warm gold rim along her cheekbone and jaw, amber bounce from the petals under her chin. No room, no wall, no ceiling.
Camera: physically very close, about forty centimetres from her face, slightly above her lying eye line, chest-up; a barely perceptible slow drift to the side so the frame stays filled by her face. Shallow depth of field; crimson leaves blur into soft red discs behind her.
Visual effects, fire-ling vocabulary only: two or three crimson petals falling slowly through the foreground, one faint ember mote drifting upward near her hair, a soft warm bloom as the gold light touches her lips; nothing covers her face.

[Shot 1] The first frame is her cheek and temple at close range, one petal caught in the hair above her ear, her eyes half open.

From 00:00.000 to 00:00.600 She draws one shallow breath; her lips part slightly; the petal in her hair trembles; her lashes lift a little, then lower.

From 00:00.600 to 00:01.400 Her head begins to turn slowly aside, chin toward the shoulder, the flame-shaped ornament and the tassel earring swinging a beat behind; the gold collar shifts against her throat; her gaze slides away from the frame.

From 00:01.400 to 00:02.000 She settles at three-quarter profile, eyes closing slowly, the corner of her mouth barely lifting; a petal lands on the silk at her shoulder and stays.

From 00:02.000 to 00:02.330 The camera holds on her closed lashes and the gold earring at rest; her breathing is the only movement; the frame stays tight and quiet.

overall_soundscape:
Faint dawn wind in the red canopy, silk shifting against petals, one small gold chime from the earring, her quiet breath; no voice, no dialogue, no magic sound.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Instrumental, slow and warm; no lip-sync, no spoken performance.
~~~

### SEG01-J03 · 6.240 s｜落花坡·躺→起→进舞：撑肘坐起、提裙起身、点脚入拍、腕圈开臂、四分之一转

- **景别 / 机位**：低角贴地→腰高紧全身
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：只借站起后的臂线、斜线开合与急停延迟
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：机位随起身从贴地上摇到腰高；起身后第一拍才进舞；花瓣低环、袖缘余烬、肩后火焰微弧。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG01-J03 — 6.240 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals with gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the arm lines, standing energy, quick weight shifts and crisp arrival of the reference clip; its white studio, anime rendering, character design, costume, ice-and-water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.24-second live-action transition in 4:3: still lying on the petal bed, Huo Ling'er rolls her weight onto one elbow, pushes up to sitting, gathers her skirt, rises to standing in one smooth unhurried flow, and only then takes her first dance step — a pointed toe onto the petals, a cross-step, both wrists circling, arms opening diagonally upward, one quarter turn that flares the skirt and lifts a ring of petals, and a crisp brake into a tight full-body pose with the faintest curve at her lips. The camera rises with her body and settles at waist height, holding her tight from hair ornament to gold sandals.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the standing arm line, the diagonal opening, the quarter turn and the crisp arrival brake, together with the delayed hair, tassel and sleeve lag.
<Video 1> is not inherited: white studio, anime style, its character, costume, ice blooms, water splashes, sparkles, source text, internal cuts and audio.
<Audio 1> is fully_copy: the complete pre-cut soundtrack for this shot, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, natural film grain, real skin, real silk, real hair. Huo Ling'er is the only person. Setting: the fire-mulberry petal bed on the southern slope, first gold morning light now full, the ancient tree's crimson canopy behind and above her, petals deep on the grass, thin mist clearing. Light: warm gold key from screen left, cool shadow fill from the right, amber bounce from the petals. No room, no wall, no studio.
Camera: starts low at petal level beside her shoulder, rises with her as she stands, then settles at waist height in front of her, physically about two metres away, framing her tight from the hair ornament to the gold sandals with only a narrow band of petals under her feet; a small arc follows her quarter turn; it never pulls back to a wide shot and never shows empty ground.
Visual effects, fire-ling vocabulary only: petals lifting in a low ring as she rises and turns, a few ember sparks trailing the sleeve edges, one soft flame-arc shimmer behind her shoulder at the brake; nothing covers her face.

[Shot 1] The first frame is her lying on her side on the petals, one hand flat beside her chest, eyes open, the camera low beside her shoulder.

From 00:00.000 to 00:00.900 Her weight rolls onto her right elbow, the shoulder lifts, her hair slides forward over the cheek; the camera begins to rise with her.

From 00:00.900 to 00:01.700 She pushes up to sitting on the petal bed, back curved, one knee drawing up; the layered skirt gathers around her hips; petals slide off the gauze.

From 00:01.700 to 00:02.600 One palm presses the petals, the other hand gathers the skirt at her thigh; she brings her raised knee under her, chin lifting; the camera keeps rising, still close.

From 00:02.600 to 00:03.400 She stands in one smooth flow, spine unfolding, arms loose at first; the camera arrives at waist height and settles, her whole figure now tight in frame from hair ornament to sandals.

From 00:03.400 to 00:04.300 Her right toe points onto the petals on the beat, then a light cross-step over the left, ankle flexing; the skirt hem swings; the camera follows with a small arc.

From 00:04.300 to 00:05.200 Both wrists circle inward at waist height, then open diagonally upward, right hand high, left hand low; hip leads and the shoulder arrives half a beat later; the sleeves trail.

From 00:05.200 to 00:05.900 She turns a quarter on the ball of her right foot; the skirt and hair flare in a red-gold arc and a low ring of petals lifts around her ankles; the camera arcs with her and stays tight.

From 00:05.900 to 00:06.240 She brakes crisply into a three-quarter pose, weight on the right leg, chin up, eyes to the lens with the faintest curve at the corner of her mouth; hair, tassels and sleeve gauze finish their swing a beat later.

overall_soundscape:
Wind through the red canopy, silk and gauze sliding over petals, gold bracelets and ankle rings chiming faintly, her sandals brushing the petal bed, a quiet breath on the brake; no voice, no dialogue, no magic sound, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. The pulse enters as she stands; no lip-sync, no spoken performance.
~~~

### SEG02-J01 · 7.400 s｜落花坡·晨间紧全身舞：交叉步、轻点跳、腕圈、反转

- **景别 / 机位**：紧全身·腰高侧移
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：交叉步、点跳、腕圈、反转、急停
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：踝腕赤金焰丝、重音亮起的低位余烬环、旋转时及腰花瓣螺旋；不拉远。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG02-J01 — 7.400 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies only the full-body crossing footwork, point jump, hip pop, reverse spin, wrist circles and quick stop from the source; its white studio, anime rendering, blue-white costume, shorts, ice-and-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.40-second live-action guofeng-wutao shot in 4:3, tight full body: on the outdoor flame-mulberry petal slope at morning, Huo Ling'er dances a springy phrase of cross-steps, a light point jump, wrist circles and a reverse spin. Fine ember-lit flame threads curl off her wrists and ankles and lift a spiral of red petals. Camera tracks sideways close at waist height, never widening.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the crossing footwork, point jump, hip pop, reverse spin, wrist circles, quick stop and delayed hair and skirt lag.
<Video 1> is not inherited: its white studio, anime style, blue-white outfit, shorts, ice-and-water bursts, bubbles, source text, internal cuts and audio; the source's burst effects are re-imagined only as her own fire-mulberry petals and ember threads.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, realistic fabric and skin, natural film grain. Huo Ling'er is the only person. Setting: the open outdoor flame-mulberry petal slope at morning, green grass strewn with crimson petals, the giant ancient flame-mulberry tree glowing red behind her, distant hills in soft golden haze. Warm sunrise key from screen right, cool sky fill from screen left. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, about two metres from her, tracking sideways with her steps and making a small arc during the turn; her full body stays tight from hair ornament to sandals, feet near the lower frame edge, only a narrow strip of grass beneath.
Visual effects, fire-ling vocabulary only: thin translucent flame threads of scarlet and gold curling around her wrists and ankles, a low ember ring that brightens at her feet on each accent, and a waist-high petal-and-ember vortex during the spin; the threads are fine as silk, never thick smoke; petals swirl around her legs but never hide her face. No water, no ice, no green wind, no glowing spheres.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, bouncy footwork, wrist circles, sharp turns and crisp brakes with eastern hand accents. This style governs choreography and movement only. Performance tone: sunny, curious and lightly playful; a soft lip curve and bright eye-line only, never a wide smile, laugh or exaggerated expression.

[Shot 1] First frame: she is already stepping, right foot crossing over left, red-gold skirt hem swinging, a thin flame thread curling off her right ankle. Camera close at waist height, side-front.

From 00:00.000 to 00:00.860 She completes two quick crossing steps and springs onto her right foot in a small point jump, left knee lifting; both low arms sweep across and the flame thread trails the ankle line.

From 00:00.860 to 00:01.720 She lands with a hip pop, wrists circling inward at chest height, shoulders counter-rotating; a second flame thread curls off her right wrist and lifts three red petals.

From 00:01.720 to 00:02.580 She steps together and turns a quick reverse half-spin on the ball of her left foot, arms wrapping then whipping open; a knee-high vortex of petals and embers catches a half-circle around her legs while hair and skirt flare outward.

From 00:02.580 to 00:03.440 She lands facing front with a light bounce, opens both arms into alternating high-low fans; the flame trails linger a beat behind her wrists and her skirt settles a fraction late.

From 00:03.440 to 00:04.300 She slides left in two fast side steps, wrists flicking upward; a thin ember band spirals once around her torso and lifts loose petals from the grass.

From 00:04.300 to 00:05.160 She pivots into a reverse quarter turn, right toe pointing, left palm pressing toward the lens; a delicate flame thread leaves her palm and spins a single petal.

From 00:05.160 to 00:06.020 Two small shoulder pops, a light knee dip then spring; arms open low-high, the ember ring at her feet pulsing once.

From 00:06.020 to 00:06.880 She finishes with a three-quarter landing, hip locked for a crisp 0.2-second brake while hair, sleeves and tassels finish their swing; the flame threads thin out into drifting petals and fade.

From 00:06.880 to 00:07.400 She holds the tight three-quarter pose, right hand high and left hand loose at her hip, eyes on the lens; camera settles at waist height with her full figure from ornament to sandals and only a narrow strip of grass below.

overall_soundscape:
Morning wind through red mulberry leaves, a faint airy hiss of flame threads passing her limbs, sandals brushing grass and petals, silk skirt and gold chimes; no voice, no dialogue, no water or ice sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Bright verse pulse at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG02-J02 · 8.000 s｜落花坡·胸上轻舞：掩口、指尖点下唇、掌心向镜、侧眼望树

- **景别 / 机位**：胸上近景
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：掩口、点唇、掌心向镜纵深、侧眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：指间拉出一根细焰丝托起红叶；表情只到眼尾。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG02-J02 — 8.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the hand-to-lips cover, fingertip point, palm-to-lens push and side-glance rhythm from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8-second live-action chest-up close dance shot in 4:3: on the outdoor flame-mulberry petal slope at morning, Huo Ling'er plays a delicate upper-body phrase of a light hand over her lips, fingertip touching her lower lip, an open palm toward the lens and a glance toward the distant tree. A thin flame thread curls from her fingers and turns red petals in the air.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the light hand-to-lips cover, fingertip-to-lip point, palm-to-lens push, side-glance, small shoulder sway and fast settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, natural skin and fine film grain. Huo Ling'er is the only person. Setting: the outdoor flame-mulberry petal slope at morning, soft crimson foliage bokeh and golden sun spots behind her, warm key from screen right, gentle amber rim from the left. No building, no hall, no wall, no studio. Camera: physically close at about one metre, chest-up from her hair ornament to just above the waist, slight off-axis, breathing gently with her weight shifts. Visual effects, fire-ling vocabulary only: a slender translucent flame thread of scarlet and gold curls from her fingers on each open-palm move and turns two or three red petals; a faint ember shimmer lifts strands of her hair; effects stay small and never cover her face. No water, no ice, no green wind.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao close-up phrasing at 139.5 BPM, soft shoulder isolations, wrist circles and quick eye-led accents. This style governs choreography and movement only. Performance tone: sweet, playful, then faintly wistful; only a tiny lip-corner lift, softened eyes, a half-lowered lid or a glance sideways — no broad smile, no laugh, no tears, no exaggerated expression.

[Shot 1] First frame: she is three-quarter to the lens, right hand already rising toward her lips, a red petal drifting behind her shoulder.

From 00:00.000 to 00:00.860 Her right hand covers her lips lightly for a beat, eyes curving at the corners; the hand slides down to her chin while her shoulder turns toward camera.

From 00:00.860 to 00:01.720 Her fingertip touches her lower lip, head tilts a fraction; a thin flame thread curls off her wrist and lifts a petal past her shoulder.

From 00:01.720 to 00:02.580 She turns the palm toward the lens and pushes gently forward; the flame thread lengthens from her fingertips and spins one red petal in a small circle.

From 00:02.580 to 00:03.440 Her hand trails along her jaw as her gaze slips past the lens to the distant flame-mulberry tree; her lids lower for a moment and the hint of a smile softens into quiet thought.

From 00:03.440 to 00:04.300 A small shoulder pop brings her eyes back to the lens; her wrist circles back so the fingertip rests near her lips, body braking for 0.2 seconds while tassels and hair settle.

From 00:04.300 to 00:05.160 Her shoulders sway once, palm opening toward the camera again; the flame thread crosses the foreground below her chin, turning petals.

From 00:05.160 to 00:06.020 She tilts her head the other way, fingertip near her lower lip, eyelids half-lowered, then lifts her gaze softly.

From 00:06.020 to 00:06.880 Her open palm presents toward the lens, a faint curve touching the corners of her lips; two petals drift across the foreground.

From 00:06.880 to 00:07.400 Her hand lowers out of frame, shoulders settling, the faint lip curve remaining as she holds the lens.

From 00:07.400 to 00:08.000 She holds the chest-up frame with a tiny breath, a petal landing on the red leaf behind her; the flame thread thins out and disappears.

overall_soundscape:
Soft morning wind, faint silk sleeve movement, a delicate gold bracelet chime, no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Bright verse pulse at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG03-J01 · 6.500 s｜落花坡·胸上：侧眼点唇→垂眸半笑→抬眼望树

- **景别 / 机位**：胸上近景
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：侧眼、指尖点下唇、轻肩转、掌心弹开
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：只留风动发丝与两片红叶；不写重特效；淡淡惆怅。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG03-J01 — 6.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the side glance, fingertip-to-lip, soft palm-out gesture and small shoulder turn from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.5-second live-action chest-up close dance shot in 4:3: on the outdoor flame-mulberry petal slope at morning, Huo Ling'er moves from a playful side glance and fingertip at her lower lip into a brief lowered-eyelid half-smile, then lifts her gaze past the lens toward the distant tree. A faint wind moves her hair and two red petals; her expression stays delicate and slightly wistful.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the side glance, fingertip-to-lip touch, small shoulder turn, palm-flick and quick settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, natural skin and fine grain. Huo Ling'er is the only person. Setting: the outdoor flame-mulberry petal slope at morning, deep red canopy bokeh and small gold sun flares behind her, warm key from screen right and soft sky fill from the left. No building, no hall, no wall, no studio. Camera: physically very close, about 0.8 metre, chest-up from hair ornament to just above the waist, slightly side-on, breathing softly with her. Visual effects: a thin breeze lifts a loose strand of hair and carries two red petals across the foreground below her chin; nothing covers her face. No water or ice.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, small shoulder pops, wrist turns and eye-led pauses. This style governs choreography and movement only. Performance tone: a light seesaw between cuteness and faint bittersweetness; only a faint lip-corner lift, soft lids, a slow blink and a glance away — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: she is turned slightly side-on, eyes sliding toward the lens, a fingertip resting near her collarbone, a red petal drifting behind her.

From 00:00.000 to 00:00.860 Her fingertip travels up from her collarbone to her lower lip; her shoulder turns a little toward the lens, eyes holding a small playful light.

From 00:00.860 to 00:01.720 She draws the fingertip across her lower lip and flicks the wrist softly outward; her head tilts, a tiny smile just touching the corners of her mouth.

From 00:01.720 to 00:02.580 A small shoulder pop; her hand turns palm-out and then lowers to her chin, body braking briefly while tassel earrings settle.

From 00:02.580 to 00:03.440 Her eyelids lower for a moment, the faint smile easing into quiet thought; a slow breath lifts her shoulders.

From 00:03.440 to 00:04.300 She lifts her eyes past the lens toward the distant flame-mulberry tree, head tilting slightly; the wind moves her hair across one shoulder.

From 00:04.300 to 00:05.160 She turns her face back toward the lens, wisps settling, the look soft and a little wistful.

From 00:05.160 to 00:06.020 One wrist circles near her collarbone; she leans a fraction closer, eyes softening; a petal crosses the lower foreground.

From 00:06.020 to 00:06.500 She holds chest-up, chin slightly lifted, only the barely-there curve at her lips remaining; the wind settles.

overall_soundscape:
Soft morning breeze through red leaves, faint silk sleeve and gold bracelet sounds; no voice, no dialogue, no water, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Verse passage at 139.5 BPM with a slight wistful color; no lip-sync, no spoken performance.
~~~

### SEG03-J02 · 7.100 s｜落花坡·紧全身：交叉步、反转、双臂开线、低位落胯、三分身脆停

- **景别 / 机位**：紧全身（人物占画面高 88–90%）
- **空间**：落花坡·晨光
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：交叉步、反转、双臂波动、点脚、低位落定
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：胸前焰丝随旋转划弧；人物填满画面、脚下只露窄窄一条落花。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG03-J02 — 7.100 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies only the full-body cross-step entrance, reverse spin, double arm wave, toe point and crisp stop from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.10-second live-action guofeng-wutao shot in 4:3, tight full body: on the outdoor flame-mulberry petal slope at morning, Huo Ling'er travels through a tight crossing step, a reverse spin, an open double-arm line and a low hip settle before braking three-quarter and glancing toward the distant tree. The camera stays close at waist height and never retreats; her figure fills 88–90% of frame height, sandals near the bottom edge with only a thin band of grass beneath.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the crossing footwork, reverse spin, double arm wave, toe point, low settle, crisp brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin texture. Huo Ling'er is the only person. Setting: the outdoor flame-mulberry petal slope at morning, grass strewn with crimson leaves, red canopy of the giant ancient tree glowing behind her, mountain haze far away; warm sun from screen right, soft cool fill from the left. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away; her body fills nearly the full frame height from hair ornament to gold sandals, sandals close to the lower edge, only a narrow strip of grass below; the camera makes a small arc with her spin and never pulls back. Visual effects: a wind tail lifts a few petals during the turn and a thin warm gold-red kinetic thread follows her sleeve edge, fading 0.3 seconds late; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, tight footwork, springy rises, compact reverse turns, crisp brakes and eastern wrist accents. This style governs choreography and movement only. Performance tone: playful turning into a light, restrained wistfulness; only a faint lip curve and a soft eye-line to the tree — no broad smile, no laugh, no tears, no exaggerated expression.

[Shot 1] First frame: she is already in mid-step, right foot crossing tightly in front of the left, arms sweeping low, red-gold skirt moving. Tight full-body frame, waist height, front-left; sandals near the lower edge.

From 00:00.000 to 00:00.860 She finishes the crossing step and springs onto the left foot, right toe pointing to the side; both arms sweep upward in a double wave, one wrist leading the other. A short wind tail lifts petals behind her.

From 00:00.860 to 00:01.720 She rolls her hips twice in a shallow bounce, torso tilting slightly over the supporting leg; sleeves swing behind and a thin gold-red thread trails from the right sleeve.

From 00:01.720 to 00:02.580 She presses off and turns a quick reverse half-spin on the ball of her left foot, arms wrapping across her chest then whipping open; hair and skirt flare outward.

From 00:02.580 to 00:03.440 She lands three-quarter away, right foot pointing forward on the beat, then rotates her torso back to the lens and lifts both arms into an asymmetric open line, right hand high.

From 00:03.440 to 00:04.300 She cross-steps left and snaps her right toe to the side, both hands sweeping down in a low fan; the skirt hem flicks. Camera arcs close with her.

From 00:04.300 to 00:05.160 She springs lightly onto both feet, knees soft, arms opening into a high V then dropping; the warm thread follows the sleeve edge and fades.

From 00:05.160 to 00:06.020 She turns a fast quarter spin into a low hip settle, knees bent, one hand brushing near her thigh; she presses up before the count completes.

From 00:06.020 to 00:06.880 She steps forward, pops her shoulder once and sweeps one arm toward the lens; her body brakes at 00:06.650 for 0.25 seconds while hair and tassels settle.

From 00:06.880 to 00:07.100 She holds the three-quarter pose, right hand curved high and left hand at her hip, her gaze drifting past the lens toward the distant flame-mulberry tree; the faintest soft curve at her lips. Full body stays tight from ornament to sandals, sandals at the lower frame edge, only a narrow strip of grass beneath.

overall_soundscape:
Morning wind through red leaves, sandals brushing grass and petals, silk skirt and gauze sleeves snapping softly, faint gold chimes; no voice, no dialogue, no water, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Verse passage at 139.5 BPM with a light wistful color; no lip-sync, no spoken performance.
~~~

### SEG04-J01 · 8.200 s｜树下午后·紧全身：hop-step 侧移、腕圈、斜线开臂、旋身落定；花瓣环悬停再释放

- **景别 / 机位**：紧全身·腰高侧移
- **空间**：树下空场·午后
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：跳步、侧移、腕圈、斜线开臂、反转刹停
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：第二句时花瓣环完全静止悬停，重音落点才释放；暖金光、树影压正面光。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG04-J01 — 8.200 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body hop-step, side travel, wrist circles, open diagonal arms and fast brake from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.2-second live-action guofeng-wutao shot in 4:3, tight full body: in the afternoon shade beneath the giant flame-mulberry tree, Huo Ling'er opens with a light hop-step, travels two steps sideways, circles her wrists and snaps open a wide diagonal line, then spins and lands a crisp three-quarter pose. A ring of red petals hangs completely still around her during the second phrase, then releases on the accent. Warm and gently resolute.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the hop-step, side travel, wrist circles, open diagonal arm line, reverse turn, fast brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real skin and fabric. Huo Ling'er is the only person. Setting: outdoors beneath the giant ancient flame-mulberry tree in the afternoon, enormous red canopy and dark branches overhead, thick roots and petal-covered grass at the edge of frame, golden sunlight breaking through leaves, distant hills glimpsed between trunks. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, moving sideways with her and making a small arc on the turn; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow band of grass and petals beneath. Visual effects: a loose ring of red petals around her waist height stops in mid-air at 00:02.6 and hangs suspended while she keeps moving; on the accent at 00:05.2 the petals resume their drift at once. Her body and dress keep normal time. No particles over her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, springy hops, side steps, wrist circles, broad diagonal lines and crisp brakes. This style governs choreography and movement only. Performance tone: warm, gently resolute with a touch of bittersweet yearning; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she is already rising from a light hop, knees soft, skirt swinging, camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She lands from the hop-step on the right foot and steps left in a light side travel, arms swinging low; petals puff under her sandals.

From 00:00.860 to 00:01.720 Two quick side steps to screen right, wrists circling at chest height, hips popping on each step; the camera tracks sideways close, keeping her full body tight.

From 00:01.720 to 00:02.580 She lands, snaps both arms open into a wide diagonal line, right hand high left hand low, chest arriving before shoulder; a ring of petals stops in mid-air around her as her body brakes for 0.2 seconds.

From 00:02.580 to 00:03.440 She holds the open line only for the brake, then circles both wrists down and up while the suspended petals hang completely still around her; her hair and sleeves keep moving naturally.

From 00:03.440 to 00:04.300 She turns a reverse half-spin on the ball of her right foot, arms wrapping across her chest then opening; skirt flares. The camera arcs close with her, never backing off.

From 00:04.300 to 00:05.160 She lands three-quarter and springs into a small hop, arms lifting open; on the accent the suspended petals release simultaneously and resume their downward drift.

From 00:05.160 to 00:06.020 She steps forward-left, pops her hip and circles both wrists near her waist; a few petals brush past her shoulder but not across her face.

From 00:06.020 to 00:06.880 She turns another quarter spin and lands three-quarter, one hand sweeping from collarbone to hip, chin lifted; a small 0.25-second brake while tassels settle.

From 00:06.880 to 00:07.520 Her eyes rest on the lens, the faint lip curve barely appearing; the camera settles at waist height, her full figure tight from ornament to sandals and only a narrow strip of grass below.

From 00:07.520 to 00:08.200 She holds the pose with a soft breath as drifting petals pass behind her; the frame stays tight on her body, no pull-back.

overall_soundscape:
Afternoon wind in the huge red canopy, sandals rustling grass and petals, silk skirt and gauze sleeves snapping softly, faint gold chimes; no voice, no dialogue, no magic sound for the petal freeze.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Rising chorus-interlude passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG04-J02 · 8.700 s｜树下金光·紧全身：背身旋启、对角开臂、腕圈并步、低位落胯、三分身

- **景别 / 机位**：紧全身
- **空间**：树下空场·午后金光
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：背身旋、大开臂、腕圈、并步、低位落胯
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：细暖金红焰丝尾随手臂、延迟消散；情绪柔中带一点酸。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG04-J02 — 8.700 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body back-view spin, opening arm line, wrist circles, step-together and low hip settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.7-second live-action guofeng-wutao shot in 4:3, tight full body: beneath the giant flame-mulberry tree in golden afternoon light, Huo Ling'er opens with a back-view spin, opens both arms into a broad diagonal, circles her wrists and steps through, then drops into a low hip settle and brakes three-quarter. A thin warm gold-red flame-silk trail follows her arms and fades late. The mood is tender, slightly aching, still brave.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the back-view spin, broad diagonal arm line, wrist circles, step-together, low hip settle, crisp brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, natural fabric and skin. Huo Ling'er is the only person. Setting: outdoors under the giant ancient flame-mulberry tree in golden afternoon, massive red canopy and dark trunk behind her, petal-covered grass beneath, shafts of warm sun cutting through leaves, distant mountain haze. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, following her in a small arc and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of grass beneath. Visual effects: a thin translucent gold-red flame-like light fire thread trails each sweeping arm by about 0.3 seconds, curling around her skirt line and fading; a few petals drift; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, expansive arm lines, quick foot swaps, low hip settles and crisp brakes with eastern wrist accents. This style governs choreography and movement only. Performance tone: tender, slightly aching but brave; eyes soft and bright, lips only faintly curved — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she is already turning away, back three-quarter to the lens, arms crossing in front of her chest, red-gold skirt swirling around her legs.

From 00:00.000 to 00:00.860 She completes the back-view spin on the ball of her right foot, arms wrapping tight then opening, hair and sleeves trailing; the camera arcs with her.

From 00:00.860 to 00:01.720 She lands facing three-quarter front and opens both arms into a broad diagonal, right hand high left hand low; chest arrives a beat before shoulder, hip braking 0.2 seconds while a flame-gold fire thread trails the right arm.

From 00:01.720 to 00:02.580 She circles both wrists inward at chest height and steps together with a light bounce; the fire thread loops around her forearm and dissolves at the wrist.

From 00:02.580 to 00:03.440 She step-touches left then right, hips popping, skirt hem swinging; a second fire thread curls from the left sleeve and fades behind her shoulder.

From 00:03.440 to 00:04.300 She pivots into a quick reverse half-turn, arms sweeping low then high; petals lift around her ankles.

From 00:04.300 to 00:05.160 She lands with feet apart and sinks into a low hip settle, torso tilting over the right knee, left arm curved overhead; she brakes for 0.3 seconds while sleeves and tassels settle.

From 00:05.160 to 00:06.020 She rises with a spring, circles both wrists outward and opens her arms toward the lens; her gaze softens and drops for a beat.

From 00:06.020 to 00:06.880 She steps forward-left, lifts her chin and opens her arms up toward the red canopy; light catches her eyes, the gold-red light thread thins out.

From 00:06.880 to 00:07.740 She turns three-quarter and lands a soft open-chest pose, right hand near her collarbone, left hand low; a 0.25-second brake settles hair and skirt.

From 00:07.740 to 00:08.700 She holds the tight full-body frame, breathing once, eyes returning to the lens with a faint lip curve; camera stays at waist height, sandals close to the bottom edge, only a narrow band of grass below.

overall_soundscape:
Warm afternoon wind in the red canopy, sandals brushing grass and petals, silk and gauze sweeping, faint gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Rising chorus-interlude passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG05-J01 · 4.800 s｜树下傍晚·胸上：手到锁骨、指尖点唇、掌心向镜、肩弹

- **景别 / 机位**：胸上近景
- **空间**：树下空场·傍晚
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：手到锁骨、指尖点唇、掌心向镜、肩弹
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：光在脸上缓慢移动；花瓣缓飘；俏皮但句尾收软。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG05-J01 — 4.800 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the hand-to-collarbone, fingertip-at-lip, open-palm and small shoulder pop from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 4.8-second live-action chest-up close dance shot in 4:3: under the giant flame-mulberry tree in golden late afternoon, Huo Ling'er brings a hand to her collarbone, touches a fingertip to her lips, opens her palm toward the lens and lands a small shoulder pop. Light moves across her face; petals drift; her look is playful with a soft, slightly wistful tail.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the hand-to-collarbone, fingertip-at-lip, palm-to-lens, shoulder pop, fast settle and shoulder-line turn. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and real skin texture. Huo Ling'er is the only person. Setting: outdoors at the foot of the giant ancient flame-mulberry tree in late afternoon, blurred red canopy and golden sun shafts behind her, a sliver of dark trunk at frame edge, warm key from screen right and soft red bounce from the left. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing gently with her. Visual effects: a subtle warm light flicker passes through the canopy and across her cheek; two petals drift past; nothing covers her face. No water or ice.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng-wutao close-up phrasing at 139.5 BPM, wrist circles, small shoulder pops and quick eye accents. This style governs choreography and movement only. Performance tone: soft, playful, mildly sweet and slightly wistful; only a small lip-corner lift, soft gaze and slow blink — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her hand rests lightly at her collarbone, chin slightly lowered, eyes lifting to the lens; gold afternoon light on her sleeve.

From 00:00.000 to 00:00.860 Her fingers lift from her collarbone to her lips, the fingertip resting a breath below her lower lip; her shoulder turns slightly toward camera.

From 00:00.860 to 00:01.720 She turns the same palm toward the lens and opens it, wrist leading; a small shoulder pop follows, body braking 0.15 seconds while tassel earrings swing.

From 00:01.720 to 00:02.580 Her hand drops to her chin and her head tilts; a faint smile just curves one corner of her mouth.

From 00:02.580 to 00:03.440 Her eyes drift toward the canopy above the lens, lids lowering briefly; the light flickers through leaves across her cheek.

From 00:03.440 to 00:04.300 She circles one wrist near her collarbone and looks back at the lens, the faint curve settling.

From 00:04.300 to 00:04.800 She holds the chest-up frame with one soft breath, a petal drifting past her shoulder; the look remains light and quiet.

overall_soundscape:
Afternoon wind in the red canopy, faint silk sleeve and gold bracelet sounds, a distant leaf rustle; no voice, no dialogue, no water, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus-side passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG05-J02 · 6.800 s｜树下傍晚·胸上：耳后别发、指尖至下唇、抬眼轻软；花瓣环缓停

- **景别 / 机位**：胸上近景
- **空间**：树下空场·傍晚
- **身份参考**：`<Picture 1>` 红金全身权威（提示词只声明此槽）
- **动作参考切片**：POSE02 切片：耳边指尖、指尖近唇、抬眼、掌心轻转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：一圈花瓣慢下来几乎悬停，再飘走；温柔而克制的想念。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG05-J02 — 6.800 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingertips near the ear, fingertip-at-lips, lifting eyes, slow palm turn and small shoulder sway from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.8-second live-action chest-up close dance shot in 4:3: under the giant flame-mulberry tree in golden late afternoon, Huo Ling'er tucks a strand behind her ear with a gold-ringed fingertip, brings the finger to her lower lip, then lifts her gaze to the lens with only the faintest softening of her lips. A ring of petals slows and hangs almost still around her, then drifts on. Tender, quietly longing.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingertips near the ear, fingertip-at-lip, lifting gaze, slow palm turn, small shoulder sway and subtle settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors at the foot of the giant ancient flame-mulberry tree in late afternoon, soft red canopy bokeh and golden sun rays behind her, warm rim from screen right, gentle red bounce from the left. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from her hair ornaments to just above the waist, slightly off-axis, breathing softly. Visual effects: three red petals slow to near stillness at waist height around her from 00:02.2 to 00:04.6, then resume drifting; a thin warm gold light thread follows her moving wrist and fades; nothing covers her face. No water or ice.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, delicate wrist turns, small shoulder sways and eye-led pauses. This style governs choreography and movement only. Performance tone: sweet and tender, quietly longing; only a faint lip lift, softened eyes, a slow blink — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her hand is raised near her temple, gold-ringed fingertips just brushing a loose strand of dark hair; warm light on her sleeve.

From 00:00.000 to 00:00.860 She tucks the strand behind her ear, fingers lingering at the gold earring; her shoulder turns slightly toward the lens.

From 00:00.860 to 00:01.720 Her fingertip slides down to trace just below her lower lip; her head tilts a fraction, eyes lowered.

From 00:01.720 to 00:02.580 She circles the wrist once and turns her palm upward; three petals around her slow and hang nearly still; the gold light thread curls from her wrist.

From 00:02.580 to 00:03.440 She lifts her eyes to the lens, lids soft; only a tiny lift touches the corners of her mouth, gone almost at once.

From 00:03.440 to 00:04.300 A small shoulder sway, hand passing near her collarbone; the still petals begin drifting again and the light thread thins out.

From 00:04.300 to 00:05.160 She turns her head slightly away, then back; her eyes soften and lower briefly in a slow blink.

From 00:05.160 to 00:06.020 Her fingertips rest at her gold neck ornament, shoulder dipping; she breathes in, chest rising gently.

From 00:06.020 to 00:06.800 She holds chest-up with her gaze on the lens, the faint curve barely present at her lips; a petal drifts across the foreground below her chin.

overall_soundscape:
Late afternoon wind in the red canopy, a faint silk and gold sound as she moves, distant leaf rustle; no voice, no dialogue, no magic sound for the petal slowing.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus-side passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG05-J03 · 6.500 s｜树下傍晚·胸上：手背托腮、掌心向镜、肩弹歪头；掌心焰丝

- **景别 / 机位**：胸上近景
- **空间**：树下空场·傍晚
- **身份参考**：`<Picture 1>` 红金全身权威（提示词只声明此槽）
- **动作参考切片**：POSE02 切片：手托腮下、掌心向镜、肩弹、歪头
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：一根暖金红焰丝自掌心卷出扫过前景；从轻逗到安静微涩。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG05-J03 — 6.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the hand under chin, palm-out push, shoulder pop, head tilt and slow calm return from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.5-second live-action chest-up close dance shot in 4:3: under the giant flame-mulberry tree in golden late afternoon, Huo Ling'er rests the back of her hand under her chin, opens a palm toward the lens, adds a small shoulder pop and tilts her head. A warm gold-red flame-like light fire thread curls out from her palm and trails softly across the foreground. Her expression moves from gentle tease to quiet, faintly bittersweet calm.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the hand under chin, palm-out push, shoulder pop, head tilt, wrist circle and calm settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors at the foot of the giant ancient flame-mulberry tree in late afternoon, blurred red canopy and glowing golden light behind her, a hint of dark trunk at frame edge, warm key from screen right and soft amber rim from the left. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornaments to just above the waist, slightly off-axis, drifting gently with her. Visual effects: a slender translucent warm gold-red flame-like light fire thread curls from her open palm and drifts across the lower foreground, fading by the last second; two petals turn slowly in the air; nothing covers her face. No water or ice.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng-wutao close-up phrasing at 139.5 BPM, delicate palm turns, small shoulder pops and quick eye accents. This style governs choreography and movement only. Performance tone: gentle tease softening into quiet bittersweet calm; only a faint lip curve, softened lids and a glance downward — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: the back of her hand rests beneath her chin, elbow low; her eyes are on the lens with a faint spark of playfulness.

From 00:00.000 to 00:00.860 She turns the hand and pushes the open palm toward the lens, wrist leading; a thin gold-red light thread curls out from her palm.

From 00:00.860 to 00:01.720 A small shoulder pop and a slight head tilt; the fire thread trails across the lower foreground, turning a petal.

From 00:01.720 to 00:02.580 She circles the wrist back toward her collarbone and lets the hand settle near her gold neck ornament; her mouth softens.

From 00:02.580 to 00:03.440 Her gaze slips past the lens toward the distant trees; lids lower a fraction, the faint smile fading into quiet thought.

From 00:03.440 to 00:04.300 She breathes in, shoulders rising lightly, fingers resting at her collarbone; the fire thread thins and parts.

From 00:04.300 to 00:05.160 She turns her face back to the lens, chin lifting slightly; the light on her cheek shifts warm.

From 00:05.160 to 00:06.020 One small shoulder sway and a slow blink; the faintest curve returns at one corner of her lips.

From 00:06.020 to 00:06.500 She settles into chest-up stillness, eyes soft, the fire thread gone; a petal drifts past the frame edge.

overall_soundscape:
Late afternoon wind in red leaves, faint silk sleeve and gold ornament sounds; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus-side passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG06-J01 · 10.000 s｜溪畔金色·紧全身：jump-step、举臂线、转、沿溪开臂、前倾、前掌旋身、三分身

- **景别 / 机位**：紧全身·跟拍
- **空间**：溪畔石滩·金色黄昏
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：跳步、举臂线、轻转、开臂、前倾、反转、低位转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：火色光沿水面流动、托起落花；湿石反光补下颌。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG06-J01 — 10.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body rising arm line, light turn, arms spreading, forward lean, reverse spin and low turn from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 10-second live-action guofeng-wutao shot in 4:3, tight full body: at the edge of a shallow petal-strewn stream at dusk-gold, Huo Ling'er opens with a jump-step and rising arm line, turns once, steps along the bank with both arms spreading, leans forward, spins on the ball of her foot and settles three-quarter with a soft, lingering gaze. A fire thread of fire-coloured light runs along the water's surface and lifts red petals into a slow spiral.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the jump-step, rising arm line, light turn, arms spreading, forward lean, reverse spin, low turn and crisp settle with delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors at the edge of a shallow clear stream flowing over stones, crimson petals floating on the current, mossy banks, the giant red flame-mulberry canopy overhanging the far bank, low golden dusk light from screen right and cool blue shade from the left, distant hills. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, tracking with her along the bank and making a small arc during the spin, never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower frame edge, only a narrow band of bank grass and water edge beneath. Visual effects: a thin translucent fire-red light thread skims the stream surface behind her, lighting the floating petals; a loose column of five or six red petals spirals up around her legs during the spin, never crossing her face. No ice, no splashes, no glowing spheres.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, light springing jump-steps, flowing arm lines, quick turns and crisp brakes with eastern wrist accents. This style governs choreography and movement only. Performance tone: warm and lightly yearning, with a soft playfulness at the corners of the mouth; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she has just landed from a light jump-step on the bank, right foot forward, both arms sweeping up from her sides. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She finishes the rising arm line, wrists crossing overhead, chest lifted; her skirt settles around her legs as the fire-red light thread begins to glow along the stream behind her.

From 00:00.860 to 00:01.720 She pivots a light half-turn on her right foot, arms trailing; the camera arcs with her, keeping her full figure tight.

From 00:01.720 to 00:02.580 She steps left along the bank, both arms spreading wide and low, hips swaying; floating petals lift slightly as the light fire thread passes.

From 00:02.580 to 00:03.440 She step-touches right, spins her wrists inward, and pops one hip; a couple of petals lift from the water's edge.

From 00:03.440 to 00:04.300 She leans forward from the waist, arms reaching toward the stream then sweeping up; her hair falls forward then swings back.

From 00:04.300 to 00:05.160 She lifts into a quick reverse spin on the ball of her left foot, sleeves and skirt fanning; petals spiral upward around her legs. Camera arcs close.

From 00:05.160 to 00:06.020 She lands three-quarter, right toe extended toward the bank edge, arms opening in a diagonal line; body brakes for 0.25 seconds while hair and tassels keep swinging.

From 00:06.020 to 00:06.880 She draws both wrists down toward her waist and lifts them again, palms up; fire-red light flickers on the stream.

From 00:06.880 to 00:07.740 She turns a low half-spin near the bank, knee bending, skirt sweeping a red-gold arc; petals trail and settle back toward the water.

From 00:07.740 to 00:08.600 She springs upright into a three-quarter pose, one hand curved near her collarbone, the other low; a soft breath visibly lifts her shoulders.

From 00:08.600 to 00:09.400 She steps one slow half step forward, arm sweeping across then opening, eyes finding the lens with a faint soft curve at her lips; the light fire thread fades.

From 00:09.400 to 00:10.000 She holds the tight full-body frame at the bank edge, sandals close to the bottom edge, only a narrow strip of bank grass below; her gaze lingers on the lens with quiet warmth.

overall_soundscape:
Shallow stream water over stones, dusk breeze through red leaves, sandals brushing grass, silk skirt and gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG06-J02 · 8.000 s｜溪畔金色·紧全身：腕交叉胸前、双弹胯、并步、向水拂手、开臂转一圈

- **景别 / 机位**：紧全身
- **空间**：溪畔石滩·金色黄昏
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：腕交叉、弹胯、并步、向水拂手、开臂、反转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：水面映出微弱火色；花瓣环腰后落定；不继承源片冰水。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG06-J02 — 8.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body crossed wrists, hip pops, step-together, hand sweeping toward the water, opening arms and reverse turn from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8-second live-action guofeng-wutao shot in 4:3, tight full body: on the shallow stream bank at dusk-gold, Huo Ling'er starts with crossed wrists in front of her chest, pops her hips twice, steps together, sweeps one hand toward the water, opens her arms and turns once before landing front-on. Water glows faintly with reflected fire-coloured light; petals circle her waist and settle.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the crossed wrists, hip pops, step-together, water-side hand sweep, opening arms, reverse turn, crisp brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors on the grassy bank of a shallow stream at dusk-gold, floating crimson petals on the water, the giant red flame-mulberry canopy across the stream, low golden sun from screen right, cool shade from the left, distant hills. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, drifting sideways with her steps and arcing slightly with the turn; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of grass along the bank beneath. Visual effects: a faint fire-red shimmer glazes the stream's surface behind her; four or five petals circle around her waist during the turn and settle at the end; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, hip pops, compact steps, sweeping arm gestures and crisp brakes with eastern wrist accents. This style governs choreography and movement only. Performance tone: softly playful and gently longing; only a faint lip curve, softened lids and a quiet gaze — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she stands front-on, wrists crossed in front of her chest, weight on her right hip, a small fire-lit shimmer on the stream behind. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She pops her hip right then left, wrists still crossed; her shoulders counter-sway and skirt hem flicks.

From 00:00.860 to 00:01.720 She steps together with a light bounce and pops her hip once more, hands dropping to her sides; a couple of petals lift from the bank.

From 00:01.720 to 00:02.580 She sweeps her right hand low toward the stream as if brushing the water's surface, then lifts it; the shimmer brightens briefly behind her.

From 00:02.580 to 00:03.440 She cross-steps left and opens both arms wide, palms up; petals circle up around her waist.

From 00:03.440 to 00:04.300 She turns a reverse half-spin on the ball of her left foot, arms wrapping then opening; hair and skirt flare.

From 00:04.300 to 00:05.160 She lands front-on, right toe pointing, arms opening into a high diagonal; body brakes 0.25 seconds while sleeves and tassels settle.

From 00:05.160 to 00:06.020 She pops both hips in quick succession, wrists circling at waist height; the petals around her begin settling.

From 00:06.020 to 00:06.880 She turns another quarter spin, arms sweeping low, then steps forward with a soft knee dip; the fire shimmer fades from the stream.

From 00:06.880 to 00:07.440 She rises into a two-hand open pose at chest height, palms slightly up, chin tilted toward the lens; a faint curve at her lips.

From 00:07.440 to 00:08.000 She holds the tight full-body frame, sandals close to the lower edge, only a narrow strip of bank grass beneath; her gaze rests on the lens, quiet and warm.

overall_soundscape:
Shallow stream running over stones, dusk wind in red leaves, sandals on grass, silk skirt and gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG07-J01 · 7.400 s｜溪畔金色·紧全身低贴足踝：点脚、踝交叉、快转、侧步、脆停

- **景别 / 机位**：紧全身（低机位，足踝贴下缘）
- **空间**：溪畔石滩·金色黄昏
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE04 切片：点脚、踝交叉步、脚跟转、侧步、腕点
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：足踝焰丝与雾线并行；保留脚踝与雾带在下画幅，红叶冠在上。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG07-J01 — 7.400 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the footwork, ankle cross-steps, toe taps, heel pivot and quick settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.4-second live-action guofeng-wutao shot in 4:3, tight full body: on the shallow stream bank at dusk-gold, Huo Ling'er performs delicate footwork — toe tap, ankle cross-step, quick pivot, side step and a crisp settle — seen in a close low-to-full framing that keeps her feet and misty ankle line near the lower frame edge and the red canopy above. The camera never pulls wide; her full figure fills the frame from hair ornament to sandals.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the toe tap, ankle cross-step, heel pivot, side step, wrist accent and quick settle. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real skin and fabric. Huo Ling'er is the only person. Setting: outdoors on the grassy bank of a shallow stream at dusk-gold, mossy stones and a strip of water with floating red petals at the lower frame edge, the giant red flame-mulberry canopy across the stream, low golden sun from screen right and cool shadow from the left. No building, no hall, no corridor, no walls, no studio. Camera: physically very close at knee height, slightly low, front-left about 1.8 metres away; it tilts gently up from her sandals and ankle line to include her whole figure, keeping sandals near the lower frame edge and only a narrow strip of grass and water edge below; the camera never retreats. Visual effects: small ripples of fire-gold light shimmer across the water edge, lifting two or three petals around her sandals; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, crisp ankle-led footwork, toe taps, tight cross-steps, heel pivots and quick stops. This style governs choreography and movement only. Performance tone: bright, lightly teasing, with a quiet softness; only a faint lip curve and gently narrowed eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: her right toe taps the grass, ankle flexed, gold ankle ring catching the dusk light; her weight on the left leg, hands resting low at her sides. Camera low and close, sandals near the lower frame edge.

From 00:00.000 to 00:00.860 Two quick toe taps with the right foot, skirt hem brushing her ankles; the camera holds at knee height and begins to rise gently.

From 00:00.860 to 00:01.720 She crosses her right ankle over the left in a small step and presses onto the ball of the foot, hip ticking; her hands flick once at hip level.

From 00:01.720 to 00:02.580 She unwinds with a heel pivot, skirt swinging; a thin fire-gold glow ripples along the water edge.

From 00:02.580 to 00:03.440 She steps left, points her toe, then snaps it in a cross-step back to the right; sandals close together for a beat.

From 00:03.440 to 00:04.300 She rises lightly and turns a quarter on the ball of her left foot, arms opening low; two petals lift around her ankles.

From 00:04.300 to 00:05.160 She lands with a quick heel-toe roll, right knee bending, left hand brushing near her skirt; body brakes 0.2 seconds while hair and tassels settle.

From 00:05.160 to 00:06.020 She does two quick side steps to screen right, toes leading, hip popping lightly; camera rises with her to keep her full figure tight.

From 00:06.020 to 00:06.880 She pivots back toward the lens and points her right toe, arms lifting into a small open frame at waist height.

From 00:06.880 to 00:07.400 She settles on both feet, sandals close to the lower frame edge, only a narrow strip of grass and water edge beneath; her chin lifts a fraction and her eyes find the lens with a faint soft curve.

overall_soundscape:
Shallow stream water, dusk wind through red leaves, sandals brushing grass, silk skirt and faint gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG07-J02 · 6.600 s｜溪畔金色·胸上：掌扫唇边、手到锁骨、垂眼望水

- **景别 / 机位**：胸上近景
- **空间**：溪畔石滩·金色黄昏
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：掌近唇、手到锁骨、侧眼望水、腕圈
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：水面落花与火色微光；小肩摆后缓慢回看镜头。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG07-J02 — 6.600 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the palm brushing near her lips, hand to collarbone, side glance toward the water, soft wrist turn and shoulder sway from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.6-second live-action chest-up close dance shot in 4:3: on the shallow stream bank at dusk-gold, Huo Ling'er sweeps her palm near her lips, rests her hand at her collarbone and glances down toward the water, where petals drift and fire-coloured light shimmers. A small shoulder sway and slow return to the lens carry a faint, sweet wistfulness.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the palm near the lips, hand to collarbone, side glance toward the water, wrist circle, shoulder sway and calm settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors on the shallow stream bank at dusk-gold, blurred stream and floating red petals behind her at waist height, red canopy glow and low golden sun from screen right, cool shade from the left. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing gently. Visual effects: fire-red light shimmers on the water behind her and reflects faintly on her sleeve; two petals drift past; nothing covers her face. No ice.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, delicate hand sweeps, small shoulder sways and eye-led pauses. This style governs choreography and movement only. Performance tone: soft, sweet and faintly wistful; only a small lip-corner lift, softened eyes and a slow glance down — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her hand is raised near her lips, palm lightly brushing past her mouth as if hiding a small breath; warm dusk light on her face.

From 00:00.000 to 00:00.860 Her palm sweeps slowly past her lips and drops to her collarbone; her shoulder turns a little toward the water.

From 00:00.860 to 00:01.720 She glances down toward the stream; her lashes lower, and only a faint curve appears at the corners of her lips.

From 00:01.720 to 00:02.580 A small shoulder sway, fingertips circling once near her gold collar; the water's shimmer brightens behind her.

From 00:02.580 to 00:03.440 She lifts her gaze back to the lens, head tilting a fraction; her lips soften, the small curve fading.

From 00:03.440 to 00:04.300 She draws a slow breath, shoulders rising; her hand trails from her collarbone down toward her waist and out of frame.

From 00:04.300 to 00:05.160 She sways her shoulder once and blinks slowly; the dusk light warms her cheek.

From 00:05.160 to 00:06.020 She leans a breath closer, eyes soft, fingertips once more near her collarbone; a petal floats past behind her.

From 00:06.020 to 00:06.600 She holds chest-up, chin slightly lifted, the barely-there curve at her lips; the stream shimmer settles.

overall_soundscape:
Shallow stream water, dusk breeze in red leaves, faint silk sleeve and gold bracelet sounds; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus-side passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG07-J03 · 7.500 s｜溪畔金色·紧全身：四分之三背身起、开臂、肩弹、旋、下沉、斜线起身

- **景别 / 机位**：紧全身
- **空间**：溪畔石滩·金色黄昏
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE04 切片：背身甩发、开臂、肩弹、反转、低膝、上升线
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：水面火光、花瓣起落；肩线与发丝延迟半拍。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG07-J03 — 7.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, full-body proportions and costume: half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, deep red and gold gown with flowing sheer layers, gold straps and ornaments, gold jewellery, gold-strapped sandals and gold ankle rings. <Video 1> supplies the full-body turn, arms opening, shoulder pop, reverse spin, low knee softness and rising line from the source; its white studio, anime rendering, character design, costume, water effects, white clothing, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.5-second live-action guofeng-wutao shot in 4:3, tight full body: on the shallow stream bank at dusk-gold, Huo Ling'er turns from a three-quarter back view, opens both arms, pops a shoulder, spins once and dips low before rising into a soft diagonal line. Fire-coloured light glints on the water; petals lift and fall around her.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the turn, opening arms, shoulder pop, reverse spin, low knee softness, rising line and crisp settle with delayed hair and skirt lag. Its white studio, anime style, character design, costume, water effects, white clothing, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors on the shallow stream bank at dusk-gold, floating crimson petals on the water, the giant red flame-mulberry canopy across the stream, low golden sun from screen right, cool shade from the left, distant hills. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, arcing with her spin and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow band of bank grass beneath. Visual effects: a thin warm fire-gold shimmer reflects off the water; petals swirl around her knees during the spin and settle at the end; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, broad arm lines, shoulder pops, quick reverse turns, low knee softness and crisp brakes. This style governs choreography and movement only. Performance tone: calm, gently yearning and slightly playful; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she stands three-quarter back to the lens, arms crossed loosely at her waist, long dark hair falling over one shoulder, blurred stream behind. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She turns her torso toward the lens and opens both arms, palms up, hair sliding behind her shoulders; the water shimmer brightens.

From 00:00.860 to 00:01.720 She pops her left shoulder, head tilting; hand flicks out toward the stream and back.

From 00:01.720 to 00:02.580 She circles both wrists at chest height and steps left, skirt and sheer layers swinging; two petals lift from the bank.

From 00:02.580 to 00:03.440 She turns a reverse half-spin on the ball of her right foot, arms wrapping then opening; petals swirl around her knees.

From 00:03.440 to 00:04.300 She lands with feet apart and softens both knees, torso leaning right, left arm curved overhead; body brakes 0.25 seconds while hair and sheer sleeves settle.

From 00:04.300 to 00:05.160 She rises from the low position in one smooth spring, arms opening into a diagonal line, chin lifted; the camera arcs close with her.

From 00:05.160 to 00:06.020 She steps forward-left and pops her hip once, a small wrist flick near her collarbone; dark hair drifts across her shoulder.

From 00:06.020 to 00:06.880 She pivots a quarter and settles three-quarter, right hand high and left hand low, palms soft; the fire-gold shimmer fades from the water.

From 00:06.880 to 00:07.500 She holds the tight full-body frame with a small breath, sandals near the lower edge, only a thin band of grass below; her eyes rest on the lens with a faint, quiet curve at her lips.

overall_soundscape:
Shallow stream running over stones, dusk wind through red leaves, sandals brushing grass, silk and sheer fabric moving, faint gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG08-J01 · 8.400 s｜月夜火桑林·唯一白发腰上近景：肩摆、腕圈、长斜线开臂、原地缓转

- **景别 / 机位**：腰上近景（永不低于腰线）
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 白发腰上权威（全片仅此一条）
- **动作参考切片**：POSE03 切片：肩摆、腕圈、开臂线、重心移、原地转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：白发只靠硬切进出；烬金丝线掠过袖口、花瓣在重音处升起；重量在肩沉与抬下巴接红光。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG08-J01 — 8.400 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the white-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, long pale silver-white hair with gold-and-red ornaments, gold neck ornaments, deep red and gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. This shot never shows below the waist: bare feet, sandals, leg lines and the full skirt are outside the frame by design. <Video 1> supplies only the shoulder sway, wrist circles, opened arm lines, weight shifts and pivots in place from the source; its footwork, white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.4-second live-action waist-up dance shot in 4:3: in the moonlit flame-mulberry forest, the white-haired Huo Ling'er sways her shoulders, circles her wrists, opens her arms into a long diagonal and pivots slowly in place, her chin lifting toward the red canopy. Ember-gold threads drift past her sleeves and ember-lit petals rise on the accents. Her weight sits low in the shoulders, her gaze quiet and heavy with years.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the shoulder sway, wrist circles, opened arm lines, weight shifts, pivot in place and delayed hair lag. Its footwork, white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy behind her, silver moonlight through the trunks, low mist at the edge of frame, petals drifting. No building, no hall, no wall, no studio. Camera: physically close at about 1.1 metre at chest height, framing from above her hair ornament down to just below her waist; slightly off-axis left, drifting slowly, never pulling back and never tilting down toward the ground. Visual effects: two or three translucent ember-gold fire threads drift past her sleeves and fade a beat late; ember-lit petals rise on the accents; cool moonlight rims her hair while a warm gold fill keeps her skin alive; nothing covers her face. No water, no ice, no blue light.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao upper-body phrasing at 139.5 BPM, shoulder-led sway, wrist circles, long arm lines, low weight in the shoulders and slow pivots in place. This style governs choreography and movement only; no footwork is shown. Performance tone: quiet, weighted, tender grief held in the body; the shoulders sink a little more than they lift, the eyes stay soft and low, only the faintest lip line moves — never a broad smile, laugh, tears or exaggerated brow. All expression stays light.

[Shot 1] First frame: she is already mid-sway, right shoulder forward, both wrists circling at waist height, her hair falling over one shoulder; moonlight along her hair edge, petals drifting behind her. Waist-up frame, camera at chest height.

From 00:00.000 to 00:00.860 She sways her shoulders left then right, hips counter-moving out of frame, wrists circling; a first ember-gold fire thread slides past her right sleeve.

From 00:00.860 to 00:01.720 She rolls both wrists outward and lifts her forearms, elbows soft; the sheer sleeves swing and settle a beat late.

From 00:01.720 to 00:02.580 She opens her arms into a long diagonal, right hand high and left low, chest arriving before the shoulders; her chin lifts toward the canopy.

From 00:02.580 to 00:03.440 She draws both hands back toward her collarbones and turns her upper body a quarter away, weight shifting; her hair swings across her shoulder.

From 00:03.440 to 00:04.300 She pivots slowly in place from the waist, arms crossing low then opening again; a second fire thread spirals up past her elbow.

From 00:04.300 to 00:05.160 She settles into a low, wide shoulder line, both palms turned up at waist height, and breathes in; three ember-lit petals rise past her sleeves.

From 00:05.160 to 00:06.020 She pushes one palm forward toward the lens and lets the other fall, shoulders sinking; her gaze drops for a beat and returns.

From 00:06.020 to 00:06.880 She circles both wrists overhead and brings them down slowly across her chest, forearms crossing; the last fire thread thins into drifting sparks.

From 00:06.880 to 00:07.740 She turns her upper body three-quarter back to the lens, then looks back over her shoulder, chin low; her hair slides across her cheek.

From 00:07.740 to 00:08.400 She holds the over-shoulder look, both hands still at her chest, eyes finding the lens with the faintest soft curve; petals settle around her shoulders and the moonlight holds on her white hair.

overall_soundscape:
Night wind through red leaves, silk sleeves and sheer gauze moving, faint gold chimes at her wrists, a single sandal shift somewhere below frame; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Pre-chorus passage at 139.5 BPM; no lip-sync, no spoken performance.

[End of file.]
~~~

### SEG09-J01 · 8.300 s｜月夜林·紧全身：step-touch、交叉步、腕圈、对角开臂、缓四分之一转、前倾、三分身

- **景别 / 机位**：紧全身
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：并点步、交叉步、腕圈、开臂线、四分之一转、前倾
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金焰丝绕腕踝；花瓣升起并悬停一拍；月光勾边。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG09-J01 — 8.300 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body step-touch, cross-step, wrist circles, opening arms, half-turn, forward lean and crisp settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.3-second live-action guofeng-wutao shot in 4:3, tight full body: in the moonlit flame-mulberry forest, Huo Ling'er dances a near-full-body phrase of step-touch, cross-step, wrist circles, diagonal arm opening, a slow quarter turn and a forward lean before landing three-quarter. Ember-gold fire threads spiral around her wrists and ankles; ember-lit petals rise and hang for a beat.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the step-touch, cross-step, wrist circles, opening arm line, quarter turn, forward lean, low knee softness and crisp settle with delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy silvered by the full moon, moonbeams falling between dark trunks, low mist, scattered red petals on grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, arcing gently with each turn and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of moonlit grass beneath. Visual effects: thin ember-gold translucent fire threads curl around her wrists and ankles, and six or seven petals with pale glowing edges rise around her during the lean, hanging for half a beat before drifting down; her body and dress keep normal time. Nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, step-touches, tight cross-steps, wrist circles, diagonal arm lines, low leans and crisp brakes. This style governs choreography and movement only. Performance tone: quietly tender, slightly lonely, still warm; only a faint lip curve, softened eyes and a gentle blink — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she stands front-on mid step-touch, right foot pointed to the side, arms opening low, moonlit grass under her sandals. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She finishes the step-touch and crosses her right foot in front, hips swaying; ember-gold fire threads curl up from her ankles.

From 00:00.860 to 00:01.720 She uncrosses and steps left, both wrists circling at waist height, ember-gold fire threads trailing her wrists.

From 00:01.720 to 00:02.580 She snaps both arms into a diagonal line, right hand high; chest arrives before shoulder, body braking 0.2 seconds while hair keeps swinging.

From 00:02.580 to 00:03.440 She circles her wrists inward and steps together with a light dip of the knees; fire threads loop around her forearms.

From 00:03.440 to 00:04.300 She turns a slow quarter on the ball of her left foot, arms sweeping low; petals lift gently from the grass.

From 00:04.300 to 00:05.160 She leans forward from the waist, arms reaching out, then rises; six or seven ember-lit petals rise and hang in the air around her.

From 00:05.160 to 00:06.020 She holds the lean's end with a tiny brake, then loops both wrists overhead; the petals begin drifting down as her fire threads curl upward.

From 00:06.020 to 00:06.880 She steps right in a quick cross-step and pops her hip, arms opening wide; a moonbeam briefly lights her face.

From 00:06.880 to 00:07.740 She pivots into a reverse half-turn, skirt flaring, then lands three-quarter with one hand near her collarbone; fire threads dissolve into drifting embers.

From 00:07.740 to 00:08.300 She settles into a tight full-body pose, sandals at the lower frame edge, only a narrow strip of grass beneath; her eyes rest on the lens with a barely-there lip curve.

overall_soundscape:
Night breeze through red leaves, grass under her sandals, silk and gauze movement, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Moonlit bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG09-J02 · 7.900 s｜月夜林·胸上：掌近唇、指到锁骨、掌心向镜、望月林

- **景别 / 机位**：胸上近景
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：掌近唇、手到锁骨、掌心外推、肩弹、侧眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金微光触到发丝；一根细焰丝托起一片花瓣；眼神柔而微涩。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG09-J02 — 7.900 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the palm near her lips, hand to collarbone, palm-out, shoulder pop and slow side glance from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.9-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er sweeps a palm near her lips, rests her fingers at her collarbone, turns a palm toward the lens and glances into the moonlit trees. Ember-gold light touches her hair; a fine fire thread lifts one petal. Her look is tender, quiet and faintly aching.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the palm near lips, hand to collarbone, palm-out, shoulder pop, side glance, wrist circle and slow settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, dark red canopy and silver moonbeams behind her, soft mist between trunks, cool moonlight from screen left and a gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing softly. Visual effects: a fine translucent ember-gold fire thread curls around her wrist and carries one petal past; moonbeams brighten slightly behind her; nothing covers her face. No water or ice.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, delicate wrist circles, small shoulder pops and eye-led pauses. This style governs choreography and movement only. Performance tone: tender, quiet, faintly aching; only a faint lip lift, softened lids, a small glance away — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her palm is raised near her lips, fingertips just touching her lower lip, moonlight edging her hair. Camera chest-up, slightly off-axis.

From 00:00.000 to 00:00.860 Her palm sweeps past her lips and settles at her collarbone; her shoulder turns gently toward the lens.

From 00:00.860 to 00:01.720 She opens her palm toward the camera, wrist leading, then lets it drop slightly; a fine ember-gold fire thread curls out and lifts a petal.

From 00:01.720 to 00:02.580 A small shoulder pop, head tilting; her eyes slide past the lens toward the moonlit trees.

From 00:02.580 to 00:03.440 Her lids lower for a slow blink; the hint of a smile fades into quiet thought.

From 00:03.440 to 00:04.300 She draws one wrist in a small circle near her collarbone and turns her face back to the lens.

From 00:04.300 to 00:05.160 Her chin lifts a fraction; moonlight shifts across her cheek and the gold collar.

From 00:05.160 to 00:06.020 She rests two fingertips lightly at her lips, breathing once; the fire thread drifts across the lower foreground and fades.

From 00:06.020 to 00:06.880 She lowers her hand, shoulder easing down; her gaze stays soft on the lens.

From 00:06.880 to 00:07.900 She holds chest-up with a small sway, only the faintest curve at her lips; a single petal drifts behind her.

overall_soundscape:
Night breeze in red leaves, faint silk sleeve and gold bracelet sounds, distant night hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Moonlit bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG09-J03 · 2.500 s｜月夜林·胸上短镜：指尖点下唇、抬眼看镜、小幅转腕

- **景别 / 机位**：胸上近景（2.5s 短镜）
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE02 切片：指尖近唇、抬眼、腕转、轻肩摆
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：月光落在发丝；唇角只留极浅的弧度；柔停。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG09-J03 — 2.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingertip at her lips, lifting eyes, wrist turn and small shoulder sway from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 2.5-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er touches a fingertip to her lower lip, lifts her eyes to the lens and turns her wrist once in a small gentle arc. Moonlight catches her hair; a faint, soft curve touches her lips.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingertip at her lips, lifting gaze, wrist turn, small shoulder sway and soft settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, soft dark red foliage and moonbeams behind her, cool moonlight from screen left, a gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.8 metre, chest-up from hair ornament to just above the waist, slightly off-axis, almost steady with a tiny breath. Visual effects: subtle silver moonlight on her hair and two drifting petals; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, fingertip accent, wrist turn and quick eye lift. This style governs choreography and movement only. Performance tone: soft, quiet sweetness with a light touch of melancholy; only a faint lip lift and softened eyes — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertip rests just below her lower lip, eyes lowered, silver moonlight along her hair.

From 00:00.000 to 00:00.430 Her fingertip traces a small line along her lower lip and leaves it; her eyelids begin to lift.

From 00:00.430 to 00:00.860 Her eyes find the lens; a very faint curve touches the corners of her lips.

From 00:00.860 to 00:01.290 She turns her wrist once in a soft arc near her chin; her shoulder gives a tiny sway.

From 00:01.290 to 00:01.720 She lowers the hand out of frame, chin tilting slightly; her gaze remains soft and steady.

From 00:01.720 to 00:02.150 A slow blink, a quiet breath; a petal drifts behind her shoulder.

From 00:02.150 to 00:02.500 She settles chest-up with the barely-there curve still at her lips; moonlight glints on the gold collar.

overall_soundscape:
Night breeze through red leaves, faint silk movement and a soft gold chime; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Moonlit bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG10-J01 · 7.800 s｜月夜林·胸上：掩唇、滑到锁骨、掌心向镜、转脸向月林

- **景别 / 机位**：胸上近景
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威（提示词只声明此槽）
- **动作参考切片**：POSE03 切片：手近唇、滑至锁骨、掌心向镜、肩摆、侧眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：细烬金焰丝托起两片花瓣；从羞怯打趣过渡到安静思念。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG10-J01 — 7.800 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the hand near her lips, turn to collarbone, palm-out gesture, shoulder sway and side glance from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.8-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er covers her lips with light fingers, slides the hand to her collarbone, opens her palm toward the lens and turns her face toward the moonlit trees. A fine ember-gold fire thread lifts two petals. Her mood moves from shy playfulness to quiet, sweet longing.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the hand near her lips, slide to collarbone, palm-out, shoulder sway, side glance, wrist circle and calm return. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, blurred dark red canopy lit silver, mist and moonbeams between trunks, cool moonlight from screen left and gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from her hair ornaments to just above the waist, slightly off-axis, breathing gently. Visual effects: a slender translucent ember-gold fire thread curls from her fingers and lifts two petals; moonlight brightens gently on her sleeve; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng-wutao close-up phrasing at 139.5 BPM, small shoulder sways, delicate wrist circles and eye-led pauses. This style governs choreography and movement only. Performance tone: shy playfulness easing into quiet, sweet longing; only a faint lip curve, lowered lids and a quick glance — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertips rest lightly over her lips, eyes curved in a small private smile; cool moonlight on her dark hair.

From 00:00.000 to 00:00.860 Her hand slides from her lips down to her collarbone, shoulder turning slightly toward the lens; only the softest lift remains at the corners of her mouth.

From 00:00.860 to 00:01.720 She circles her wrist and pushes her palm gently toward the lens; the ember-gold fire thread curls out from her fingers and lifts a petal.

From 00:01.720 to 00:02.580 A small shoulder pop, head tilting; her eyes flick past the lens toward the moonlit trees.

From 00:02.580 to 00:03.440 Her lids lower for a slow blink, the smile fading; the mist glows faintly behind her.

From 00:03.440 to 00:04.300 She draws the hand back to her collarbone, tracing once along the gold neck ornament; the fire thread thins.

From 00:04.300 to 00:05.160 She lifts her gaze back to the lens, chin rising a fraction; only a faint soft curve at her lips.

From 00:05.160 to 00:06.020 A slow shoulder sway and a small breath; her fingertips brush near her lip once more.

From 00:06.020 to 00:06.880 She lowers the hand out of frame, eyelids softening; the second petal drifts past behind her shoulder.

From 00:06.880 to 00:07.800 She holds chest-up with steady soft eyes, a barely-there curve on her lips; the moonlight settles on her face and dark hair.

overall_soundscape:
Night breeze through red leaves, faint silk sleeve and gold ornament sounds, quiet forest hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Moonlit bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG10-J02 · 8.100 s｜月夜林·紧全身：交叉步＋点脚、开臂转、软下沉、三分身

- **景别 / 机位**：紧全身
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威（提示词只声明此槽）
- **动作参考切片**：POSE04 切片：交叉步、点脚、侧步、转、开臂、低膝、上升线
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金焰丝绕踝与腰；花瓣围绕升起，在重音处落定。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG10-J02 — 8.100 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, full-body proportions and costume: half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, deep red and gold gown with flowing sheer layers, gold straps and ornaments, gold jewellery, gold-strapped sandals and gold ankle rings. <Video 1> supplies the close ankle footwork, side steps, turn, arm opening, low knee softness and upright settle from the source; its white studio, anime rendering, character design, costume, water effects, white clothing, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.1-second live-action guofeng-wutao shot in 4:3, tight full body: in the moonlit flame-mulberry forest, Huo Ling'er steps through delicate cross-steps and toe points, turns with arms opening, dips softly and rises to a three-quarter pose. Ember-gold fire threads circle her ankles and waist; ember-lit petals rise around her and settle on the accent.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the cross-steps, toe points, side steps, turn, arm opening, low knee softness, rising line and crisp settle with delayed hair and sheer-fabric lag. Its white studio, anime style, character design, costume, water effects, white clothing, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy silvered by the full moon, moonbeams through branches, low mist between dark trunks, scattered petals on grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, drifting with her footwork and arcing with her turn, never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of moonlit grass beneath. Visual effects: thin ember-gold translucent fire threads coil around her ankles and wrists, lifting seven or eight ember-lit petals; petals hover for half a beat at the dip then drift down; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, crisp ankle-led footwork, tight cross-steps, graceful arm lines, soft dips and quick settles. This style governs choreography and movement only. Performance tone: quiet, tender and lightly playful; only a faint lip curve, softened eyes and a gentle blink — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: her right toe is pointed forward, weight on the left leg, hands low and soft; moonlight catching her dark hair and sandals. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She taps her right toe, then crosses it behind the left in a tight step; ember-gold fire threads curl from her ankles.

From 00:00.860 to 00:01.720 She uncrosses and steps left, wrists circling low; petals lift lightly from the grass.

From 00:01.720 to 00:02.580 She turns a half-turn on the ball of her left foot, arms opening into a soft diagonal; the fire threads trail around her waist.

From 00:02.580 to 00:03.440 She lands front-on and cross-steps right, right hip popping; her sheer skirt layers swing.

From 00:03.440 to 00:04.300 She softens both knees into a gentle dip, left arm curved over her head, right hand low; ember-lit petals rise and hover around her.

From 00:04.300 to 00:05.160 She holds the dip for a beat, then springs upright as the petals release and drift down.

From 00:05.160 to 00:06.020 She circles both wrists at chest height and steps forward-left, fire threads spiraling up her forearms.

From 00:06.020 to 00:06.880 She turns another quarter, arms sweeping low then opening; the camera arcs close with her, never retreating.

From 00:06.880 to 00:07.500 She settles three-quarter with one hand near her collarbone and the other low, chin lifted; the fire threads dissolve into drifting embers.

From 00:07.500 to 00:08.100 She holds the tight full-body pose, sandals close to the bottom edge, only a narrow strip of grass beneath; her eyes rest on the lens with a faint curve at her lips.

overall_soundscape:
Night breeze in red leaves, grass brushing her sandals, soft silk and sheer fabric movement, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Moonlit bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG11-J01 · 7.300 s｜月夜林·紧全身：侧步、小 jump-step、开臂转、单膝下沉、三分身

- **景别 / 机位**：紧全身
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：侧步、跳步、交叉转、开臂线、低膝、急停
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金焰丝卷过手腕、在旋转后拖尾；花瓣微微被烬光照亮。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG11-J01 — 7.300 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body side step, jump-step, cross-turn, opening arms, knee dip and crisp settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.3-second live-action guofeng-wutao shot in 4:3, tight full body: in the moonlit flame-mulberry forest, Huo Ling'er takes a light side step, springs into a small jump-step, turns with arms opening, dips one knee and settles three-quarter. Ember-gold fire threads curl around her wrists and trail behind the spin; faintly ember-lit petals drift down around her.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the side step, jump-step, cross-turn, opening arm line, knee dip, crisp brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy silvered by the full moon, moonbeams through dark trunks, low mist, petals scattered on grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, arcing gently with the spin and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of moonlit grass beneath. Visual effects: thin ember-gold translucent fire threads curl around her wrists and trail behind the spin, and five or six petals with faint glowing edges drift down around her; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, light side steps, airy jump-steps, compact turns, knee dips and crisp brakes. This style governs choreography and movement only. Performance tone: gentle and brave, with a quiet touch of longing; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she stands mid side-step, right foot leading, arms swinging low, mist curling around her sandals. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She takes two light side steps to screen right, shoulders swaying, gold ankle rings catching moonlight.

From 00:00.860 to 00:01.720 She springs into a small jump-step, left knee lifting, arms sweeping up; ember-gold fire threads curl from her wrists.

From 00:01.720 to 00:02.580 She lands and turns a compact half-turn on the ball of her right foot, arms wrapping then opening; hair and skirt fanning.

From 00:02.580 to 00:03.440 She lands front-on and opens both arms into a diagonal line, right hand high; chest arrives before shoulder, body braking 0.2 seconds while sleeves keep moving.

From 00:03.440 to 00:04.300 She steps left, circles both wrists, then lowers her hands toward her hips; fire threads trail behind her spin.

From 00:04.300 to 00:05.160 She dips the right knee lightly, left arm curving overhead, torso leaning; ember-lit petals drift down around her.

From 00:05.160 to 00:06.020 She rises smoothly, turns a quarter and pops one shoulder; the fire threads thin into drifting sparks.

From 00:06.020 to 00:06.880 She steps forward-left and settles three-quarter, right hand near her collarbone, left hand low; her chin lifts slightly.

From 00:06.880 to 00:07.300 She holds the tight full-body pose, sandals near the lower frame edge, only a narrow strip of grass beneath; her eyes find the lens with a faint soft curve at her lips.

overall_soundscape:
Night breeze through red leaves, grass under her sandals, silk skirt and gauze sleeves moving, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG11-J02 · 6.400 s｜月夜林·胸上：指尖点下唇、掌心向镜、肩弹、望月林

- **景别 / 机位**：胸上近景
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：指尖点唇、掌心外推、肩弹、歪头、侧眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：一根细焰丝翻转一片花瓣；表情从温柔俏皮转向轻愁。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG11-J02 — 6.400 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingertips at her lips, palm-out push, shoulder pop, head tilt and slow glance toward the trees from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6.4-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er touches a fingertip to her lower lip, opens her palm toward the lens, pops a shoulder and glances toward the moonlit trees. A delicate ember-gold fire thread turns a petal; her expression is tender, lightly playful, then softly wistful.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingertips at her lips, palm-out push, shoulder pop, head tilt, side glance and calm return. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, blurred dark red foliage and moonbeams behind her, cool ember light from screen left and gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing gently. Visual effects: a thin translucent ember-gold fire thread curls from her fingers and rotates a single petal; moonlight softly edges her hair; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, fingertip accent, palm turn, small shoulder pop and eye-led pause. This style governs choreography and movement only. Performance tone: tender, lightly playful, then softly wistful; only a faint lip curve, softened lids and a glance away — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertip is at her lower lip, eyes on the lens, a small spark of playfulness in them.

From 00:00.000 to 00:00.860 She turns the fingertip into an open palm pushing gently toward the lens; a thin ember-gold fire thread curls from her hand.

From 00:00.860 to 00:01.720 A small shoulder pop and head tilt; the fire thread spins a petal in the air beside her cheek without crossing her face.

From 00:01.720 to 00:02.580 Her eyes slide past the lens toward the moonlit trees; the faint smile eases.

From 00:02.580 to 00:03.440 Her lids lower in a slow blink; she draws her hand back to her collarbone.

From 00:03.440 to 00:04.300 She breathes in softly, shoulders rising; moonlight brightens across her sleeve.

From 00:04.300 to 00:05.160 Her gaze returns to the lens, chin lifting a fraction; the petal drifts slowly behind her.

From 00:05.160 to 00:06.020 A small wrist circle near her collar, then her hand lowers; only the faintest curve remains at her lips.

From 00:06.020 to 00:06.400 She holds chest-up, soft-eyed, the moonlight settling; a quiet stillness.

overall_soundscape:
Night breeze in red leaves, faint silk sleeve and gold bracelet sounds, distant night hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG12-J01 · 7.800 s｜月夜林·紧全身：交叉脚、单臂过顶、腕圈、缓半转、低蹲起身、三分身

- **景别 / 机位**：紧全身
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：交叉步、举臂、腕圈、缓半转、低膝、上升线
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金焰丝缠绕手臂与腰；花瓣绕凉鞋飘落；全片幅度最大段之一。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG12-J01 — 7.800 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body cross-step, rising arm lift, wrist circle, slow half-turn, low knee dip and crisp settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.8-second live-action guofeng-wutao shot in 4:3, tight full body: in the moonlit flame-mulberry forest, Huo Ling'er crosses her feet, lifts one arm overhead, circles her wrist, turns a slow half-turn, dips low and rises into a tight three-quarter pose. Ember-gold fire threads coil around her arm and waist; ember-lit petals drift down around her sandals.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the cross-step, rising arm lift, wrist circle, slow half-turn, low knee dip, rising line and crisp settle with delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy silvered by the full moon, moonbeams between dark trunks, low mist, scattered petals on grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, arcing gently with her slow turn and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of moonlit grass beneath. Visual effects: thin ember-gold translucent fire threads coil around her raised arm and waist; six or seven ember-lit petals drift down around her sandals; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng wutao at 139.5 BPM with a softer, quieter pulse here, but still light and resilient — cross-steps, rising arm line, wrist circles, slow half-turn, knee dip and clean settle. This style governs choreography and movement only. Performance tone: quiet, tender, faintly lonely; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she crosses her right foot in front of the left, hands low, moonlight on her hair. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She finishes the cross-step and lifts her right arm slowly overhead, wrist soft; a ember-gold fire thread coils around her arm.

From 00:00.860 to 00:01.720 She circles her wrist above her head, then draws the arm down across her chest; hips swaying.

From 00:01.720 to 00:02.580 She turns a slow half-turn on the ball of her left foot, arms held wide and soft; fire threads trail around her waist, petals lifting.

From 00:02.580 to 00:03.440 She lands with feet apart and begins to dip both knees, left hand brushing down her skirt, right hand curved overhead.

From 00:03.440 to 00:04.300 She reaches the low point and brakes for 0.25 seconds, hair and skirt settling late; ember-lit petals hover around her briefly.

From 00:04.300 to 00:05.160 She rises in one smooth line, arms opening into a diagonal, chin lifting; the petals continue drifting down.

From 00:05.160 to 00:06.020 She steps left and circles both wrists at chest height, shoulder popping once; the fire threads thin out into mist.

From 00:06.020 to 00:06.880 She pivots a quarter and settles three-quarter, right hand near her collarbone, left hand low.

From 00:06.880 to 00:07.800 She holds the tight full-body pose, sandals close to the bottom edge, only a narrow strip of moonlit grass beneath; her eyes rest on the lens with a faint soft curve.

overall_soundscape:
Night breeze through red leaves, grass under her sandals, silk skirt and gauze sleeves moving, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG12-J02 · 8.300 s｜月夜林·紧全身：踝交叉步＋点脚、脚跟转、开臂、弹胯、四分之一转落定

- **景别 / 机位**：紧全身
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE04 切片：踝交叉步、点脚、脚跟转、开臂、弹胯、四分之一转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：焰丝绕踝腕；花瓣旋起飘落；收势干脆。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG12-J02 — 8.300 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the ankle cross-steps, toe taps, heel pivot, open arm line, hip pop, quarter turn and settle from the source; its white studio, anime rendering, character design, costume, water effects, white clothing, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.3-second live-action guofeng-wutao shot in 4:3, tight full body: in the moonlit flame-mulberry forest, Huo Ling'er performs ankle cross-steps and toe taps, pivots on her heel, opens her arms, pops her hip and turns a quarter before settling. Ember-gold fire threads curl around her ankles and wrists; ember-lit petals swirl and fall.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the ankle cross-steps, toe taps, heel pivot, open arm line, hip pop, quarter turn and crisp settle with delayed hair and skirt lag. Its white studio, anime style, character design, costume, water effects, white clothing, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit forest of ancient flame-mulberry trees at night, dark red canopy silvered by the full moon, moonbeams between dark trunks, low mist, scattered petals on grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, drifting with her footwork and arcing slightly with her turn, never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of moonlit grass beneath. Visual effects: thin ember-gold fire threads coil around her ankles and wrists, lifting seven or eight ember-lit petals that swirl and fall; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, crisp ankle-led footwork, toe taps, heel pivots, open arm lines, hip pops and clean settles. This style governs choreography and movement only. Performance tone: quiet, graceful, a little wistful; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: right toe tapping beside the left sandal, hands low, red-gold skirt hem swaying. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 Two quick toe taps, then she crosses her right ankle over the left and presses onto the ball; a ember-gold fire thread curls from her ankle.

From 00:00.860 to 00:01.720 She unwinds with a heel pivot, hips ticking; her arms flick at waist height.

From 00:01.720 to 00:02.580 She steps left, opens both arms into a wide diagonal; fire threads spiral around her wrists.

From 00:02.580 to 00:03.440 She crosses back and pops her right hip, chin tilting; ember-lit petals lift around her.

From 00:03.440 to 00:04.300 She turns a quarter on the ball of her right foot, skirt layers flowing, arms low and open.

From 00:04.300 to 00:05.160 She lands with a soft knee dip, left arm curved overhead; petals swirl at knee height.

From 00:05.160 to 00:06.020 She springs upright, both wrists circling, and steps together; fire threads trail upward.

From 00:06.020 to 00:06.880 She takes a small side step left and points her right toe, hands opening at waist height.

From 00:06.880 to 00:07.600 She settles three-quarter, right hand near her collarbone, left hand low; fire threads dissolve into drifting embers and petals fall around her sandals.

From 00:07.600 to 00:08.300 She holds the tight full-body pose, sandals close to the bottom edge, only a narrow strip of grass beneath; her eyes on the lens with the faintest soft curve.

overall_soundscape:
Night breeze in red leaves, sandals brushing grass, silk and gauze movement, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG13-J01 · 6.000 s｜月夜林·胸上：耳后别发、指尖滑唇、掌心向镜、垂眸

- **景别 / 机位**：胸上近景
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：指尖至太阳穴、滑向唇、掌心向镜、肩弹、垂眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：烬金月光为发丝描边；微风托起一片花瓣；安静、甜、微涩。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG13-J01 — 6.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingertips at her temple, hand sliding to lips, palm-out, shoulder pop and slow lowered glance from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 6-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er tucks a strand behind her ear, lets her fingertip drift to her lips, opens her palm toward the lens and drops her eyes for a moment. Ember-gold moonlight rims her hair; a faint wind lifts a petal. Her look is quiet, sweet and a touch sad.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingertips at her temple, hand sliding to lips, palm-out, shoulder pop, lowered glance and slow return. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, blurred dark red leaves and moonbeams behind her, cool silver key from screen left and gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing gently. Visual effects: soft moonlight glints on the gold ornament in her hair; a faint wind lifts two petals slowly past; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, delicate hand movements, small shoulder pop and eye-led pause. This style governs choreography and movement only. Performance tone: quiet, sweet and a touch sad; only a faint lip lift, softened lids and a lowered glance — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertips rest at her temple, brushing a loose strand of hair; moonlit leaves blurred behind.

From 00:00.000 to 00:00.860 She tucks the strand behind her ear, fingers lingering at her tassel earring; her shoulder turns slightly to the lens.

From 00:00.860 to 00:01.720 Her fingertip drifts down to rest softly against her lower lip; her head tilts a fraction, eyes lowering.

From 00:01.720 to 00:02.580 She opens her palm toward the lens and flicks it gently outward; a petal lifts in the background.

From 00:02.580 to 00:03.440 A small shoulder pop, hand dropping to her collarbone; body brakes briefly while tassel earrings settle.

From 00:03.440 to 00:04.300 Her gaze slips down and aside; a slow blink, a faint curve fading at her lips.

From 00:04.300 to 00:05.160 She breathes in softly, shoulders lifting; moonlight brightens across her sleeve.

From 00:05.160 to 00:06.000 Her eyes lift back to the lens, soft and steady; only the faintest trace of a curve remains at one corner of her lips.

overall_soundscape:
Night breeze in red leaves, faint silk sleeve and gold bracelet sounds, a quiet forest hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG13-J02 · 5.250 s｜月夜林·胸上：腰肩对拉、微转开、回眸看镜

- **景别 / 机位**：胸上近景
- **空间**：月夜火桑林
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE04 切片：腰肩对拉、背肩转、过肩回望、掌心轻转
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：一根细焰丝跟随转肩；余烬照亮的花瓣在身后飘；柔而羞怯。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG13-J02 — 5.250 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the waist-shoulder counterpull, back shoulder turn, look-back over the shoulder, soft palm turn and slow settle from the source; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 5.25-second live-action chest-up close dance shot in 4:3: in the moonlit flame-mulberry forest, Huo Ling'er twists her waist and shoulders in opposite directions, turns slightly away, then looks back over her shoulder toward the lens. A thin ember-gold fire thread follows her turning shoulder; a few ember-lit petals drift behind her. Her expression is soft, shy and faintly longing.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the waist-shoulder counterpull, back shoulder turn, over-shoulder look-back, soft palm turn, small shoulder settle and delayed hair and tassel lag. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors in the moonlit flame-mulberry forest, blurred dark red canopy and silver moonbeams behind her, cool moonlight from screen left, gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, drifting gently with her turn. Visual effects: a thin translucent ember-gold fire thread follows her turning shoulder and lifts three ember-lit petals behind her; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, waist-shoulder counter-rotation, over-shoulder look-back, soft palm turn and quick settle. This style governs choreography and movement only. Performance tone: soft, shy and faintly longing; only a faint lip curve, lowered lashes and a look back — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her shoulders are angled three-quarter away, face turning toward the lens, waist already twisting; moonlit leaves behind.

From 00:00.000 to 00:00.860 She counter-twists her waist and shoulders, right shoulder drawing back as her face turns away; her long hair swings across her cheek and settles.

From 00:00.860 to 00:01.720 She looks back over her shoulder to the lens; her eyelids are lowered a fraction and a very faint curve touches her lips.

From 00:01.720 to 00:02.580 She turns her upper body back toward the camera, letting the palm of one hand turn softly upward near her collarbone; a ember-gold fire thread trails the shoulder.

From 00:02.580 to 00:03.440 A small shoulder settle, head tilting; ember-lit petals drift behind her.

From 00:03.440 to 00:04.300 Her gaze softens, a slow blink; she draws a small breath and her lips ease back to stillness.

From 00:04.300 to 00:05.250 She holds chest-up, turned slightly three-quarter, eyes lingering on the lens; only the barest hint of a curve remains, the fire thread thinning to mist.

overall_soundscape:
Night breeze through red leaves, faint silk sleeve and gold jewelry sounds, quiet forest hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Late bridge passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG14-J01 · 10.000 s｜云海山脊落日·紧全身：向云海开臂、腕圈、半转、轻步、双臂举向落日

- **景别 / 机位**：紧全身
- **空间**：云海山脊·落日
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE01 切片：开臂、腕圈、半转、轻并步、低斜、上升臂线
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：火金焰丝横掠脚下云海；花瓣自脚边升起飘出崖边；力度用于温柔。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG14-J01 — 10.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the full-body arms opening, wrist circles, half-turn, light step-touch, low lean, rising arm line and crisp settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 10-second live-action guofeng-wutao shot in 4:3, tight full body: on a grassy ridge above a rolling sea of clouds at sunset, Huo Ling'er opens her arms toward the cloud sea, circles her wrists, turns a half-turn, steps lightly and leans into a rise with both arms lifting toward the setting sun. A fire-gold light fire thread streams across the cloud sea below; petals lift around her and drift out over the edge. The mood is tender, wide and quietly hopeful.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the arms opening, wrist circles, half-turn, light step-touch, low lean, rising arm line, crisp settle and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors on a grassy mountain ridge above a vast rolling sea of clouds at sunset, a lone ancient flame-mulberry tree at the edge of frame, warm orange-gold sun low on the horizon, soft violet and amber sky, distant peaks breaking the cloud surface. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, orbiting gently with her and catching the sunset behind her, never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of ridge grass beneath. Visual effects: a thin translucent fire-gold light fire thread streams along the cloud surface behind her; seven or eight red petals lift around her legs and drift outward over the cloud sea; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, wide opening arm lines, wrist circles, light steps, low leans and rising lifts with clean brakes. This style governs choreography and movement only. Performance tone: tender, wide and quietly hopeful; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she stands facing the cloud sea, three-quarter back to the lens, already opening both arms; sunset rim on her shoulders. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She opens both arms wide toward the horizon, palms up; the fire-gold light thread lights along the cloud surface behind her.

From 00:00.860 to 00:01.720 She circles both wrists, lowering the arms to hip height, then lifts them again; her shoulder blades drawing together softly.

From 00:01.720 to 00:02.580 She turns a slow half-turn on the ball of her left foot, arms trailing; hair and skirt fan against the sunset.

From 00:02.580 to 00:03.440 She lands three-quarter front and takes a light step-touch right, hip popping; petals lift from the ridge grass.

From 00:03.440 to 00:04.300 She leans forward from the waist, arms reaching toward the cloud sea, then sweeps them outward and up.

From 00:04.300 to 00:05.160 She rises from the lean, both arms lifting high in a wide V toward the setting sun; her chest lifts and her body brakes 0.2 seconds while sleeves settle.

From 00:05.160 to 00:06.020 She steps left and circles both wrists overhead, shoulder popping once; fire threads of cloud drift below.

From 00:06.020 to 00:06.880 She turns another quarter, descending arms crossing near her waist, then opens them at waist height; petals swirl around her knees.

From 00:06.880 to 00:07.740 She arches slightly back with arms open, face turning toward the sunset; warm light washes the side of her face.

From 00:07.740 to 00:08.600 She steps forward-right and dips one knee softly, left hand curved near her waist; hair blowing gently across her shoulder.

From 00:08.600 to 00:09.400 She rises into a three-quarter pose, right hand lifted toward the sky, left hand low; the fire-gold light thread fades along the cloud edge.

From 00:09.400 to 00:10.000 She holds the tight full-body frame at the ridge edge, sandals near the bottom of frame, only a narrow strip of grass beneath; her eyes rest on the lens with a faint, warm curve.

overall_soundscape:
High-altitude wind across ridge grass, soft movement of silk and sheer sleeve fabric, distant wind through leaves, faint gold chimes; no voice, no dialogue, no magic sounds.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Final chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG14-J02 · 4.450 s｜云海山脊落日·胸上：手托腮下、掌心向镜、歪头

- **景别 / 机位**：胸上近景
- **空间**：云海山脊·落日
- **身份参考**：`<Picture 1>` 红金全身权威（提示词只声明此槽）
- **动作参考切片**：POSE02 切片：手托腮下、掌心向镜、肩弹、歪头、腕圈
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：落日暖光沿发亮起；一根细焰丝托起花瓣；甜美而含泪不落。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG14-J02 — 4.450 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the hand under her chin, palm-out push, shoulder pop, head tilt and soft settle from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 4.45-second live-action chest-up close dance shot in 4:3: on the mountain ridge above the sea of clouds at sunset, Huo Ling'er rests her hand under her chin, opens her palm toward the lens and tilts her head. Warm sunset light glows along her dark hair; a thin fire thread lifts a petal. Her look is sweet, soft and faintly tearless-bittersweet.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the hand under chin, palm-out push, shoulder pop, head tilt, wrist circle and soft settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors on the mountain ridge above the cloud sea at sunset, glowing orange-gold horizon and soft violet sky blurred behind her, warm sunset rim from screen right, cool sky fill from the left. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from her hair ornaments to just above the waist, slightly off-axis, drifting gently. Visual effects: golden sunset light glints along her dark hair and gold ornaments; one or two petals drift past; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, delicate palm turn, small shoulder pop, head tilt and quiet settle. This style governs choreography and movement only. Performance tone: sweet, soft and faintly bittersweet; only a faint lip curve, softened eyes and a small tilt of the head — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: the back of her hand rests beneath her chin, sunset rim lighting her dark hair; her eyes are on the lens.

From 00:00.000 to 00:00.860 She turns her hand and pushes her open palm gently toward the lens, wrist leading.

From 00:00.860 to 00:01.720 A small shoulder pop and a slight head tilt; sunset light shifts warmly across her cheek.

From 00:01.720 to 00:02.580 She circles her wrist back toward her collarbone, fingertips resting near the gold ornament; a faint curve touches her lips.

From 00:02.580 to 00:03.440 Her eyelids lower briefly, the soft curve easing into quiet thought; the wind lifts a strand of her hair.

From 00:03.440 to 00:04.000 She lifts her gaze back to the lens, chin rising a fraction; the warm rim light holds.

From 00:04.000 to 00:04.450 She settles chest-up with a small breath, only the faintest trace of a curve at her lips; a petal drifts past the lower edge.

overall_soundscape:
High-altitude wind, faint silk sleeve and gold ornament sounds; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Final chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG15-J01 · 9.000 s｜云海山脊入夜·紧全身：腰肩对拉、回望、侧步、转一圈、单臂伸向天际、三分身

- **景别 / 机位**：紧全身
- **空间**：云海山脊·入夜
- **身份参考**：`<Picture 1>` 红金全身权威
- **动作参考切片**：POSE04 切片：腰肩对拉、回望、侧步、紧凑转、伸臂、急停
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：火金焰丝与一条薄风带沿山脊划过；花瓣被吹远；力道比 SEG12 收一分。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG15-J01 — 9.000 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her complete red-gold strapless high-slit gown, layered sheer skirt, flame-shaped sheer sleeves, gold collar, gold bracelets, red-painted fingernails, gold-strapped sandals, gold ankle rings, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings and full-body proportions. <Video 1> supplies the waist-shoulder counterpull, back shoulder turn, over-shoulder look-back, side step, compact turn, reaching arm and settle from the source; its white studio, anime rendering, blue-white costume, shorts, ice-water effects, bubbles, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 9-second live-action guofeng-wutao shot in 4:3, tight full body: on the mountain ridge above the cloud sea at the edge of night, Huo Ling'er twists her waist and shoulders in opposite directions, looks back over her shoulder, steps sideways, turns once and reaches one arm out toward the horizon before settling three-quarter. A fire-gold thread and a thin band of wind trace the ridge; petals blow past and away into the dark.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the waist-shoulder counterpull, back shoulder turn, over-shoulder look-back, side step, compact turn, reaching arm, crisp brake and delayed hair and skirt lag. Its white studio, anime style, blue-white outfit, shorts, ice-water effects, bubbles, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, real fabric and skin. Huo Ling'er is the only person. Setting: outdoors on a grassy ridge above the sea of clouds at the edge of night, the last amber line on the horizon under a deepening indigo sky with first stars, a lone ancient flame-mulberry tree silhouetted at frame edge, soft wind over grass. No building, no hall, no corridor, no walls, no studio. Camera: physically close at waist height, front-left about two metres away, orbiting gently with her turn and never retreating; her full figure stays tight from hair ornament to sandals, sandals near the lower edge, only a narrow strip of ridge grass beneath. Visual effects: a thin translucent fire-gold thread follows her reaching arm; a faint wind band traces the grass at her feet and lifts six or seven petals that blow past and away into the dark; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): fast-paced guofeng wutao at 139.5 BPM, waist-shoulder counter-rotation, quick side steps, compact turns, reaching arm lines and clean brakes. This style governs choreography and movement only. Performance tone: brave tenderness, a light touch of farewell sadness; only a faint lip curve and softened eyes — never a broad smile, laugh, tears or exaggerated expression.

[Shot 1] First frame: she is in a three-quarter back view, waist and shoulders already counter-turning, long hair swinging; the last amber light on her sleeve. Camera close at waist height, front-left.

From 00:00.000 to 00:00.860 She counter-twists her waist and shoulders, right shoulder drawing back; hair and tassels lag a beat.

From 00:00.860 to 00:01.720 She looks back over her shoulder toward the lens, eyes soft; a tiny brake as her hair settles.

From 00:01.720 to 00:02.580 She turns back to the front and steps left in two quick side steps, arms opening low; wind moves the grass at her sandals.

From 00:02.580 to 00:03.440 She pops her hip and circles both wrists at waist height; petals lift and stream past her.

From 00:03.440 to 00:04.300 She turns a compact reverse half-spin on the ball of her right foot, arms wrapping then opening; skirt flares.

From 00:04.300 to 00:05.160 She lands front-on and reaches her right arm out toward the horizon, left hand resting near her collarbone; the fire-gold thread runs along her arm and fades into the wind.

From 00:05.160 to 00:06.020 She brings the reaching hand back, takes one light step forward, shoulder popping once; the wind band lifts petals away into the dark.

From 00:06.020 to 00:06.880 She pivots a quarter, arms sweeping down then up, chin lifting toward the first stars.

From 00:06.880 to 00:07.740 She lands with a small knee dip, left arm curved overhead; her body brakes 0.25 seconds while hair and skirt settle.

From 00:07.740 to 00:08.400 She rises into a three-quarter pose, right hand near her heart and left hand low; the fire-gold thread is gone.

From 00:08.400 to 00:09.000 She holds the tight full-body frame, sandals near the bottom edge, only a narrow strip of grass beneath; her eyes rest on the lens with a faint, quiet curve.

overall_soundscape:
High-altitude wind over ridge grass, silk skirt and gauze sleeves moving, faint gold chimes; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Final chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG15-J02 · 8.500 s｜云海山脊夜·胸上：触唇、滑到锁骨、掌心向镜、转脸向星天

- **景别 / 机位**：胸上近景
- **空间**：云海山脊·初夜
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE03 切片：指尖触唇、手到锁骨、掌心向镜、肩弹、侧眼
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：一根细暖焰丝自指间卷出；夜风带花瓣掠过；柔软轻愁。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG15-J02 — 8.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingers at her lips, hand to collarbone, palm-out, shoulder pop and side glance from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
An 8.5-second live-action chest-up close dance shot in 4:3: on the mountain ridge above the cloud sea at early night, Huo Ling'er touches her lips, slides her hand to her collarbone, opens her palm toward the lens and turns her face toward the starry horizon. A thin warm fire-gold thread curls from her fingers; petals drift past in the night wind. Her expression is soft, sweet and lightly melancholy.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingers at her lips, hand to collarbone, palm-out, shoulder pop, side glance, wrist circle and calm settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors on the mountain ridge above the cloud sea in early night, deep indigo sky with first stars, a faint amber horizon line and soft cloud surface blurred behind her, cool starlight from screen left, a delicate warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, breathing gently. Visual effects: a slender translucent warm fire-gold thread curls from her fingers and drifts across the foreground; two petals drift past in the night wind; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, fingertips accent, palm turn, small shoulder pop and eye-led pause. This style governs choreography and movement only. Performance tone: soft, sweet and lightly melancholy; only a faint lip curve, softened lids and a small glance toward the stars — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertips rest just below her lower lip, eyes on the lens; soft fire-gold light on her hand.

From 00:00.000 to 00:00.860 Her hand slides from her lips to her collarbone, shoulder turning slightly toward the lens.

From 00:00.860 to 00:01.720 She turns her palm outward toward the camera, wrist leading; the fire-gold thread curls out and lifts a petal.

From 00:01.720 to 00:02.580 A small shoulder pop, head tilting; her eyes slip past the lens toward the starry horizon.

From 00:02.580 to 00:03.440 Her eyelids lower in a slow blink; the hint of a smile fades into quiet thought.

From 00:03.440 to 00:04.300 She circles one wrist near her collarbone and returns her gaze to the lens; starlight glints on the gold collar.

From 00:04.300 to 00:05.160 She breathes in softly, shoulders lifting; the fire-gold thread drifts across the lower foreground.

From 00:05.160 to 00:06.020 She rests two fingertips lightly at her lips for a beat, then lowers them.

From 00:06.020 to 00:06.880 A small head tilt, chin lifting; only the faintest curve returns at one corner of her lips.

From 00:06.880 to 00:07.740 The thread thins and fades; a petal drifts past behind her shoulder; she holds soft eye contact.

From 00:07.740 to 00:08.500 She settles chest-up with one quiet breath, face calm and luminous in the starlight; the barely-there curve lingers.

overall_soundscape:
Night wind over the ridge, faint silk sleeve and gold ornament sounds, distant open air hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Final chorus passage at 139.5 BPM; no lip-sync, no spoken performance.
~~~

### SEG16-J01 · 7.500 s｜云海山脊夜·胸上收尾：指尖点唇、手覆心口、掌心向镜、望星天再回头

- **景别 / 机位**：胸上近景
- **空间**：云海山脊·夜
- **身份参考**：`<Picture 1>` 黑发胸上面部权威
- **动作参考切片**：POSE02 切片：指尖近唇、手覆心口、掌心向镜、肩弹、天际回望
- **参考槽位**：`<Picture 1>` ＋ `<Video 1>` ＋ `<Audio 1>`
- **片段说明**：最后一根细焰丝自指间卷出后熄灭；花瓣飘散入夜；最后一眼柔而微涩。

~~~text
H3 MULTIMODAL VIDEO PROMPT — SEG16-J01 — 7.500 seconds.
<Picture 1>
<Video 1>
<Audio 1>
subject_definitions:
<Subject 1>: the woman shown in <Picture 1>, the dark-haired state of Huo Ling'er. <Picture 1> is the sole authority for her identity, face, upper-body proportions, half-up long dark hair with flame-shaped red-gold ornament, red-gold tassel earrings, gold collar, red-gold gown bodice, flame-shaped sheer sleeves, gold bracelets and red-painted fingernails. Frame stays chest-up only; never show waist below, feet or lower skirt. <Video 1> supplies only the fingertips near her lips, hand over her heart, palm-out gesture, shoulder pop, glance toward the horizon and slow return from the source close-up; its white studio, anime rendering, character design, costume, water effects, text, internal cuts and audio are not inherited. One woman only. No text, no watermark, no split screen.

summary:
A 7.5-second live-action chest-up close dance shot in 4:3: on the mountain ridge above the cloud sea at night, Huo Ling'er touches a fingertip to her lips, rests her hand over her heart, opens her palm toward the lens and glances toward the starry horizon before turning back. A final thin fire-gold thread curls from her fingers and fades; petals drift away into the night. Her last look is soft, tender and faintly bittersweet, with a quiet, barely-there smile.

retention_analysis:
<Subject 1> is fully_preserved from <Picture 1>.
<Video 1> is transferred: the fingertips near her lips, hand over her heart, palm-out, shoulder pop, horizon glance, slow return and final settle. Its white studio, anime style, character design, costume, water effects, source text, internal cuts and audio are not inherited.
<Audio 1> is fully_copy: the complete pre-cut soundtrack, used continuously and unchanged.

detailed_description:
A live-action cinematic fantasy dance film, 4:3, 24fps, fine film grain and natural skin. Huo Ling'er is the only person. Setting: outdoors on the mountain ridge above the cloud sea at night, deep indigo sky filled with stars, soft silver moonlight and a faint distant amber glow on the cloud surface blurred behind her, cool starlight key from screen left and a gentle warm fill from the right. No building, no hall, no wall, no studio. Camera: physically close at about 0.9 metre, chest-up from hair ornament to just above the waist, slightly off-axis, settling into a gentle push-in of a few centimeters. Visual effects: a last thin translucent fire-gold thread curls from her fingers, rises and fades; four or five red petals drift away into the dark behind her; moonlight edges her hair; nothing covers her face.

CHOREOGRAPHY STYLE (movement only): guofeng-wutao close-up phrasing at 139.5 BPM, fingertip accent, hand-over-heart, palm turn, small shoulder pop and slow settle. This style governs choreography and movement only. Performance tone: soft, tender and faintly bittersweet, ending on a quiet, barely-there smile; only a faint lip lift, softened eyes and a slow blink — never a broad smile, laugh, tears or exaggerated brow.

[Shot 1] First frame: her fingertip rests at her lower lip, eyes on the lens, starlight on her hair; red-gold sleeve catching a faint glow.

From 00:00.000 to 00:00.860 She lowers her hand from her lips and lays it flat over her heart, shoulder easing; the fire-gold thread begins to glow at her wrist.

From 00:00.860 to 00:01.720 She turns her palm outward toward the lens, fingers opening; the thread lifts and curls upward.

From 00:01.720 to 00:02.580 A small shoulder pop and slight head tilt; her eyes slide toward the starry horizon.

From 00:02.580 to 00:03.440 Her gaze lingers on the horizon, lids lowering a fraction; a gentle breath lifts her chest.

From 00:03.440 to 00:04.300 She turns her face back to the lens, the fire-gold thread thinning in the night air.

From 00:04.300 to 00:05.160 She circles one wrist near her collarbone, a petal drifting away behind her shoulder.

From 00:05.160 to 00:06.020 Her hand lowers out of frame; only the faintest curve touches the corners of her lips.

From 00:06.020 to 00:06.880 She holds soft eye contact, a slow blink, a quiet breath; the last petals drift out of focus.

From 00:06.880 to 00:07.500 She settles chest-up with a barely-there smile, calm and luminous in the starlight; the thread is gone, the night is still.

overall_soundscape:
Night wind over the ridge, faint silk sleeve and gold ornament sounds, distant open-air hush; no voice, no dialogue, no magic sounds, no water.

non_diegetic_music:
<Audio 1> is the complete pre-cut soundtrack for this shot; play it in full, unchanged, from first frame to last. Final chorus cadence at 139.5 BPM; no lip-sync, no spoken performance.
~~~

