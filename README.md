# Academic Personal Homepage

一个纯静态（HTML + CSS，无构建步骤）的个人学术主页，可直接托管在 GitHub Pages 上。

风格参考 [kmlei.site](https://www.kmlei.site/team.html)：极简白底、衬线标题、清晰分组。

---

## 1. 目录结构

```
academic-homepage/
├── index.html            # 首页：个人简介 / 研究方向 / 最新动态 / 代表论文 / 联系方式
├── publications.html     # 完整论文列表（按年份分组）
├── teaching.html         # 教学：课程 + 教学理念
├── team.html             # 团队：博士后 / 博士生 / 硕士生 / 校友 / 招募
├── assets/
│   ├── css/style.css     # 全部样式（含响应式与打印样式）
│   └── img/profile.jpg   # 头像（已放入你的照片，可替换）
├── .nojekyll             # 告诉 GitHub Pages 不要跑 Jekyll
└── README.md
```

没有框架、没有依赖、没有构建命令。改 HTML 就是改网站。

---

## 2. 本地预览

直接双击 `index.html` 用浏览器打开即可。

如果希望更接近线上效果（相对路径、字体加载都正常），可以起一个本地服务：

```bash
cd academic-homepage
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

---

## 3. 部署到 GitHub Pages

### 方案 A：项目仓库（推荐，最简单）

1. 在 GitHub 新建一个仓库，例如 `academic-homepage`（Public）。
2. 把本目录内容推上去：

```bash
cd academic-homepage
git init
git add .
git commit -m "Initial academic homepage"
git branch -M main
git remote add origin https://github.com/<你的用户名>/academic-homepage.git
git push -u origin main
```

3. 仓库页面 → **Settings → Pages** → Source 选 **Deploy from a branch** →
   Branch 选 `main`、目录选 `/ (root)` → Save。
4. 等 1–2 分钟，访问：

```
https://<你的用户名>.github.io/academic-homepage/
```

### 方案 B：用户主页（地址更短）

仓库名必须叫 `<你的用户名>.github.io`，推上去后直接访问：

```
https://<你的用户名>.github.io/
```

### 自定义域名（可选）

1. 在域名 DNS 添加一条 CNAME 记录，指向 `<你的用户名>.github.io`。
2. 在仓库根目录新建文件 `CNAME`，内容只有一行：

```
www.yourdomain.com
```

3. 回到 Settings → Pages，勾选 **Enforce HTTPS**。

---

## 4. 需要替换的内容清单

全站搜索下面这些字符串，逐个替换：

| 占位内容 | 说明 |
| --- | --- |
| `Your Name` | 英文姓名（出现在导航、标题、页脚） |
| `你的名字` / `你的中文姓名` | 中文姓名（导航右侧、首页大标题下） |
| `Your University` | 学校 / 机构名 |
| `Department of Electrical and Computer Engineering` | 院系名 |
| `Assistant Professor` | 职称 |
| `your.name@university.edu` | 邮箱（共 4 处） |
| `Room 000, Building Name` | 办公室 |
| `https://scholar.google.com/` | Google Scholar 主页链接 |
| `https://github.com/` / `github.com/username` | GitHub 链接 |
| `assets/cv.pdf` | 简历 PDF（把文件放进 `assets/` 即可，目前链接是空的） |
| `assets/img/profile.jpg` | 头像照片 |

### 分页面要点

- **index.html**
  - `hero-bio` 段落：一句话研究简介
  - `#about`：个人简介（教育背景、经历、招生说明）
  - `#research`：4 张方向卡片，按需增删 `<article class="card">`
  - `#news`：动态列表，最新在上，格式 `<li><time>月份 年份</time><div>内容</div></li>`
  - `#publications`：只放 3–5 篇代表作
- **publications.html**
  - 每篇论文是一个 `<article class="pub">`，复制/删除即可
  - 自己的名字包在 `<span class="me">` 里会自动加粗下划线
  - 年份分组用 `<div class="pub-year">2027</div>`
- **teaching.html**
  - 每门课是一个 `<div class="course">`，左侧学期、右侧课程信息
- **team.html**
  - 按 `people-group` 分组；每个人的照片目前是首字母占位块
  - 换成真实照片：把图片放进 `assets/img/`，然后把
    `<div class="person-photo placeholder">Q</div>`
    改成 `<img class="person-photo" src="assets/img/qi-zhou.jpg" alt="Qi Zhou" />`
  - 如果暂时没有团队成员，保留 `Openings` 一节即可，其余分组可整段删除

---

## 5. 小提示

- 头像建议用正方形、长边 ≥ 600px 的正式照片，圆框由 CSS 自动裁切。
- 想换主题色，只改 `assets/css/style.css` 里的 `--accent`（默认深蓝 `#12395f`）。
- 每个页面导航里的 `class="active"` 记得跟着页面走，用于高亮当前页。
- 页面已适配手机，导航在窄屏会折叠成菜单按钮。
- 提交前可以在浏览器里按 `Ctrl/Cmd + P` 预览打印效果，样式已做打印优化。

---

## 6. 更新维护

改完内容后：

```bash
git add .
git commit -m "Update publications"
git push
```

GitHub Pages 会自动重新构建，1 分钟左右生效。
