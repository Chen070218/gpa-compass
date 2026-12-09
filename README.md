# GPA Compass · 绩点罗盘

一个纯静态的单文件 GPA 规划工具：GPA 环形图、按模块分类的学分看板、成绩单文字识别/图片 OCR、培养大纲导入、目标 GPA 推演。

- 无框架、无构建、无后端、无数据库；数据只存在浏览器 localStorage。
- 空白版：页面不含任何成绩，谁打开都是空表，自己填的分数只存在自己设备上。
- 图片识别（OCR）引擎已内置在本站 `ocr/` 目录（tesseract.js 5.1.1 + eng/chi_sim fast 语言包），
  首次约 7 MB、直连本站下载，之后浏览器缓存秒开；打开「成绩单」页会自动后台预载。

## 线上地址

- Cloudflare Pages（主）：https://gpa-compass.pages.dev/
- GitHub Pages（镜像）：https://chen070218.github.io/gpa-compass/

## 目录结构

```
index.html            网站本体（单文件，HTML + CSS + 原生 JS）
ocr/                  图片识别引擎（tesseract.js + core + 语言包），自托管
  tesseract.min.js
  worker.min.js
  core/tesseract-core-simd-lstm.wasm.js
  core/tesseract-core-lstm.wasm.js
  lang/eng.traineddata.gz
  lang/chi_sim.traineddata.gz
_headers              Cloudflare Pages 缓存头（/ocr/* 缓存一年）
.nojekyll             让 GitHub Pages 原样发布
```

## 更新方式

改 `index.html` 后：

```bash
git add index.html
git commit -m "update gpa tool"
git push
```

GitHub Pages 会自动重建；Cloudflare 用 `wrangler pages deploy` 重新发布（或在 Cloudflare Dashboard 里重新上传）。

独立于个人博客仓库（`Chen070218/Cxy0218-blog`），博客里只保留一个跳转入口。
