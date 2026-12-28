# 《仕途人生》官方网站（静态站）

目标地址：**https://shiturensheng.github.io**
部署方式：GitHub Pages（免费托管，用户站）。

## 站内结构

```
website/
├── index.html          首页（全部内容都在这一个文件里，样式内联，无外部依赖）
├── README.md           本文件：部署说明与维护方法
└── assets/
    ├── icon.webp       游戏图标（用户选定的 3 号图标，带金色书法标题“仕途人生”，已做轻微清晰化/提亮，未换设计）
    ├── icon.png        APK 启动器图标源文件（游戏真实素材）
    ├── bg-main.webp    主背景纹理（游戏真实素材）
    ├── bg-map.webp     地图背景图（游戏真实素材）
    ├── splash.webp     启动画面（游戏真实素材）
    ├── shot-menu.png   实机截图：主菜单 v1.0.0-beta.1
    ├── shot-home.png   实机截图：政务主页（行动力/晋升进度/9 大属性）
    ├── shot-apply.png  实机截图：报考选择
    └── shot-create.png 实机截图：创角（出身背景选择）
```

全部链接均为相对路径，不依赖任何域名，在本地直接打开或任意静态托管上都能正常显示。

## 页面内容（均已按要求核实）

- **游戏介绍**：玩法循环、11 级官职晋升、9 大属性、事件系统、地图、存档、小游戏、银行/人脉/常委会、创角——全部按源码审计报告（`~/workspace/goals/goal-6/hidden_files/审计报告-2026-12-28.md`）与 v1.0.0-beta.1 试玩截图里的真实内容写，没有编造的功能。
- **实机截图**：4 张试玩截图 + 启动画面，均为真实游戏画面；地图界面留了诚实占位“实机截图待 v1 发布后补上”，没有放假图。
- **公告**：当前只有一条真实公告（2026-12-28：v1.0.0-beta.1 测试版正在打包，首版即将发布）。
- **为什么要做《仕途人生》**：只写了已核实的事实（17 岁创作者冷偌宸、只有手机和云主机、从 1.48MB 单文件 HTML 开始、目标是完整可玩的游戏 + APK + 官网）；“创作者的话”是简短草稿，页面上已标注“草稿 · 待用户改写”，未编造感人故事。
- **下载**：首版 APK 还在打包，页面如实显示“打包中”，没有假下载链接。
- **登录与云端存档**：只留了入口和说明（账号系统随新站重建，部署后接通），按钮为禁用状态，没有假装可用。
- **风格**：暗色红金，与游戏一致；已做手机适配（单列布局、图片自适应、无横向溢出）。

## 部署到 GitHub Pages（待用户选定地址后进行）

目标是用户站 `https://shiturensheng.github.io`。前提：**GitHub 用户名（或组织名）必须是 `shiturensheng`**，仓库名也叫 `shiturensheng.github.io`。按核查，该用户名目前还没有人用，需要先注册下来（新建个人账号或组织，名额先到先得，越早注册越稳）。

步骤：

1. **注册 GitHub 账号或组织，名字就叫 `shiturensheng`**（个人账号或 Organization 都可以；组织更适合以后多人协作）。
2. **新建公开仓库，仓库名 `shiturensheng.github.io`**（必须与用户名完全一致，一字不差）。
3. **把 `website/` 里的全部内容推到该仓库的默认分支根目录**（index.html、README.md、assets/ 都放在根目录，不要再套一层 website 文件夹）。可用网页上传或 git：
   ```bash
   git clone https://github.com/shiturensheng/shiturensheng.github.io.git
   cp -r website/* shiturensheng.github.io/
   cd shiturensheng.github.io
   git add . && git commit -m "仕途人生官网 v1" && git push
   ```
4. **开 Pages**：仓库 Settings → Pages → Build and deployment → Source 选 **Deploy from a branch**，Branch 选默认分支（main），文件夹选 **/ (root)**，保存。
5. **等待生效**：一般几分钟，打开 https://shiturensheng.github.io 就能看到官网。以后每次改站，往仓库推新内容即可，Pages 会自动重新部署。
6. **不需要 CNAME 文件**：用户站默认地址就是 `https://shiturensheng.github.io`，不用配自定义域名。

注意：

- 如果 `shiturensheng` 这个用户名已被别人注册，`https://shiturensheng.github.io` 这个地址就领不到了，只能改用项目站地址 `https://<用户名>.github.io/shiturensheng`（地址里仍有 shiturensheng，但不是用户要的那个）。所以第一步注册用户名要尽快。
- 旧的官网空间（Muse 搭建的 artifact）已按用户要求删除，不再使用。
- 本站不收集任何信息，没有统计、没有外链、没有第三方脚本。

## 日常维护（发版时要改的地方）

- **APK 上架**：`~/workspace/goals/goal-6/files/` 里出现 APK 和 version.json 后，把 `#download` 区的“打包中”按钮换成真实下载链接，并把版本号、文件大小写上去；同时在 `#notice` 的公告列表最前面加一条新公告。
- **加公告**：在 `index.html` 里找到 `<ul class="notice-list">`，在最前面复制一 `<li>`，改日期、标题、正文即可（新公告放最前面）。
- **换实机截图**：新截图放进 `assets/`，在 `#shots` 的 `.shots` 网格里加一个 `<figure>`；地图界面截图出来后，把那个“实机截图待 v1 发布后补上”的占位块换成真实截图。
- **“创作者的话”改写**：用户写好正式版本后，替换 `#why` 里 `.draft` 区块的内容，并去掉“草稿 · 待用户改写”的标注。
- **登录/云端存档接通后**：把 `#account` 里的两个禁用按钮换成真实入口，并更新说明文字。
- **本地预览**：在 `website/` 目录下运行 `python3 -m http.server 8000`，浏览器打开 `http://localhost:8000` 即可查看。
