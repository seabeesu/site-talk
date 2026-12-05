# 工地通 结构图

> 这是本应用的「法律」（见 [ADR-0000](docs/adr/ADR-0000-structure-map-is-the-law.md)）。动模块划分、模块之间的连接或公用零件之前，先在 `docs/adr/` 写一条 ADR，业主同意后再动手，同一个 PR 里改好这份结构图。改动记录见 [docs/adr/](docs/adr/)。

中文 · Español · English 三语语音翻译，给工地上说话用。纯 Node，不装任何软件包。代码很小，只分两块，不用再分。

## 模块

| 模块 | 管什么 | 为什么单独分 | 代码在哪 |
|---|---|---|---|
| 后台 | 语音转文字、三语翻译、朗读；静态文件 | 调 AI 的钥匙只能放在服务器上 | `server.js` |
| 前台 | 录音、显示三语结果、常用短语、离线可用 | 手机上用，历史只留在手机里 | `public/`（`app.js` `phrases.js` `index.html` `style.css` `sw.js`） |

图标：`icons.json`（Fluent Emoji 3D，许可见 `ICONS-LICENSE.txt`）。自测：`test.js`。

## 模块之间怎么连

1. 前台只走后台的三个接口：`/api/voice`（录音 → 三语）、`/api/text`（文字 → 三语）、`/api/tts`（朗读）。
2. 服务器不存任何对话内容。
3. 常用短语只在 `public/phrases.js` 一处，随便改不影响别的。

## 现在违反的地方（2026-12-05 体检）

- 没有。只差一个自动测试关卡（PR 自动跑 `node test.js`）。
