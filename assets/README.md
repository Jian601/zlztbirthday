# 美术 / 音频资源规范

所有资源放在 `public/assets/` 下，Vite 会原样拷贝到产物根目录，因此代码里用
`this.load.image('key', 'assets/sprites/player/amiya-idle.png')` 这样的**相对路径**即可，
不需要 import。

```
public/assets/
├─ sprites/
│  ├─ player/      主角（阿米娅风格像素小人）待机/跑/跳/落地
│  ├─ props/       蛋糕、路灯、纸箱、传送带零件
│  └─ enemies/     障碍物 / 巡逻单位
├─ tiles/
│  ├─ streets/     无人街区图块
│  ├─ lab/         疯狂科学家实验室图块
│  └─ platform/    月台尽头图块
├─ ui/             按键图标、HUD 元素、标题装饰
├─ audio/
│  ├─ sfx/         跳跃、拾取、受击
│  └─ bgm/         三关各一首循环
└─ fonts/          像素中文字体（.woff2）
```

## 硬性约定

| 项目 | 规定 |
| --- | --- |
| 图块边长 | 16×16 px |
| 角色尺寸 | 16×24 px 附近（碰撞盒 10×22） |
| 颜色 | 只用 `src/game/constants.ts` 里 `PALETTE` 的色值 |
| 图片格式 | PNG-8 / PNG-24，关闭抗锯齿，禁止半透明羽化边缘 |
| 雪碧图 | 横向排列，帧宽固定，文件名带帧数：`amiya-run-6.png` |
| 命名 | 全小写 + 连字符，`<对象>-<动作>-<帧数>.png` |

## 字体

标题与正文优先使用 `Zpix`（最像素）→ `Fusion Pixel 12px Proportional SC` → 系统中文字体回退。
把 `.woff2` 放进 `public/assets/fonts/` 后，在 `index.html` 里加 `@font-face` 并 `font-display: swap`，
即可让像素字生效；没有字体文件时游戏仍能正常显示。

## 加载

资源清单集中到 `src/scenes/PreloadScene.ts` 的 `preload()` 里（目前该场景用占位进度条）。
新增资源后，把 `runPlaceholderLoad` 换成真实的 `this.load.on(PROGRESS/COMPLETE)` 监听。
