# TaikoNavigation

太鼓达人的导航页。纯静态站点，没有构建步骤：把目录丢给任意静态服务器（或 GitHub Pages）就能跑。

## 目录结构

```
index.html            导航页（结构、样式、脚本都在里面）
editor.html           在线编辑器：改 data.json 并提交到 GitHub
data.json             所有页面数据；pages 数组，每个 page = { name, header, rows }
img/
  Panel.png           面板外框（九宫格拉伸）
  Panel_Side.png      面板左右装饰条（精灵图，6 帧）
  MiniPlate.png       网站挂牌（精灵图，6 帧，对应 6 种底板样式）
  Plate_Arrow.png     翻页箭头（单张左箭头，右箭头靠镜像）
  GaugeCondition_Bar.png  预览卡片的卡框
  title.png           卡片顶部的备注条
  background.webp     背景图（宽屏用）
  background.jpg      背景图（窄屏用，竖版）
  icon/               每个网站的小图标（显示在挂牌的圆里）
  intro/              每个网站的预览图，见下
font/
  FZCuYuan-GBK.woff2  方正粗圆_GBK（转成 WOFF2，供没装这字体的机器兜底）
tools/
  compress-intro.py   批量压缩 img/intro 下的预览图
  compress-icons.py   批量压缩 img/icon 下的图标
```

## 加一个网站

数据都在 `data.json` 里，结构是：

```json
{
  "version": 1,
  "pages": [
    {
      "name": "主页",
      "header": ["name", "url", "desc", "icon", "style"],
      "rows": [
        ["网站名", "https://...", "简介", "图标.png", 1]
      ]
    }
  ]
}
```

- `pages` 里的每一项就是一个页面顶部的标签，`name` 是标签文字；
- `header` 声明每一列的含义，脚本按表头认列（不依赖列的位置）：`name` 网站名、
  `url` 网址、`desc` 简介、`icon` 图标文件名、`style` 底板样式 1~6、`alias` 别称（分支页用）；
- `rows` 是数据行，列顺序和 `header` 对齐；分支页只要 `["name", "style"]` 两列
  （行标题行的 `style` 写 `linetitle`），网站信息按 `name` 从主页补全；
- 网站名 **必须与 `img/intro/` 下的文件夹名完全一致**。

推荐直接在 `editor.html` 里加/改，不用手改 JSON。

## 分支页的别称（alias）

分支页（如 `自制谱专区`、`家用鼓选购`）可以在 `header` 里加一列 `alias`
（也认 `别名` / `别称` / `显示名`，按表头识别）：

- 填了别称，这一页的牌匾和名字栏就显示别称，点开"网页速览"的标题也用别称；
- 对应哪个网站、网址 / 简介 / 图标 / 底板样式，仍然按 `name` 去完整页（主页）里取；
- 留空就照旧显示原来的 `name`；主页和其它页面互不影响。

在编辑器里点牌匾打开编辑窗，填「别称（只在本页显示，留空用名称）」即可；
这个页面如果原本没有 `alias` 列，保存时会自动补上一列。

## 加预览图

在 `img/intro/<网站名>/` 下放 `1.png`、`2.png`、`3.png`（16:9 截图，最多三张），
再放一份可选的 `desc.txt`：

- 第 1 行是第 1 张图的备注，第 2 行配第 2 张，依此类推
- **有备注**的卡片：套 `GaugeCondition_Bar.png` 卡框，顶部用 `title.png` 写备注
- **没有备注**的卡片：不套卡框，图片直接铺满并描一圈 `rgb(148,128,95)`
- 备注文件可以没有；一张图都没有的网站，弹窗里「网页速览」照样显示，只是空的

## 压缩素材

原始截图很大（一张 16:9 截图两三 MB，图标甚至有 2547×2547 的），务必先压缩再提交：

```bash
python tools/compress-intro.py     # 预览图 -> 宽 1280 的 WebP
python tools/compress-icons.py     # 图标   -> 最长边 256 的 WebP
```

两个脚本都是**增量且幂等**的：已经压过的会跳过，只处理新丢进来的文件，
压缩完默认删掉原图（想保留加 `--keep`，只想看效果加 `--dry-run`）。
页面取值时会先试 `.webp`，失败再回落到原始文件名，所以压过的和没压过的都能显示。

## 本地预览

**不要双击 `index.html` 用 `file://` 打开**——脚本要用 `fetch` 读 `data.json`，
`file://` 下会被 CORS 拦掉。起一个静态服务器：

```bash
python -m http.server 8000
# 或 VS Code 的 Live Server
```

然后访问 <http://127.0.0.1:8000/>。

## 上传到 GitHub Pages 的注意事项

- Pages 跑在 Linux 上，**路径区分大小写**。`img/intro/` 下的文件夹名必须和
  `data.json` 里 `name` 列的名字逐字符一致（包括全角/半角、空格）。
- 仓库里只应包含 `index.html`、`data.json`、`img/`、`font/`、`tools/`
  和本说明；`.gitignore` 已挡掉本地调试产物。
- 全部资源都是相对路径，放在仓库根目录即可，无需额外配置。

## 在线编辑 data.json（editor.html）

在浏览器里直接维护 `data.json`，不用装 Excel：

- 打开站点地址下的 `editor.html`（GitHub Pages 一般是
  `https://<用户名>.github.io/TaikoNavigation/editor.html`），或本地起服务器后访问
  `http://127.0.0.1:8000/editor.html`。
- 打开后要先输入**编辑密码**才能进入；同一标签页内解锁状态保留，点右上角「锁定」可立即退回锁屏。
  密码写在这个静态页面的脚本里（`editor.html` 里的 `EDIT_PASSWORD` 常量，要改密码就改它），
  只能挡住随手打开 `editor.html` 的人，不是真正的权限控制；
  真正防止别人改数据靠的是下面的 GitHub Token（只在编辑者自己的浏览器里）。
- 第一次点右上角「设置 / Token」，填一个 GitHub **fine-grained token**：
  - Repository access 选 `Only select repositories` → `DoveonZ/TaikoNavigation`；
  - Permissions → Repository permissions → `Contents: Read and write`。
  - 勾「在本浏览器记住 Token」会存到 `localStorage`（不勾只存在当前标签页）；
    共用的电脑用完建议点「清除 Token」。
- 编辑界面是**所见即所得**的：它运行时从 `index.html` 里取出站点现有的 `<style>`，按和主页完全相同的结构
  渲染标题条、金底名字栏和牌匾网格（含移动端缩放、空位暗置底板、图标和底板样式），改动实时反映在预览里。
  所以 `editor.html` 和 `index.html` 要放在同一目录（`fetch('index.html')` 取样式）。
- **拖拽排序**：鼠标直接按住牌匾拖到目标位置（悬停时牌匾右上角有 `⠿` 把手；触摸屏要抓这个把手）。
  拖到另一块牌匾左/右半边 = 插到它前/后；拖到行标题上 = 插到该分组开头；拖到底部 = 移到末尾。
  拖动**行标题条**会把整个分组（标题 + 下面的链接）一起移动。
- **点牌匾、名字或标题**会弹出编辑窗：改名称/网址/简介/图标/底板样式；「+ 新增链接」和「+ 新增行标题」
  也会直接打开编辑窗。简略页（如自制谱专区）只填名字，名字可从主页记录里选；也可以「+ 新建简略页」加新页面标签。
- **网站编辑窗也是所见即所得的**：点牌匾打开的弹窗直接复用主页「网页速览」的 `.site-modal` 结构和样式 ——
  左边是挂牌（带图标和底板样式），右边是标题、简介、打开网站，以及和主页一样的预览图卡位
  （有备注的套卡框+备注条，没备注的直接铺图）。改名称/别称/简介/底板样式/图标会立刻反映在弹窗里。
- **编辑预览图**：弹窗下方的「预览图」区可以逐张上传/替换/删除第 1~3 张图
  （在浏览器里压成宽 800 的 WebP，和 `tools/compress-intro.py` 一致），也可以改备注
  （每行一条依次对应第 1/2/3 张图，空行忽略，与主页规则一致）；上方卡位实时按最新图片和备注渲染，
  点预览图还能放大。文件保存在 `img/intro/<名称>/`（`1.webp`、`2.webp`、`3.webp`、`desc.txt`），
  和 `data.json` 一样在点「保存到 GitHub」时一起提交/覆盖/删除。
  注意预览图文件夹按条目的「名称」（`name`，不是别称）对应；改名后要把预览图放到新名字的文件夹才会显示，
  弹窗里也会提示。列表读不到 GitHub API 时会退回到直接探测站点上的预览图。
- 图标编辑时**直接显示缩略图**：点「上传图标」选本地图片，会自动压成最长边 256px 的
  `.webp`（与 `tools/compress-icons.py` 同规格），保存时和 `data.json` 一起提交到
  `img/icon/<底名>.webp`，`data.json` 的 `icon` 字段照旧写原文件名（页面会先试 `.webp`）；
  点「选用已有」可以从仓库 `img/icon/` 里的现有图标中挑选。待上传的图标数会显示在
  顶部状态栏，**点「保存到 GitHub」时才会真正上传**。
- 底板样式 1~6 在编辑器里分别显示为：**资讯、查分、资源、工具、bot、店铺**。
- 点「保存到 GitHub」会通过 GitHub Contents API 把新的 `data.json` 提交到当前分支
  （默认 `main`），GitHub Pages 一般几十秒后自动更新。保存前会校验空名字/空网址/
  样式 1~6，并提醒主页重名、图标文件不存在、`img/intro/` 下缺同名文件夹、
  简略页名字在主页找不到等问题。
- 也可以「导出 data.json」下载修改结果自己上传。`data.json` 是纯文本 JSON，保存时
  直接写回、GitHub 上能看出每行改动；不再经过 Excel/SheetJS，不会丢格式。

## 调试

- 点开任意挂牌会弹出「网页速览」；← → 翻页（单页内循环）、Esc 或点空白处退出、
  点预览图放大、手机上左右滑动翻页。
- `Ctrl + Shift + P`（或网址后加 `?icondebug=1`）打开图标微调面板，
  里面还有弹窗翻页动画的速度倍率，会记在 `localStorage`。

## 日常同步到 GitHub

`D:\Downloads\TaikoNavigation` 就是一个普通的 git 工作区，推上去的流程很短：

```bash
cd D:\Downloads\TaikoNavigation
python tools/compress-intro.py     # 有新素材就先压一遍
python tools/compress-icons.py
git add -A                         # 新增、修改、删除一次算清，不用手工删旧文件
git commit -m "更新素材"
git push
```

`git add -A` 会把"本地已经不存在、但仓库里还有"的文件自动标记为删除，
所以压缩脚本删掉的那些旧 png 不需要你手动去 GitHub 上一个个删。

### 两个环境相关的坑

- **代理**：本机的系统代理在 `127.0.0.1:7000`。PowerShell / 浏览器会自动走它，
  但 **git 不读系统的代理设置**，直连 `github.com:443` 会超时。
  这个仓库的 `.git/config` 里已经写好了 `http.proxy`，所以在这里 `git push` 正常。
  哪天不用代理了，执行 `git config --local --unset http.proxy` 去掉即可。
- **目录属主**：这个目录的属主 SID 与当前登录用户不同，git 会报
  `detected dubious ownership`。已经加过例外
  （`git config --global --add safe.directory D:/Downloads/TaikoNavigation`），
  换机器后如果又报，照提示再加一次就行。
