# 首页 SEO 修改建议（可直接应用）

日期：2026-01-29

目的：在不改动页面视觉的前提下，对首页 head 与少量语义结构进行 SEO 优化（包含：title、meta、canonical、OG/Twitter 卡、JSON‑LD、图片可访问性与资源加载建议）。文档包含可直接复制到 `head` 的代码片段与前端实现说明，方便开发者快速落地。

---

## 1. 优先级（必做 → 推荐）
1. 添加 rel="canonical"
2. 优化 title（保留公司名）与 meta description
3. 保证唯一 H1（导航的 H1 改为非语义元素）
4. 为关键图片补充 alt、width/height、loading="lazy"；优化图片大小/格式
5. 将非关键 JS 使用 `defer` 或移至 body 末尾，合并/压缩 CSS
6. 补全 Twitter Card，校验 OG image 尺寸
7. 校验并补充 JSON‑LD（Organization / WebSite）

---

## 2. 可直接替换到 `<head>` 的片段（建议）
请把下面片段合并到现有 head（替换原有 title/description/OG/tw meta）：

```html
<link rel="canonical" href="https://www.jzwh.com.cn/">
<title>小蜜蜂AI标书助手 | 智能标书生成与投标评估 — 甲子万合（广东）科技有限公司</title>
<meta name="description" content="小蜜蜂AI标书助手：3分钟解析招标文件并生成高质量投标方案。支持私有化部署与可行性评估，已服务 500+ 企业。立即免费试用。">

<!-- Open Graph -->
<meta property="og:title" content="小蜜蜂AI标书助手 | 智能标书生成与投标评估 — 甲子万合（广东）科技有限公司">
<meta property="og:description" content="小蜜蜂AI标书助手：3分钟解析招标文件并生成高质量投标方案。支持私有化部署与可行性评估，已服务 500+ 企业。">
<meta property="og:image" content="https://www.jzwh.com.cn/source/image/logo.png">
<meta property="og:url" content="https://www.jzwh.com.cn/">
<meta property="og:type" content="website">

<!-- Twitter Card -->
<meta name="twitter:card" content="summary_large_image">
<meta name="twitter:title" content="小蜜蜂AI标书助手 | 智能标书生成与投标评估 — 甲子万合（广东）科技有限公司">
<meta name="twitter:description" content="小蜜蜂AI标书助手：3分钟解析招标文件并生成高质量投标方案。支持私有化部署与可行性评估，已服务 500+ 企业。">
<meta name="twitter:image" content="https://www.jzwh.com.cn/source/image/logo.png">
```

说明：请保证 `og:image` 尺寸 >= 1200x630，或提供一张合适的分享图（PNG/WebP）。

---

## 3. JSON‑LD（建议补充/同步 company 名称）
当前页面已有 SoftwareApplication 类型 JSON‑LD，建议把 `provider.name` 与上面 title 的公司写法一致，并考虑新增 Organization / WebSite：

```json
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "SoftwareApplication",
  "name": "小蜜蜂AI标书助手",
  "description": "小蜜蜂AI标书助手是专业的智能标书生成平台，3分钟快速解析招标文件并生成高质量投标文书。",
  "url": "https://www.jzwh.com.cn/",
  "provider": {
    "@type": "Organization",
    "name": "甲子万合（广东）科技有限公司",
    "url": "https://www.jzwh.com.cn/"
  }
}
</script>
```

如果站点有公司联系信息（电话/地址），建议补充 `contactPoint` 到 Organization，有助本地和公司名检索。

---

## 4. 图片与可访问性示例
- 关键图片（产品预览、logo）应有描述性 alt；装饰性图片可保留 alt=""。
- 添加 width/height 防止 CLS，并使用 loading="lazy" 延迟加载。示例：

```html
<img src="/source/image/computer.png" alt="小蜜蜂AI标书助手界面预览" width="1200" height="675" loading="lazy">
```

---

## 5. H1 与语义结构（操作建议）
- 目前导航区域使用了 `<h1>`（logo 区）。建议将导航的 h1 改为 div 或 span：

```html
<!-- 原： -->
<!-- <h1 style="font-size: 24px;">AI大模型标书即时生成助手</h1> -->

<!-- 改为： -->
<div class="site-title" aria-hidden="true">AI大模型标书即时生成助手</div>

<!-- 页面主 hero 标题设为唯一 H1 -->
<h1 class="hero-title">AI标书助手，即时生成，高效如蜂</h1>
```

说明：保持页面仅有一个语义 H1，有利于搜索引擎理解主题。

---

## 6. 资源加载建议（性能）
- 将非关键脚本使用 `defer`：
```html
<script src="/source/swiper/swiper-bundle.min.js" defer></script>
<script src="/source/js/common.js" defer></script>
```
- 对关键 CSS 使用压缩版本，或在 head 中 `preload` 关键 CSS：
```html
<link rel="preload" href="/source/index.css" as="style" onload="this.rel='stylesheet'">
<noscript><link rel="stylesheet" href="/source/index.css"></noscript>
```
- 启用服务器端 gzip/Brotli 压缩与合理的 Cache-Control

---

## 7. 测试与上线前检查清单
- [ ] 在 staging 上替换 head 片段并通过 Google Rich Results / Structured Data 测试工具校验 JSON‑LD
- [ ] 用 Lighthouse（移动）跑一次报告，确保性能、可访问性与 SEO 没有回退
- [ ] 检查 sitemap.xml 是否包含主页并提交到 Google Search Console
- [ ] 确认 og:image 在微信/QQ/微博/Telegram/WhatsApp 的分享效果

---

## 8. 提交建议（git）
- 建议分支名：fix/seo-head
- commit message：chore: SEO - add canonical, optimize title/OG/twitter/meta and JSON-LD

---

如需我帮你：
- 生成一个 patch/PR（在仓库内自动修改并提交）
- 或者直接把上面片段拆成单个小补丁文件（方便 review）

我已将本文件保存到：`/workspaces/moltbot_dis/SEO_CHANGELOG.md`。
