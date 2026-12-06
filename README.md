<div align="center">

**2026 AI Vibe Coding 大赛**  
主办单位｜香港中文大学（深圳）人文社科学院跨文化交流学科部

**2026 AI Vibe Coding Competition**  
Presented by the Division of Intercultural Communication  
School of Humanities and Social Science  
The Chinese University of Hong Kong, Shenzhen

团队成员 / Team Members｜林清琰（MASI）、刘诗雨（MASI）

</div>

---

# INTERPRET THE IDOL · 译梦同行

**中英双语项目说明 / Bilingual Project README**

版本 / Version：`V2.3 最终交付版`  
更新日期 / Last updated：2026-12-06  
主文件 / Main file：`index.html`（同时作为 GitHub Pages 入口 / also the GitHub Pages entry）

---

## 目录索引 · Index

| 语言 / Language            | 跳转 / Jump                                 |
| ------------------------ | ----------------------------------------- |
| 中文完整内容 · Chinese Version | [→ 阅读中文版](#zh-version)                    |
| English Version · 英文完整内容 | [→ Read the English version](#en-version) |


---

<a id="zh-version"></a>

---

# 第一部分 · 中文完整内容

## 1. 项目定位

`INTERPRET THE IDOL · 译梦同行` 是一款以娱乐产业为背景、以真实交替传译任务为核心玩法的双语口译训练游戏。玩家不扮演被固定介绍的“专属口译员”，而是在不同剧情场景中代入 Ilya、媒体、品牌、粉丝活动或舞台团队相关的视角，通过听录音、做口译、查看复盘来推动故事发展。

故事围绕中国新生代歌手 Ilya 首次进入美国市场展开，包含五个章节、二十五个关卡：初次见面、媒体采访、商业合作、粉丝见面会、美国首秀。游戏重点为职业成长、跨文化沟通与团队协作。

---

## 2. 目标用户

- **核心用户**：MATI、MASI 等翻译/口译方向研究生，以及高年级英语、翻译专业学生。
- **进阶用户**：希望练习中英双向交替传译、媒体采访、商务谈判、活动主持与公开演讲场景的自学习者。
- **课堂与展示用户**：希望用游戏化案例进行口译教学、课堂演示或课程设计讨论的教师与课程负责人。
- **泛用户**：对偶像产业、娱乐英语、追星场景和互动叙事感兴趣，同时愿意进行语音练习的玩家。

---

## 3. 实际问题

| 问题         | 说明                                      |
| ---------- | --------------------------------------- |
| 传统口译练习缺少情境 | 单句训练难以迁移到媒体、商务、粉丝互动和舞台协作等真实场景。          |
| 难度梯度不清晰    | 材料长度、信息密度和专业术语需要按阶段递进，而不是简单加长。          |
| 反馈不够具体     | 学习者需要知道漏译、错译、翻译腔、术语不一致和语域不当分别出现在哪里。     |
| 录音与配音影响沉浸感 | 用户测试指出部分角色语音包 AI 感偏重，粉丝见面会章节还存在语音包顺序问题。 |
| 结局表现力不足    | 用户测试建议大结局加入背景音乐以增强观感。                   |
| 缺少回溯入口     | 用户测试提出希望增加游戏存档选项，便于回看进度和表现。             |

---

## 4. 使用方法

### 4.1 启动

1. 在线访问：`https://linapple2288.github.io/interpret-the-idol/`（GitHub Pages，随 `main` 分支更新）。
2. 本地运行时，保持 `index.html` 与 `assets/` 文件夹在同一目录。
3. 建议通过本地静态服务器打开，而不是直接双击 `file://` 文件，例如：

```bash
python3 -m http.server 8123
```

4. 浏览器打开 `http://localhost:8123/index.html`。
5. 推荐使用 Chrome 或 Edge，并允许麦克风权限。

### 4.2 首页与设置

- 首页左下角显示主办方与赛事署名水印（中英双语）。
- 进入首页后，开场背景音乐默认播放；音乐面板显示“默认播放中”与曲目时长（舞台序曲 2:01），喇叭按钮可一键静音/取消静音。若浏览器拦截自动播放，首次点击页面后会继续播放。
- 进入正式关卡时背景音乐会暂停，返回首页或章节选择后自动恢复；玩家主动设置静音的状态会一直保持。
- 右侧图标栏可打开设置、音乐面板、帮助，以及“上传练习文件”演示入口。
- “上传练习文件”用于预览后续“陪伴学习”功能：选择文件后仅在当前页面显示文件名、类型和大小，不会上传或保存文件。
- 设置中可调整背景音乐音量；“继续游戏”会从最近解锁的章节继续。

### 4.3 游玩流程

1. 点击「开始游戏」观看开场动画，或点击「继续游戏」进入章节选择。
2. 选择章节与关卡；共五章、二十五关，难度从初级到高级递进。
3. 阅读剧情对话，点击继续推进。
4. 进入口译任务后，先听原始录音；若录音缺失，系统会用浏览器语音合成兜底朗读。
5. 点击麦克风进行语音口译，也可手动输入文字；长材料可分段播放并逐段作答。
6. 停止录音后，录音行下方会出现回听条：可播放/暂停、拖动进度条定位回听，或点「↓ 下载录音」把本次录音保存到本地（文件格式依浏览器而定，Chrome/Edge 通常为 webm）。
7. 提交后查看复盘：综合分、四项维度、问题清单、术语库、提升版译文和改动说明。
8. 完成任务后继续剧情；通关后点击「观看结局」进入带背景音乐的大结局。
9. 关卡选择页左侧会显示“分数趋势”与“口译能力”两张图表，随每次任务复盘自动累积。

---

## 5. AI 工具与技术组成

| 工具/技术                             | 用途                                           | 当前状态                       |
| --------------------------------- | -------------------------------------------- | -------------------------- |
| DeepSeek Chat（`deepseek-chat`）    | 通过 API 生成结构化译后复盘，包括四维评分、问题清单、术语库、提升版译文与改动说明。 | 已接入；无 Key 或接口异常时自动回退到内置复盘。 |
| ChatGpt                           | 生图，制作人物立绘、场景图等。                              | 已用于素材制作。                   |
| Tdream                            | 制作开场动画。                                      | 已用于素材制作。                   |
| TTS免费语音生成                         | 生成人物对话录音。                                    | 已用于素材制作。                   |
| 译后复盘方法论 / Translation Postmortem  | 以具体原文与译文片段为依据，区分“硬伤”和“可优化”，避免空泛评价。           | 已写入 AI 提示词与反馈展示。           |
| Web Speech API（SpeechRecognition） | 将玩家口译语音转成文字；英译中使用 `zh-CN`，中译英使用 `en-US`。     | 已接入；依赖浏览器支持。               |
| MediaRecorder                     | 录制玩家原始语音，并在停止后提供回听（进度条拖动）与录音下载。             | 已接入。                       |
| SpeechSynthesis                   | 当 `assets/audio/` 中缺少对应录音时，朗读原文作为兜底。         | 已接入；也是“AI 感偏重”的主要来源之一。     |
| localStorage                      | 自动保存章节解锁、星级、背景音乐音量、API Key，以及任务历史（`itg_task_history`，用于生成图表）。 | 已实现；不等同于多存档槽。              |
| 原生 SVG                            | 绘制关卡选择页的分数趋势折线图与六维能力雷达图，无外部图表依赖。           | 已实现；数据来自本地任务历史。            |
| 静态 HTML + 本地资源                    | 单文件游戏主体，配 `assets/` 图片、音频与视频。                | 当前交付形态。                    |

**评分公式**：准确性 40% + 流畅度 25% + 术语 20% + 语域 15%；每处硬伤扣 2 分，最多扣 10 分。

> 注意：当前 HTML 中含用于原型测试的 DeepSeek Key 常量。公开部署前应移除硬编码密钥，改为用户自填或后端代理，避免密钥泄露。

---

## 6. 用户反馈与处理

### 用户一

**MATI 研一学生，2026-12-04 测试**

| 反馈 | 处理 |
|---|---|
| 游戏形式新颖，将口译练习与交互游戏结合；人物立绘与录音质量较高，游玩体验不错。 | 保留作为设计基线，继续沿用章节叙事、立绘与任务结构。 |
| 人物语音包听起来 AI 感还是有点重。 | 当前优先使用 `assets/audio/` 中预录音频，缺失时才用浏览器语音合成兜底；后续计划替换为更自然的真人录音或高质量语音。 |
| 粉丝见面会章节粉丝语音包顺序有问题，需调整。 | 已按说话人与出场顺序重构音频解析，并支持按 `1-1`、`1-2` 等顺序分段播放；建议下一轮逐关复测。 |
| 大结局剧情如果插入背景音乐观感可能更好。 | 已实现：点击「观看结局」自动播放 `assets/ending_bgm.mp3`，返回首页或章节时停止。 |

### 用户二

**MASI 研一学生，2026-12-05 测试**

| 反馈 | 处理 |
|---|---|
| 游戏页面精美，美工非常具有吸引力。 | 保留现有视觉体系与角色立绘。 |
| 形式新颖，同时和专业学习结合得很紧密。 | 继续保持“剧情推进 + 交替传译 + 译后复盘”的核心闭环。 |
| 可以添加一个游戏存档选项供用户回溯。 | 已实现自动进度保存：章节解锁、星级、音量与 Key 存于 localStorage；关卡选择页还新增了分数趋势与六维雷达图，可回看整体表现走势。多存档槽与逐条复盘回看尚未实现，列入下一迭代。 |

---

## 7. 改进、优化与迭代记录

| 阶段 | 改动 | 状态 |
|---|---|---|
| 基础版本 | 建立五章二十五关、剧情对话、录音输入、手动输入、AI 复盘与章节解锁机制。 | 已完成 |
| 剧本 V2.1 | 优化七个重点关卡，扩充专访回答、数字口译、开场致辞、粉丝多轮问答、现场突发情况与国际首秀演讲。 | 已完成 |
| 结局配乐 | 新增 `assets/ending_bgm.mp3`；进入结局播放，离开结局停止，避免与普通 BGM 重叠。 | 已完成 |
| 默认音乐 | 开场背景音乐由“需点击舞台序曲”改为进入首页默认开启。 | 已完成 |
| 背景音乐调度 | 替换开局（舞台序曲 2:01）与结局配乐；进入正式关卡时自动暂停，返回首页或章节选择后恢复，玩家静音状态保持。 | 已完成 |
| 开始界面署名 | 首页左下角新增“2026 AI Vibe Coding 大赛 / 主办单位”中英双语水印。 | 已完成 |
| 录音回听与下载 | 录音停止后显示回听条：播放/暂停、进度条拖动、时长显示，并支持一键下载录音；关闭弹窗或重新录音时释放音频，避免内存占用。 | 已完成 |
| 分数趋势与雷达图 | 关卡选择页左侧新增分数趋势折线图与六维能力雷达图，按每次任务复盘累积，数据保存在本地。 | 已完成 |
| 陪伴学习演示 | 首页书本按钮改为“上传练习文件”，展示文件名、类型、大小，作为后续 Companion Learning 入口演示。 | 已完成 |
| 音频顺序 | 按人物与出场顺序解析音频，支持多段音频分段播放。 | 已完成，待复测 |
| 用户反馈闭环 | 根据两位真实用户测试记录整理 AI 语音感、结局音乐、存档回溯等议题。 | 已记录并分派状态 |
| 下一迭代 | 多存档槽、逐条复盘回看、更自然语音包、完整 Companion Learning 功能。 | 计划中 |

---

## 8. 文件结构与运行要求

```text
261206爱豆口译游戏/
├── index.html
├── README.md
├── assets/
│   ├── audio/                # 关卡原始录音
│   ├── opening_bgm.mp3       # 开场背景音乐
│   ├── ending_bgm.mp3        # 结局背景音乐
│   ├── chapter*.png          # 章节图
│   ├── *_v7.png 等           # 角色立绘
│   └── ui_icons.png          # 首页图标栏
└── 剧本1.0-INTERPRET_THE_IDOL完整版.docx
```

运行时必须保持 HTML 与 `assets/` 文件夹一起存放，否则图片、录音、背景音乐和视频可能无法加载。

根目录的 `index.html` 同时是 GitHub Pages 入口：Pages 直接托管整个仓库，资源均以 `assets/` 相对路径引用，因此不需要额外构建步骤，推送到 `main` 后会自动更新线上版本。

关卡页的分数趋势与六维雷达图数据存放在浏览器 `localStorage`（键 `itg_task_history`，最多保留 60 条），不会上传到任何服务器；清除浏览器数据或点击章节选择页的「↻ Reset」会一并清空。

---

## 9. 已知限制与后续计划

- 浏览器自动播放策略可能阻止有声音乐自动开始；代码已提供首次交互后恢复播放的兜底。
- Web Speech API 的识别准确率受浏览器、麦克风与网络环境影响。
- 部分角色录音仍可能使用浏览器语音合成，AI 感偏重。
- 当前存档是 localStorage 自动进度，不是多存档槽；关卡页只有聚合的趋势图与雷达图，不能逐条回放历史任务的复盘内容。
- 录音回听仅在当前任务弹窗内有效，关闭弹窗或重新录音后音频即被释放；下载文件格式取决于浏览器（Chrome/Edge 通常为 webm，Safari 可能为 m4a）。
- “上传练习文件”目前是前端演示，不上传文件、不解析内容、不保存数据。
- 公开部署前必须处理硬编码 API Key。

---

<a id="en-version"></a>

---

# Part II · English Version

## 1. Project Overview

`INTERPRET THE IDOL` is a bilingual interpreting-training game set in the entertainment industry, with consecutive interpreting as its core mechanic. Instead of playing a fixed, pre-described “personal interpreter”, players shift perspectives across story situations involving Ilya, the media, brand teams, fan events and stage production, advancing the plot by listening, interpreting and reviewing feedback.

The story follows Ilya, a rising Chinese singer, during his first entry into the U.S. market. It contains five chapters and twenty-five levels: First Meeting, Media Interview, Business Cooperation, Fan Meeting and Debut in America. The emotional focus is professional growth, cross-cultural communication and teamwork rather than romance.

---

## 2. Target Users

- **Primary users**: MATI/MASI students and graduate or advanced undergraduates in translation and interpreting.
- **Advanced learners**: Self-learners who want to practise Chinese–English consecutive interpreting in media interviews, business negotiation, event hosting and public speaking.
- **Teaching users**: Instructors and curriculum designers looking for a gamified case for interpreting classes or demos.
- **General users**: Players interested in idol culture, entertainment English and interactive storytelling who are also willing to practise speaking.

---

## 3. Real Problems Addressed

| Problem                  | Description                                                                                                                             |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- |
| Context-free drills      | Sentence-level practice does not transfer well to media, business, fan interaction and stage coordination scenarios.                    |
| Unclear progression      | Materials need staged growth in length, information density and terminology, rather than simply becoming longer.                        |
| Generic feedback         | Learners need to see exactly where omissions, mistranslations, translationese, terminology drift and register mismatch occur.           |
| Audio immersion issues   | User testing reported that some voice packs still sound noticeably AI-generated and that the fan-meeting audio order needed adjustment. |
| Weak ending presentation | User testing suggested adding background music to the finale to improve impact.                                                         |
| Limited review support   | User testing requested save/review options so players can revisit progress and performance.                                             |

---

## 4. How to Use

### 4.1 Launch

1. Play online: `https://linapple2288.github.io/interpret-the-idol/` (GitHub Pages, updated with the `main` branch).
2. For local runs, keep `index.html` and the `assets/` folder in the same directory.
3. Open the game through a local static server rather than directly via `file://`, for example:

```bash
python3 -m http.server 8123
```

4. Visit `http://localhost:8123/index.html`.
5. Chrome or Edge is recommended; allow microphone access when prompted.

### 4.2 Home and Settings

- The bottom-left corner of the home screen shows the bilingual organiser and competition watermark.
- Opening background music starts by default; the music panel shows “Playing by default” and the track length (Opening Theme, 2:01), and the speaker button toggles mute. If the browser blocks autoplay, playback resumes after the first interaction.
- Background music pauses when a level starts and resumes when returning home or to chapter select; a mute set by the player is kept.
- The right-side icon rail opens settings, the music panel, help and the “Upload Practice File” demo.
- “Upload Practice File” previews the future Companion Learning feature: the selected file name, type and size are shown locally only; nothing is uploaded or stored.
- Music volume can be adjusted in settings; “Continue” resumes from the latest unlocked chapter.

### 4.3 Gameplay Loop

1. Click “Start Game” to watch the opening video, or “Continue” to enter chapter select.
2. Choose a chapter and level; there are five chapters and twenty-five levels, progressing from beginner to advanced.
3. Read the story dialogue and click to continue.
4. In an interpreting task, listen to the source recording first; if no recording is found, browser speech synthesis is used as a fallback.
5. Speak your interpretation using the microphone, or type manually; long materials can be played and answered in segments.
6. After stopping the recording, a playback bar appears below the recording row: play or pause, drag the progress bar to scrub, or click “↓ Download” to save the recording locally (the file format depends on the browser; Chrome and Edge usually produce webm).
7. Submit to view the postmortem: overall score, four dimensions, issue list, terminology bank, improved version and revision notes.
8. Continue the story after each task; after completion, click “Watch Ending” to enter the finale with background music.
9. The left side of chapter select shows two charts, “Score Trend” and “Interpreting Ability”, which accumulate after every task postmortem.

---

## 5. AI Tools and Technical Stack

| Tool / Technology                  | Purpose                                                                                                                                          | Current status                                                               |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------- |
| DeepSeek Chat (`deepseek-chat`)    | Generates structured translation postmortems via API: four-dimension scoring, issue list, terminology bank, improved version and revision notes. | Integrated; falls back to built-in review when no key or API failure occurs. |
| ChatGpt                            | Image generation for character art, scene images and other visual assets.                                                                        | Used for asset production.                                                   |
| Tdream                             | Opening animation production.                                                                                                                    | Used for asset production.                                                   |
| TTS免费语音生成                          | Generating character dialogue recordings.                                                                                                        | Used for asset production.                                                   |
| Translation Postmortem methodology | Requires evidence-based diagnosis citing source and learner segments, distinguishing hard errors from optimisable choices.                       | Embedded in the AI prompt and feedback UI.                                   |
| Web Speech API (SpeechRecognition) | Converts the player’s spoken interpretation into text; uses `zh-CN` for English-to-Chinese and `en-US` for Chinese-to-English.                   | Integrated; browser-dependent.                                               |
| MediaRecorder                      | Records the player’s raw audio and, once stopped, offers playback with a scrubbable progress bar plus download.                                   | Integrated.                                                                  |
| SpeechSynthesis                    | Reads the source aloud when a matching file is missing in `assets/audio/`.                                                                       | Integrated; also a major source of the “AI-sounding” voice issue.            |
| localStorage                       | Autosaves chapter unlocks, star ratings, music volume, API key and task history (`itg_task_history`, used for the charts).                        | Implemented; not equivalent to multiple save slots.                          |
| Native SVG                         | Renders the score-trend line chart and six-axis ability radar on chapter select, with no external chart library.                                  | Implemented; data comes from local task history.                             |
| Static HTML + local assets         | Single-file game shell with images, audio and video in `assets/`.                                                                                | Current delivery format.                                                     |

**Scoring formula**: Accuracy 40% + Fluency 25% + Terminology 20% + Style 15%; minus 2 points per hard error, capped at 10 points.

> Note: The current HTML contains a demo DeepSeek key constant for prototyping. Before public deployment, remove the hardcoded key and use user-provided keys or a backend proxy.

---

## 6. User Feedback and Responses

### User 1

**MATI first-year graduate, tested 2026-12-04**

| Feedback | Response |
|---|---|
| The game format is novel, combining interpreting practice with interactive play; character art and recordings are high quality and the experience is enjoyable. | Retained as the design baseline; chapter narrative, character art and task structure remain unchanged. |
| Some voice packs still sound noticeably AI-generated. | Pre-recorded files in `assets/audio/` are preferred; browser TTS is only a fallback. Replacing remaining synthetic voices is planned. |
| Fan-meeting voice packs were out of order. | Audio resolution now follows speaker and appearance order, with sequential part playback such as `1-1`, `1-2`; a level-by-level retest is recommended. |
| Background music in the finale would improve impact. | Implemented: `assets/ending_bgm.mp3` plays when entering the ending and stops when returning home or to chapters. |

### User 2

**MASI first-year graduate, tested 2026-12-05**

| Feedback | Response |
|---|---|
| The page is polished and the visual design is very attractive. | The current visual system and character art are retained. |
| The format is novel and closely connected to professional study. | The loop of story progression, consecutive interpreting and postmortem feedback remains the core. |
| A game save option would help users review previous progress. | Autosave is implemented for unlocks, stars, volume and key via localStorage; chapter select now also shows a score-trend chart and a six-axis ability radar for reviewing overall progress. Multiple save slots and per-task postmortem replay remain on the roadmap. |

---

## 7. Improvement and Iteration Log

| Stage | Change | Status |
|---|---|---|
| Baseline | Built five chapters and twenty-five levels with story dialogue, audio input, manual input, AI review and chapter unlocks. | Done |
| Script V2.1 | Optimised seven key levels: expanded interview answers, numbers interpreting, opening remarks, multi-fan Q&A, on-site incident handling and debut speech. | Done |
| Ending music | Added `assets/ending_bgm.mp3`; plays on entering the ending and stops on exit, without overlapping regular BGM. | Done |
| Default music | Opening BGM changed from click-to-play on “舞台序曲” to enabled by default on the home screen. | Done |
| BGM scheduling | Replaced the opening (Opening Theme, 2:01) and ending tracks; music pauses on entering a level and resumes on returning home or to chapter select, while the player’s mute state is kept. | Done |
| Home watermark | Added a bilingual “2026 AI Vibe Coding Competition / Presented by” watermark to the bottom-left of the home screen. | Done |
| Recording playback and download | A playback bar appears once recording stops: play/pause, a scrubbable progress bar, elapsed duration and one-click download; audio is released when the modal closes or a new recording starts. | Done |
| Score trend and radar chart | Added a score-trend line chart and a six-axis ability radar to the left of chapter select, accumulated from each task postmortem and stored locally. | Done |
| Companion Learning demo | The home book button now opens “Upload Practice File”, showing file name, type and size as a demo entry for future Companion Learning. | Done |
| Audio order | Audio files are resolved by speaker and appearance order, with segmented playback support. | Done; retest recommended |
| Feedback loop | Documented real-user issues: AI-sounding voices, ending music and save/review support. | Recorded and triaged |
| Next iteration | Multiple save slots, per-task postmortem replay, more natural voices and a full Companion Learning module. | Planned |

---

## 8. File Structure and Requirements

```text
261206爱豆口译游戏/
├── index.html
├── README.md
├── assets/
│   ├── audio/                # Source recordings for levels
│   ├── opening_bgm.mp3       # Opening BGM
│   ├── ending_bgm.mp3        # Ending BGM
│   ├── chapter*.png          # Chapter images
│   ├── *_v7.png, etc.        # Character art
│   └── ui_icons.png          # Home icon rail
└── 剧本1.0-INTERPRET_THE_IDOL完整版.docx
```

Keep the HTML file together with the `assets/` folder at runtime; otherwise images, recordings, BGM and video may fail to load.

`index.html` in the repository root is also the GitHub Pages entry: Pages serves the whole repository as-is, all assets are referenced through relative `assets/` paths, and any push to `main` updates the live site without a build step.

Score-trend and radar data on chapter select is stored in the browser’s `localStorage` (key `itg_task_history`, up to 60 entries) and is never uploaded; clearing browser data or clicking “↻ Reset” on chapter select removes it.

---

## 9. Known Limitations and Roadmap

- Browser autoplay policies may block audio with sound; a first-interaction resume fallback is implemented.
- Web Speech API accuracy depends on the browser, microphone and network.
- Some character audio may still rely on browser speech synthesis and sound artificial.
- Current saving is localStorage-based progress autosave, not multiple save slots; chapter select only offers aggregated trend and radar charts, with no per-task postmortem replay.
- Recording playback works only inside the current task modal: audio is released when the modal closes or a new recording starts, and the downloaded format depends on the browser (usually webm in Chrome/Edge, possibly m4a in Safari).
- “Upload Practice File” is a front-end demo only: no upload, parsing or storage is performed.
- The hardcoded API key must be removed before public deployment.
