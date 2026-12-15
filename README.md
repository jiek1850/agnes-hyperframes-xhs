# agnes-hyperframes-xhs

把 Agnes 短视频素材生成与 HyperFrames 小红书竖版成片合并的 AI Skill：先生成 3 段 5 秒素材，再合成 10–15 秒竖版成片，适用于穿搭与情绪类短视频。

A reusable AI skill that chains Agnes 5-second clip generation with HyperFrames vertical composition to produce 10–15s Xiaohongshu-ready videos.

## 工作流
```
选题与视觉方向 → Agnes 生成 3 段 5s 素材 (Hook / Mood / Payoff)
              → HyperFrames 工程 (字幕 / 标题 / 转场 / CTA)
              → lint 校验 → 渲染 final.mp4 → 小红书 caption
```

核心原则：先统一主题、人设和情绪再批量生成；每段先控制在 5 秒；保持同一人物感；HyperFrames 只负责节奏与包装，不凭空补世界观。

## 快速开始

1. 准备环境：Agnes 访问方式（脚本或 API）、HyperFrames CLI、`ffmpeg` / `ffprobe`。
2. 按 [`SKILL.md`](SKILL.md) 的 Step 1 定赛道、人设、气质、节奏（`hook -> mood -> payoff`）。
3. 按 Step 3 生成 3 段素材，命名为 `clip_01_hook.mp4` / `clip_02_mood.mp4` / `clip_03_payoff.mp4`。
4. 按 Step 4–5 建 HyperFrames 工程，先跑 `npx --yes hyperframes lint <project-dir>` 到 0 error。
5. 按 Step 6 渲染：`npx hyperframes render <project-dir> --output <project-dir>/final.mp4`。

完整示例见 [`examples/commute-outfit/`](examples/commute-outfit/README.md)。

## 依赖

- Agnes 图片/视频生成（默认图片 `agnes-image-2.1-flash`、视频 `agnes-video-v2.0`，以你环境实际可用模型为准）
- HyperFrames CLI（`npx --yes hyperframes doctor` 自检）
- `ffmpeg` / `ffprobe`（最终渲染；macOS 可 `brew install ffmpeg`）

> 注：本仓库是 Skill 说明与流程规范，不含 Agnes 密钥与私有脚本。调用 Agnes 时请使用你自己的脚本或 API 凭据，不要把密钥写进代码或日志。

## 输出物

- 3 段 Agnes 竖版素材
- 1 个 HyperFrames 竖版合成工程（`index.html` + `DESIGN.md` + `handoff.md`）
- 1 份小红书 caption（口语化开头 + 一句“为什么有感觉” + 可收藏结尾 + 3–5 个标签）
- 渲染成功的 `final.mp4`（环境不全时如实说明卡点，不假装已渲染）

## 常见失败

- Agnes 任务完成但脚本没下载：先查 `task_id` 状态，从下载字段手动取，不要直接重跑生成。
- HyperFrames lint 报错：优先修 `media_missing_data_start`、`video_nested_in_timed_element`、timed element 缺 `class="clip"`。
- 渲染失败：先分清是缺 `ffmpeg`/`ffprobe`、内存不足，还是素材问题。

## 参与

提问题或建议请走 Issues；想改流程请看 [`CONTRIBUTING.md`](CONTRIBUTING.md)。版本记录见 [`CHANGELOG.md`](CHANGELOG.md)。

## 许可

本项目采用 [MIT License](LICENSE) 开源。
