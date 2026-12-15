# 文集阅读器 · 可复用模板

此模板基于 Zen 配色 + 侧边栏阅读器布局，可直接套用到任意网站。

---

## 所需文件

```
你的项目/
├── zen-color-palette.css   # 配色系统（复制本项目的 _layouts/ 下的）
├── articles.json            # 文章数据
└── index.html               # 阅读器页面（本模板）
```

---

## 第一步：复制配色文件

将 `_layouts/zen-color-palette.css` 复制到你的项目目录。

---

## 第二步：准备文章数据 (`articles.json`)

格式如下：

```json
[
  {
    "filename": "0001_文章标题.md",
    "title": "文章标题",
    "date": "2006-03-05 02:05:37",
    "body": "正文内容，段落之间用两个换行分隔。\n\n这是第二段。\n\n这是第三段。"
  },
  {
    "filename": "0002_另一篇文章.md",
    "title": "另一篇文章",
    "date": "2006-03-06 20:30:27",
    "body": "正文内容……"
  }
]
```

> body 中可以直接使用 HTML 标签（如 `<br>`、`<strong>`、`<a>`）。

---

## 第三步：修改 `index.html` 占位内容

| 位置 | 说明 |
|------|------|
| `<title>` | 页面标题 |
| `#sidebar h1` | 侧边栏标题 |
| `searchInput` placeholder | 搜索框提示文字 |
| `introArticle` 对象 | 简介/首页文章（内联，无须网络加载） |
| `fetch('articles.json')` | 确保路径正确 |

---

## 完整模板

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>文集标题</title>
    <link rel="stylesheet" href="zen-color-palette.css">
    <style>
        /* ===== 布局样式（无需修改） ===== */
        :root {
          --sidebar-width: 300px;
          --container-width: 1200px;
          --font-body: system-ui,-apple-system,blinkmacsystemfont,"Segoe UI",roboto,"Helvetica Neue",arial,sans-serif,"Segoe UI Emoji","Noto Serif SC","Source Han Serif SC","Songti SC",Georgia;
          --font-heading: "Noto Sans SC","PingFang SC","Microsoft YaHei",system-ui,sans-serif;
        }
        * { margin:0; padding:0; box-sizing:border-box; }
        html { scroll-behavior:smooth; }
        body { font-family:var(--font-body); font-size:16px; line-height:1.9; color:var(--color-nearblack); background:var(--color-white); }
        body.dark { background:#1a1a1a; color:#ccc; }
        .page-wrapper { max-width:var(--container-width); margin:0 auto; padding:0; display:flex; min-height:100vh; }
        .sidebar { width:var(--sidebar-width); flex-shrink:0; background:var(--color-nearwhite); border-right:1px solid var(--color-grey-200); box-shadow:2px 0 12px rgba(0,0,0,0.08); position:sticky; top:0; height:100vh; display:flex; flex-direction:column; overflow:hidden; z-index:10; }
        body.dark .sidebar { background:#222; border-color:#333; box-shadow:2px 0 12px rgba(0,0,0,0.35); }
        .sidebar-header { padding:32px 24px 20px; border-bottom:1px solid var(--color-grey-200); }
        body.dark .sidebar-header { border-color:#333; }
        .sidebar-header h1 { font-size:1.35em; font-weight:500; font-family:var(--font-heading); color:var(--color-nearblack); letter-spacing:0.05em; }
        body.dark .sidebar-header h1 { color:#ddd; }
        .sidebar-header p { color:var(--color-text-meta); font-size:0.8em; margin-top:6px; }
        .search-box { padding:16px; border-bottom:1px solid var(--color-grey-200); }
        body.dark .search-box { border-color:#333; }
        .search-box input { width:100%; padding:10px 14px; border:1px solid var(--color-grey-300); border-radius:4px; background:var(--color-nearwhite); color:var(--color-nearblack); font-size:13px; font-family:var(--font-body); transition:border-color 0.2s; }
        .search-box input:focus { outline:none; border-color:var(--color-nearblack); }
        .search-box input::placeholder { color:var(--color-grey-400); }
        body.dark .search-box input { background:#2a2a2a; color:#ccc; border-color:#444; }
        body.dark .search-box input:focus { border-color:#888; }
        .article-list { flex:1; overflow-y:auto; padding:8px; }
        .article-list::-webkit-scrollbar { width:4px; }
        .article-list::-webkit-scrollbar-track { background:transparent; }
        .article-list::-webkit-scrollbar-thumb { background:var(--color-grey-300); border-radius:2px; }
        .article-item { padding:10px 16px; cursor:pointer; border-radius:2px; margin-bottom:1px; transition:all 0.15s; color:var(--color-nearblack); }
        .article-item:hover { background:var(--color-grey-100); }
        .article-item.active { background:var(--color-nearblack); color:var(--color-white); }
        body.dark .article-item.active { background:var(--color-grey-600); }
        .article-item .title { font-size:13px; line-height:1.4; white-space:nowrap; overflow:hidden; text-overflow:ellipsis; font-weight:400; font-family:var(--font-heading); }
        .article-item .date { font-size:11px; color:var(--color-text-meta); margin-top:2px; }
        .article-item.active .date { color:rgba(255,255,255,0.6); }
        .article-item .index { display:inline-block; width:24px; text-align:right; margin-right:10px; color:var(--color-grey-400); font-size:11px; }
        .article-item.active .index { color:rgba(255,255,255,0.5); }
        .sidebar-footer { padding:16px; border-top:1px solid var(--color-grey-200); }
        body.dark .sidebar-footer { border-color:#333; }
        .theme-toggle { width:100%; padding:8px; border:none; background:transparent; color:var(--color-text-meta); cursor:pointer; font-size:12px; font-family:var(--font-heading); transition:color 0.2s; }
        .theme-toggle:hover { color:var(--color-nearblack); }
        body.dark .theme-toggle { color:#666; }
        body.dark .theme-toggle:hover { color:#ccc; }
        .main-content { flex:1; min-width:0; padding:0; }
        .article-wrapper { padding:60px 72px; max-width:780px; margin:0 auto; min-height:100vh; }
        .article-header { margin-bottom:48px; padding-bottom:32px; border-bottom:1px solid var(--color-grey-200); }
        body.dark .article-header { border-color:#333; }
        .article-header h1 { font-size:2em; color:var(--color-nearblack); margin-bottom:16px; font-weight:500; line-height:1.35; font-family:var(--font-heading); letter-spacing:0.02em; }
        body.dark .article-header h1 { color:#ddd; }
        .article-meta { color:var(--color-text-meta); font-size:0.85em; }
        body.dark .article-meta { color:#777; }
        .paragraph { margin-bottom:1.6em; font-size:16px; color:var(--color-nearblack); line-height:1.9; }
        body.dark .paragraph { color:#bbb; }
        .quote { border-left:2px solid var(--color-grey-400); padding:12px 20px; margin:1.4em 0; background:var(--color-nearwhite); color:var(--color-grey-600); font-style:italic; }
        body.dark .quote { background:#222; border-color:#555; color:#999; }
        .back-to-top { position:fixed; bottom:24px; right:24px; width:36px; height:36px; background:var(--color-nearblack); color:var(--color-white); border:none; cursor:pointer; display:none; align-items:center; justify-content:center; font-size:14px; opacity:0.6; transition:all 0.2s; }
        .back-to-top:hover { opacity:1; }
        .back-to-top.show { display:flex; }
        .progress-bar { position:fixed; top:0; left:0; right:0; height:2px; background:var(--color-grey-200); z-index:300; }
        body.dark .progress-bar { background:#333; }
        .progress-fill { height:100%; background:var(--color-nearblack); width:0%; transition:width 0.15s ease; }
        body.dark .progress-fill { background:#888; }
        @media (max-width:1024px) {
            .sidebar { width:260px; }
            .article-wrapper { padding:40px 48px; }
        }
        @media (max-width:768px) {
            :root { --sidebar-width:100%; }
            .page-wrapper { flex-direction:column; }
            .sidebar { position:relative; height:auto; max-height:45vh; box-shadow:0 2px 10px rgba(0,0,0,0.1); border-bottom:1px solid var(--color-grey-200); }
            .article-wrapper { padding:32px 24px; max-width:100%; }
            .article-header h1 { font-size:1.5em; }
            .paragraph { font-size:15px; }
        }
    </style>
</head>
<body class="light">
    <div class="progress-bar"><div class="progress-fill"></div></div>
    <div class="page-wrapper">
        <div class="sidebar">
            <div class="sidebar-header">
                <h1>文集标题</h1>
                <p>共 N 篇文章</p>
            </div>
            <div class="search-box">
                <input type="text" id="searchInput" placeholder="搜索文章标题或日期...">
            </div>
            <div class="article-list" id="articleList"></div>
            <div class="sidebar-footer">
                <button class="theme-toggle" onclick="toggleTheme()">切换主题</button>
            </div>
        </div>
        <div class="main-content">
            <div class="article-wrapper">
                <div class="article-header">
                    <h1 id="articleTitle">点击左侧文章开始阅读</h1>
                    <div class="article-meta">
                        <span id="articleDate"></span>
                    </div>
                </div>
                <div id="articleContent">
                    <p class="paragraph">加载中...</p>
                </div>
            </div>
        </div>
    </div>
    <button class="back-to-top" onclick="scrollToTop()">↑</button>
    <script>
        // ===== 在这里修改你的简介文章 =====
        var introArticle = {
            "filename": "0000_关于.md",
            "title": "关于",
            "date": "",
            "body": "<h2>欢迎</h2>\n\n这是文集简介。"
        };
        var articles = [introArticle];

        function renderArticle(filename) {
            var article = articles.find(function(a) { return a.filename === filename; });
            if (!article) return;
            document.getElementById("articleTitle").textContent = article.title;
            document.getElementById("articleDate").textContent = article.date ? "发布日期: " + article.date : "";
            var content = article.body;
            var blocks = content.replace(/\r\n/g,"\n").split(/\n\n+/).filter(function(p) { return p.trim(); });
            var htmlContent = "";
            blocks.forEach(function(b) {
                if (b.charAt(0) === ">") {
                    htmlContent += "<blockquote class=\"quote\">" + b.replace(/^>\s*/gm, "").replace(/\n/g, "<br>") + "</blockquote>";
                } else {
                    htmlContent += "<p class=\"paragraph\">" + b.replace(/\n/g, "<br>") + "</p>";
                }
            });
            document.getElementById("articleContent").innerHTML = htmlContent;
            document.querySelectorAll(".article-item").forEach(function(item) { item.classList.remove("active"); });
            var sel = document.querySelector('[data-filename="' + filename.replace(/"/g, '\\"') + '"]');
            if (sel) sel.classList.add("active");
            window.scrollTo({top: 0, behavior: "smooth"});
            window.location.hash = filename;
        }

        document.getElementById("searchInput").addEventListener("input", function(e) {
            var kw = e.target.value.toLowerCase();
            document.querySelectorAll(".article-item").forEach(function(item) {
                var t = item.querySelector(".title").textContent.toLowerCase();
                var d = item.querySelector(".date").textContent.toLowerCase();
                item.style.display = (t.indexOf(kw) >= 0 || d.indexOf(kw) >= 0) ? "" : "none";
            });
        });

        function toggleTheme() { document.body.classList.toggle("dark"); }
        function scrollToTop() { window.scrollTo({top: 0, behavior: "smooth"}); }

        window.addEventListener("scroll", function() {
            var st = window.scrollY;
            var dh = document.documentElement.scrollHeight - window.innerHeight;
            document.querySelector(".progress-fill").style.width = (st / dh) * 100 + "%";
            document.querySelector(".back-to-top").classList.toggle("show", st > 300);
        });

        function generateArticleList() {
            var list = document.getElementById("articleList");
            list.innerHTML = "";
            var realArticles = articles.filter(function(a) { return a.filename !== introArticle.filename; });
            document.querySelector(".sidebar-header p").textContent = "共 " + realArticles.length + " 篇文章";
            articles.forEach(function(article, index) {
                var item = document.createElement("div");
                item.className = "article-item";
                item.setAttribute("data-filename", article.filename);
                var numMatch = article.filename.match(/^(\d+)/);
                var num = numMatch ? numMatch[1] : String(index + 1);
                var dateStr = article.date ? "(" + article.date + ")" : "";
                var tDiv = document.createElement("div");
                tDiv.className = "title";
                var iSpan = document.createElement("span");
                iSpan.className = "index";
                iSpan.textContent = num;
                tDiv.appendChild(iSpan);
                tDiv.appendChild(document.createTextNode(" " + article.title));
                var dDiv = document.createElement("div");
                dDiv.className = "date";
                dDiv.textContent = dateStr;
                item.appendChild(tDiv);
                item.appendChild(dDiv);
                item.addEventListener("click", function() { renderArticle(article.filename); });
                list.appendChild(item);
            });
        }

        // 立即渲染简介
        renderArticle(introArticle.filename);
        document.querySelector(".sidebar-header p").textContent = "共 N 篇文章";

        // 后台加载剩余文章
        fetch('articles.json')
          .then(function(r) { return r.json(); })
          .then(function(data) {
            articles = articles.concat(data);
            generateArticleList();
            var hash = window.location.hash.slice(1);
            if (hash && hash !== introArticle.filename) {
                var match = data.find(function(a) { return a.filename === hash; });
                if (match) renderArticle(hash);
            }
          });
    </script>
</body>
</html>
```

---

## 自定义配色

如果想修改颜色，直接编辑 `zen-color-palette.css` 中的 `:root` 变量：

```css
--color-brand:      #3d3d3f;   /* 主色 / 链接色 / 按钮色 */
--color-brand-alt:  #999;      /* 悬停色 */
--color-nearblack:  #3d3d3f;   /* 标题 / 正文 */
--color-backdrop:   #f2f2f2;   /* 页面背景 */
--color-text-meta:  #7a7a7a;   /* 辅助文字 */
```

## 主要功能

- ✅ 侧边栏文章列表（自动编号、搜索过滤）
- ✅ 正文区阅读，支持 HTML 标签
- ✅ 浅色/深色模式切换
- ✅ 滚动进度条
- ✅ 回到顶部按钮
- ✅ URL 哈希定位（可分享文章链接）
- ✅ 异步加载（简介瞬间显示，其余后台加载）
