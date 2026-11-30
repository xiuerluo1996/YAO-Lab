# Yao Lab — 课题组网站维护指南

**姚锺平（Prof. Zhongping Yao）课题组**英文官方网站，香港理工大学（PolyU）生命科学系。
本站为纯静态站点（HTML / CSS / JS），托管在 **Netlify**，内容通过 **Decap CMS**（内容管理系统）在线编辑，编辑保存后自动提交到 GitHub 并重新部署。

## 站点信息

| 项目 | 地址 |
|---|---|
| 网站前台 | https://yaolab-polyu.netlify.app |
| 内容管理登录界面 | https://yaolab-polyu.netlify.app/admin/ |
| Netlify 后台 | https://app.netlify.com/sites/yaolab-polyu |
| Deploys（部署）界面 | https://app.netlify.com/sites/yaolab-polyu/deploys |
| GitHub 仓库 | https://github.com/xiuerluo1996/YAO-Lab |

> 站点名（Netlify 子域名）为 `yaolab-polyu`，GitHub 仓库名为 `YAO-Lab`，两者是同一个项目。

## 目录结构

```
yao-lab/
├── index.html            首页（Home）
├── pi.html               PI 简介
├── research.html         研究方向（7 个方向 + 示意图）
├── people.html           成员（JSON 驱动，可后台编辑）
├── publications.html     论文列表（JSON 驱动，可后台编辑）
├── gallery.html          活动相册（JSON 驱动，可后台编辑）
├── join.html             招聘 / 加入我们（JSON 驱动，可后台编辑）
├── portal.html           研究门户（Netlify Identity 登录保护，可后台编辑文件列表）
├── assets/
│   ├── style.css         共享样式
│   ├── main.js           共享脚本
│   ├── img/              页面图片与研究方向示意图
│   └── uploads/          CMS 上传的媒体文件（media_folder）
├── content/              内容数据（CMS 编辑后自动写回这里）
│   ├── gallery.json       相册活动
│   ├── people.json        成员
│   ├── publications.json  论文
│   ├── openings.json      招聘
│   └── portal-files.json  研究门户文件
├── admin/
│   ├── index.html        Decap CMS 入口
│   └── config.yml        CMS 集合配置（相册 / 成员 / 论文 / 招聘 / 门户）
└── netlify.toml          Netlify 构建配置
```

## 本地预览

读取 `content/*.json` 的页面使用 `fetch()`，浏览器会拦截 `file://` 协议下的请求，因此**不能直接双击 HTML 文件**，需用本地 HTTP 服务器预览：

```bash
cd yao-lab
npx serve .          # 或：python -m http.server 8000
```

然后浏览器打开终端提示的地址（如 `http://localhost:3000`）即可。

## 一、内容管理的登录界面

内容管理界面即 Decap CMS，入口为：

**https://yaolab-polyu.netlify.app/admin/**

### 1. 登录步骤

1. 用浏览器打开上面的 `/admin/` 地址，页面会加载 Decap CMS，并显示一个登录框，中间有一个 **“Login with Netlify Identity”** 按钮。
2. 点击该按钮，进入 Netlify Identity 的登录页。
3. 输入**已受邀的邮箱**和密码登录（注册为“仅邀请”，未受邀者无法创建账号，只能浏览前台）。
4. 登录成功后自动返回 CMS 管理面板。

### 2. 管理面板

登录后左侧边栏会列出可编辑的内容集合，对应关系如下：

| 集合 | 说明 | 数据文件 |
|---|---|---|
| Gallery | 活动相册（活动、日期、分类、封面、图片集、说明、外链） | content/gallery.json |
| People | 成员（研究助理教授 / 博士后 / 博士生 / 访问学生 / 研究助理 / 校友） | content/people.json |
| Publications | 论文（年份、标题、作者、期刊、DOI 链接） | content/publications.json |
| Join us | 招聘启事（介绍 + 职位列表） | content/openings.json |
| Research Portal | 研究门户文件（分类、标题、文件、说明） | content/portal-files.json |

### 3. 编辑与保存

- 在左侧点击某个集合，右侧出现编辑表单；列表项可拖动排序、添加、删除。
- 图片、文件通过“上传”控件上传，保存后进入 `assets/uploads/` 目录。
- 点击顶部 **Publish**（发布）按钮，CMS 会：
  1. 把改动以一次 commit 的形式写回 GitHub 仓库（`main` 分支）；
  2. GitHub 通知 Netlify，Netlify 自动重新构建并发布。

保存成功后，前台网页通常在 1 分钟内更新（可在 Deploys 界面查看进度）。

### 4. 受邀编辑者

编辑权限由 Netlify 后台邀请授予（注册为“仅邀请”模式）：

| 编辑者 | 邮箱 |
|---|---|
| Mr. Xiuer Luo | xiuerluo1996@gmail.com |

> 如需新增编辑者：Netlify 后台 → **Identity → Invite users** 邀请对应邮箱即可；对方登录 `/admin/` 就能编辑内容。移除权限在 **Identity** 中删除该用户。

## 二、Deploys 界面（部署管理）

Deploys 界面用于查看网站每次构建/发布的记录、排查失败、手动重新部署或回滚：

**https://app.netlify.com/sites/yaolab-polyu/deploys**

### 1. 进入方式

1. 打开 Netlify 后台 https://app.netlify.com，选择站点 **yaolab-polyu**。
2. 顶部导航点击 **Deploys**，进入部署列表页。

### 2. 界面内容

- **Production deploys（生产部署）**：每次 `main` 分支有提交（包括通过 CMS 保存内容）都会自动触发一次部署，按时间倒序排列。
- 每条部署记录显示：提交信息、提交者、时间，以及状态标签：
  - **Building**：正在构建中；
  - **Published**：已发布成功（网站已更新）；
  - **Failed**：构建/发布失败（可点击查看日志定位原因）。

### 3. 常用操作

| 操作 | 位置 / 方法 | 说明 |
|---|---|---|
| 查看构建日志 | 点击某次部署 → 查看日志 | 排查发布失败的原因 |
| 手动重新部署 | 页面右上角 **Trigger deploy → Deploy site** | 无需改代码，手动触发一次全新发布 |
| 回滚到旧版本 | 在某次历史部署上点 **Publish deploy** | 把网站恢复到该次部署的版本（生成一条新的部署记录） |
| 修改构建设置 | 顶部 **Site settings → Build & deploy** | 修改构建命令、发布目录、分支等 |

> 本站构建设置：Build command 留空，Publish directory 为 `.`（站点根目录），见 `netlify.toml`。

### 4. Deploy Previews（预览部署）

推送到非 `main` 分支（或 Pull Request）时会生成 **Deploy Preview**，用于上线前预览改动；确认无误后再合并到 `main` 触发正式发布。

## 三、内容更新常见场景

- **更新成员 / 论文 / 相册 / 招聘 / 门户文件**：直接登录 `/admin/` 编辑对应集合并 Publish。
- **修改首页文案、研究方向、PI 简介**：这些目前硬编码在 `index.html`、`research.html`、`pi.html` 中，需直接改文件后提交到 GitHub（或后续将其迁入 CMS）。
- **修改样式**：编辑 `assets/style.css`，提交后 Netlify 自动发布。

## 注意事项

- 论文配图均为**原创 SVG 示意图**，未使用受版权保护的期刊图片。
- 上传到 CMS 的图片/文件保存在 `assets/uploads/`，删除内容时注意同步清理，避免仓库臃肿。
- 修改 `admin/config.yml`（新增集合或字段）后，需提交并重新发布，CMS 界面才会更新。
