# 俞强律师 · 民商事诉讼（宣传单页）

上海君澜律师事务所 俞强律师 民商事诉讼业务宣传页，纯静态单文件 HTML + 本地图片，无外部依赖。

## 结构

```
index.html          页面本体（内联 CSS / JS，含结构化数据）
assets/hero-court.jpg   首屏背景（法庭内景）
assets/files-desk.jpg   选择理由配图（卷宗典籍）
assets/skyline.jpg      联系区背景（陆家嘴夜景）
```

## 本地预览

直接双击 `index.html`，或用任意静态服务器：

```bash
python3 -m http.server 8080
```

## 部署

- Cloudflare Pages：<https://minshang-litigation.pages.dev/>
- GitHub Pages：<https://yuqiang1013.github.io/minshang-litigation/>（仓库 Settings → Pages → Source 选 `main` 分支根目录）

## 说明

页面内容为律师执业信息与业务介绍，不含案件结果承诺；页脚已附免责声明。
