# 示例：都市通勤穿搭（10–15 秒）

用 agnes-hyperframes-xhs 流水线做一条通勤穿搭竖版视频的完整示例。结构：`hook -> mood -> payoff`，同一角色、同一气质。

## 设定
- 赛道：穿搭（通勤）
- 人设：同一位年轻女性，气质统一，不换主角
- 气质：都市自然光 / 电影感 / 高级感
- 画幅：竖版 `768x1152`，3 段 × 5 秒，合成 15 秒

## 三段 Prompt

1. Hook（0–5s，第一眼亮相）
   `Elegant young woman stepping out from a subway entrance, cinematic natural light, premium city commute fashion, vertical composition, 5 seconds`
   → `clip_01_hook.mp4`
2. Mood（5–10s，细节推进）
   `Close-up details of a tailored commute outfit, fabric texture and bag strap in soft morning light, same woman, vertical composition, 5 seconds`
   → `clip_02_mood.mp4`
3. Payoff（10–15s，结尾停留）
   `Same woman walking confidently across a city crosswalk at golden hour, calm premium mood, vertical composition, 5 seconds`
   → `clip_03_payoff.mp4`

生成命令以你自己的 Agnes 脚本/API 为准；若任务返回 `task_id` 但未自动下载，先查任务状态再手动下载，不要直接重跑。

## HyperFrames 工程结构

```
commute-outfit/
├── DESIGN.md        # 颜色 / 字体 / 节奏 / 不要做什么
├── handoff.md       # 素材清单与交接说明
├── index.html       # 3 段视频 + 每段标题字幕 + 结尾 CTA
├── clip_01_hook.mp4
├── clip_02_mood.mp4
├── clip_03_payoff.mp4
└── final.mp4        # 渲染产物
```

## 验收清单

- [ ] 3 段素材同一人物感，无换主角
- [ ] 每段 timed element 带 `class="clip"`，视频自带 `data-start` / `data-duration`
- [ ] `npx --yes hyperframes lint commute-outfit/` 为 0 error
- [ ] `npx --yes hyperframes doctor` 通过（缺 ffmpeg/ffprobe 时如实记录卡点）
- [ ] 成片有结尾 CTA 或可收藏句子
- [ ] caption：口语化开头 + 一句“为什么有感觉” + 可收藏结尾 + 3–5 个标签
