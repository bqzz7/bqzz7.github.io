# bqzz7.github.io

白琦的个人门户站：纯静态、零依赖、零构建。手写 HTML + 一份共享 CSS + 一份共享 JS，直接由 GitHub Pages 托管。

线上地址：<https://bqzz7.github.io>

现有 6 个栏目：01 首页 / 02 鉴赏 / 03 关于 / 04 友链 / 05 工具箱 / 07 Ghost。
（原 03 笔记栏目已整体下线，编号保留空位，不再补号。）

## 目录结构

```
.
├── index.html              01 首页
├── works.html              02 鉴赏（分类筛选 + 灯箱）
├── about.html              03 关于 + 时间线
├── links.html              04 友链
├── lab.html                05 工具箱（时间戳 / 文本统计 / JSON）
├── roster.html             07 Ghost「一群幽灵」（档案卡 + 封存卡 + 大图查看）
├── 404.html                自定义 404
├── assets/
│   ├── css/style.css       全站样式（18 段，含深色主题与 07 Ghost 专段）
│   ├── js/main.js          全站脚本（主题 / 灯箱 / 搜索 / 工具箱等独立模块）
│   ├── fonts/              自托管字体子集（含 README 与指纹文件）
│   └── img/
│       ├── favicon-*.png  icon-*.png  apple-touch-icon.png
│       ├── *.jpg           鉴赏页作品图
│       └── ghost/          07 Ghost 的角色肖像（见下节命名规则）
├── data/search.json        站内搜索索引
├── legacy/index-v1.html    旧版单页备份（不改动）
├── subdirectory/           零散文件（2077 音频与封面、单页实验）
├── tools/build-fonts.py    字体子集裁剪脚本（配合 assets/fonts）
├── _preview/               本地预览用页面，不入库（见 .gitignore）
├── .nojekyll               关闭 Jekyll，按原样发布
├── robots.txt  sitemap.xml
```

## 07 Ghost（一群幽灵）

这一页是「角色档案卡」的展示面：可滚动的卡片墙，九张可见卡 + 第十张封存卡，页尾仍是站内统一的小尾巴。

**卡片结构**（`roster.html` 里每个 `<article class="gh-card">`）：

| 元素 | 作用 |
|---|---|
| `.gh-card__hd` | 左上罗马数字编号（`.gh-no`）+ 右上档案号（`.gh-code`，如 `GH-007`） |
| `.gh-card__art` | 肖像位：有图放 `<img>`；没有就留 `<span class="gh-none">No Portrait</span>` |
| `.gh-card__name` | 角色名 |
| `.gh-card__note` | 一句话描述 |
| `.gh-card__ft` | 状态（已迷失 / 待续 / 在档 / 已查阅） |

`data-status` 控制视觉：`lost`（整卡压暗）、`pending`（卡名与肖像位压淡）、`filed`（正常）、`read`（解锁后）。

**加一张照片**：把文件放进 `assets/img/ghost/`，命名 `编号-名字-肖像.jpg`（多张加 `-02`、`-03` 后缀），然后在对应卡片的 `.gh-card__art` 上补一个 `data-shots`，逗号分隔：

```html
<div class="gh-card__art"
     data-shots="./assets/img/ghost/09-白玖-肖像-02.jpg,./assets/img/ghost/09-白玖-肖像-03.jpg">
  <img src="./assets/img/ghost/09-白玖-肖像.jpg" alt="白玖 肖像" width="1200" height="1200" loading="lazy">
</div>
```

- **一张图**：点开就是单张大图，没有叠层、没有翻页器。
- **多张图**：点开摊成一摞错开的卡片，点图 / `‹ ›` 按钮 / 键盘左右键翻页，计数显示 `1 / 3`。
- 图片建议短边 1000px、JPEG 质量 88（本仓库现在的四张分别 104–202KB），别直接塞原图。

**改口令**：第十张卡是前端校验，口令当前为 `2077`。改法是在 `roster.html` 底部脚本里替换 `PASS_HASH` 为**新口令的 SHA-256 十六进制**：

```bash
# macOS / Linux
printf '%s' '新口令' | shasum -a 256
```
```powershell
# Windows PowerShell
$s='新口令'; $b=[Text.Encoding]::UTF8.GetBytes($s); (Get-FileHash -InputStream (New-Object IO.MemoryStream(,$b)) -Algorithm SHA256).Hash.ToLower()
```

注意这是「挡随手一看」的门槛，不是真密码：源码公开，哈希也在源码里。口令输对后原地把封存卡换成一张新卡片，不跳转、不刷新。

**页头统计**：`roster.html` 里 `.gh-stat` 三格（已迷失 / 待续 / 在档），数字手工维护，改卡片状态时顺手同步。

**样式位置**：`assets/css/style.css` 第 17 段是卡片与封存卡（含 `archive` 暗房配色，另有 `darkroom` / `plaque` / `atlas` 三套备用皮肤可切），第 18 段是点开后的透明玻璃层与叠卡。

## 本地预览

在本目录打开终端，任选一种：

```bash
python -m http.server 5173
# 或
npx serve .
```

然后访问 <http://localhost:5173>。不要直接双击 HTML：`file://` 下站内搜索读不到 `data/search.json`（其它功能正常）。

## 修改内容

| 想改什么 | 改哪里 |
|---|---|
| 姓名 / 一句话简介 | `index.html` 的 `.hero` 区块 |
| 联系邮箱 | 每个页面 rail 底部与 `.contact`，以及 `assets/js/main.js` 的 `data-copy` 属性值所在处（搜索 `969379064`） |
| 社交链接 | `index.html` / `about.html` 的 `.links`，`links.html` 的 `.linkcard`（B 站：`space.bilibili.com/46888718`） |
| 主色 / 字体 | `assets/css/style.css` 顶部 `:root` 的 `--accent`、`--sans`、`--mono` |
| 深色配色 | 同文件 `:root[data-theme="dark"]` |
| 作品图 | 把 `<span class="card__media ph ...">` 换成 `<img src="./assets/img/xxx.jpg" alt="…" loading="lazy">`，外层比例已锁好 |
| 工具箱 | `lab.html` 加一个 `.tool` 卡片，逻辑写进 `assets/js/main.js` 第 10 段 |
| Ghost 角色卡 / 肖像 / 口令 | `roster.html`（详见上面「07 Ghost」一节） |
| 站内搜索条目 | `data/search.json`（新增页面或段落时同步补一条） |

## 发布

```bash
git add -A
git commit -m "update: 说明这次改了什么"
git push origin main
```

GitHub Pages 会在一分钟内自动更新。仓库 Settings → Pages 应为：Source = `Deploy from a branch`，Branch = `main`，目录 = `/ (root)`。

推送后想确认真的生效，可以带时间戳抓一次（避开 CDN 缓存）：

```powershell
Invoke-WebRequest "https://bqzz7.github.io/roster.html?t=$([int](Get-Date -UFormat %s))" | Select-Object StatusCode
```

改了 `style.css` 或 `main.js` 时，记得把引用处的 `?v=` 版本号加一（例如 `style.css?v=15`），否则浏览器可能继续用旧的缓存副本。

## 约定

- 不引入框架、不引 CDN、不加第三方追踪；需要外部服务（评论、统计）时先确认。
- 每个页面共享 `assets/css/style.css` 与 `assets/js/main.js`，改一处全站生效。
- 新增功能小步提交，出问题直接回滚单个提交。
- 旧版单页保留在 `legacy/index-v1.html`。
- 网站现阶段以「搭建完成、保持现状」为准：改内容前先确认需求，不随手改文案与配色。
- 角色资料（白玖等）在独立的人设仓库里维护，与本站不做交叉引用。
