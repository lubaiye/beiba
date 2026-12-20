# 背吧 · 钢结构设计原理记忆闯关

把《钢结构设计原理练习题库（选择题+填空题）》做成一个能长期刷的记忆闯关小应用：答对累计、答错重排、按掌握度归档，附带背诵分析、每日签到和主题换肤。

**在线打开：** https://lubaiye.github.io/beiba/

单文件实现，`index.html` 双击就能跑，不依赖后端、不联网、进度存在浏览器本地（localStorage）。

## 下载

| 平台 | 文件 | 说明 |
| --- | --- | --- |
| Windows（v3.1） | [`beiba-win64-v3.1.exe`](https://github.com/lubaiye/beiba/releases/latest) | 原生桌面程序，免安装、启动即全屏、左下角退出；exe 未签名，首次运行若被 SmartScreen 拦，点「更多信息 → 仍要运行」 |
| 安卓（v2.5） | [`beiba-v2.5.apk`](https://github.com/lubaiye/beiba/releases/latest) | 竖屏 WebView 壳，同签名覆盖安装不丢进度 |
| 网页版 | https://lubaiye.github.io/beiba/ | 不用安装，浏览器直接开 |

历史版本、更新说明和校验值都在 [Releases](https://github.com/lubaiye/beiba/releases) 里。

## 功能

- **92 道内置题**：第1章 6 / 第2章 35 / 第3章 29 / 第4章 22
- **闯关逻辑**：答对自动跳下一题；答错停在本题显示正确答案，点「下一题 →」继续。答对的题隔 7–10 题再出现，答错隔 3 题回来；每题累计答对 N 次即归档（N 在设置里可调，1–10，默认 5）
- **背诵分析**：通关进度环、掌握度分布、章节进度条、还没拿下的题、错得最多的题、全题库热力图，任意格子可点击直接跳到那道题
- **签到**：连续 / 累计 / 本月签到、月度日历、每日目标进度
- **设置**：切换题库、通关次数、每日目标、12 套主题（主色 + 页面底色一起换）、自定义主色、背景图 + 透明度、账号同步码、安装包入口
- **题库管理**：导入 docx / txt 生成新题库、改名、设为默认进入
- **电脑版 exe（v3.1）**：Windows 原生桌面程序（C# WinForms 自绘，不是套网页），启动即全屏、左下角有退出按钮，含背吧 / 分析 / 签到 / 设置四栏；单文件 `beiba-win64-v3.1.exe`，免安装、无角标，数据存 `%LOCALAPPDATA%\BeiBa\desktop.json`
- **电脑端网页**：宽屏（≥1000px）自动切成左侧竖向导航、内容放宽，分析页和签到页双列排布，鼠标悬停有反馈
- **导出**：分析页可一键导出「错题本」和「背诵统计」为 txt（题干、选项、正确答案、错次、章节正确率），手机和电脑都支持
- **进度互通**：三端用同一套 `BA1:` 同步码。电脑版设置里能「导出进度 / 导入进度」存成 txt，和网页版 / 手机版的同步码互相粘贴就能搬数据
- **检查更新**：电脑版设置页有「检查更新」，比对 GitHub 最新 Release 的版本号
- **意见与反馈**：写建议 → 一键复制 / 发邮件到 2497407644@qq.com / 去 GitHub 提 Issue
- **其它**：头像昵称、首次引导（可跳过）、收藏本、整体复习、手势翻题

## 目录

```
index.html       # 全部功能，单文件（HTML + CSS + JS 内联）
beiba-v2.5.apk   # 安卓安装包（WebView 壳，同签名覆盖安装不丢进度）
beiba-win64-v3.1.exe  # 电脑版原生桌面程序 v3.1（全屏、左下角退出、导出/导入进度、检查更新）
README.md
```

## 安卓安装包

`beiba-v2.5.apk`：包名 `com.lubaiye.gjg`，versionCode 16 / versionName 2.5，竖屏，WebView 加载内置页面，支持相册选图与 docx/txt 导入。覆盖安装同签名版本不会清掉本地进度。

## 数据存储

全部数据留在本机 `localStorage`，键名以 `gjg_` 开头：

`gjg_bank_v1` / `gjg_banks_v1` / `gjg_state_v1:<题库id>` / `gjg_theme_v1` / `gjg_bg_v1` / `gjg_target_v1` / `gjg_daily_v1` / `gjg_user_v1` / `gjg_hello_v1` / `gjg_tour_v1` / `gjg_entry_v1` / `gjg_checkin_v1`

换手机用设置里的「同步码」搬数据（`BA1:` 裸 base64，`BA1d:` deflate-raw）。

## 题库格式

导入的 txt 每道题四行：题干、A、B、C、D，最后一行为答案字母并在后面接空行分隔。docx 走同一套文本解析。
