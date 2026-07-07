# 3️⃣ 数据展示 HTML（动态可视化）

> 目标：把分镜表里标「数据动效」的画面，做成**可叠加到视频上的动态图**（数字跳动、条形图增长、信息图等）。

## 用什么

[**HyperFrames**](https://www.npmjs.com/package/hyperframes)（HeyGen 的 HTML → 确定性 MP4 框架）。写一个 HTML + GSAP 动画，它逐帧渲染成 MP4，帧率稳定、可复现。

```bash
npx hyperframes            # 无需安装，直接跑
```

## 我的约定（照做能少踩坑）

- **单个 `index.html`**，一条 **暂停的 GSAP timeline** 注册到 `window.__timelines["master"]`。
- **只用确定性逻辑**：不要 `Date.now()` / `Math.random()` / `fetch()`——否则每次渲染画面不一致。
- **中文字体用 Noto Sans SC**（Google Fonts `<link>` 引入）。PingFang SC 不在渲染器的自动解析列表里，会渲染失败。

## 透明 / 绿幕（决定能不能叠到视频上）

- `--format mov` → ProRes 4444，**真 alpha 透明**（`yuva444p12le`），可直接叠。
- `--format webm` 是**不透明**的；ffmpeg 的 VP9 alpha 不可靠（会渲成黑底），别用。
- **剪映对 alpha 支持差** → 交付**绿幕 MP4**，让剪映做色度抠图：

  ```bash
  # 先渲出透明 MOV，再套绿底
  ffmpeg -f lavfi -i color=0x00FF00:s=1080x1920:r=30 -i shot.mov \
    -filter_complex "[0][1]overlay=shortest=1,format=yuv420p" out.mp4
  ```

  绿幕 MP4 体积小（~0.5MB）；大的 ProRes MOV（真 alpha）留给剪映专业版 / 达芬奇。

## 工作流命令

```bash
hyperframes snapshot --at 0,1,2      # 先出关键帧 PNG 检查
hyperframes render -c shot1.html      # 渲染某个独立合成（一个项目可多合成）
hyperframes lint <目录>               # 注意 lint 吃「目录」，不是单文件
```

先 `snapshot` 抽几帧确认，再 `render` 全片，省时间。

## 产出

- 每个数据镜头一个透明 MOV（+ 给剪映的绿幕 MP4）
- 文件名对应分镜表的时间点，方便第 5 步套用

## 提示

- 设计时就做成**利于抠像**的样式：粗体不透明文字 + 紧贴的深色阴影（阴影在成片里读作「文字投影」，可保留）。
- 竖屏 9:16（1080×1920）发抖音/小红书，横屏 16:9（1920×1080）发 B站。
