# AI封面 — Cover Studio

AI 封面生成器，一键生成适用于社交媒体、公众号、推文的精美封面图。

## 功能

- **4 套模板** — 故障风 / 黑金风 / 科技风 / 马赛克
- **多种比例** — 16:9、21:9、4:3、1:1、9:16 等
- **自动 Logo** — 输入项目名或 @用户名，自动搜索并获取 Logo
- **头像上传** — 支持用户头像显示在封面右下角
- **自定义配色** — 主色、辅色、高亮色自由搭配
- **字体切换** — 10+ 中英文字体可选
- **导出 PNG / SVG** — 高清导出，适用于社交平台发布
- **移动端适配** — 手机浏览器也可正常使用

## 技术栈

- 纯前端单页应用（HTML + CSS + JavaScript）
- [html2canvas](https://github.com/niklasvh/html2canvas) — PNG 导出
- Vercel Serverless Function — CORS 代理（Logo 图片跨域）
- Google Fonts — 字体加载

## 本地运行

```bash
python3 -m http.server 3333 -d prototype
```

然后打开 http://localhost:3333

## 部署

项目配置了 `vercel.json` 和 `api/proxy.js`，可直接部署到 Vercel：

```bash
npm install -g vercel
vercel --prod
```

Vercel 会自动处理：
- 静态文件托管（`prototype/` 目录）
- Serverless Function（`api/proxy.js` 用于图片代理）

## Vercel 代理 API

```
GET /api/proxy?url=<encoded-image-url>
```

用于解决 Logo 图片跨域问题，服务端抓取图片并返回 CORS 头。

## 项目结构

```
├── prototype/
│   ├── index.html          # 主应用
│   └── DESIGN_PHILOSOPHY.md
├── api/
│   └── proxy.js            # Vercel CORS 代理
├── vercel.json             # Vercel 部署配置
└── README.md
```
