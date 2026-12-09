# Sarom's Blog

Sarom Chars 的个人技术博客，记录学习、开发与思考。文章涵盖计算机安全、密码学、浏览器机制、人工智能和大语言模型等主题。

**[访问博客](https://www.saromchars.tech/)** · [全部文章](https://www.saromchars.tech/posts/) · [文章归档](https://www.saromchars.tech/archives/) · [RSS 订阅](https://www.saromchars.tech/rss.xml)

## 阅读入口

| 想做什么 | 入口 |
| --- | --- |
| 阅读最近文章 | [博客首页](https://www.saromchars.tech/) |
| 浏览全部文章 | [文章列表](https://www.saromchars.tech/posts/) |
| 按主题浏览 | [标签](https://www.saromchars.tech/tags/) |
| 按时间回看 | [归档](https://www.saromchars.tech/archives/) |
| 查找关键词 | [站内搜索](https://www.saromchars.tech/search/) |
| 了解作者 | [关于](https://www.saromchars.tech/about/) |
| 在阅读器中订阅 | [RSS](https://www.saromchars.tech/rss.xml) |

## 仓库内容

本仓库保存博客的静态发布产物，由 Astro 构建后部署到 GitHub Pages，并通过 `www.saromchars.tech` 提供访问。

| 路径 | 内容 |
| --- | --- |
| [index.html](../index.html) | 博客首页 |
| [posts/](../posts/) | 文章页面与文章列表 |
| [archives/](../archives/) / [tags/](../tags/) | 时间归档与标签页面 |
| [search/](../search/) / [pagefind/](../pagefind/) | 搜索页面与静态搜索索引 |
| [articles/](../articles/) / [diagrams/](../diagrams/) | 随站点发布的文章资料与图示 |
| [_astro/](../_astro/) | 构建后的页面资源 |
| [rss.xml](../rss.xml) | RSS 订阅源 |
| [CNAME](../CNAME) | 自定义域名配置 |

博客源码在独立项目中维护；这里用于分发可直接访问的静态站点。历史文章地址也保留在发布目录中。

## 本地预览

安装 Git 与 Python 3 后执行：

```sh
git clone https://github.com/SaromChars/SaromChars.github.io.git
cd SaromChars.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

打开 <http://127.0.0.1:8000/>。阅读和本地预览可直接使用本仓库中的静态文件。

## 交流与反馈

文章内容有误、链接失效或站点显示异常时，欢迎提交 [Issue](https://github.com/SaromChars/SaromChars.github.io/issues)，附上文章链接和具体问题。

作者：[SaromChars](https://github.com/SaromChars)。文章版权及第三方内容署名以对应页面标注为准。
