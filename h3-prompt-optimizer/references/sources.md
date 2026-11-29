# H3 提示词优化技能 v1.0.0 的来源

于 2026-11-20 读取 MiniMax 官方提示词技能入口和两份英文指南。项目版本固定为 `199b7d0e1fd95e7b3eafa8c15eca692534142427`。本技能根据公开格式和下列创作资料独立编写；本地调用时可以离线读取指南。[固定版本入口](https://github.com/MiniMax-AI/MiniMax-H3/blob/199b7d0e1fd95e7b3eafa8c15eca692534142427/skills/h3-prompt-writing/SKILL.md)

| 官方原件 | 本地核对用途 | 下载文件的 SHA-256 |
| --- | --- | --- |
| [基础生成指南](minimax-h3/base-en.txt) | 三字段、三种关键帧首行、镜号、对白和音乐 | `2cfebc096a6e08370f288d468d90b60f7f9bcb938f94bf090816e910e48e75fc` |
| [全参考指南](minimax-h3/ref-en.txt) | 六字段、素材关系、保留标记、音频复用 | `1e574f356716ad55612247ffb7bbccbcdb484ad96599d63c7dca1af186b1fab7` |

本地两份英文指南按原字节保存，同目录附带[官方许可](minimax-h3/LICENSE)和[原作者声明](minimax-h3/NOTICE)。对应的上游文件见[基础指南原版](https://github.com/MiniMax-AI/MiniMax-H3/blob/199b7d0e1fd95e7b3eafa8c15eca692534142427/skills/h3-prompt-writing/references/base-en.txt)与[全参考指南原版](https://github.com/MiniMax-AI/MiniMax-H3/blob/199b7d0e1fd95e7b3eafa8c15eca692534142427/skills/h3-prompt-writing/references/ref-en.txt)。

### 本项目已有写法

复核人物服装替换技能中的 `references/h3-adapter.md`、粉色毛衣任务实际使用的 `h3-prompt.txt` 以及之后写成的 `h3-prompt-v2-garment-stability.txt`。沿用素材编号、编辑范围、遮挡次序和跨帧材质约束；将换装案例的全静音、源片运镜和服装构造放回对应任务中使用。加强版用于研究写法，未作为过往成片的实测证据。本技能运行时所需的文件均在本目录树内。

### 同类项目

- 万相 Wan2.2 的可读系统提示词展示了文生视频与图生视频的不同扩写方式。本技能据此在图像已定义外观时，将文字篇幅留给动作过程、运镜和构图变化。[Wan2.2 扩写提示词源码](https://github.com/Wan-Video/Wan2.2/blob/main/wan/utils/system_prompt.py)
- Runway Gen-4 的实例区分主体、机位和环境的运动。本技能用这一方法安排「接触点带起沙粒」等动作的因果顺序。[Runway Gen-4 提示词指南](https://help.runwayml.com/hc/en-us/articles/39789879462419-Gen-4-Video-Prompting-Guide)
- Google Veo 的示例提供了焦点、镜头运动、照明、时间演变以及对白、环境、拟音分层的写法。本技能将这些创作细节放回 H3 对应镜头及声音字段。[Google Veo 视频提示词指南](https://cloud.google.com/vertex-ai/generative-ai/docs/video/video-gen-prompt-guide)
