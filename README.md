# 星盘缘分 · PWA 网页版

iPhone / Android 通用，无需安装，直接添加到桌面使用。

---

## 📁 文件说明

```
ZodiacPWA/
├── index.html      ← 主页面（完整 App 逻辑）
├── manifest.json   ← PWA 配置（App 名称、图标、颜色）
├── sw.js           ← Service Worker（支持离线使用）
└── icons/          ← App 图标（各尺寸）
    ├── icon-72.png
    ├── icon-96.png
    ├── icon-128.png
    ├── icon-144.png
    ├── icon-152.png  ← iOS 主屏图标
    ├── icon-192.png  ← Android 主屏图标
    ├── icon-384.png
    └── icon-512.png  ← PWA 启动图标
```

---

## 🚀 部署到 GitHub Pages（免费，5分钟）

### 第一步：注册 GitHub 账号
访问 https://github.com 注册，已有账号跳过。

### 第二步：新建仓库
1. 登录后点右上角 **「+」** → **「New repository」**
2. Repository name 填：`zodiac-love`（或任意名称）
3. 选 **Public**（公开，才能启用免费 Pages）
4. 点 **「Create repository」**

### 第三步：上传文件
1. 进入刚创建的仓库页面
2. 点 **「uploading an existing file」**（或 「Add file」→「Upload files」）
3. 把整个 `ZodiacPWA` 文件夹里的**所有内容**拖进去
   - index.html
   - manifest.json
   - sw.js
   - icons 文件夹（连同里面所有图片）
4. 点底部 **「Commit changes」**

### 第四步：开启 GitHub Pages
1. 进入仓库 → 点顶部 **「Settings」**
2. 左侧找 **「Pages」**
3. Source 选 **「Deploy from a branch」**
4. Branch 选 **「main」**，文件夹选 **「/ (root)」**
5. 点 **「Save」**

### 第五步：获取网址
稍等 1-2 分钟，刷新页面，顶部会出现：

> **Your site is live at `https://你的用户名.github.io/zodiac-love/`**

这就是你的 App 网址！复制分享给用户即可。

---

## 📱 用户如何"安装"到手机桌面

### iPhone（Safari 浏览器）
1. 用 Safari 打开网址（**必须用 Safari**，其他浏览器不支持）
2. 点底部中间的 **「分享」按钮**（方框+箭头的图标）
3. 向下滑，找到 **「添加到主屏幕」**
4. 点 **「添加」**
5. 桌面上会出现「星盘缘分」图标，点击即可像 App 一样使用！

### Android（Chrome 浏览器）
1. 用 Chrome 打开网址
2. 点右上角 **「⋮」** 菜单
3. 选 **「添加到主屏幕」** 或 **「安装应用」**
4. 确认添加即可

---

## ✨ PWA 特性

- ✅ 支持 iPhone / Android / 电脑 全平台
- ✅ 添加到桌面后，全屏运行，没有浏览器地址栏
- ✅ Service Worker 缓存，加载一次后可离线使用
- ✅ 完全免费部署，无服务器费用
- ✅ 用户无需注册，直接使用

---

## 🔗 在公众号推广

把网址发在公众号里：

> 「关注后台回复『星盘』获取链接，iPhone / 安卓通用，点击即可添加到桌面！」

也可以把链接生成二维码，更方便用户扫码访问。
推荐免费二维码生成：https://qr.io 或 https://cli.im
