[README.md](https://github.com/user-attachments/files/27866268/README.md)
# 🎯 CS2 中文站 — Counter-Strike 2 全方位指南

![Preview](https://img.shields.io/badge/CS2-Counter--Strike--2-faa21a?style=flat-square)
![Language](https://img.shields.io/badge/lang-中文-ff6b35?style=flat-square)
![Tech](https://img.shields.io/badge/tech-HTML%20%7C%20CSS%20%7C%20JS-0a0a0f?style=flat-square)

> 一个精美的 **Counter-Strike 2** 中文资讯静态页面，涵盖武器数据、地图介绍、游戏模式、职业赛场与配置指南。纯前端实现，开箱即用。

---

## 📸 预览

| 区块 | 内容 |
|------|------|
| **Hero** | 全屏动态首页，展示 CS2 标语与号召按钮 |
| **游戏介绍** | Source 2 引擎亮点与玩家数据统计 |
| **武器库** | AK-47、M4、AWP、Desert Eagle 等武器卡片 |
| **地图** | Dust II、Mirage、Inferno 等竞技地图 |
| **游戏模式** | 竞技、休闲、军备竞赛、死亡竞赛等 |
| **职业赛场** | s1mple、ZywOo、NiKo 等明星选手卡片 |
| **配置要求** | 最低 / 推荐配置对比表格 |

---

## 🚀 快速开始

直接打开 `cs2网站.html` 即可运行，无需任何构建工具或服务器：

```bash
# 方式一：浏览器双击打开
open cs2网站.html

# 方式二：本地启动简易服务器（推荐，可避免部分浏览器跨域限制）
npx serve .
```

---

## 🛠 技术栈

| 技术 | 说明 |
|------|------|
| **HTML5** | 语义化标签结构 |
| **CSS3** | 自定义属性、Flex/Grid 布局、渐变、动画、响应式设计 |
| **Vanilla JS** | 导航栏滚动效果、移动端菜单切换、滚动交叉观察器 (Intersection Observer) 动画 |
| **Google Fonts** | Inter 字体族 |
| **SVG** | 内置噪点纹理背景 |

### 设计亮点

- 🎨 **暗色主题** — `#0a0a0f` 底色搭配 CS2 标志性橙色 `#faa21a`
- 📱 **响应式适配** — 桌面 / 平板 / 手机三端断点 (`900px` / `700px` / `450px`)
- ✨ **滚动入场动画** — Intersection Observer 驱动的渐入效果
- 🔫 **交互 Hover 效果** — 卡片上浮、边框高亮、阴影增强
- 🧩 **纯单体文件** — 零依赖，一个 HTML 包含全部样式和脚本

---

## 📁 项目结构

```
📦 cs2-website/
 ┣ 📜 cs2网站.html      # 主页面（全部代码）
 ┗ 📜 README.md          # 本文件
```

---

## 🌐 部署到 GitHub Pages

1. 将本仓库推送至 GitHub
2. 进入 **Settings → Pages**
3. 在 **Source** 中选择 `main` 分支，根目录 (`/`)
4. 访问 `https://<你的用户名>.github.io/<仓库名>/cs2网站.html`

> 也可以将 `cs2网站.html` 重命名为 `index.html`，这样访问仓库根 URL 即可直接显示。

---

## 🧩 自定义指南

如需修改内容或样式，直接在 `cs2网站.html` 中编辑：

- **武器数据** — 搜索 `.weapon-card`，修改武器名、价格与描述
- **地图信息** — 搜索 `.map-card`，更换地图名与配色
- **选手资料** — 搜索 `.pro-card`，更新头像、ID、队伍与战绩
- **品牌色** — 全局搜索 `#faa21a`（橙色）替换为您喜欢的颜色

---

## 📄 许可

本项目仅供学习与交流参考。所有游戏素材（武器名、地图名、选手信息等）版权归 **Valve Corporation** 所有。

---

**Made with ❤️ for the CS2 Chinese community**
