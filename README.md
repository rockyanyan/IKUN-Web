<div align="center">

<img src="docs/banner.png" alt="IKUN-Web · 小黑子服务中心 v3.0 🐔🏀" width="100%" />

<img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="badge" />
<img src="https://img.shields.io/badge/22%20files-0ea5e9?style=for-the-badge&logo=files&logoColor=white" alt="badge" />
<img src="https://img.shields.io/badge/css-6366f1?style=for-the-badge" alt="badge" />
<img src="https://img.shields.io/badge/entertainment-6366f1?style=for-the-badge" alt="badge" />
<img src="https://img.shields.io/badge/fan--site-6366f1?style=for-the-badge" alt="badge" />

</div>

---

# IKUN-Web · 小黑子服务中心 v3.0 🐔🏀

> 练习时长两年半的单文件梗文化站点。v3.0 为完整重制版：**一个 HTML 文件，零依赖、零构建**，可直接双击打开，也可丢进仓库由 GitHub Pages 直接渲染。

[![Open in GitHub Pages](https://img.shields.io/badge/demo-GitHub%20Pages-2ea44f?style=for-the-badge&logo=github)](https://rockyanyan.github.io/IKUN-Web/)

> 🔗 在线演示：**https://rockyanyan.github.io/IKUN-Web/**

---

## ✨ v3.0 重制亮点

| 对比项 | v2.0 | v3.0 |
| --- | --- | --- |
| 文件结构 | `index.html` + `css/style.css` + `js/app.js` 三文件 | **单文件 HTML**（内联 CSS / JS），双击即开 |
| 依赖 / 构建 | 无依赖，但需要多文件同目录 | **零依赖、零构建**，任意位置单文件运行 |
| 视觉 | 基础深色主题 | 霓虹玻璃拟态 + 篮球橙主题、轨道 mascot 动画、响应式网格 |
| 主题 | 深色 / 浅色两档 | **跟随系统 / 深色 / 浅色**三档，本地记忆 |
| 梗图墙 | 静态瀑布流 + 灯箱 | 搜索 + 分类筛选 + 灯箱键盘导航（← → / Esc），素材缺失自动降级为矢量图 |
| 鉴定问答 | 5 题固定顺序 | 题目 + 选项乱序、进度条、环形分数、结果重玩 |
| 素材兜底 | 无，缺图即破图 | 在线素材不可用时自动使用内联 SVG 占位，**永不白屏** |
| 部署 | 需配置 Pages 指向分支根目录 | 仓库默认分支根目录，Pages 已开启 |

## 🎯 功能一览

- 🎵 **音乐播放器** — 双曲目、播放/暂停/切歌、进度拖拽、音量、碟片旋转（可选外链素材）
- 🔍 **小黑子鉴定所** — 5 题趣味问答，四档评级：真爱 ikun / 合格 ikun / 路人 / 纯纯小黑子
- 🖼 **梗图墙** — 15 张梗图、关键词搜索、分类筛选、灯箱大图 + 键盘导航
- 📜 **鸡语录生成器** — 一键生成坤坤语录，含隐藏彩蛋
- ⏱ **练习时长计时** — 本地累计在线时长，向「两年半」目标推进（localStorage 持久化）
- 🌙 **三档主题** — 跟随系统 / 深色 / 浅色，点击顶栏按钮循环切换
- ✨ **点击粒子 & Toast** — 点哪儿都蹦篮球和小鸡，操作有反馈
- 📱 **底部 Dock 导航** — 移动端 App 式交互，键盘 1–5 快速切页

## 📂 目录结构

```
IKUN-Web
├── index.html          # v3.0 单文件应用：全部 HTML / CSS / JS 内联
├── css/style.css       # [v2.0 遗留] 旧版样式
├── js/app.js           # [v2.0 遗留] 旧版逻辑
└── assets/             # [v2.0 遗留] 梗图与音频素材（v3.0 可选加载，缺失时自动降级）
```

> v3.0 的所有功能都封装在 `index.html` 一个文件里；其他目录为 v2.0 历史遗留，保留作素材备用，不影响 v3.0 运行。

## 🚀 运行 / 部署

零依赖、无构建：

- **本地**：直接双击 `index.html`
- **GitHub Pages**：已开启，直接访问 https://rockyanyan.github.io/IKUN-Web/
- **自己部署**：把 `index.html` 放进任意静态托管（Pages / Netlify / Vercel）根目录即可

## 🛠 技术栈

纯原生 HTML + CSS + JavaScript（ES2020），无框架、无 CDN、无外部字体，全部资源离线可用。

## 📄 许可与声明

- 代码部分：随意学习、修改、开分支。
- 图片 / 音频素材：均来自网络，仅供娱乐，**请勿商用**；如有侵权请联系仓库所有者删除。
- 本站为粉丝娱乐性质的梗文化作品，与任何真实人物及商业主体无关。
