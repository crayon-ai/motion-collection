# 我的动效收藏 · 动效库

自用动效参考库（静态站，无构建步骤）。结构参考封面收藏库：`index.html` 读取 `catalog.json`，支持分类筛选（胶囊）、搜索、点卡片看详情。

## 本地打开

```bash
cd /workspace/motion-collection && python3 -m http.server 8765 --bind 127.0.0.1
# 浏览器打开 http://127.0.0.1:8765/
```

直接双击 `index.html`（file://）时浏览器不允许读取 `catalog.json`，页面会提示加载失败，所以要用本地服务器打开。

## 线上地址

https://crayon-ai.github.io/motion-collection/

GitHub 仓库：https://github.com/crayon-ai/motion-collection （公开）。推送到 `main` 分支后，GitHub Pages 会自动从根目录重新发布。

## 结构

```
index.html            浏览页面
catalog.json          索引：categories + motions
videos/               动效视频（m001-opening.mp4 完整开场，m001-entrance-1s.mp4 入场 1 秒）
posters/              封面帧（m001 取约 0.8 秒，三条横条刚铺满）
keyframes/m001/       关键帧
screenshots/          桌面 1440 / 手机 390 检查截图（不发布）
_dev/                 截图检查用脚本（不发布）
```

## 新增一条动效

1. 把视频放到 `videos/`，封面帧放到 `posters/`。
2. 在 `catalog.json` 的 `motions` 里加一条，字段参考 m001：`id`、`title`、`category`、`summary`、`prompt`（风格提示词）、`video`、`poster`、`clips`、`timeline`（分段时间线）、`subtitles`、`keyframes`、`implementationNote`、`source`、`sourceUrl`、`tags`、`addedAt`。
3. 新分类加到 `categories`。
4. 推送到 `main`，等 GitHub Pages 发布完成。

## 风格提示词（`prompt`）

每条动效都要写 `prompt`：一段完整的中文提示词，复制后可以直接交给 AI，让 AI 用这种风格做一段用户自己的动效（单个自包含 HTML，CSS/JS 或 GSAP 时间轴），而不是一比一复刻原片。详情页标题下方的「风格提示词」区块会显示全文（可滚动），点「复制提示词」一键复制，按钮短暂变成「已复制」（clipboard API 失败时自动改用 textarea + `document.execCommand('copy')`）。没有 `prompt` 的条目不显示这个区块。

写 `prompt` 时：
- 目标是借用这种风格，让孙涛用它做自己的动效，不是一比一复刻原片的内容、文字和截图。
- 写清要保留的视觉风格和运动方式：布局、底色、运动方向、错开节奏。
- 把素材、文字、主题留成可替换的位置。用户没给自己的素材或文字时，用占位，并说明该准备什么。
- 时间线只作节奏参考，不要写成必须卡死原片每一秒。
- 不要编造没核实的实现细节，也不要声称原片用了某个具体的库（除非已确认）。

播放方式：卡片里静音循环自动播放（浏览器不允许时停在封面帧）；详情里带播放控件、可循环，默认静音，可手动开声音。点时间线某一段或某张关键帧，视频跳到对应时间。
