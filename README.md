# 国豪野史

<div align="center"><img alt="Checks: static site" src="https://img.shields.io/github/actions/workflow/status/GPDdev/ghc.hachile.org/verify.yml?label=checks"><img alt="License: CC BY-NC-SA 4.0" src="https://img.shields.io/badge/license-CC%20BY--NC--SA%204.0-green"><img alt="Language: HTML and JavaScript" src="https://img.shields.io/badge/language-HTML%20%2F%20JavaScript-orange"></div>

同济大学国豪书院的非官方网络志书，记录正史、校园野史与共同记忆。每篇专题均标注史料置信度。

网站以零依赖的 HTML、CSS 和 JavaScript 编写，由 GitHub Pages 托管：

**<https://ghc.hachile.org>**

## 目录

- [本地预览](#本地预览)
- [内容与检查](#内容与检查)
- [史料编辑](#史料编辑)
- [参与贡献](#参与贡献)
- [许可证与联系](#许可证与联系)

## 本地预览

```bash
python -m http.server 8000 --directory docs
```

也可以使用任意静态文件服务器打开 `docs` 目录。

## 内容与检查

- 页面：[docs/index.html](docs/index.html)
- 样式：[docs/styles.css](docs/styles.css)
- 交互与搜索：[docs/app.js](docs/app.js)
- 条目资料：[docs/data.json](docs/data.json)
- 匿名化群史：[docs/group-history.json](docs/group-history.json)
- 官网事件索引：[docs/events.json](docs/events.json)

站点现有34篇野史，包含27篇群聊材料整理，以及199条官网事件索引。原始聊天JSON、成员账号、照片和录取材料不随网站上传。

同步国豪书院官网“书院动态”：

```bash
node scripts/sync-events.mjs
```

```bash
node scripts/check.mjs
```

GitHub Pages 从 `main` 的 `docs/` 发布，`docs/CNAME` 保存自定义域名。文章路由使用 `#/entry/<slug>`，事件路由使用 `#/event/<id>`；没有服务端API，也不需要安装MediaWiki才能运行静态站。

## 史料编辑

| 字段 | 用途 |
| --- | --- |
| `slug`、`title`、`summary` | 稳定链接、标题和列表摘要 |
| `sections` | 分段正文，每节包含标题与段落数组 |
| `confidence`、`confidenceNote` | 证据等级及适用范围 |
| `sources` | 可公开访问的参考链接与发布者 |
| `provenance` | 单篇材料说明，优先于群史文件的默认来源 |

详细条目应交代背景、可核对的时间节点、经过与结果。对跨群消息，应区分当前群的发言、他群转发、反串与原图缺失。材料没有记录的后续不补写；围观群的导出不能当成争议群的完整独立记录。

条目应提供可核验来源，并区分“正史”“较可信”“有争议”和“待考”。不收录私人联系方式、课表、行程或没有可靠来源的敏感指控。

## 参与贡献

欢迎通过 [Issues](https://github.com/GPDdev/ghc.hachile.org/issues) 或联系邮箱提交勘误。请提供能够核对的日期与材料，不在公开Issue中上传原始聊天记录或私人证件。

## 许可证与联系

本站与同济大学及国豪书院官方无关。原创内容采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.zh-hans) 许可。

许可证见 [LICENSE](LICENSE)；第三方文章、标识与保留的MediaWiki部署参考遵守各自授权。原始群聊材料的权利不因整理成本站文章而转移。

运营：微信公众号“同济大学未来技术班非官方”；国豪野史 QQ 交流群：1109714588；联系与勘误：<anontjer@outlook.com>。
