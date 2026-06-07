---
name: agnes-hyperframes-xhs
description: Use this skill whenever the user wants to generate XiaoHongShu video assets with Agnes and turn them into a 10-15 second vertical video with HyperFrames, especially for fashion, commute outfit, emotional lifestyle, or character-consistent short-form content. Also use it when the user asks for 2-3 five-second Agnes clips, a HyperFrames handoff, a reusable XHS production workflow, or wants the whole process wrapped into a repeatable content factory.
---

# Agnes + HyperFrames XHS Skill

把 Agnes 的 5 秒短视频素材能力，和 HyperFrames 的竖版成片能力拼成一条稳定流程，用来产出小红书 `10-15 秒` 视频。

## 什么时候用

满足任一条件就应该触发：

- 用户明确提到 `Agnes`
- 用户明确提到 `HyperFrames`
- 用户要做 `小红书视频`
- 用户要 `3 段 5 秒素材`
- 用户要把 Agnes 素材拼成 `10-15 秒` 成片
- 用户要一套可复用的内容工厂，而不是一次性 prompt

## 目标产物

默认交付这几样：

- `3 段` Agnes 竖版短视频素材
- `1 个` HyperFrames 竖版合成工程
- `1 份` 文案 / caption
- `1 份` handoff 说明

如用户只要最小交付，也至少给：

- `1 段` Agnes 视频
- `1 份` caption

## 固定原则

- 先统一主题、人设和情绪，再批量生成素材
- 每段 Agnes 视频先控制在 `5 秒` 左右
- 优先保持同一人物感，不要每段都换主角
- HyperFrames 负责节奏、字幕、标题、转场，不负责“凭空补世界观”
- 不要编造 Agnes 模型名或 HyperFrames 命令，先查本地脚本和环境
- 所有测试和交付素材，默认落到 `data/agnes/` 下

## 执行顺序

### Step 1. 先找题和视觉方向

先明确下面四件事：

1. 赛道：穿搭 / 情感 / lifestyle / 其他
2. 人设：同一位女性、同一套人物气质、是否要锁脸
3. 成片气质：高级感 / 温柔 / 冷感 / 电影感 / 日常感
4. 节奏：`hook -> mood -> payoff`

如果没有额外要求，可以默认：

- 竖版 `768x1152` 或适合 XHS 的竖版比例
- `3 段 x 5 秒`
- `15 秒` 合成
- 都市自然光 / 电影感 / 高级感 / 同一角色

### Step 2. 优先复用工作区已有能力

优先使用这些本地资产：

- `scripts/agnes_api_test.py`
- `codexagnes/SKILL.md`
- `codexagnes/references/hyperframes_xhs_pipeline.md`
- `codexagnes/references/character_locking.md`
- `codexagnes/references/xhs_daily_integrated_workflow.md`

先查模型：

```bash
python3 scripts/agnes_api_test.py models
```

默认模型：

- 图片：`agnes-image-2.1-flash`
- 视频：`agnes-video-v2.0`

### Step 3. 生成 3 段 Agnes 素材

把三段 prompt 写成统一主题，按这三个段落输出：

1. `Hook`
2. `Mood`
3. `Payoff`

建议结构：

- `0-5s` 第一眼亮相
- `5-10s` 细节推进
- `10-15s` 结尾停留

视频建议命名：

- `clip_01_hook.mp4`
- `clip_02_mood.mp4`
- `clip_03_payoff.mp4`

示例命令：

```bash
python3 -u scripts/agnes_api_test.py video \
  --prompt "Elegant young woman stepping out from a subway entrance, cinematic natural light, premium city commute fashion, vertical composition, 5 seconds" \
  --width 768 \
  --height 1152 \
  --num-frames 121 \
  --frame-rate 24 \
  --output data/agnes/projects/<project-name>/clip_01_hook.mp4
```

如果脚本轮询异常，但 Agnes 返回了 `task_id`，就直接调用 Agnes 状态接口查询结果，不要误判为素材失败。

### Step 4. 建立 HyperFrames 工程

在成片目录至少准备：

```text
<project-dir>/
├── DESIGN.md
├── SKILL.md (如果是对外打包 skill，可放在 skill 目录而不是项目目录)
├── handoff.md
├── index.html
├── clip_01_hook.mp4
├── clip_02_mood.mp4
├── clip_03_payoff.mp4
└── capture/assets/fonts/
```

HyperFrames 视觉前置必须完成：

- 写 `DESIGN.md`
- 明确颜色、字体、节奏
- 明确不要做什么

没有视觉方向时，默认使用：

- 风格：`Velvet Standard`
- 关键词：premium / editorial / quiet luxury / vertical mobile

### Step 5. HyperFrames 合成规范

成片里至少要有：

- 3 段按时间播放的视频素材
- 每段对应的一组标题或字幕
- 统一的背景装饰和字体系统
- 结尾 CTA 或可收藏句子

尽量遵守这些规则：

- 每个 timed element 都要有 `class="clip"`
- 视频元素要自己带 `data-start` / `data-duration`
- 不要把 timed video 再嵌套进另一个 timed wrapper
- `window.__timelines` 必须注册
- 先让 `hyperframes lint` 过 `0 error`

校验命令：

```bash
npx --yes hyperframes lint <project-dir>
```

### Step 6. 环境检查与最终渲染

先检查：

```bash
npx --yes hyperframes doctor
```

如果缺少 `ffmpeg` / `ffprobe`，如实说明当前不能直接渲染最终 MP4，并给出最小命令：

```bash
brew install ffmpeg
```

最终渲染：

```bash
npx hyperframes render <project-dir> --output <project-dir>/final.mp4
```

## 输出格式

对用户汇报时，优先给这些信息：

1. 成片目录
2. 三段 Agnes 素材路径
3. HyperFrames 工程路径
4. lint / doctor 结果
5. 若无法出最终 MP4，明确卡点是环境还是素材

## 文案结构

小红书 caption 默认使用：

- 一句抓人的口语化开头
- 一句解释“为什么这套有感觉”
- 一句可收藏 / 可抄作业的结尾
- 3 到 5 个标签

## 常见失败处理

### Agnes 视频任务完成但脚本没下载

- 不要直接重跑生成
- 先查 `task_id` 的完成状态
- 从 `remixed_from_video_id` 或等价下载字段手动下载

### HyperFrames lint 有 error

优先修这些：

- `media_missing_data_start`
- `video_nested_in_timed_element`
- timed element 缺少 `class="clip"`

### HyperFrames render 失败

优先判断：

- 是否缺 `ffmpeg`
- 是否缺 `ffprobe`
- 是否内存不足

## 交付目录建议

```text
data/agnes/projects/<project-name>/
├── clip_01_hook.mp4
├── clip_02_mood.mp4
├── clip_03_payoff.mp4
├── DESIGN.md
├── handoff.md
├── index.html
└── final.mp4
```

## 不要这样做

- 不要一开始就追求超复杂长片
- 不要每段都换人设和镜头语言
- 不要假装 HyperFrames 已经成功 render，如果环境没装好
- 不要把密钥写进 skill、代码或日志
