# OpenTizi 知识库博客 (`opentizi.blog`) — 纯 HTML + 原生 CSS 极速静态版

完全放弃构建器与外部重型框架，仅采用**纯 HTML + 原生 CSS + 极轻量本地搜索脚本**构建的知识库博客网站。所有 CSS、JS、图片及站内页面跳转链接均严格使用标准相对路径，支持**本地直接双击 `index.html`（`file://` 协议）离线完美打开**，同时可直接上传部署至 `opentizi.blog` 秒开访问。

## 核心特点

- **零构建器 / 零依赖**：无需 Node.js、无需 `npm install`、无需打包编译，打开即可预览，上传即可上线。
- **严格相对路径**：全站严禁 `/` 开头的根绝对路径，所有资源与跳转链接均为 `css/style.css`、`../css/style.css`、`knowledge/index.html` 等标准相对路径，兼容 `file://` 本地双击与任何域名/子目录部署。
- **离线可用站内搜索**：`search.html` 搭配轻量原生脚本 `js/search.js`，即使直接双击本地 HTML 文件也能实时按关键词与栏目检索全站文章。
- **完整 SEO / GEO 优化**：保留 `https://opentizi.blog` 正式 canonical URL、独立 `title` / `meta description`、Open Graph 标签、JSON-LD 结构化数据（`WebSite`、`Organization`、`Article`、`FAQPage`、`BreadcrumbList`），以及 `robots.txt`、`sitemap.xml` 与 `llms.txt`。

## 目录结构

```text
opentizi.blog/
├── index.html                                    # 首页（可直接双击打开）
├── about.html                                    # 关于页面
├── contact.html                                  # 联系与反馈页面
├── privacy.html                                  # 隐私说明页面
├── search.html                                   # 站内搜索（支持 file:// 离线检索）
├── 404.html                                      # 404 页面
├── favicon.svg                                   # 站点图标
├── robots.txt                                    # 搜索引擎抓取规则
├── sitemap.xml                                   # XML 站点地图
├── llms.txt                                      # 生成式搜索站点索引
├── css/
│   └── style.css                                 # 全站原生 CSS 样式表
├── js/
│   └── search.js                                 # 极轻量本地搜索脚本（无外部依赖）
├── images/                                       # 本地 SVG 图解与封面图
├── knowledge/                                    # 知识库栏目页与文章
├── guides/                                       # 使用教程栏目页与文章
├── comparisons/                                  # 推荐与比较栏目页与文章
├── blog/                                         # 博客文章栏目页（含分页）与文章
├── categories/                                   # 分类归档总览与 6 个专题归档页
└── templates/
    └── article-template.html                     # 新增文章纯 HTML 模板
```

## 本地预览方式

1. **直接双击打开（最简单）**：在文件管理器中直接双击根目录下的 `index.html`，所有样式、图片、目录跳转和站内搜索均可正常加载运行。
2. **可选本地静态服务器**：如希望模拟线上 HTTP 访问，可使用任意静态服务器（例如 `python -m http.server 8080`）。

## 部署到 `opentizi.blog`

由于全站均为纯静态文件，直接将整个目录上传至任意静态托管平台即可，**无需配置构建命令**：

- **Cloudflare Pages**：连接 Git 仓库（或直接拖拽文件夹上传），Build command 留空，Build output directory 填 `.`（或根目录），绑定自定义域名 `opentizi.blog`。
- **GitHub Pages / Vercel / Netlify**：直接托管根目录静态文件并绑定 `opentizi.blog` 与 HTTPS。
- **自有服务器（Nginx）**：将全部文件上传至站点根目录（如 `/var/www/opentizi.blog`），配置 `error_page 404 /404.html;` 即可。

## 如何新增文章

1. 复制 `templates/article-template.html` 到对应栏目目录（如 `knowledge/your-article.html`）。
2. 修改 `<title>`、`<meta name="description">`、`canonical` URL、面包屑、正文与来源核查日期。
3. 在对应栏目页（如 `knowledge/index.html`）、对应分类页（`categories/*.html`）、`js/search.js` 和 `sitemap.xml` 中补充新文章条目。
4. 全程保持所有 `href` / `src` 使用相对路径（如 `../css/style.css`），不引入 `/` 开头路径。
