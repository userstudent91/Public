# 🌊 厄尔尼诺的形成 · 动画演示

> El Niño Formation — 一个用纯 HTML / CSS / JavaScript 实现的交互式科普动画网页，演示热带太平洋海气相互作用与厄尔尼诺事件的完整形成过程。

![HTML](https://img.shields.io/badge/HTML-5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)
![No Dependencies](https://img.shields.io/badge/依赖-零依赖-brightgreen?style=flat-square)

---

## 📖 目录

- [项目简介](#-项目简介)
- [在线演示](#-在线演示)
- [功能特性](#-功能特性)
- [动画阶段说明](#-动画阶段说明)
- [科学原理](#-科学原理)
- [技术栈](#-技术栈)
- [文件结构](#-文件结构)
- [本地运行](#-本地运行)
- [部署到 GitHub Pages](#-部署到-github-pages)
- [浏览器兼容性](#-浏览器兼容性)
- [许可证](#-许可证)

---

## 🎯 项目简介

厄尔尼诺（El Niño）是赤道中东太平洋海温异常偏高的气候现象，对全球天气、农业、渔业产生深远影响。本项目通过**四阶段动画**直观展示其形成机制：

1. 信风如何把暖水推向西太平洋
2. 信风减弱后暖水如何东移
3. 海温—风场正反馈如何放大异常
4. 厄尔尼诺事件如何引发全球气候异常

整个演示**无需任何框架、无需联网、无需服务器**，单文件即可运行，适合科普教学、课堂演示与个人学习。

---

## 🌐 在线演示

本项目已部署至 GitHub Pages，可直接在浏览器中访问：

 **https://userstudent91.github.io/Public/**

> 支持 Edge、Chrome、Firefox、Safari 及手机浏览器。

---

## ✨ 功能特性

- 🎬 **四阶段自动播放**：每 6 秒切换一个阶段，循环演示完整过程
- 🎮 **手动控制**：支持「上一步 / 下一步」逐帧查看
- ⏯️ **播放 / 暂停**：一键控制动画节奏
- 📍 **阶段跳转**：底部圆点可直接跳转到任意阶段
- 📊 **进度条**：实时显示当前演示进度
- 💬 **中文解说**：每个阶段配有详细科普文字
- 🎨 **动态视觉元素**：
  - 信风箭头随风强减弱逐渐消失
  - 暖水池自西向东扩张（颜色渐变）
  - 温跃层由「西深东浅」逐渐压平
  - 沃克环流流动虚线逐渐瓦解
  - 东岸冷水上涌逐渐消失
  - 云系 / 降雨带自西向东迁移
  - 海表温度（SST）标签实时更新

---

## 📋 动画阶段说明

| 阶段 | 名称 | 关键现象 |
|:---:|------|----------|
| 1 | 正常年份 | 信风强盛，暖水堆积西太平洋形成「暖水池」；东岸冷水上涌，温跃层西深东浅 |
| 2 | 信风减弱 | 西风爆发使信风减弱，暖水开始东移，沃克环流减弱 |
| 3 | 正反馈 | 暖水东移加热大气 → 信风更弱 → 暖水更东；降雨带东移，上升流消失 |
| 4 | 厄尔尼诺事件 | 中东太平洋海温异常 ≥ +0.5℃ 持续 5 个月以上，引发全球气候异常 |

---

## 🔬 科学原理

厄尔尼诺的形成是**海洋与大气耦合**的结果：

$$\text{信风减弱} \;\Rightarrow\; \text{暖水东移} \;\Rightarrow\; \text{海温升高} \;\Rightarrow\; \text{信风进一步减弱}$$

这一**正反馈回路**使异常不断放大。当赤道中东太平洋海温持续偏高并维持足够时间，即进入厄尔尼诺状态，进而通过大气遥相关影响全球气候：

- 🌧️ 南美沿岸：暴雨洪涝、渔业减产
- 🔥 印尼 / 澳洲：干旱、森林大火
- 🌨️ 中国：易现暖冬、南方洪涝

---

## 🛠️ 技术栈

| 技术 | 用途 |
|------|------|
| HTML5 | 页面结构、SVG 矢量场景 |
| CSS3 | 样式、关键帧动画（`@keyframes`） |
| JavaScript (ES6) | 阶段状态机、交互控制、DOM 操作 |
| SVG | 海洋、信风、环流、温跃层等矢量图形 |

> 零第三方依赖，单文件 `index.html` 即包含全部内容。

---

## 📁 文件结构

```
Public/
├── index.html        # 主页面（含全部 HTML / CSS / JS）
└── README.md         # 本说明文档
```

---

## 💻 本地运行

无需安装任何环境，任选其一：

1. **双击打开**：直接双击 `index.html`，在默认浏览器中查看
2. **快捷键打开**：浏览器中按 `Ctrl + O`，选择该文件
3. **拖拽打开**：把文件拖入浏览器窗口

---

## 🚀 部署到 GitHub Pages

1. 创建公开仓库，上传 `index.html`（文件名必须为 `index.html`）
2. 进入 **Settings → Pages**
3. **Source** 选择 `Deploy from a branch`
4. **Branch** 选择 `main`，文件夹选择 `/ (root)`，点击 **Save**
5. 等待 1~3 分钟，访问：

```
https://<你的用户名>.github.io/<仓库名>/
```

> ⚠️ 建议使用**英文仓库名**，避免中文被 URL 编码后出现 404。

---

## 🌍 浏览器兼容性

| 浏览器 | 支持情况 |
|--------|:---:|
| Microsoft Edge | ✅ |
| Google Chrome | ✅ |
| Mozilla Firefox | ✅ |
| Apple Safari | ✅ |
| 手机浏览器 | ✅ |

> 需支持 SVG 与 CSS3 动画的现代浏览器。

---

## 📄 许可证

本项目基于 [MIT License](https://opensource.org/licenses/MIT) 开源，可自由使用、修改与分发。

---

<div align="center">

**Made with ❤️ for Science Popularization**

</div>
