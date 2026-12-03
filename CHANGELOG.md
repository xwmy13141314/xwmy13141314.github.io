# CHANGELOG

## 2026-12-03 · 联系方式：页面底部增加邮箱

- 用户主动提供 xwmy1314@gmail.com 要求放上页面（此前的"不放邮箱"是默认保守做法，非硬性红线，用户明确要求即放开）
- 两处：联系终端 GitHub 按钮下加 `$ mail rocky → xwmy1314@gmail.com`（mailto 链接，绿色虚线下划线）；页脚 foot-links 增加 `xwmy1314@gmail.com` 地址链接；联系区文案补"或直接发邮件聊聊"

## 2026-12-03 · 修复：悬停扫线被当成"整页黑带刷新"

- **问题**：用户反馈页面不停有黑色横带从上到下刷，像屏幕刷新故障。根因是终端卡 CRT 扫线 `:hover` + `animation: sweep 1.15s linear infinite`——鼠标停在卡片区不动、滚轮滚动时，卡片从光标下滑过会反复触发 hover，扫线无限循环；亮色主题下淡绿半透明带叠在明亮项目图上呈深色，观感即"黑带"
- **修复**：整块移除 `.term::after` / `.term:hover::after` / `@keyframes sweep`（index.html），其余动效（打字机/开机日志/逐行打印/ping/数字滚动）不受影响
- 设计教训：**页面级滚动场景下不要给大块卡片挂无限循环的 hover 动效**——长页面滚动必然造成"光标下的卡片轮播式触发"
- 附注：用户截图中卡片图上的"大脑图标"浮窗是浏览器 AI 扩展注入的，非站点内容（无头渲染同卡片无此元素）

## 2026-12-03 · README 增加预览截图

- 新增 `docs/screenshots/`：preview-dark-hero.png / preview-light-hero.png（1280×889）、preview-projects.jpg（1280×2059，8 卡全览，照片多故转 JPEG q88 控制体积）、preview-repos.png（1280×923，17 行清单），README 顶部「预览截图」区块内嵌
- 截图管线（无头 Edge + 内置 Python Pillow，全程可复现）：
  - Edge 无头截图需 danger-full-access + `--disable-crashpad`（沙箱内 crashpad 无法启动）；`--force-prefers-reduced-motion` 让动效静态呈现终态
  - 制图副本 `_shot_dark/_light.html`（临时、不入库）：锁定主题（改 getItem 返回值）、countUp 直接写终态（无头虚拟时钟使 rAF 时间戳早于 performance.now，会产生负数中间帧 "-9"）、注入 `?goto=` 锚点与 `__offsets`（--dump-dom 读出各区块真实 offsetTop，实测 projects=1238 / skills=3554 / repos=4511 / contact=5549）
  - 教训：副本必须放在仓库目录内（assets 相对路径才通）；超高窗口 1440×8000 整页一次渲染后按 offsetTop 裁切，比 scrollTo 滚动定位可靠（虚拟时钟下滚动落点会漂）

## 2026-12-03 · 控制台风格改版 + 内容更新（已上线，commit fe6a9dd）

### 上线记录
- 用户确认后推送：fe53474 → **fe6a9dd**（5 文件，+829/-821），`git push` 需 `-c http.sslBackend=openssl -c http.version=HTTP/1.1`（沙箱内 schannel 连接被重置、openssl 首次超时，HTTP/1.1 后成功）
- 线上验证：https://xwmy13141314.github.io/ 返回新版（themeBtn / jsprint 标记在、旧渐变变量已消失）
- 二轮调整（用户预览反馈）：数字滚动放慢（900→1900ms + 逐个错开 200ms）；Hero 打字机重做为逐字符输出；打字机移除 prefers-reduced-motion 降级（用户系统关闭动画导致永远看不到打字过程）

### 改了什么
- 二轮补充（用户要求增加动态效果，2026-12-03）：
  - 关于我画像卡「开机日志」：进入视口后 `profile` 各行逐条亮起（160ms 起步、每行 +230ms）
  - 「全部项目」清单逐行打印（每行 +55ms，像 `ls` 输出刷屏）
  - 联系区 `ping rocky` 实时滚动：icmp_seq 递增、ttl/time 抖动，1.2s/包，离开视口自动暂停（IntersectionObserver 门控）
  - 导航品牌位闪烁光标；终端卡 hover CRT 扫线（绿色渐变带循环下扫）
  - 无障碍：以上全部尊重 `prefers-reduced-motion`（直接静态呈现）；`.jsboot/.jsprint` 隐藏态由 JS 注入，JS 失效不影响内容显示；`#pingLog` 固定 min-height 防跳版
  - 验证：静态自检 PASS + `node --check` 内联 JS 语法 OK
  - 数字滚动调慢（用户反馈「跳动太快没看到就跳完」）：时长 900ms → 1900ms，进入视口后 350ms 起跳、四个数字依次错开 200ms
  - Hero 打字机重做（用户反馈终端「像静态的」）：提示符与输出全部逐字符打出（提示符 65ms/字符、输出 26ms/字符），输出按片段渐进渲染（保留琥珀/绿色高亮），行间 720ms、整段循环停 6500ms
  - 打字机移除 `prefers-reduced-motion` 降级（用户系统开了「减少动态效果」导致永远静态直出、看不到打字）；其余动效（开机日志/逐行打印/ping/扫线）保留该降级；数字滚动本来就不降级
- `index.html` 全量重写（794 行，41KB）：
  - 风格：样张 A「工程控制台」——等宽字体、终端窗口卡（●●● 标题栏）、网格底纹、`$` 提示符/`//` 注释装饰。
  - 新增亮色/暗色主题切换：导航 `◐` 按钮，`localStorage('rocky-theme')` 记忆，首访跟随系统 `prefers-color-scheme`，默认暗色，`<head>` 内联脚本防首帧闪烁；CSS 自定义属性双令牌组。
  - Hero 改为打字机终端（4 行循环，`prefers-reduced-motion` 时整段直出），新增 4 项数据统计。
- 内容更新：
  - 新增精选项目 2 个：**录音转写工作台**（recording-transcript-workbench，真实截图 `assets/recording-workbench.png`，来自其 docs/screenshot.png）、**桌面世界**（deskworlds-windows，封面 `assets/deskworlds.jpg`，由其 docs/images/worlds/koiscape.png 压缩为 1280×800 JPEG q82）。
  - 精选扩为 8 个（原 6 个保留：跨域迁移脑暴★10、墨签 InkPad、VoC、水镜进化、职迹、AI 试衣实验室）。
  - 统计区更新：16+ 开源仓库 / 10 年跑者 ≈1 万 km / **深圳十峰 10/10 全部登顶**（用户 2026-12-02 明确放开此条位置红线）/ 3 期训练营连读。
  - 「全部项目」清单扩为 17 个仓库（新增 recording-transcript-workbench、deskworlds-windows、Personal-Work-Blackbox、cross-domain-brainstorm、inkpad、six-hats-deep-review、voc-platform、ai-tryon-lab、watermirror-desktop、superpowers-enhanced）。
  - 关于我引言补充山野/十峰一句；删除原版「跨境电商」字样（更稳妥）。
- `README.md` 同步新结构、主题机制、技术点。
- 新增图片资产：`assets/recording-workbench.png` (84KB)、`assets/deskworlds.jpg` (63KB)。

### 为什么
- 用户 2026-12-02 拍板：从 3 张风格样张中选样张 A（科技感最强），并要求亮/暗双主题切换。
- 11 月两个新项目（录音转写工作台、桌面世界）未收录，需补充最新内容。

### 遇到的问题与解法
- 本沙箱内 curl(schannel)/Invoke-WebRequest 出网全挂：git 需 `-c http.sslBackend=openssl`，HTTP 下载用内置 Python（自带 OpenSSL）经 raw.githubusercontent.com 完成。
- 子进程写工作区被沙箱拦截：图片资产用一次 danger-full-access 授权的 Python（Pillow 压缩）写入；$env:TEMP 每次调用会话目录不同，脚本路径用绝对路径传递。
- deskworlds 仓库 depth-1 完整克隆失败（invalid index-pack output），改为逐文件 raw 下载所需场景图。

### 下一步
- 用户本地预览新站 → 确认后 `git add -A && git commit && git push` 上线（push 需在工作区写 .git，同样要走授权）。
