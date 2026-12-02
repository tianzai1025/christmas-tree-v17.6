# 部署说明（自包含版 · 定制文案）

原仓库 `Hwescon/christmas-tree-v17.6` 依赖 jsdelivr / Google Fonts / Google 模型仓库，国内网络会卡在 `SYSTEM INITIALIZING`。本目录已把依赖改为本地相对路径，断网也能跑，并按人名拆成多个页面。

## 页面结构
```
index.html          导航页（2×2 卡片，选择名字进入）
default/            通用版 Merry / Christmas
wanqing/            万清 · 圣诞节快乐
zhengyiting/        郑依婷 · 圣诞节快乐
huwenfei/           胡雯菲 · 圣诞节快乐
huanghaiyu/         黄海玉 · 快乐
lib/                three.js 0.160.0 + 9 个 addons
lib/mediapipe/      手势运行时 + wasm
models/             手部模型 hand_landmarker.task
fonts/              Cinzel / Great Vibes / Monoton / Abril Fatface / 马善政毛笔（含中文子集 92 个）
```

## 访问地址
`https://<用户名>.github.io/<仓库名>/` → 导航页
`https://<用户名>.github.io/<仓库名>/wanqing/` → 万清那页
其余同理：`/zhengyiting/`、`/huwenfei/`、`/huanghaiyu/`、`/default/`

## 改名字或换一句祝福
1. 打开对应目录下的 `index.html`
2. 搜索 `display-line1` / `display-line2` 两处 `<h1>`，改里面的文字
3. 再搜索一次 `applyTextConfig("style1", ...)` 那一行的默认值，一并改掉
4. 提交后 Pages 会自动重新构建（约 1 分钟）

> 页面上左侧「场景定制 → 祝福语录」也能现场改文案，但只保存在你自己浏览器里，不会影响别人看到的版本。
