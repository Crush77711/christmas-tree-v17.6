# Christmas Tree v17.6

单文件 HTML 圣诞树（Grand Luxury Tree v17.6.5）：Three.js 粒子树 + MediaPipe Hands 手势控制 + 照片挂饰 + 雪花粒子 + 字体/音乐/粒子参数面板。

## 打开方式

- 在线：开启 GitHub Pages 后访问仓库的 Pages 地址。
- 本地：直接双击 `index.html` 可看画面；手势控制（摄像头）需要 http/https 安全上下文，建议用任意静态服务器：

```bash
python3 -m http.server 8123
# 浏览器打开 http://127.0.0.1:8123/index.html
```

## 说明

- 依赖 CDN 加载：three@0.160.0、@mediapipe/tasks-vision@0.10.3、MediaPipe 手部模型、Google Fonts，需要能访问 jsdelivr 与 Google 服务。
- 手势控制需要浏览器授权摄像头；不授权也能正常看树，只是没有手势交互。
- 源码来源：飞书文档《12.13号圣诞树代码 🎄 V17.6 版本》（社区公开整理版 v17.6.5，已修复 5 处被吞掉的换行）。
