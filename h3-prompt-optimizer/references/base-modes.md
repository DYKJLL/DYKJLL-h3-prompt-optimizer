# 基础模式：文生、首帧、首尾帧、尾帧

| 输入意图 | 模式 | 镜头写法 |
| --- | --- | --- |
| 直接描述要拍什么 | T2VA | 建立开场、动作和落点，直接写三字段 |
| 让这张画面动起来 | I2VA | 首帧构图就是第一个瞬间，从图中已经成立的姿态向前发展 |
| 从第一张过渡到第二张 | FL2VA | 交代主体、道具和机位如何经过中间状态到达尾图。通常单镜，用户指定切镜时才拆分 |
| 最终定格在提供的这张图 | L2VA | 倒推合理的起始状态，使最后一镜在结束时落到参考图 |

### 关键帧首行

下列三行分别属于 I2VA、FL2VA、L2VA。只输出对应的一行，之后空一行再写三字段。用真实最后镜号替换 N，结束时间 S.SS 保留两位小数。无图的 T2VA 直接从字段开始。

```text
For the target video, at 0.00 seconds into the target video, <Picture 1> (from [Shot 1]) is fully referenced.
How the reference pictures align with the target video — Picture 1 (from Shot 1) aligns with the 0.00-second mark of the target video; Picture 2 (from Shot N) aligns with the S.SS-second mark of the target video.
How the reference pictures align with the target video — <Picture 1> (from [Shot N]) aligns with the S.SS-second mark of the target video.
```

### 三字段及声音写法

1. `integrated_multimodal_description` 从 `[Shot 1]` 开始，紧接画风、初始构图、主体位置及动作，按播放顺序写出变化与同步声。首镜无切点；每次真实切镜另写 `[Shot 2] At 00:03.500, the camera cuts to ...` 这类标记，时间严格递增并小于总时长。焦点移动、人物转身或烟花绽开可以发生在同一镜。
2. `overall_soundscape` 用一个短段概括环境、动作拟音和非语言人声。用户明确要求全片静音时写 `N/A`。只说画面中「无人」或「无配音」仍可用符合场景的声音。用户对音频留白时，可在正文外标明所选声场假设。
3. `non_diegetic_music` 写观众听见的画外配乐，用乐器、速度和动态描述；没有配乐写 `N/A`。镜内唱歌、收音机等声源放在相应镜头里。

有明确台词、歌词时，在镜内用 `(S1)`、`(S2)` 为发声者建稳定编号，用 `<d>[Mandarin] 原句</d>` 保留原语言、用词和用户给的标点。声音描述、动作和情绪放在标签外。多人合说可用 `(S1,S2)`。画外旁白用 `says in an off-screen voiceover`，旁白对应的人若在画面中，写明说这句时嘴唇闭合。跨镜同一句在切点两端用 `<scenetrans>` 并交代声线延续；确需在片尾截断才用 `<cutoff>`。可见字串用英文双引号逐字括起。没有人声不分配说话人编号。

### 一段完整成稿

处理重复读、发音歧义或多句台词的时间安排时，读取[对白控制指南](dialogue-control.md)后填写对应镜头。

用户给「六秒，陶杯放回木桌，杯口余热看得见。镜头慢慢靠近，只要现场声」。一个杯子的动作已经足够，焦点和声响都落在同一事件上。

```text
integrated_multimodal_description: [Shot 1] Live action. A low, table-level medium close-up frames a ceramic cup held just above a wooden tabletop. A hand lowers it until the base lands flat with a soft tap. The fingers release the handle and leave the frame. The camera eases forward over the six seconds, settling with the rim in focus. A thin curl of steam drifts across a darker patch of background, visible in soft window light from the left.

overall_soundscape: Quiet room tone surrounds the single muted ceramic-on-wood tap.

non_diegetic_music: N/A
```

遇到跨切点唱词、合声或关键帧首行的边界情况，可直接查阅[离线官方基础指南](minimax-h3/base-en.txt)中的对应示例。
