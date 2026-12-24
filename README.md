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
- **网站编辑弹窗是就地编辑的**：点牌匾打开的就是主页「网页速览」本身（复用 `.site-modal` 结构和样式），
  没有一堆输入框 —— 想改什么就点哪里：
  - 点标题直接改文字（完整页改的是站点 `name`；分支页改的是只在本页显示的别称 `alias`；
    分支页的标题下面还有一行「关联站点：xxx ✎」，点它会打开「从主页选择站点」列表（带搜索），只能从主页里选一个已存在的站点；
  **在分支页点「＋ 从主页添加站点」也是同样的选择列表，不会新建站点名**（新站点请到主页添加）；
  - 点简介文字直接改（主页等完整页；分支页的简介来自主页，只读）；
  - 点「打开网站」的小胶囊就地变成网址输入框，回车/失焦保存，Esc 取消；
  - 点挂牌上的圆形图标 → 打开图标选择器（可「上传新图标」、选已有；每个图标右上角的 `×` 可删除仓库
    `img/icon/` 里已有的图标文件，见下方图标条目）；点挂牌空白处切换底板样式（1~6 循环）；
    （分支页的图标/样式来自主页，只读）
  - 所有改动都会实时反映在弹窗和背后的牌匾预览里。
- **编辑预览图**（也是点哪里改哪里）：预览图卡位直接显示真实图片——
  - 点图片放大预览；
  - 卡位有备注时，点备注文字就地改；没有备注时悬停/常驻「＋ 备注」按钮，点它就地写；
  - 卡位右上角悬停有「替换」「删除」；没有图片的空槽位显示一个虚线「＋ 第 N 张预览图」卡位，点它上传；
  - 上传的图会压成宽 800 的 WebP（同 `tools/compress-intro.py`）；待提交的卡位有「待上传」小标。
  文件在 `img/intro/<名称>/`：`1.webp`~`3.webp`、`desc.txt`；备注按槽位逐行对应
  （第 1 行配第 1 张、第 2 行配第 2 张，空行表示该张没有备注，最后面的空行保存时省略；
  主页的预览图和备注解析也按槽位来，删掉/缺掉中间某张不会让后面的卡和备注错位）。
  预览图与备注在点「保存到 GitHub」时一起提交/覆盖/删除；列表读不到 GitHub API 时会退回到直接探测站点上的预览图。
  注意预览图文件夹按条目的「名称」（`name`，不是别称）对应；改名后要把预览图放到新名字的文件夹才会显示，
  弹窗底部会有提示。
- 图标编辑时**直接显示缩略图**：点挂牌上的圆形图标打开图标选择器：
  - 「上传新图标」选本地图片，会自动压成最长边 256px 的 `.webp`（与 `tools/compress-icons.py` 同规格），
    保存时和 `data.json` 一起提交到 `img/icon/<底名>.webp`，`data.json` 的 `icon` 字段照旧写原文件名（页面会先试 `.webp`）；
  - 点某个图标就是用它；待上传的图标数显示在顶部状态栏，**点「保存到 GitHub」时才会真正上传**；
  - 每个图标右上角的 `×` 可以**删除仓库里已有的图标**：先弹确认框，并在里面列出正在使用它的条目
    （删除后这些条目的图标会显示不出来，记得改掉或换图标）；同底名的原图和 `.webp` 会一起删，
    删除是立即通过 GitHub Contents API 提交的（需要 Token，不需要等「保存到 GitHub」）。
- **静态资源的缓存**：GitHub Pages 给静态文件 `Cache-Control: max-age=14400`（4 小时），而且 404 也会被浏览器按同样时长缓存。
  `index.html` 和 `editor.html` 里各有一个 `ASSET_VER` 常量，图标/预览图/desc.txt 的 URL 都会带 `?v=ASSET_VER`。
  如果遇到「删掉图标又重新上传同名文件后一直加载不出来」「刚上传的图在页面/编辑器里还是旧图或失败」这类缓存问题，
  把两个文件里的 `ASSET_VER` 都加 1 再提交，所有浏览器就会重新拉取这些资源。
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
