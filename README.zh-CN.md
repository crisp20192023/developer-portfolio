# 独立开发者作品集

**crisp20192023 · 独立开发者**

我开发面向中国文学学习与互动阅读的软件，将实用的学习流程与浏览器实时 3D 场景结合起来。

[English](README.md) · [技术摘要](project-summary.md) · [GitHub](https://github.com/crisp20192023) · [X](https://x.com/s9crisp)

## 01 — 3D 折纸书屋 · 秋分纸境

**Origami Bookhouse / Qiufen Paper Realms｜浏览器可运行原型 · 开发中 · 计划发布开源样例**

![本地运行实拍：夜景、纸鹤、浮灯及楼阁](assets/origami-bookhouse/screenshots/lantern-flight.jpg)

如果一本书是一个可以走进去的地方呢？秋分纸境把五卷文学场景变成可游览的 3D 立体书，用纸艺地景、桥梁、水面和人物将文学阅读与探索体验串联起来。

![从本地运行录屏中截取的六秒开书动画](assets/origami-bookhouse/demos/book-opening-preview.gif)

*实际本地运行画面，并非概念效果图。* [完整约18秒演示视频（MP4）](assets/origami-bookhouse/demos/origami-bookhouse-walkthrough.mp4)

| 实时翻页 | 春卷河岸 |
| --- | --- |
| ![翻起的书页](assets/origami-bookhouse/screenshots/page-turn.jpg) | ![河岸、桥梁与居民](assets/origami-bookhouse/screenshots/spring-riverside.jpg) |

### 已实现内容

- **实时渲染：** 程序化书页、桥梁与纸艺生物几何体，纹理图集、实例化插画立牌及纸张、水面、光照的自定义着色器。
- **探索交互：** 键盘、鼠标点选与触屏操作，相机预设，桥面与地面采样，人群局部间距及避让规则，纸鹤飞行、昼夜光照切换与场景采集。
- **文学阅读：** 文学检索、阅读工坊、短路线探索及本地进度保存。

**技术栈：** JavaScript · Vite · Three.js · WebGL · Anime.js · Node.js · Web Audio

**当前状态：** 5.5 版可在本地运行。一版 5.5 构建通过有记录的桌面端 12 项验收，之后进行了行走、控件和人群间距专项检查。实体手机测试及干净环境下的可复现安装仍待完成。

**下一里程碑：** 发布包含一卷场景、权利清晰的文学样例和可复现运行说明的独立开源演示。正式发布前核查代码与素材许可；目前完整项目尚未开源。

## 02 — 平分秋色 · 文学考研学习工具

**Pingfen Qiuse｜闭源产品 · 小红书小工具与微信小程序**

面向中国文学考研学习的同一产品，采用两个针对不同平台的实现版本，整合间隔复习、学习资料检索、练笔和文学阅读。

| 小红书 — 词库 | 微信 — 练笔 | 微信 — 文脉年表 |
| :---: | :---: | :---: |
| <img src="assets/xhs-toolkit/screenshots/xiaohongshu-library.png" width="220" alt="词条搜索与学习筛选"> | <img src="assets/xhs-toolkit/screenshots/wechat-essay.png" width="220" alt="练笔与草稿编辑"> | <img src="assets/xhs-toolkit/screenshots/wechat-timeline.png" width="220" alt="中外文学对照年表"> |

[查看7秒小红书小工具录屏（MP4）](assets/xhs-toolkit/demos/xiaohongshu-walkthrough.mp4)

### 同一学习流程，两个平台实现

| 小红书小工具 | 微信小程序 |
| --- | --- |
| 宿主网页容器内的 HTML、CSS、JavaScript；Python 打包免费版与完整书房版。 | 原生 JavaScript、WXML、WXSS、JSON；题目及阅读详情分包；微信云开发。 |
| 每日复习、词条检索、章节试读、完整书房阅读与批注。 | 限时练习、练笔草稿、量规自评、作答归档、文学年表。 |

两端共用学习内容来源，采用基于 FSRS 的复习调度，支持自评、挖空和默写。

### 实际工程问题

- **宿主兼容性：** 小红书创服预览中的按需脚本加载曾失效，构建改为提前声明必要脚本，并保留数据对象的延迟构造。
- **学习连续性：** 保存的段落批注可以跳回对应原文；微信端支持练笔草稿恢复与归档回看。

**展示来源及状态：** 小红书早期版本发布、微信 0.9.1205 发布均为开发者确认。小红书录屏展示本地候选版 2.0.11 在模拟宿主桥下的运行；微信截图来自本地开发者工具。这些是实现效果展示，而非线上可用性的独立证明。商业源代码不公开。

## 我希望用 Grok 继续完成的工作

- **学习流程可靠性：** 用模拟数据将保存中断、跨日切换、平台特有的跳转整理为可复现的回归测试。
- **3D 性能优化：** 检查帧时序记录，在实体移动设备上验证相机、碰撞及桥面落脚行为。
- **可复现的公开样例：** 利用 Grok Build 辅助整理一个具有清晰文档、能够从干净检出环境运行的 Three.js 示例。

以可重放测试、保存的性能记录和可复现构建评估改进，不虚构用户数量或项目采用情况。

## 联系方式

GitHub：[crisp20192023](https://github.com/crisp20192023) · X：[@s9crisp](https://x.com/s9crisp)

*本仓库仅用于作品展示，不是源代码发布仓库。展示素材反映项目当前开发状态；仓库不提供单独的代码、图像资产、字体、音频或文学数据的再分发授权。*
