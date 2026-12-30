# H3 Prompts — 《月夜圣诞舞厅》双人舞（25 Segments / 36 Jobs）

25 段、36 个独立 H3 Ref2VA Job 提示词，按 SEG01–SEG25 顺序排列。每个 Job 均自包含、可单独复制；参考素材见 `images/`，输入参数见 `parameters/`。

## Job Index

| Job | Title | Duration | Shots | Audio slice |
|---|---|---:|---:|---|
| SEG01-J01 | Invitation | 5.8s | 2 | `seg01_00m00p00s-00m12p32s_mix-seg01-j01.wav` |
| SEG01-J02 | Echo | 6.52s | 1 | `seg01_00m00p00s-00m12p32s_mix-seg01-j02.wav` |
| SEG02-J01 | The space between | 7.875s | 2 | `seg02_00m12p32s-00m23p72s_mix-seg02-j01.wav` |
| SEG02-J02 | First light | 3.527s | 1 | `seg02_00m12p32s-00m23p72s_mix-seg02-j02.wav` |
| SEG03 | Rose on the turn | 10.34s | 3 | `seg03_00m23p72s-00m34p06s_mix.wav` |
| SEG04 | A reply from the right | 11.261s | 1 | `seg04_00m34p06s-00m45p32s_mix.wav` |
| SEG05 | Two rebounds | 10.501s | 3 | `seg05_00m45p32s-00m55p82s_mix.wav` |
| SEG06-J01 | Room for an answer | 8.771s | 2 | `seg06_00m55p82s-01m08p86s_mix-seg06-j01.wav` |
| SEG06-J02 | First shared step | 4.27s | 1 | `seg06_00m55p82s-01m08p86s_mix-seg06-j02.wav` |
| SEG07-J01 | Folded wings | 9.53s | 2 | `seg07_01m08p86s-01m22p87s_mix-seg07-j01.wav` |
| SEG07-J02 | Unfurl | 4.471s | 1 | `seg07_01m08p86s-01m22p87s_mix-seg07-j02.wav` |
| SEG08-J01 | Suspended | 2.729s | 1 | `seg08_01m22p87s-01m33p47s_mix-seg08-j01.wav` |
| SEG08-J02 | Gold wings | 7.871s | 2 | `seg08_01m22p87s-01m33p47s_mix-seg08-j02.wav` |
| SEG09 | Crossed sweep | 10.729s | 1 | `seg09_01m33p47s-01m44p19s_mix.wav` |
| SEG10 | Two axes | 13.773s | 3 | `seg10_01m44p19s-01m57p97s_mix.wav` |
| SEG11 | Figure eight | 13.761s | 3 | `seg11_01m57p97s-02m11p73s_mix.wav` |
| SEG12 | Winter portrait | 11.541s | 1 | `seg12_02m11p73s-02m23p27s_mix.wav` |
| SEG13 | The red knot | 12.581s | 3 | `seg13_02m23p27s-02m35p85s_mix.wav` |
| SEG14 | Against the beat | 11.42s | 3 | `seg14_02m35p85s-02m47p27s_mix.wav` |
| SEG15-J01 | Return signal | 2.824s | 1 | `seg15_02m47p27s-02m59p13s_mix-seg15-j01.wav` |
| SEG15-J02 | Counterpoint | 9.037s | 2 | `seg15_02m47p27s-02m59p13s_mix-seg15-j02.wav` |
| SEG16 | A moving axis | 10.201s | 3 | `seg16_02m59p13s-03m09p33s_mix.wav` |
| SEG17 | A quiet glance | 9.741s | 2 | `seg17_03m09p33s-03m19p07s_mix.wav` |
| SEG18 | Passing the turn | 10.66s | 2 | `seg18_03m19p07s-03m29p73s_mix.wav` |
| SEG19 | One traveling turn | 11.521s | 1 | `seg19_03m29p73s-03m41p25s_mix.wav` |
| SEG20-J01 | Waiting | 7.14s | 2 | `seg20_03m41p25s-03m54p06s_mix-seg20-j01.wav` |
| SEG20-J02 | The question | 5.661s | 1 | `seg20_03m41p25s-03m54p06s_mix-seg20-j02.wav` |
| SEG21-J01 | The answer | 3.75s | 1 | `seg21_03m54p06s-04m06p96s_mix-seg21-j01.wav` |
| SEG21-J02 | Full bloom | 9.151s | 2 | `seg21_03m54p06s-04m06p96s_mix-seg21-j02.wav` |
| SEG22 | The ceiling opens | 12.561s | 4 | `seg22_04m06p96s-04m19p52s_mix.wav` |
| SEG23-J01 | Follow the glance | 4.0s | 1 | `seg23_04m19p52s-04m28p62s_mix-seg23-j01.wav` |
| SEG23-J02 | Catch the glance | 5.102s | 1 | `seg23_04m19p52s-04m28p62s_mix-seg23-j02.wav` |
| SEG24-J01 | Remember | 0.917s | 1 | `seg24_04m28p62s-04m40p52s_mix-seg24-j01.wav` |
| SEG24-J02 | One silent bar | 2.658s | 1 | `seg24_04m28p62s-04m40p52s_mix-seg24-j02.wav` |
| SEG24-J03 | Together | 8.325s | 2 | `seg24_04m28p62s-04m40p52s_mix-seg24-j03.wav` |
| SEG25 | Curtain call | 11.64s | 3 | `seg25_04m40p52s-04m52p16s_mix.wav` |

---

## SEG01-J01 — Invitation

- **duration**: `5.8`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg01_00m00p00s-00m12p32s_mix-seg01-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 5.800-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Open just above the parquet on two pairs of shoes, gold on screen left and red on screen right, the wood seam dead centre. Skim sideways with the reflected tree lights as the feet draw two offset crescents, keeping the red toe visible behind the gold.
At 00:00.000 Both face front side by side in soft preparation, weight on the outside legs, inside toes resting behind the standing ankles and arms rounded low in a quiet low oval. Shoulders settle before the feet move.
At 00:00.395 Misaka lowers into her outside knee and draws her inside toe in one smooth crescent from behind the ankle to the front, her outside arm opening low against the sweep. Her heel stays light and her balance never tips past the supporting foot.
At 00:00.695 Kuroko answers half a beat later with the same crescent, keeping her torso tall and her inside arm delayed behind the leg. Both ankles bend into the brushed floor as the two toes finish parallel.

[Shot 2] At 00:00.995, Cut on the gathered ankle to a level chest-high 50 mm two-shot, holding the moon window on the centre seam. Give each turning skirt its own radius; let the gold skirt open first and the red-checked skirt answer half a beat behind before the bodies settle into one synchronized window-push.
At 00:01.295 Both draw the brushed feet tight to the standing ankles and rise onto the balls of the feet in demi-point. Misaka leads, arms opening to a rounded second; Kuroko follows half a beat later, arms folding in slightly faster to catch up.
At 00:01.795 Misaka pivots one full compact turn on the balls of her feet, spotting the moon window, opening her arms in a soft oval and drawing the elbows a little closer mid-turn to keep the spin alive. The gold skirt lifts late around her.
At 00:02.295 Kuroko completes her own single turn half a beat behind, a narrower radius and a quicker whip of the twin ponytails, landing as Misaka's turn is already gathering. The two turning axes stay vertical and separated.
At 00:02.795 Both close the turns onto their outside heels with soft knees and let the inside toes find the floor. The skirts finish their arcs one beat after the shoulders, then fall quiet.
At 00:03.395 From the heel catch, Misaka and Kuroko draw the shoulder blades down and the bent elbows back past the ribs in a single low pull, fists soft at chest height. The chest stays lifted over the pelvis.
At 00:04.095 They alternate: Misaka sweeps her right arm high while the left cuts low as Kuroko reverses the diagonal, each torso leaning with the arm line and the hips staying level beneath the weight shift.
At 00:04.795 Both bring the forearms across the chest, then press the palms outward to shoulder height in a simultaneous window-opening push. The elbows soften on the release and the shoulder blades settle down the back.
At 00:05.195 The arms lift only to shoulder height, elbows bent and fists turning upward, bodies leaning in a small side accent; then both press the wrists down through a slow liquid wave, fingertips leading toward the floor.
At 00:05.495 On a small lunge exchange, both open and close their fingers once, then draw the arms back low with the elbows just behind the ribs. Knees soften, inside toes stay beside the standing ankles, weight settling onto the outside legs.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG01-J02 — Echo

- **duration**: `6.52`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg01_00m00p00s-00m12p32s_mix-seg01-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 6.520-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline follows the real head, neck, shoulders, torso, arms, legs and feet; the hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Match the previous heel strike from chest height on the same centre seam. Keep the moon above the space between the two heads. See the weight sink before either hand rises. Each bent elbow leaves a small wedge of bright glass between upper arm and waist. Let those wedges trade sizes as the dancers counterbalance. Hold the architecture still while the shoulders change level. The last low curve of the arms leads into the next transfer.
At 00:00.000 Continue the heel catch with both elbows drawn back, outside knees flexed and inner toes beside the standing ankles. Momentum travels down through the shoulders.
At 00:00.295 Both pull the bent elbows down past the ribs. The inside feet slide sideways only far enough to widen the base.
At 00:00.595 Drive up from the outside legs. Misaka throws her right forearm high as the left cuts down. Kuroko mirrors her with the left arm high.
At 00:00.895 Settle over the inside knees. Leave a slim gap between the two raised hands and keep the outside toes grounded.
At 00:01.195 Push back to the outside legs and reverse both diagonals. Let the ribs bend away from the raised arms.
At 00:01.795 Rebound upright. Both forearms cross briefly in front of each dancer's own chest as the feet gather.
At 00:02.095 Uncross in one sharp sweep. The elbows lead, then the palms turn outward together as if pushing open two windows.
At 00:02.395 Stop the arms at shoulder height. Keep the knees springy and let loose hair finish the arc.
At 00:02.995 Fold the forearms upright. Transfer onto the inside feet while the outside knees straighten and the heads incline outward.
At 00:03.595 Lengthen both forearms forward. Soften the wrists and let the fingertips pour down as the heels slowly lower.
At 00:04.195 Misaka bends the left knee into a short side lunge. Her right toes stay pointed and the arms scoop beneath the elbows.
At 00:04.495 Kuroko echoes on her right. Misaka is already pushing off the floor as Kuroko reaches the bottom.
At 00:04.795 Exchange weight to the inside legs, drawing the outside ankles inward. Stop the elbows close to the ribs.
At 00:05.395 Both open the outside feet again and reach the inside arms diagonally above shoulder level.
At 00:05.995 Let the arms fall through a wide arc as the inside toes brush behind the supporting ankles.
At 00:06.295 Round the arms low. Keep the outside legs loaded and the inside toes light behind, ready to take weight.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG02-J01 — The space between

- **duration**: `7.875`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg02_00m12p32s-00m23p72s_mix-seg02-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 7.875-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin on the low arm curve, the loaded outside feet still visible. Track parallel to their travel by less than a window pane. The near edge of a dark column slips out of the left margin while the distant moon barely shifts. Keep a slit of bright floor between the shoes. Come to rest a fraction before the spring, letting the jump finish against a stationary window.
At 00:00.000 Begin with rounded low arms, weight on the outside legs and inside toes tucked just behind. Keep both dancers in their own lanes.
At 00:00.075 Transfer onto the inside foot behind the standing ankle. Lift the opposite heel without raising the shoulders.
At 00:00.375 Place the outside foot a hand span sideways. The arms open from the elbows.
At 00:00.675 Close the inside foot in front and take weight. Complete the three quick changes with the torso tall.
At 00:01.275 Sink through both knees. Slide the outside foot outward as the inside foot chases it, the free arm curving overhead.
At 00:01.575 Gather underneath the hips on lifted heels. Keep the upper body floating at a steady height.
At 00:01.875 Land softly on the outside leg. Extend the inside toe back toward centre while the shoulders turn toward one another.
At 00:02.475 Reverse the glide toward the original marks. Let the outside foot chase and close, keeping the pairs of shoes separated.
At 00:03.075 Let both heels settle. Sweep the arms down into a low oval and bend the knees to load the spring.
At 00:03.675 Misaka brushes her right foot sideways and springs just clear of the floor. Both feet gather beneath her.
At 00:03.975 Misaka lands on both forefeet and bends the knees as the heels lower. Kuroko now springs from her own mark.

[Shot 2] At 00:04.275, Cut on contact to the original straight-on 50 mm axis. Let Kuroko's silhouette on screen right compress while Misaka's silhouette on screen left lengthens. The bright window traces only their bare shoulders, waists, hips and legs. A narrow stripe of reflected window separates the two supporting ankles. Hold through the deceleration. The feet become quiet first; the wrists keep climbing until a small island of light remains between them. Leave that exact opening for the return.
Kuroko lands through her toes and knees. Misaka rises smoothly through the ankles in reply.
At 00:04.875 Both sweep the inside arm up across the body while the outside foot takes the weight. The outside hand extends low.
At 00:05.475 Roll up through the supporting feet. Draw the inside toes to the ankles and let the two high arms unfold above the elbows.
At 00:06.075 Turn the heads inward. Lower the supporting heels progressively while keeping the fingertips suspended.
At 00:06.675 Lengthen both inside wrists toward the moon window. The knees straighten while the outside arms settle.
At 00:07.275 Suspend the two diagonals with the outside feet grounded and heads inclined toward centre. Leave a clear sliver of window between the hands.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG02-J02 — First light

- **duration**: `3.527`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg02_00m12p32s-00m23p72s_mix-seg02-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 3.527-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Open on the same narrow gap between raised wrists, full figures against the window. Stay level as the two elbows release to different heights. With the first exchanged look, slide left and push through the space vacated by the arms. Let Kuroko remain as a soft red shoulder on the right edge. Transfer sharpness from the nearer cuff to Misaka's gaze. Follow the falling hand out of the frame.
At 00:00.000 The inside wrists are suspended toward the moon, the outside feet bearing weight. The gowns are already in full colour.
At 00:00.300 Kuroko drops into a low knee spring. Misaka sustains the high diagonal, the gold skirt still as the checked hem rebounds.
At 00:00.600 Kuroko cuts her left elbow down and springs upright. Misaka follows the rising shoulder with her eyes.
At 00:00.900 Kuroko adds a second, smaller heel beat beneath Misaka's unbroken reach.
At 00:01.200 Exchange levels. Misaka bends into the left leg, right arm curving over her head. Kuroko lengthens up onto the right forefoot.
At 00:01.800 Let the two shoulders pass level as they look at each other. Kuroko opens to screen right, making room for the lens to follow Misaka.
At 00:02.400 Misaka sweeps her right hand beside the rose. Her gaze stays with Kuroko as the elbow drops.
At 00:03.000 Follow the hand down past the right cheek. Kuroko tracks it with her eyes. Keep the downward motion alive across the cut.
Through 00:03.527 Carry the motion through the last frame.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG03 — Rose on the turn

- **duration**: `10.34`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg03_00m23p72s-00m34p06s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 10.340-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Enter behind the descending hand at cheek height. One blurred candle passes along the left border, briefly masking the cut from the previous shoulder. Misaka's rose stays in the upper left and the space she looks into stays open on the right. Wait for the forearm to cross the bodice before changing scale.
At 00:00.000 Misaka alone, right hand already descending beside her face, gaze still directed to screen right.
At 00:00.673 She steps diagonally onto the right foot and sweeps the left forearm across her chest, keeping her shoulder low.

[Shot 2] At 00:01.273, Cut down the diagonal of the forearm to a waist-high full figure with the supporting ankle directly under the rose. Travel sixty degrees around that ankle against the turn, accelerating only as the arms gather. Keep the floor line level. The window bars sweep behind the still-spotted head, then slow as her free toe reverses. End three-quarter front, close enough to read the fingers rising.
Draw the free toe a few centimetres behind the standing ankle. Oppose the advancing right hip with the left shoulder.
At 00:01.873 The left elbow circles over the shoulder. Her left toe describes a shallow crescent as the torso follows.
At 00:02.473 Trace a horizontal oval with the forearms. Fold the elbows in toward the axis as the free toe closes.
At 00:03.073 Sink on the standing knee and pick one fixed point across the room for the turn.
At 00:03.673 Push from the back foot into a clockwise half turn. The short front hem lifts first, the long back layers follow.
At 00:04.273 Keep looking at that point as the shoulders rotate underneath. Draw the forearms close to speed the pivot.
At 00:04.873 Plant the right heel and snap the head back toward the lens. Hold the shoulder line for half a beat while the rose and hair settle.
At 00:05.173 Open the left arm across the turn to check the remaining momentum. The right leg takes the landing.
At 00:06.073 She draws the left foot around the outside of the planted heel, easing out of the twist through the waist.
At 00:06.673 Reverse the toe arc, brushing the inside edge of the supporting shoe without taking weight.
At 00:07.273 Roll upward from ankle to knee to shoulder, opening the left palm at the end of the rise.

[Shot 3] At 00:07.873, Pick up the upward impulse in a chest-up three-quarter portrait. Complete the last few inches of the arc while her chin stays still. Let the near edge of the rose drift into focus, then give the eye beyond it the final beat. Leave looking room on the right for the answering face.
Rise through the knees and let the right fingers float toward the flower. The camera finishes its arc at a close three-quarter angle.
At 00:08.773 Follow the right wrist toward the flower, then let the gaze move past it.
At 00:09.673 Stop the fingers beside the rose and send the gaze just beyond screen right.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG04 — A reply from the right

- **duration**: `11.261`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg04_00m34p06s-00m45p32s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 11.261-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] One continuous full-body three-quarter shot at eye height, gliding alongside Kuroko's travelling phrase from the moon axis toward the candle wall without a cut. Keep her ears, both shoes and the floor reflection in frame from start to finish so the modern-dance footwork, released torso and continuous travelling momentum read as one unbroken dance sentence.
At 00:00.000 Looking back over her right shoulder from screen right, Kuroko starts over the left leg with the right toe touching behind, arms relaxed and open low beside the hips, chest lifted. The glance leaves before the chin.
At 00:01.100 She sinks into a soft knee bend, presses through the balls of both feet to a high half-point, and begins a tight run of quick alternating steps travelling left: feet brushing close beneath the hips, knees soft, torso floating while the arms open into a low oval with one light ballet-inflected line; shoulders stay quiet and the head remains lifted.
At 00:02.350 Without a reset she passes through a light three-step weight shift: right foot crosses behind, left foot opens sideways, right foot closes in front under the pelvis, weight rolling continuously and hips staying level. Arms weave low opposite the stepping foot, wrists soft, breath carrying the phrase.
At 00:03.650 A low gliding step follows: left foot brushes forward and right closes to it as she travels, feet skimming close to the floor, torso held tall with a slight sideways inclination into the travel; the red skirt trails one beat behind.
At 00:04.850 She gathers both feet under the hips and springs into a small low jump, closing both feet in the air with toes lightly pointed, arms lifting into a soft oval; she lands toe-ball-heel with knees bending to absorb and no shoulder bounce.
At 00:05.850 The moment the heels settle she rebounds forward into three quick small steps, feet tight and body sailing; then two low buoyant hops in alternating directions, ankles close, head spotting the moon window.
At 00:07.350 She links the hops with fast alternating connecting steps, feet skimming close under the body, hips quiet, arms carried in a loose low open curve with a trace of ballet line. The whole modern phrase keeps travelling forward with rebound and released weight instead of stopping between steps.
At 00:08.600 At the end of the travel she sinks into a soft knee bend and rolls through a compact cross turn toward the front, drawing the free foot snugly under her, spotting the window, elbows closer to the ribs to keep the turn alive.
At 00:09.700 The turn completes on the ball of the foot; she closes both feet, lowers the heels into a stable narrow stance and opens the arms softly low to the sides. The skirt settles one beat after the body.
At 00:10.550 She shifts weight onto the left foot and slides the right toe forward until it hovers a few centimetres above the bright floor reflection, chest lifted and chin level. Hold the poised toe, eyes front.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG05 — Two rebounds

- **duration**: `10.501`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg05_00m45p32s-00m55p82s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 10.501-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Low full-body view sliding briefly opposite her weight shift, keeping both feet and the floor reflection in frame. Frame the hip and rib isolations clearly; let the bounce read in the knees, not in the camera.
At 00:00.000 Start over the left supporting leg, right toe pointed forward just above the bright floor reflection, left hand planted on hip, right hand resting lightly on the right thigh, chest lifted and eyes front.
At 00:00.550 She lowers the right toe to touch and rebounds instantly: a crisp upward knee-and-hip accent as the right foot snaps back beside the left, hip popping left, right hand sliding off the thigh while the shoulders counter-rotate. A sharp hit and release, not a sway.
At 00:01.350 Her head returns last from the rebound; feet together in parallel, knees spring once, elbows stay sharp and wide.
At 00:02.150 Mirror to the left: left leg extends straight to the side, left toe touches and rebounds with the same crisp accent, hip shifting right while the left hand leaves the hip and the right hand settles on the right hip; the ribcage tilts opposite the hip.
At 00:02.950 She closes the left foot to the right, lowers into a small knee bend with both hands on hips and a chin dip; ponytails finish their swing a beat behind.

[Shot 2] At 00:03.672, Three-quarter full-body view orbiting slowly around the left front of her stance and rising slightly, keeping the wide feet and hip line readable. Do not cut on the hip hits; let the bounce complete inside the frame.
At 00:03.672 She opens both feet into a wide parallel stance with hands on hips, knees never locked, weight dropping onto the left hip.
At 00:04.500 Left hip pops sharply out, ribs curve right, right knee softens; then weight snaps across to pop the right hip out and ribs curve left, head staying level. Two dry hip accents with no travel.
At 00:06.000 She repeats the left-right hip pops with a small down-up bounce on each, elbows pressing forward and shoulders relaxed; ponytail tips lag behind the head.
At 00:07.000 On the last downbeat she settles into the wide stance, both hands still on hips, chest proud, chin dipping once.
At 00:08.000 She peels the right hand off her hip and lets the left arm sweep out wide toward screen left, eyes following the hand while her feet stay grounded.

[Shot 3] At 00:08.472, Cut to a shoulder-up portrait with a static lens and shallow focus. Hold the left arm's outward sweep at frame left and settle on her eyes as the chin lifts.
At 00:08.472 Close shoulder-up portrait: Kuroko holds the wide stance, left hand sweeping down and out toward screen left, right hand on hip, shoulder line tilted, one last small chin nod.
At 00:09.300 Her gaze returns to camera, lips easing into a confident half-smile, chest lifting as both shoulders settle; the left hand remains extended low out of frame left.
At 00:10.000 Hold the close portrait with the left arm extended toward screen left and eyes bright, weight planted evenly.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG06-J01 — Room for an answer

- **duration**: `8.771`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg06_00m55p82s-01m08p86s_mix-seg06-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 8.771-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin at half-body height and glide around the near hand as it crosses her face. Let the forearm pass close to the lens before opening the view down to her feet; keep the candle wall and dark floor as a quiet background.
At 00:00.000 From her right side Misaka's right hand leads the phrase: wrist lifting, fingers trailing as she enters from screen left, right elbow soft and lifted, weight sinking onto the left leg.
At 00:00.700 She begins a cloud-hand spiral: right hand arcs across the front of her face toward screen left, palm turning outward, left hand following below the elbow; torso winds with the hand, shoulders relaxed, head following the leading fingers.
At 00:01.550 Left foot steps across in a cover step, knees soft, pelvis turning under the ribbon of her hands; right palm rolls over at the peak as the elbows sink, the arms moving as one continuous winding ribbon rather than two separate gestures.
At 00:02.500 The skirt lags behind the spiral, then gets drawn forward as she turns her torso; her right hand passes low and begins to draw an invitation line toward screen right, palm up and fingers leading.

[Shot 2] At 00:03.371, Orbit in a slow half-circle around her supporting leg from three-quarter full body, decelerating as the turn completes. Arrive in a quiet full-body view with the right arm line opening toward screen right.
At 00:03.371 She takes weight onto the left foot as pivot and steps back around with the right, turning back to front; shoulders spiral above the supporting leg while the head leads the turn and the eyes spot front before the body arrives.
At 00:04.600 Both arms cross before her face and sink slowly along the body, palms brushing down; knees bend softly as the crossed wrists descend, sleeves and skirt settling late.
At 00:05.900 She opens both arms low and wide, right arm extending toward screen right, left palm resting near the hip; chest lifts, shoulders soften, weight settles into the left leg.
At 00:07.300 Her right arm draws a final long soft line toward the empty space at screen right, palm turning up as an invitation; eyes follow the fingertips, head tilting gently.
At 00:08.200 She holds the line for a breath, left foot light, skirt settling; the right hand remains open, waiting for the reply.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG06-J02 — First shared step

- **duration**: `4.27`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg06_00m55p82s-01m08p86s_mix-seg06-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 4.270-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Full-body two-shot with a gentle sway that settles and locks on the shared beat. Keep Misaka's pointing arm at frame left and Kuroko's entering foot at frame right, then hold both faces and the window between them.
At 00:00.000 Misaka stands screen left with her right arm still pointing into the empty space at screen right, holding one deliberate empty beat, chest lifted and feet light. The gap stays open.
At 00:00.800 Kuroko enters from screen right on the answer: right toe taps twice quickly against the floor beside her left foot, crisp small accents matching the pulse, knees soft and hands loose at her sides. Misaka's eyes shift toward the sound.
At 00:01.650 Both fold their hands in front of the chest and drop into one synchronized knee bounce, weight sinking and recovering together. This is the first shared beat: only the landing is mirrored, not the entire phrase.
At 00:02.500 Each opens one arm to her side while the other hand stays near the heart; Misaka's left arm opens toward screen left and Kuroko's right arm toward screen right, shoulders relaxed.
At 00:03.200 They return their hands to the chest and give two light alternating head nods, eyes finding each other half a beat after the chins turn.
At 00:03.750 Both draw their elbows back and fold their forearms across the chest, knees softening; Kuroko's right foot closes beside her left, ready for the next turn.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG07-J01 — Folded wings

- **duration**: `9.53`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg07_01m08p86s-01m22p87s_mix-seg07-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 9.530-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Keep full colour and warm, steady front exposure throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Warm key from the window side, soft return from the pale floor. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin in a near-full two-shot and follow the shoulders through one quick three-beat phrase, then keep both bodies and the narrowing gap between them readable as they fold and open. Let the camera arc slightly with the outward turn, never crossing between the two profiles.
At 00:00.000 Shoulder to shoulder in the warm light, Misaka on screen left and Kuroko on screen right lean inward until their temples nearly meet, fists tucked under their chins and elbows pointing down. Both sink together into a soft knee bend, inner shoulders almost brushing while keeping separate contours.
At 00:00.800 Still leaning in, left leads and right follows: Misaka pivots on the ball of her support foot as her left shoulder opens away; Kuroko follows half a beat later, both turning outward to face away from the camera. Their hair and ponytails swing into two delayed arcs.
At 00:01.500 Looking over the same shoulder, each sends her eyes back toward camera before the chin follows, spines twisting gently above the supporting hips. The gaze lands cleanly over the shoulder before the bodies begin to return.
At 00:01.900 They complete the outward turn and face front again, feet drawing back under the bodies, fists returning under the chins.
At 00:02.200 Both suffer one crisp synchronized bounce: fists lift a fraction under the chins with a small knee pulse, chins and elbows rising together and bodies lengthening as the ponytails finish their swing.
At 00:02.600 From the front finish, both open their arms to a low diagonal wing line, outer arms reaching low and inner hands near the waist, weight over the outside feet and inside toes drawing toward centre. The camera eases back to hold the full wing span.
At 00:03.700 They sink into soft knees and draw elbows back, folding forearms over the ribs like folded wings while the chests stay lifted and the inner shoulders stay separate. The two low folded silhouettes hold a fraction longer than a breath.
At 00:04.700 From the low fold, both rise through the balls of the feet as elbows lead outward; arms open into a wide high diagonal wing, chests lifting, heads turning outward with the line of the arms. Keep a narrow strip of polished floor between the two bodies.

[Shot 2] At 00:05.330, Lift above the two backs in a slow overhead arc as they pivot, then settle down to a front full-body view as they lower into the final folded stance. Keep a strip of pale floor visible between their bodies and both shoes in frame.
At 00:05.330 Seen from above and behind, both pivot a quarter turn outward with arms held in the high wing, Misaka and Kuroko keeping their outside feet loaded and the inside toes pointed toward centre; a strip of floor stays visible between their bodies.
At 00:06.600 They turn back to the front together, weight settling onto the outside legs, arms lowering in a low semicircle as the elbows soften.
At 00:07.800 Each draws the inner hand across the chest into folded forearms while the outer arm settles low; shoulders stay down, chests lifted and the two figures clearly apart.
At 00:08.700 Both finish loaded over the outside legs with the inside toes pointed to centre, forearms folded across the chest and chins level; hold the quiet folded-wings stance with no extra bounce and no repeat of the turn.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG07-J02 — Unfurl

- **duration**: `4.471`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg07_01m08p86s-01m22p87s_mix-seg07-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 4.471-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Stay at 50 mm, no zoom, in one locked take. Start at waist height in a tight full-body two-shot from slightly front-left, with the folded forearms and the triangular wedges of bright window between arm and waist filling the frame; keep both head ornaments and the soles inside the top 5% and bottom 3% margins. Hold steady at the opening pose. As their hips rock, lower the camera to knee height and tilt up just enough to keep the round moon window centred behind their shoulders. When both palms push forward and the bodies sink, begin a shallow 30-degree arc from front-left toward front-right, staying inside the backlight so the two silhouettes remain separated against the bright glass. On the outward quarter turn and rebound, rise smoothly to chest height while completing the arc back to front centre. Settle as the low crossed-forearm V forms, holding that level 50 mm full-body two-shot on the centre axis through the final beat; keep the same backlight direction and exposure throughout, and keep separate toe shadows visible.
At 00:00.000 Both face slightly outward in backlit silhouette, weight on the outside legs, knees soft; forearms folded across the chest, elbows lifted just enough to leave triangular wedges of bright window between arm and waist. The realistic body contours stay continuous; no garment volume breaks the line.
At 00:00.500 Kuroko rocks first: her hips shift over the outside hip and the bent elbow snaps back a fraction as her outside knee bends; Misaka sustains the folded shape half a beat, then answers with a small hip-driven rock to her side. Both bodies sway from the hips, not the shoulders.
At 00:01.100 They bring folded forearms across the body toward the middle as the ribs turn inward over outward-facing knees. Keep the inner shoulders close but not merged.
At 00:01.650 Both press their palms forward and slightly down in one smooth push, shoulders following the hands while the heels stay grounded; the force travels from the shoulder blades down through the sternum and bent knees, sinking the bodies lower.
At 00:02.200 Let the push continue down: hands sweep behind the hips as if pushing water away, chests folding forward over the thighs, pelvis shifting back to keep balance; the heads stay in line with the spines.
At 00:02.850 They rebound upward through the balls of the feet into a small quarter turn outward, outer shoulders leading and heads following late so the two profiles stay apart.
At 00:03.350 Both pivot back to front, opening their forearms only to low diagonals as the feet widen. Then draw the elbows inward across the ribs and sink over the outside legs, inside toes sliding toward centre.
At 00:04.000 They reach the lowest level with elbows folded low near the waist, crossed forearms forming a soft V, heels grounded and eyes lifted. Hold the low rebound with a clear gap of window light under each elbow.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG08-J01 — Suspended

- **duration**: `2.729`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg08_01m22p87s-01m33p47s_mix-seg08-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 2.729-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Dead-still full-body two-shot with headroom above the raised hands and shoe shapes visible against the bright floor. Let the frame open with the arms and heels without adding camera motion; end just after the heels leave the floor, with the bodies already softening for the cut.
At 00:00.000 Both stand in low backlit preparation over the outside legs, knees bent, inside toes pointed diagonally toward centre; forearms crossed low in front of the pelvis, shoulders relaxed, heads slightly lowered. The body outline stays continuous, with only headpieces and shoe shapes readable.
At 00:00.750 The crossed forearms draw apart, elbows leading as the arms sweep out low; heels stay planted, knees hold the load, chests begin to lift.
At 00:01.450 Arms open wider in a curved displaying-sleeves arc, palms turning up; outer arms rise diagonally toward the top of frame while inner arms stay lower, carving one clean diagonal. The heels are the last to leave the floor.
At 00:02.050 Both rise smoothly onto the balls of the feet, the outer arm reaching its highest diagonal just as the heels lift. Keep a narrow wedge of window light between each upper arm and waist.
At 00:02.500 The high-low diagonal begins to soften before the cut: chests stay lifted, shoulders down, heads turned slightly toward the raised hand, bodies still on high half-point as the knees start lowering into the next turn.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG08-J02 — Gold wings

- **duration**: `7.871`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg08_01m22p87s-01m33p47s_mix-seg08-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 7.871-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Static full-body two-shot keeping the moon window on the seam and both turning radii readable on the floor. The high diagonal is already lowering on the cut into colour; keep both dancers in frame and let the gold skirt open wide while the checked skirt stays narrow and quick. No paused pose before the turns.
At 00:00.000 Cut from silhouette into full colour on the same high diagonal while both bodies are already lowering into a soft knee bend, arms opening wide for momentum; Kuroko gathers her inside toe tight to the support ankle while Misaka lets her free leg brush a wider arc.
At 00:00.900 Kuroko steps onto the ball of her support foot and begins a compact single turn on a narrow radius, arms rounding to a small oval then drawing close to her ribs mid-turn, head spotting; Misaka delays half a beat, sweeping her free leg through a wide crescent before closing it.
At 00:01.900 Misaka follows with a broader single revolution, arms opening wider and free leg brushing a long arc before closing tight; the two vertical axes stay parallel and separated, one narrow, one wide.
At 00:02.700 Both land on their outside heels on the same beat, knees absorbing and arms opening softly; the gold skirt blooms wide while the checked skirt closes faster.
At 00:03.500 Without a reset, Kuroko lets the rebound carry her into one low flowing step toward screen right, arms lifting through the low centre; Misaka stays grounded on the left, opening one arm toward her in farewell.

[Shot 2] At 00:04.800, Start closer at knee-up height as Kuroko travels out of the rebound, track a short half-step right with her, then ease back to the full-body two-shot by 00:06.600; keep Misaka at screen left and both pairs of shoes in frame for the handoff.
At 00:04.800 Cut catches Kuroko mid-step at knee-up height, right shoulder leading as she turns toward screen right, twin ponytails streaming behind; Misaka remains grounded screen left, one arm opening low toward centre.
At 00:05.900 Kuroko's right foot catches the floor on a soft knee and her right shoulder carries one continuous finishing quarter turn; she keeps travelling toward screen right, no stop, no landing rebound.
At 00:07.000 The camera eases into the full-body two-shot with both pairs of shoes and the moon window seam readable; Misaka holds screen left with outside leg loaded and arm opening toward centre, while Kuroko carries her turn and rightward step out of the two-shot, gaze already leading to the empty right side.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG09 — Crossed sweep

- **duration**: `10.729`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg09_01m33p47s-01m44p19s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 10.729-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones, true red-white-gold checked dress and red shoes; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] One continuous full-body single shot on the front axis at waist height, matching the closing full-body scale of the previous segment. Cut to Kuroko alone at screen right, already moving out of the shared two-shot; leave the left side of the ballroom open. Let the camera drift slowly toward screen right with her travel rather than holding still, keeping the lit tree, candles, headpiece and both shoes in frame throughout. No cut to a shoe close-up.
At 00:00.000 Cut catches Kuroko already stepping away from the shared two-shot at screen right, rightward gaze leading; the left side of the ballroom now open and her left arm still finishing a low trail from the turn.
At 00:00.700 Weight sinks onto the left ball; the right toe crosses behind the left and both arms pass low in front before opening to the sides as her torso turns half toward screen right, the checked skirt fanning.
At 00:01.800 The cross-step unfolds into a long low side sweep toward screen right: left foot opens, right foot closes, knees stay bent and the torso sinks through the whole curve; no jump, no hop.
At 00:03.000 She rises slightly onto the left ball and travels with one long gliding step to screen right; arms keep a low oppositional swing and ponytails trail a beat behind.
At 00:04.200 She gathers both feet under her hips and rolls through one compact cross turn to face front; elbows stay close to the ribs while the skirt spirals outward.
At 00:05.400 The turn finishes on the ball of the left foot and the heel lowers; both arms open low as weight transfers onto the left and the right toe slides forward along the floor.
At 00:06.600 The right toe reaches forward with the heel lifted; her gaze sweeps screen left before the head follows, chest lifting as the right heel begins to descend.
At 00:07.800 She does not hover: the right heel keeps lowering as weight moves over it, left arm trailing back, body already travelling toward the next landing.
At 00:09.000 The right heel is a breath above the floor and still descending; left knee softens, left arm opens wide for the coming duet, and the camera gives a half step with the landing.
At 00:10.000 The right heel meets the floor as weight rolls onto it; body stays tall, left arm still opening wide, gaze front-left; the landing itself carries out of the shot.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG10 — Two axes

- **duration**: `13.773`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg10_01m44p19s-01m57p97s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 13.773-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin at waist height with a short arc around both bodies, keeping the two standing feet in separate pools of reflection. Resist chasing the heads during the tuck; let the spotting heads and the different turning radii read in the lower and middle frame.
At 00:00.000 Kuroko lands on her right heel screen right while Misaka rises from her left foot screen left, both lowering into a soft knee bend; arms open wide to a taut horizontal line to gather angular momentum, chests lifted and heads spotting opposite marks.
At 00:00.500 Both push up onto the ball of the supporting foot and release into the first of two flat revolutions, Misaka tracing a wider circle around her axis and Kuroko a tighter one. Free feet draw snug beneath the body, arms opening long.
At 00:01.400 Halfway through, elbows draw inward toward the ribs to speed the turn; shoulders stay down and heads whip around to spot first while the vertical axes never tilt. Skirts and ribbons flare late into wide horizontal rings.
At 00:02.200 They pass through back view and complete the first pair of turns, arms opening again to brake; outside heels catch the floor with a soft knee dip, the two landing accents arriving together despite different radii.
At 00:02.900 Without resetting, both rebound from the heel catch into the second pair of turns, keeping elbows closer through the middle and letting the free legs brush a narrower path; arms float open to slow.
At 00:03.400 They complete the second pair of turns with vertical spines, arms opening from a tight oval to a wide horizontal line as they spot and stop, arriving back to camera at the same instant.
At 00:04.000 They stop hard on the back-facing mark: outside arm shoots straight up above the shoulder, other arm low, free toe pointed slightly behind. Hair and ribbon inertia whips past the shoulder a beat later, and the raised arm holds through the cut.

[Shot 2] At 00:04.200, Cut on the back-facing high pose to a wide back view and crane slowly upward, keeping both backs and the two fans of reflected floor marks visible. Hold the high diagonal backward pose, then let the frame stay still as the heads look back over the left shoulder.
At 00:04.200 Seen from behind and slightly above, both hold the back-facing high diagonal: outside arm straight up, other arm low, free toe pointed slightly behind, spines vertical and chests lifted.
At 00:05.000 The raised outside arm lowers slowly while the shoulders soften; hair and ribbons settle down the back, arms easing toward the sides.
At 00:05.800 Both heads begin turning over the same left shoulder, eyes leading and chins following; bodies remain back-facing, feet crossed on the marked axes.
At 00:06.600 They look back over the left shoulder toward camera, chins lifting after the eyes, arms settling low and slightly curved; the two backs stay in separate pools of reflected light.
At 00:07.300 A soft knee pulse settles weight onto the outside legs while the inside toes draw under, shoulders lifting on a quiet breath.
At 00:08.000 They hold the back-facing crossed-foot stance with eyes over the left shoulder, chests lifted and breath slowing.
At 00:09.000 The same still back-facing pose continues, with only a faint settle of the skirts and one small chin lift, no extra turn and no second raise of the arm.
At 00:10.000 Hold the back-facing crossed-foot stance, eyes over the left shoulder, ready for the cut to the shoes.

[Shot 3] At 00:10.200, Descend toward the two pairs of shoes and the crossing footprints at floor level, keeping the arcs of light reflected in the wood between them. Let the final crossover read clearly before the segment ends.
At 00:10.200 Close on the two pairs of shoes: Misaka's left toe draws a slow crossover line while Kuroko's right heel pivots inward; both shift weight across in front and settle into a narrow figure-eight stance.
At 00:11.600 The toes separate into two opening arcs, then cross again; knees stay soft, ankles close, weight transferring smoothly from outside heel to inside ball.
At 00:12.700 Both finish back to camera over crossed feet, outside arms settled low but still slightly curved, heads looking over the left shoulder; Misaka's left shoe arcs forward along the polished floor, ready for the next step.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG11 — Figure eight

- **duration**: `13.761`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg11_01m57p97s-02m11p73s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 13.761-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start in a close-up of the gold shoe on the polished floor, tracking low around its half-circle. Hold the foot and ankle as the figure-eight base completes, then begin rising as the spiral reaches the knee.
At 00:00.000 Close on Misaka's gold shoe as her left toe begins a slow half-circle forward along the polished floor, heel lifted, ankle supple, weight travelling over the left leg; the hem sways after the foot.
At 00:00.900 She lets the left foot trace a figure-eight base: crossing gently to centre, rolling from ball to inner edge, then opening outward, knee bending and extending with each loop as the pelvis follows.
At 00:01.800 The right foot picks up the other half of the figure-eight, crossing behind the left with weight low; the hip spirals upward through the waist, initiating the arm path above.
At 00:02.800 She finishes one full base loop and rises through both feet, left heel lifting off the floor as the ankle carries the spiral upward into the knees and pelvis.

[Shot 2] At 00:03.627, Rise from full-body to a close orbit around her upper body as the palm spiral climbs, circling about one hundred and fifty degrees behind her before revealing the face. Keep the hands and the turning shoulders in frame as the weight settles onto the left ball.
At 00:03.627 From the feet the spiral travels up: pelvis turns, ribs follow, right hand leads a cloud-hand across the face toward screen left, left hand circling below the elbow, head following the leading fingers.
At 00:04.800 She steps the left foot across in a cover step, palm rolls over at the top of the arc, elbow sinking; torso winds around the vertical axis, weight staying low and connected to the floor.
At 00:06.100 She pivots on the left foot and steps the right foot back around, turning from back view to front; shoulders spiral over the support leg, head spotting front before the body arrives; arms stay one continuous rounded line.
At 00:07.500 Both arms cross before her face and sink down along the chest, palms brushing downward as knees bend; the gold skirt cascades late, sleeves settling after the hands.
At 00:08.700 Arms open low and wide, right arm extending long, left palm near the hip; she rises onto the left ball, right heel stopping as the outer arm finishes its curve.

[Shot 3] At 00:09.627, Settle into a static shoulder close-up with a slow focus change, framing the rose and her lowered eyes. Do not push on the reach; hold the small gap between fingertips and petals.
At 00:09.627 Close shoulder-up: her left heel stops, weight suspends on the ball; the left elbow rises first, then right fingertips drift toward the rose at shoulder height, wrist soft.
At 00:10.900 Her fingers hover just short of the petals, hand turning slowly palm down; eyes remain lowered, chin slightly tucked, breathing quiet.
At 00:12.100 She holds the suspended touch, shoulder relaxing an inch, rose catching warm light; no further reach until the next image.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG12 — Winter portrait

- **duration**: `11.541`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg12_02m11p73s-02m23p27s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 11.541-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] One continuous portrait move: begin at 85 mm on the rose and lowered eyes, draw back slowly with her breathing to a knee-up view, then ease back in to the shoulder and the gold flower knot. Keep the light direction consistent and let the camera settle before the final stillness.
At 00:00.000 Close shoulder portrait: Misaka stands poised with fingertips resting at the rose on her chest, eyes lowered, breathing shallow; the gold shoulder flower catches the light. This is a held editorial portrait with movement kept tiny and precise.
At 00:01.500 Her shoulders lower first, ribs sliding down and inward; knees soften a fraction, chin stays level; the hand at the rose resets one finger at a time, only knuckles shifting.
At 00:03.000 Weight eases toward the left foot by a centimetre, hip lifting slightly, torso lengthening to the right; the shoulder line tilts then recovers.
At 00:04.500 Her chin lifts a centimetre and the eyes slide up to the lens before the head follows; brows soften, breath visible at the collarbone.
At 00:06.000 She lets one arm drift outward in a slow side reach toward the candle wall, wrist turning over, fingers trailing, skirt fold changing after the ribs; then weight returns to centre.
At 00:07.500 The hand at the rose leaves the flower and her fingers trace a lazy spiral near the shoulder knot, elbow floating; head tilts minutely left then recovers.
At 00:09.000 Weight settles back between both feet; shoulders drop and the neck lengthens; her gaze stays on camera, lips easing.
At 00:10.200 Her hand brushes past the shoulder gold flower knot and pauses, thumb and fingertips just grazing; body still, portrait patience, breathing slow.
At 00:11.000 Hold the final still portrait, fingers at the shoulder knot, eyes steady; let the room light shift subtly on the gold folds.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG13 — The red knot

- **duration**: `12.581`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg13_02m23p27s-02m35p85s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 12.581-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start tight on the red bow as the cut lands from the gold rose; the bow is still swinging as the hand leaves it. Rise with the withdrawing arm to her head and shoulders, then ease back to a waist-up view as the first turn begins. Keep one long arm arc continuous and readable; do not break it into wrist flourishes.
At 00:00.000 Cut lands on the red bow while her fingers leave the knot and the ribbon swings; before the swing dies, her right hand draws one long arc diagonally down and out to screen left, left hand following at chest height.
At 00:00.600 The same arm arc carries out of frame left; her chest turns after it, shoulder before head, as the camera rises from the bow to her shoulders.
At 00:01.200 The arc loops around her side into a wide open line at shoulder height; weight rolls onto the left foot and the right toe touches lightly.
At 00:01.800 On the same continuous line, her right arm sweeps overhead and the whole body begins a quarter turn; the checked skirt trails the turn.
At 00:02.400 The open arm line reaches the opposite diagonal as weight rolls onto the ball of the left foot, body already turned three-quarter; no pause before the cut.

[Shot 2] At 00:02.925, Cut to a three-quarter full-body view and retreat with her travelling line. Keep the supporting foot, hips and both arms in frame; let the camera give ground along the floor without dropping the body.
At 00:02.925 Cut catches the same open diagonal arm as her right toe steps behind the left; she travels through one continuous half-turn rather than a series of quick steps.
At 00:03.600 Weight carries onto the left foot while the right leg opens behind; the torso turns and both arms sweep from one diagonal to the opposite in one uninterrupted curve.
At 00:04.800 She finishes the half-turn and glides two long steps toward screen left, left arm leading and right arm following; hips stay over the supporting foot as the camera tracks alongside.
At 00:06.000 Without stopping, she reverses the path on a deeper knee bend and sends the right arm low, left arm high; skirt and ponytails lag behind the change.
At 00:07.200 One long side step carries her back toward centre; both arms rise through centre and open wide, chest lifting as the step lengthens.
At 00:08.000 Weight moves onto the right ball as she passes into a soft quarter turn toward screen left; the left arm already begins its lift.

[Shot 3] At 00:08.325, Lift to a high three-quarter view following the feet, then level out slowly at chest height as she travels. Keep the supporting shoe, travelling step and lifted wrist readable in one frame.
At 00:08.325 Cut to the high three-quarter view as her left foot steps forward and the right toe draws a half arc behind it; the open arm ripple continues through the torso, not the wrist.
At 00:09.300 The step opens into a travelling slide toward screen left, right toe barely skimming the floor; both arms are carried high to one side and the body tilts with the momentum.
At 00:10.200 Weight sinks through the left knee and rises into another half turn; the right knee softens and the left wrist opens at shoulder height during the turn.
At 00:11.200 The turn carries past quarter while the right foot catches behind; left wrist keeps opening forward and the camera begins to level with the full body.
At 00:12.000 Instead of stopping, she takes one more low step screen left with the left wrist open and right knee soft; chest and gaze already lead toward the front of the room, carrying the motion into the next passage.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG14 — Against the beat

- **duration**: `11.42`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg14_02m35p85s-02m47p27s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 11.420-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start low front full-body in a short level track. The first beat catches her arriving from the previous left step, then let both diagonal arm lines and the floor contact stay in frame through the weight shift. Keep both feet on the floor through the low bend; no jump and no rebound at the end.
At 00:00.000 Cut catches her arriving front from the previous left step: left wrist already open at shoulder height, right knee softened, both feet under her, weight still moving onto the left foot.
At 00:00.600 Her left arm sweeps up past her head to a high diagonal while the right fist draws into the chest; the left leg takes full weight and the right knee turns out.
At 00:01.200 The right arm opens onto the opposite high diagonal as the left heel lifts behind her; chest tilts with the reach and the whole body follows one continuous line.
At 00:01.800 She lets the lifted heel float back down and rolls through both feet into a low knee bend without leaving the floor; both arms gather through the low centre.
At 00:02.300 At the bottom of the bend, both hands float outward at shoulder height with soft elbows; knees stay deep and the torso keeps turning side-on, no extra bounce and no stop.

[Shot 2] At 00:02.600, Side full-body view with the camera still. Leave negative space toward screen left and keep the feet and floor reflection visible; the anti-jump beat is a suspended rise, not a dead stop.
At 00:02.600 Cut catches the low bend from the side; she starts to rise for a second jumping beat but lets the lift die before her feet leave the floor, knees staying deep as both arms lower to waist height.
At 00:03.500 The unspent lift stays suspended for one beat: chest rises, shoulders lift, gaze slides toward screen left; no step lands, and the tension reads as a held breath rather than a stopped pose.
At 00:04.400 Her weight rolls slowly onto the left foot; the right toe brushes the floor beside it, and the left hand peels away from the waist with a soft elbow.
At 00:05.400 The left hand keeps rising toward screen left while her torso follows the shoulder blade; the right heel begins to lift and the gaze stays left.
At 00:06.200 The right heel peels off the floor as the left hand reaches further left; body already turning and travelling, momentum carries through the cut.

[Shot 3] At 00:06.544, Glide from half-body to an open view that includes the extended hand and the floor line, moving with the arm toward screen left. Keep her head, open palm and the left edge of frame composed together.
At 00:06.544 Cut catches the rising left arm from half-body; the camera glides back to include the extended hand and the supporting shoe as she turns toward screen left.
At 00:07.800 The left palm reaches its furthest point toward screen left at chest height, fingers long; right hand rests near her heart, weight fully over the left foot, right heel lifted.
At 00:08.800 Without dropping the arm, she turns her torso further left and takes a soft sliding step toward screen left; the palm stays open and the chest leads.
At 00:09.800 The right foot passes behind and closes softly; left palm continues forward, weight rolling through the step as the camera moves with her.
At 00:10.600 The reach is a moving offer, not a held pose: left arm still extending toward screen left, body still travelling, right heel light; the open palm leads out of frame into the next hand.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG15-J01 — Return signal

- **duration**: `2.824`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg15_02m47p27s-02m59p13s_mix-seg15-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 2.824-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Close on the wrists and forearms, sliding along the incoming forearm with shallow focus. Follow the hands through the X-cross and horizontal opening, ending with the right palm suspended just left of centre.
At 00:00.000 Close on Misaka's forearm as her right hand enters from screen left and moves toward centre, wrist soft and fingers long; body steady and lifted.
At 00:00.600 Both forearms cross in front of her chest in a clean X, one wrist passing over the other; elbows stay close to the ribs, shoulders down.
At 00:01.300 The crossed arms open horizontally to both sides, palms turning up, fingers lengthening away; the opening is controlled from the centres of the shoulder blades.
At 00:02.000 Her right palm floats on a left-of-centre line, elbow soft; left arm continues off frame left. She leaves the offered palm there, waiting.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG15-J02 — Counterpoint

- **duration**: `9.037`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg15_02m47p27s-02m59p13s_mix-seg15-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 9.037-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin in a two-shot from medium to full body, retreating along the joined palm line. Keep both shoes and the space between their shoulders in frame as they move into the modern duet phrase with a light ballet-inflected arm line.
At 00:00.000 From the wrist close-up, Misaka's right palm waits left of centre; Kuroko's left palm meets it palm-to-palm with a light touch, sleeves brushing, both elbows soft.
At 00:00.700 They lower their hands and step together into a narrow parallel stance with soft knees, weight over the balls of both feet, shoulders quiet; Kuroko echoes Misaka's breath half a beat behind.
At 00:01.500 Both rise onto the balls of the feet and travel through quick small alternating steps, feet closing tightly under the hips, knees soft and torsos lifting tall; outer arms open to a low wide line with a hint of ballet carriage while inner arms stay linked by the shared palm line.
At 00:02.500 They pass through a light three-step weight shift in place: back foot crosses behind, side foot opens, front foot closes, hips level; hands separate and open low, Kuroko following half a beat late without losing the gap.
At 00:03.200 Misaka leads a low gliding step sideways, foot brushing forward and trailing foot closing; Kuroko chases and closes beside her, skirts lifting late, the space between shoulders held even.

[Shot 2] At 00:03.700, Drop to a low tracking view beside the floor and stop as they stop. Keep both pairs of feet and the lifted heel legible; let the final asymmetry settle inside the frame.
At 00:03.700 They sink into a soft knee bend, gather both feet under the hips, then spring into a small low jump closing both feet in the air; landing toe-ball-heel, knees bend together, arms opening low.
At 00:04.800 Without resetting, Misaka glides through a second low gliding step toward screen left while Kuroko mirrors with a slightly smaller step; both reverse the three-step weight shift: back foot crosses behind, side opens, front closes, weight rolling continuously.
At 00:06.000 They finish with one small hop and land with knees absorbing, hands drawing in to the chest; shoulders stay level and faces front.
At 00:07.000 Both settle into a quiet parallel stance, inner hands opening low toward the gap; Kuroko lifts her right heel first while Misaka remains planted on her left foot.
At 00:08.000 Misaka softens her left knee, right foot pointed lightly behind; Kuroko's right heel stays suspended, left hand opening toward Misaka's palm.
At 00:08.700 Hold the poised asymmetry: compact stances, one heel lifted, both chests lifted, ready for the next step.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG16 — A moving axis

- **duration**: `10.201`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg16_02m59p13s-03m09p33s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 10.201-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Diagonal full-body two-shot, drifting back with the red checked skirt as they exchange depth. Keep both extended index fingers and the gap between their bodies visible; let the arm lines connect across the frame.
At 00:00.000 Kuroko begins with her right heel lifted, Misaka planted on her left foot; both raise their arms on a high-low diagonal, index fingers extended and other fingers curled, backs arching as they look up toward the fingertips.
At 00:00.900 The arms sweep down to level and point straight forward, index lines parallel with zero angle, torsos tipping forward from the hips; feet stay shoulder-width, knees soft.
At 00:01.900 Both cross-step to exchange foreground and background: Misaka passes behind Kuroko with enough room, index arms staying pointed forward unbroken like parallel arrows; hips turn while the arm line holds.
At 00:02.900 They open diagonally downward, pointing toward the floor with side tilts, then sweep back diagonally up; heads follow the pointing fingers, chests opening, the two arrow lines staying parallel.

[Shot 2] At 00:03.663, Drop low and closer to Kuroko, passing under the paired arm lines. Keep her side lunge, extended fingers and the floor reflection sharp while Misaka partially blurs behind the arm line.
At 00:03.663 Cut lower and closer on Kuroko as she passes under the paired arm lines: right foot steps out into a side lunge, left leg straight, right arm pointing low and left arm high, torso leaning into the diagonal.
At 00:04.600 She reverses the height of her arms while holding the lunge: left arm points low, right arm lifts high, spine lengthening from hip to fingertip, head looking up.
At 00:05.400 She pushes off the lunge to switch sides, feet crossing softly beneath her; the arm line rotates with her shoulders but the index fingers stay extended.

[Shot 3] At 00:06.063, Rise from Misaka's side lunge to full two-shot as the heights swap, then level off for the final hand-to-eye glance. Keep both faces and the negative space between them readable.
At 00:06.063 Misaka comes forward into her own side lunge, left foot out, right arm high and left low, eyes following the high finger; Kuroko settles to her right with the opposite arm diagonal.
At 00:07.400 They exchange heights: Misaka lowers into the lunge while Kuroko rises onto the balls of her feet, one arm reaching high; then both reverse, arms painting two clean counter-diagonals without touching.
At 00:08.600 Arms fold down to the sides and feet gather, both facing front; Misaka lifts her right hand to the side of her eye, fingers framing the glance, while Kuroko stops on screen right with arms relaxed.
At 00:09.600 Misaka's eyes settle on the space right, chin lifted, hand still near her eye; Kuroko waits.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG17 — A quiet glance

- **duration**: `9.741`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg17_03m09p33s-03m19p07s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 9.741-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start in a near portrait and pull back slowly outside the shoulder as the arm lifts and she turns. Keep the crossed wrists and the rib arch readable, then settle closer on the face and hand at the end.
At 00:00.000 Near portrait: Misaka holds her right hand at the side of one eye, gaze lowered, shoulders still. The eyes do not move first; the shoulder line initiates a slow lateral arc.
At 00:00.800 Both arms lift overhead, wrists crossing above the crown as she rises onto the balls of her feet; elbows frame the face as she pivots half a turn to back view, head staying last.
At 00:01.700 Back view: arms open horizontally into a T with palms facing behind, shoulder blades sliding down; the right elbow bends to drape the forearm over her head while the hip pushes right into a sassy back pose.
At 00:02.500 She turns back to front, arms lowering, right hand trailing to her face; weight settles over the outside foot, chest lifted.
At 00:03.100 Her right hand arrives beside her eye again, fingers framing the glance, left hand moving to her hip; chin tucks, eyes find camera then slide right, lips easing into a small smile.

[Shot 2] At 00:03.662, Lock on the supporting foot and hold a full-body side view. Let the final right-shoulder rotation and the sweep of the gold skirt travel across the frame while her face stays in profile.
At 00:03.662 She holds the still pose three beats: right arm folded over her head, wrist bent, left hand on hip, chin tucked, eyes to camera then glancing right; shoulders quiet, only breath moving the ribs.
At 00:05.000 Then only her right shoulder rotates back, initiating a long side arc toward back view; she does not complete a full turn—the right shoulder and gold skirt sweep out toward screen right while her face stays in profile.
At 00:06.800 Her left arm opens low for balance, right arm trailing the shoulder arc; the gold skirt fans and sweeps right, hem lagging after the torso.
At 00:08.300 She settles side-on, right shoulder back, chin lifted, eyes looking right; gold fabric still moving as she holds the pose, offering the turn to the next dancer.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG18 — Passing the turn

- **duration**: `10.66`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg18_03m19p07s-03m29p73s_mix.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 10.660-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start close on the edge of the red checked skirt and rise to full body along her front, following the sweep in the same direction. Let the camera make room for the turning skirt without crossing the body line; keep the supporting foot and skirt arc readable and leave no dead stop at the check.
At 00:00.000 Cut catches the gold skirt's sweep leaving the previous frame: Kuroko's right shoulder continues the same direction, her red checked skirt still travelling as she crosses the left foot in front and rolls onto its ball.
At 00:00.900 She turns through the crossing step, arms opening to mid-height for balance and then drawing closer to the ribs to keep the turn alive; head stays on its spot until the last moment.
At 00:01.800 Her head releases to the new direction, twin ponytails whipping behind; the free leg brushes the floor and closes under her as the half turn completes.
At 00:02.900 Instead of checking still, her weight rolls straight into a low side step; side-on to camera, arms open to low diagonals with one wrist leading, red skirt still finishing its arc.
At 00:03.500 The right foot takes weight while the left toe points out; arms gather for the next push and the torso already turns back toward camera.

[Shot 2] At 00:04.121, Lock the supporting foot in a front-side full-body view, then push slowly toward her upper body as the left wrist rises. Keep the still supporting shoe and lifted wrist in frame, and let the camera drift right with her exit step.
At 00:04.121 Cut catches the left toe pointing out over the right foot; she sits into a soft knee bend, arms opening at different heights with palms up.
At 00:05.000 She presses off the right foot into another compact half turn, arms sweeping into a soft oval and then opening; head spots the new direction before the shoulders arrive.
At 00:06.000 The half turn lands on the ball of the left foot, free foot checking beside it, knees soft; ponytails trail the landing.
At 00:07.000 The left wrist begins to rise below shoulder height as the right toe slides back; torso begins turning toward screen right and the camera eases with it.
At 00:08.000 The right hand brushes near the opposite shoulder while the left wrist continues up; she takes one sliding step toward screen right, chest leading.
At 00:09.000 Weight travels onto the right foot; left wrist reaches shoulder height, right toe trailing, camera following a little.
At 00:09.800 Without stopping at the pose, she carries the lifted left wrist through toward screen right; torso is already opening for the duet, right toe leaving the floor as the cut arrives.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG19 — One traveling turn

- **duration**: `11.521`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg19_03m29p73s-03m41p25s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 11.521-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones, true gold gown and red-white-gold checked dress; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] One continuous two-shot on the front axis, starting at full-body width with both dancers and the floor between them visible. The camera is already drifting a short half-step with the opening weight shift; through the turn it tracks the shallow diagonal toward screen right, then eases inward to a chest-up two-shot as their hands meet. Keep both pairs of hands and chests in frame. No internal cuts.
At 00:00.000 Cut catches Kuroko arriving on screen right: left wrist already lifted at shoulder height, weight still flowing through the right foot; on screen left Misaka opens her right arm in one long low arc, both knees soft.
At 00:00.800 Misaka draws a slow half-circle with her right arm, weight moving left to right over four beats, hips tracing a shallow arc; Kuroko answers with one continuous side glide on screen right, ribs curving away from the motion, no quick bounce.
At 00:01.800 Misaka's arc widens as her left foot steps forward; Kuroko glides back toward her mark on one softened knee, left arm trailing; both stay in their own lanes with clear space between them.
At 00:02.900 Their arcs meet at centre: Misaka's right hand sweeps low while Kuroko's left wrist turns over; both roll onto the right foot together and stay tall through the chest.
At 00:04.000 Both close the gap slightly, arms folding across the chest as they pivot onto the right ball; gazes turn toward the same shallow diagonal toward screen right.
At 00:04.800 They step onto the right ball and drive into one full flat traveling spin toward screen right; Misaka leads half a beat and Kuroko follows on the same axis, elbows tucking in mid-turn, heads spotting, skirts opening into two separate circles.
At 00:06.600 Halfway through the turn the axes remain parallel and well separated, skirts flaring, free feet tucked close under the hips and both pairs of shoes readable; the camera slides a short half-step right so the turn reads as travel across the floor.
At 00:07.800 They complete the full revolution facing front, open both arms wide to brake and land together in a soft knee dip; skirts settle late, lanes kept with space between them.
At 00:08.800 The rebound is one continuous rise: both knees extend slowly as the arms float down from the open line, with no bounce in place.
At 00:09.800 They turn slightly toward each other, hands drawing inward toward the chest as weight rolls onto the inside feet; the camera starts pushing in.
At 00:10.800 Their hands close to a soft point at chest height, Misaka's gaze finding Kuroko's across the gap; camera keeps pushing in, no held pose.
At 00:11.300 They are still settling onto their feet as the hands meet, chests lifting with the breath and motion continuing into the close view of the folded hands.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG20-J01 — Waiting

- **duration**: `7.14`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg20_03m41p25s-03m54p06s_mix-seg20-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 7.140-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Close on the folded hands and follow the elbows up to the side face, keeping both wrists in frame through the cheek frames. Use shallow focus so the small circles stay legible.
At 00:00.000 Close on Misaka's hands folded at the centre of her chest, wrists close, elbows soft, shoulders lowered; the pose is quiet and small.
At 00:00.600 Right wrist makes a small inward circle and draws back to the chest, index finger flicking outward on the accent; left wrist follows with its own small circle.
At 00:01.400 Both wrists spiral outward together, hands opening only to shoulder width, fingers spread; the movement stays in the wrists and forearms.
At 00:02.300 Right hand lifts to frame her cheek, elbow floating, head tilting into the palm; left hand mirrors half a beat later, side rose catching the warm light.
At 00:03.000 Both arms ripple upward from the elbows, wrists waving above head height, fingers loose; she rises onto the balls of her feet.

[Shot 2] At 00:03.540, Pull back to a full-body view near the centre mark. Keep her right side and the extended palm in frame as the elbow leads the slow turn to screen right.
At 00:03.540 Continue the overhead ripple, both wrists waving like ribbons above her head, elbows lifted and chest open; knees soften in a light counter-accent.
At 00:04.200 Both hands drop sharply with a quick downward flick; knees release, arms settling low for a beat.
At 00:04.800 She settles onto the centre mark, feet under her, chest lifted; hands return to rest at the chest as the ripple dies.
At 00:05.200 Right elbow leads a slow outward circle, hand turning palm up as it rises to her side; torso turns right with the elbow while the left hand rests near the sternum.
At 00:05.900 Right palm extends to screen right at chest height, fingers long, elbow soft; left shoulder stays back, weight on right leg, eyes following fingertips.
At 00:06.500 She settles the turn, right palm turned up, body side-lit; left hand leaves the chest and falls to her side.
At 00:07.000 Hold the offered palm toward screen right, torso turned, eyes on the hand, feet grounded.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG20-J02 — The question

- **duration**: `5.661`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg20_03m41p25s-03m54p06s_mix-seg20-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.

summary:
A 5.661-second vertical 9:16 live-action dance passage. One dancer only, Misaka with her short bob and a small side rose. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Static full-body silhouette on the front axis. Keep the palm, the foot half-circle and the narrow gaps of bright window between arm and waist legible; hold the final hovering palm in the same frame.
At 00:00.000 Hard cut from full colour into real backlit silhouette on the same extended right palm height. In backlit silhouette Misaka begins from the extended right palm, body turned right, feet apart, left hand near her side; the realistic body outline stays continuous, only head ornaments and shoe shapes readable.
At 00:00.700 Right palm leads a cloud-hand across the front of her face toward screen left, wrist turning, elbow soft; torso winds with the arm while the left foot begins a slow half-circle on the floor.
At 00:01.600 The left foot draws its half-circle, cover-stepping across the body with knee soft; right palm rolls over at the top, elbow sinking as the spiral passes through her waist.
At 00:02.600 She settles weight onto the left foot, heel stopping, torso still spiraling; right arm sinks low and then opens out toward screen right.
At 00:03.500 Right palm turns upward as it extends right, elbow soft, body side-turning right; left hand rests near the hip, and a slim band of window light opens between right arm and waist.
At 00:04.500 Hold the offered palm toward screen right, weight on the left leg, head turned to follow the hand, totally still; the last spiral settles in the outline.
At 00:05.200 One quiet breath lifts the chest, the palm staying open and the body balanced; ready for the answer.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG21-J01 — The answer

- **duration**: `3.75`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg21_03m54p06s-04m06p96s_mix-seg21-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 3.75-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Static full-body silhouette on the front axis, keeping Misaka held on screen left and Kuroko on screen right. Frame both pairs of shoes and the space between their palms; let the small knee dip read before the arms open.
At 00:00.000 Continuing the same real backlit silhouette, Misaka on screen left reaches her right hand toward centre while Kuroko on screen right lifts her left palm to meet the same height; both elbows soft, feet apart, body contours continuous and only headpieces and shoe shapes readable.
At 00:00.700 Their hands gather and fold in front of the breastbone as both knees dip in one small bounce; shoulders stay down, chests lifted, backs straight.
At 00:01.450 Each opens her outer arm sideways at the same height, palm up: Misaka's left arm opens to screen left, Kuroko's right to screen right; inner hands stay at the centre line, eyes finding each other.
At 00:02.250 They return both hands to the chest and give two light alternating head nods, chins arriving after the eyes; the knees soften on each nod.
At 00:02.950 Both draw their elbows back toward the waist, hands opening into low soft fists, knees bending into a quiet soft-knee load; weight settles evenly to load the first spin.
At 00:03.500 Hold the loaded stance with a narrow wedge of window between each bent elbow and waist, faces front, ready to spring.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG21-J02 — Full bloom

- **duration**: `9.151`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg21_03m54p06s-04m06p96s_mix-seg21-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 9.151-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Full-body two-shot on a fixed centre axis, wide enough for the skirts to open without clipping the frame. Keep both pairs of feet and both turning circles readable; do not follow the faces during the turns.
At 00:00.000 Hard cut from silhouette into full colour on the same loaded stance. From the loaded stance both step onto the right foot and lift the left arm to lead, palms turning; knees spring and torsos straighten as if opening upward.
At 00:00.550 First full turn: both push into a clockwise 360-degree spin on the ball of the supporting foot, arms opening wide initially and drawing slightly closer mid-turn to accelerate, free legs tucked near the ankles. The gold skirt and the red checked skirt flare into two separate circles.
At 00:01.800 They complete the full turn facing front and swing both arms outward to brake, skirts still travelling; knees dip to absorb the landing.
At 00:02.500 A small bounce cushions the stop: knees dip and rise once, arms relaxing only a fraction, eyes bright and ready to reverse.

[Shot 2] At 00:03.120, Begin on the same full-body axis, then arc outward and rise into a wide three-quarter back view as the rebound carries them around. End with both backs to camera and the bright hall opening in front of them.
At 00:03.120 Both rebound from the cushion and launch into a counterclockwise 360-degree turn, left arm lifting first; elbows tuck a little tighter at the middle to keep the spin alive, spotting heads whipping after shoulders, two skirts flaring opposite.
At 00:04.700 They finish facing front and fling both arms outward, shoulders opening; feet close together as arms drop and settle, hair and skirts finishing late.
At 00:05.900 A final soft knee bounce lands with both feet together; then they open their arms wide and use the rebound to pivot back to camera, a clean half-turn on the balls of the feet, skirts swinging outward with the change of direction.
At 00:07.200 Both settle with backs to camera, feet closing under them, arms opening low and wide; skirts float outward as the bright hall opens before them.
At 00:08.300 Hold the back-facing stance, shoulders relaxed, skirts settling outward, ready for the wide glide.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG22 — The ceiling opens

- **duration**: `12.561`
- **shots**: `4`
- **audio_file**: `task/audio_cuts/seg22_04m06p96s-04m19p52s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 12.561-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] High back view craning down along the centre axis to full-body height. Keep both backs, the skirts and the floor reflection visible while they glide sideways; let the camera descend smoothly with the drop rather than shaking with the steps.
At 00:00.000 Both stand with backs to camera in the bright ballroom, feet wide, arms opened diagonally down from the sides with palms facing down, chests lifted. The gold and red skirts float outward after the turn.
At 00:00.700 Kuroko shifts her hips left and Misaka right, both sinking from the hips as weight slides sideways; arms stay long in the sloping gliding position, bodies leaning only slightly with the ankles.
At 00:01.600 They glide one step sideways without lifting their feet high: the lead foot slides and the other follows close to the floor, skirts and hair lagging two beats behind the hips; arms remain wide like wings.
At 00:02.600 Both press their arms down along their sides to hip height, knees bending deeply, pelvis dropping to the lowest point; heads stay lifted and shoulders draw back slightly.
At 00:03.400 From the bottom they sweep both arms behind the hips like pushing water, using the arm swing to turn direction and rise; chests lift, feet slide back under them, skirts catching up.

[Shot 2] At 00:04.238, Push in briefly from Misaka's same side, keeping her full arm arc, shoulder line and turning profile in frame. Follow the hand toward screen right and hold the long line before the cut.
At 00:04.238 Misaka gathers her weight over the left foot and starts a slow four-beat arc with the right arm: the arm opens low to the side, rises across the front of her body, and reaches toward screen right, fingers long and wrist soft.
At 00:05.300 Her torso follows the arm in a long side curve, ribs lengthening, eyes tracking the fingertips; feet stay planted, left hand resting near her waist.
At 00:06.400 She folds the arm down in a soft spiral and brings her left hand toward the centre line, ending with both hands open toward Kuroko; her face turns right, chin lifting.
At 00:07.200 Hold the long line a beat while the arm settles, shoulders soft, ready for the answer.

[Shot 3] At 00:07.838, Shift to Kuroko's main view and focus along the arriving hand line. Keep her face, both hands and the floor contact in frame as the long line meets her fingertips.
At 00:07.838 Kuroko receives the line with her left hand open, palm up; one light foot accent—right heel pressing then left toe—marks the catch as her wrist bends to meet the incoming gesture.
At 00:08.700 She draws the line toward her own shoulder with both hands, elbows soft, torso turning slightly inward; head dips once.

[Shot 4] At 00:09.638, Cut to a half-length two-shot and pan slowly along the falling wrist line. Keep both faces and shoulders in frame; settle as Misaka turns right and Kuroko's arm drops.
At 00:09.638 Both bring the shared line back toward their left shoulders; Misaka's right arm lowers while Kuroko's left hand settles near her collarbone, shoulders easing.
At 00:10.600 Misaka turns her head toward screen right, chin leading; Kuroko lets her arm fall completely to her side, head still slightly turned toward Misaka.
At 00:11.500 Hold the two half-figures in quiet profile, arms lowered; the skirts settle and breathing slows.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG23-J01 — Follow the glance

- **duration**: `4.0`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg23_04m19p52s-04m28p62s_mix-seg23-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.

summary:
A 4.000-second vertical 9:16 live-action dance passage. Misaka dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Begin just outside Misaka's turning shoulder, cropped below the waist, and wrap in a tight half-circle clearing the rose as her head passes through profile. Slow as the wrist winds inward, then take the remaining speed into a short rightward whip pan as the shoulder stops.
At 00:00.000 Misaka begins from her rightward glance, bending softly over the left supporting knee as the right toe crosses in front of the ankle, heel light; the right shoulder starts the turn before the head.
At 00:00.700 She rises slightly and pivots through a half-circle on the ball of the left foot, hips turning under a lifted ribcage, free foot checking behind; the right wrist winds inward ahead of the shoulder.
At 00:01.600 Her head stays on its original spot until the last instant, then whips right with the short bob; shoulders finish turning as the supporting heel turns, chest tall.
At 00:02.400 She brakes the rotation with a soft knee, letting the right shoulder overshoot and the right hand whip outward at shoulder height, fingers trailing.
At 00:03.000 Hold the half-turn finish, right arm extended to the side, left hand low, eyes on the right; weight settles on both feet and the held finish breathes through 00:04.000.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG23-J02 — Catch the glance

- **duration**: `5.102`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg23_04m19p52s-04m28p62s_mix-seg23-j02.wav`

```text
subject_definitions:
<Subject 1>: Kuroko. Use <Picture 1> for her identity, the face shown in <Picture 1>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, red shoes, and bare wrists with only her red-and-white plaid bow cuffs; no watch, no bracelet, no ring.

summary:
A 5.102-second vertical 9:16 live-action dance passage. Kuroko dances alone throughout. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Start close on the already-moving right arm and pull back smoothly to full body as its low arc carries her weight. Follow the cross-step and half-turn with one steady rightward arc, slow on the turn axis, then settle at medium distance as the left palm opens toward screen left at chest height.
At 00:00.000 Kuroko is already in motion on the right foot, left toe sliding behind the ankle, right arm sweeping down past her hip while her torso turns left and her gaze follows the hand. Her wrists are bare apart from the plaid bow cuffs.
At 00:00.800 Her left foot opens to screen left and takes the weight; the right arm carries the same low arc across her body while the left arm opens behind her for counterbalance, knees soft and hips level.
At 00:01.600 The weight rolls onto the left ball into one continuous half-turn, right leg brushing close, elbows held near the ribs, head spotting the candle wall; the checked skirt follows the turn a beat late.
At 00:02.600 Her right foot catches behind and opens into one low travelling step to screen left, both arms carried by the turn rather than breaking into separate gestures; shoulders stay quiet over the moving ribs.
At 00:03.600 The right foot takes her weight and she rises tall, torso turning to face camera as her left arm sweeps up and out to screen left at chest height, fingers long, right hand resting on her hip.
At 00:04.500 The turn resolves into the offered-palm line: left palm open to screen left, gaze left, weight on the right leg, right hand on hip; she holds the finished line with only breath moving through 00:05.102.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG24-J01 — Remember

- **duration**: `0.917`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg24_04m28p62s-04m40p52s_mix-seg24-j01.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 0.917-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Hold the static front two-shot on the moon window axis. Keep both bodies full in frame, the palm gap visible and the ankles readable against the bright floor; do not pan.
At 00:00.000 Hard cut from the full-colour ending into real backlit silhouette on the same offered palm height. Misaka's right hand rises from screen left to meet Kuroko's left palm near centre; both faces front, feet hip-width, knees soft, arms beginning to fold at chest height.
At 00:00.450 Kuroko holds her left palm open a fraction longer while Misaka eases closer; both draw their inner toes behind the outer ankles, knees bending slightly, weight settling over the centre of the feet.
At 00:00.900 Their palms remain one palm-width apart, fingers soft; chests lifted and shoulders quiet, real body contours continuous with only headpieces and shoe shapes readable; hold through the end of the job.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG24-J02 — One silent bar

- **duration**: `2.658`
- **shots**: `1`
- **audio_file**: `task/audio_cuts/seg24_04m28p62s-04m40p52s_mix-seg24-j02.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> only for her identity, the face shown in <Picture 1>, her short bob, small side rose, body proportions and shoes.
<Subject 2>: Kuroko. Use <Picture 2> only for her identity, the face shown in <Picture 2>, her twin ponytails, upright bunny ears, body proportions and shoes.

summary:
A 2.658-second vertical 9:16 live-action dance passage. Two dancers only. Misaka stays on screen left with her short bob and a small side rose. Kuroko stays on screen right with two separate ponytails and two upright bunny ears. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and warm reflections on the polished floor. Fixed exposure for the bright window; real backlit silhouettes throughout.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka's identity, short bob, side rose, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko's identity, twin ponytails, bunny ears, body proportions and shoe shapes. Release the reference outfit, pose, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Expose for the warm white glass. All practical lights stay behind the dancers. No frontal fill. The dancers occlude the window and their bodies fall into deep backlit silhouette, shaped by real light and occlusion into a realistic unclothed human body outline. The outline stays continuous along the real head, neck, shoulders, torso, waist, hips, arms, legs and feet; no garment volume breaks the body contour. The hair merges into the shadow, and only the head ornaments, shoe shapes and heels stay readable. The silhouette interior remains naturally dark, with no facial features, material texture, outline strokes or decorative highlights. Real light passes through the spaces between limbs. Keep contact shadows, shifting reflections and natural motion blur; no drawn edges or painted black fill. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Hold the same static front two-shot. Keep the palm gap and both heels in frame through the rise; let the change from flat feet to lifted heels be the final visible action.
At 00:00.000 Continuing the same real backlit silhouette in the same locked framing. In backlit silhouette both keep palms facing each other with a narrow gap of window light between them, weights centered, knees soft; the inner toes rest behind the outer ankles.
At 00:00.700 They dip through a small synchronized knee pulse, then both inner feet sweep outward along the floor in a short arc before closing back under the ankles; hips stay level and shoulders still.
At 00:01.400 Both rise smoothly onto the balls of the feet, heels peeling off the floor last, chests lifting, arms steady with the palm gap unchanged; the silhouettes lengthen.
At 00:01.900 Hold the lifted half-point with palms still facing, breath quiet and outlines separate, ready to turn.

overall_soundscape:
Silent visual performance. No dialogue, footsteps or room effects.

non_diegetic_music:
No generated music. The movement follows a 100 BPM pulse in four-four time.
```

---

## SEG24-J03 — Together

- **duration**: `8.325`
- **shots**: `2`
- **audio_file**: `task/audio_cuts/seg24_04m28p62s-04m40p52s_mix-seg24-j03.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 8.325-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Front full-body two-shot on the centre axis, matching the opening framing. Keep both lifted heels, the palm gap and both turning circles readable; hold still through the landing so the synchronized finish registers.
At 00:00.000 Hard cut from silhouette into full colour on the same lifted half-point with palms facing. Lifted on the balls of the feet with palms facing each other, Misaka screen left and Kuroko screen right both draw their inside feet snugly underneath and take a soft knee bend on the balls of the feet.
At 00:00.600 Together they rise and turn outward—Misaka toward screen left, Kuroko toward screen right—each performing one full flat revolution on a vertical axis, arms opening then drawing slightly closer at mid-turn to keep the spin.
At 00:01.700 Heads spot the front before shoulders arrive; skirts flare into two separate circles, gold wider and red checked quicker; keep the two axes separated.
At 00:02.700 Both complete the revolution and land on their outside heels on the same accent, knees absorbing, arms opening low as skirts settle one beat late.
At 00:03.500 They hold the landing with chests lifted and inside toes beside the ankles; eyes meet across the gap.

[Shot 2] At 00:04.200, Cut low to both pairs of shoes at the second gathering of feet, then rise slowly along the falling folds to a half-length two-shot. Hold the empty space around the ankles for the expected spin, then retreat gently as they lower.
At 00:04.200 Close on both pairs of shoes: Misaka's heels lift first, then Kuroko's, both gathering their feet under and rising as if to repeat the spin; the skirts begin to lift from the hems.
At 00:04.900 They suspend the rise for half a beat—elbows open slightly instead of turning, heads staying front, breath caught on the up—then lower back through the heels instead of spinning.
At 00:05.900 Hips drop gently into a soft knee bend, both hands slide down the sides of their skirts to rest at their sides; shoulders soften, gazes level.
At 00:07.000 They ease out of the knee bend, feet close and evenly planted; hands rest along the skirt sides without gripping, chins coming level.
At 00:07.800 Hold the quiet front-facing stance, eyes front, chests lifted, ready for the bow.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```

---

## SEG25 — Curtain call

- **duration**: `11.64`
- **shots**: `3`
- **audio_file**: `task/audio_cuts/seg25_04m40p52s-04m52p16s_mix.wav`

```text
subject_definitions:
<Subject 1>: Misaka. Use <Picture 1> for her identity, the face shown in <Picture 1>, her short brown bob, side rose, layered gold-orange rose gown with a short front hem and trailing back, and gold shoes.
<Subject 2>: Kuroko. Use <Picture 2> for her identity, the face shown in <Picture 2>, her twin ponytails, paired bunny ears, red-white-gold checked dress with a red bow, and red shoes.

summary:
A 11.640-second vertical 9:16 live-action dance passage. Misaka at screen left and Kuroko at screen right, with separate paths and distinct costumes. The Christmas ballroom has a lit tree at screen left, candles along the right wall, a round moon window above the centre window and soft neutral-warm reflections on the polished floor. Keep the full-colour grade locked to SEG08-J02: neutral warm-white window light, clean mid-high exposure, natural skin tones and true costume colours; no amber wash, no yellow cast, no dimming.

retention_analysis:
<Picture 1>: partially_preserved. Preserve Misaka and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Picture 2>: partially_preserved. Preserve Kuroko and her exact hair, headpiece, clothing and footwear. Release the posed stance, backdrop and crop.
<Audio 1>: fully_copy at original speed. Follow the instrumental pulse for the movement.

detailed_description:
Bright full-colour look locked to the SEG08-J02 opening: neutral warm-white key from the window side, soft clean return from the pale floor, steady mid-high exposure. Keep white balance neutral and colours true to the reference; protect against amber or yellow cast, dimming and haze. Keep skin texture and cloth weave distinct at portrait distance. Preserve the same light direction and brightness through changes of scale. Cut directly between views on the indicated action. Carry momentum across each cut. In close full-length views allow about 5% above the headpiece and 3% below the soles.

[Shot 1] Full-body two-shot, moving in slowly and tenderly from the waist down to a shoulder view as they rise. Keep both pairs of hands, skirt sides and the half-beat stagger legible, then let the synchronized rise fill the frame.
At 00:00.000 Both stand at the centre in neutral warm-white window light, hands resting along the sides of their skirts, chins lowered, eyes down; weight even, shoulders soft, preparing the final bow.
At 00:00.800 Their knees bend and torsos incline slightly forward; Misaka's bow begins on the beat, Kuroko's arrives half a beat later, both sets of fingers trailing down the skirt sides. Keep the half-beat difference in the depth of the incline, not in the feet.
At 00:02.000 They hold the bow for a breath: necks long, eyes lowered, hands relaxed at the skirt sides, the two skirts settling in quiet folds.
At 00:03.100 Together they begin to rise: legs straighten, torsos lift, hands leave the skirt sides and glide out to low diagonals; this rise is exactly synchronized, the earlier half-beat difference swallowed.
At 00:04.000 Their chins lift last, eyes coming level as the arms open softly; shoulders settle together.

[Shot 2] At 00:04.875, Hold a close two-shot portrait on a locked axis, shifting focus gently between the two faces. Keep the resting hands and the quiet eye line in frame; do not move the camera on the glance.
At 00:04.875 Both stand tall with hands open, one palm breadth apart at the centre line; they lift their eyes to each other only after the shoulders settle, Misaka first, Kuroko a fraction later, so the audience discovers the exchange a half-beat behind them.
At 00:05.800 They hold each other's gaze, breath steady, hands floating in the gap; fingers soft, palms facing.
At 00:06.700 Both lower their hands a little and let the elbows round, keeping the shared space at chest height; eyes stay connected.

[Shot 3] At 00:07.875, Return to the opening wide front axis. Frame both full bodies and the gap between their palms; hold the final stillness with the moon window centred behind them.
At 00:07.875 Both extend one foot and draw a final small toe arc along the floor—Misaka's left, Kuroko's right—then close their feet softly under the body, returning to the opening centre axis.
At 00:08.900 They lift both hands toward the space between them, palms facing, and stop with a palm's width of moonlight between them; feet planted, weight settled.
At 00:09.800 Chins lift and eyes meet across the open palms; shoulders drop and breath slows. This mutual look replaces another turn.
At 00:10.600 Hold the final stance: palms facing with a streak of moonlight between, soles rooted, gazes held, skirts at rest.

overall_soundscape:
The supplied recording alone. No spoken dialogue, added footsteps or room effects.

non_diegetic_music:
<Audio 1> runs at its original tempo. Follow the 100 BPM pulse without singing to camera or adding beats.
```
