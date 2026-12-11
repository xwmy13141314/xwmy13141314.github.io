# 个人网站 · Rocky

Rocky（GitHub [@xwmy13141314](https://github.com/xwmy13141314)）的个人作品集单页网站。纯静态无构建：一个 `index.html` + 一个 `assets/` 目录（图片与自托管的 three.min.js），没有任何构建步骤。

**线上地址：** https://xwmy13141314.github.io/

## 预览截图

| 暗色首屏 | 亮色首屏 |
|---|---|
| ![暗色首屏](docs/screenshots/preview-dark-hero.png) | ![亮色首屏](docs/screenshots/preview-light-hero.png) |

**精选项目**（8 张卡片，含两个新项目的真实界面截图）：

![精选项目](docs/screenshots/preview-projects.jpg)

**全部项目清单**（终端表格，17 行）：

![全部项目清单](docs/screenshots/preview-repos.png)

## 内容结构

| 区块 | 内容 |
|---|---|
| Hero | 打字机终端窗（whoami / mission / 长跑与山野）+ 4 项数据统计（数字滚动） |
| 01 关于我 | 开发者画像卡（终端风格 profile）+ 长跑式产品观 |
| 02 精选项目 | 8 个精选项目卡片网格（新增：录音转写工作台、桌面世界，真实截图） |
| 03 方法论 | 3 个 Claude Skills 卡片 |
| 04 技术栈 | 6 组技术标签（终端 `ls` 样式） |
| 05 全部项目 | 17 个开源仓库清单（终端表格） |
| 06 联系 | `ping rocky` 终端窗 + GitHub CTA + 页脚 |

## 主题

工程控制台风格（等宽字体、终端窗口卡、网格底纹），支持 **亮色 / 暗色切换**：

- 导航右侧 `◐` 按钮切换，`localStorage` 记忆（key: `rocky-theme`）
- 首次访问跟随系统 `prefers-color-scheme`，默认暗色
- CSS 自定义属性双令牌组，切换无闪烁（`<head>` 内联首帧脚本）

## 技术点

- 原生 CSS + IntersectionObserver + 自托管 three.js r128（仅 Hero 3D 地形使用，加载失败/WebGL 不可用自动降级为手写 Canvas 2D 线框地形），无任何构建步骤
- 动效：Hero 真 3D 山野地形（GPU 顶点位移 + 雾化景深 + 萤火虫粒子 + 相机视差 + 光标隆起）、全站鼠标跟随光晕、Hero 打字机循环、顶部滚动进度条、数字滚动、翻转入场、卡片悬停 3D 倾斜、导航 scrollspy
- 响应式适配桌面 / 平板 / 手机，尊重 `prefers-reduced-motion`（减少动效时打字机直接整段呈现）

## 本地预览

双击 `index.html` 即可，或：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## License

MIT
