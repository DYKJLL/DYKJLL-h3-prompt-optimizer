# 对白去重、发音与时间安排

有对白、旁白、歌词，或用户反馈重复读、读错字、串人声、口型不同步时读取本指南。沿用基础模式或全参考模式的原字段结构。

## 先确定声音来源

明确本次声音是生成新台词、借参考音色重说，还是复用已有录音。将每个实际发声者绑定稳定的 (S1)、(S2) 等编号，跨镜沿用。画内人物说话、画外人物说话和旁白各自标明身份及用途。安静听者保持自然反应，闭嘴或跟随原片已指定的口型。

借音色时只取音色和指定的说话方式，目标台词按用户输入。复用录音时按原时间线使用信号，镜内转写仅作该段录音的同步提示，明确相应文字已经在录音里，不再分配一条重新朗读的声音。仅复用配乐、替换对白时明确哪些层被保留，哪些层移除。全片静音沿用两个声音字段 N/A 与视觉口型要求。

## 台词逐句安排

在起草时建立「发声者—原句—先后顺序—时间区间—镜头—声音来源」对应关系。用户给定的重复、合说、回声、打断或叠话要保留。其余情况下，每句台词作为一个发声事件，只出现一次。若交付正文外的对应表会造成复制混淆，表内使用短句编号即可。

实际台词只在 integrated_multimodal_description 或 detailed_description 的镜头叙述中使用 <d>[Language] 原句</d>。subject_definitions、summary、retention_analysis、overall_soundscape、non_diegetic_music 描述说话人或音频用途，不重复整句台词。画内字幕作为可见文字处理，其展示行为与是否朗读分别说明，字幕与对白相同文字时，明确只有对应说话者发声一次。

开始时间、停顿、语速、语气、发音说明和结束后的停口写在 <d> 外。无叠话需求时，让第二人等第一人说完后再开口。台词结束后给自然闭口和听者反应留空间。旁白采用官方 says in an off-screen voiceover 写法，并在对应画内人物存在时交代嘴唇闭合。

跨镜延续同一句话时，在切点两侧的对应片段使用官方 <scenetrans> 标记，并明确音频连续。前镜只放切点前的文字，后镜只放剩余文字，不能在后镜从整句开头重说。仅在用户确需末尾截断时用 <cutoff>。无法确定分词位置时，可将切点移至台词停顿处，但锁定原片切点的任务需按实际录音核对。

## 发音和字面文本

- 保留用户台词的语言、用词和字面文本，不为了发音擅改为同音字或翻译。
- 多音字、人名、地名和专业术语，使用用户确认或可核实的读法。在 <d> 外写普通话拼音及声调、音节停顿或适当的音标说明。不要把这些注音写成额外台词，也不要创建未经接口支持的发音参数或 SSML 标签。
- 缩写、数字、日期、金额和单位区分展示形式与读出形式。如需把原句中的缩写展开成正式口播稿，先明确这是经用户认可的口播文本调整。已要求逐字原文时，保持原句并在标签外说明读法。
- 对无法确定的人名读音，指出具体歧义并请求确认，同时完成其他可确定部分。听不清的录音按官方规则标记 [unclear]，不要猜词。
- 注音是提示约束，不能保证生成语音精确。特别要求逐字准确时，可建议先试听并修正配音，再以 audio reuse 方式使用。最终直接封装已确认的原录音可以保留信号内容，模型生成的口型仍须对齐检查。

## 语速和成片检查

根据实际台词长度、语言、停顿与表演估算所需时间，音频已存在时测量真实时长。不要用固定字数/秒作为所有角色和语言的硬上限。超时时指出冲突，提供延长、分段或经用户同意压缩口播的方案。避免通过异常加速或默认片尾截断来塞台词。

提示词交付前逐句核对原句、发声次数、说话人、读法、区间和切点，检查原录音与新生成人声是否叠加。若任务还包括生成视频，生成后必须听对白及关键读音、核对说话口型，再检查背景声是否掩盖人声。文本校验与试听结果分别报告。只有提示词优化任务时，完成文本自检即可。

## 示例

用户要求六秒双人对话，依次说「收到。」「谢谢！」，没有配乐。

```text
integrated_multimodal_description: [Shot 1] A locked medium two-shot frames two colleagues. During the opening two seconds, the colleague on the left (S1) says once in clear, naturally paced Mandarin, <d>[Mandarin] 收到。</d> S1 then closes their lips. After a short pause, the colleague on the right (S2) replies once, <d>[Mandarin] 谢谢！</d> S1 listens silently through the reply. Both remain silent through the end of the six-second shot.

overall_soundscape: Quiet office room tone stays beneath the sequential voices.

non_diegetic_music: N/A
```

发音说明可在镜头叙述中写作 The place name in the following line is pronounced Chóngqìng in Mandarin; this pronunciation note is silent. 随后用 <d>[Mandarin] 我到重庆了。</d> 写原句。画内若显示同一句文字，另行描述其位置和字串，并说明它与现有对白同步出现。

本指南中的防重复、时间安排及发音注释是本技能的写作策略。字段、说话人、对白和跨镜标签依据[离线官方基础指南](minimax-h3/base-en.txt)与[全参考指南](minimax-h3/ref-en.txt)。
