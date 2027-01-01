# styayur — 旧 URL 兼容入口

[English](README.md) · [当前主站](https://styayur.co.uk)

浏览项目和文章请前往 [styayur.co.uk](https://styayur.co.uk)。这里保留旧版 GitHub Pages 书签的跳转规则，原书法演示入口会转到 [Calligra](https://styayur.github.io/calligra/)。

## 路由

| 入口 | 目标 | 机制 |
| --- | --- | --- |
| [根目录](https://styayur.github.io/)及 `/index.html` | [styayur.co.uk](https://styayur.co.uk) | JavaScript 保留查询参数和片段，`/index.html` 归一为 `/` |
| `/projects/`、`/writing/` 等旧路径 | [styayur.co.uk](https://styayur.co.uk) 上的同一路径 | `404.html` 中的脚本保留路径、查询参数和片段 |
| [`/calligraphy-studio/`](https://styayur.github.io/calligraphy-studio/) | [Calligra 演示](https://styayur.github.io/calligra/) | 兼容页面跳转时保留查询参数和片段 |

跳转目标的域名固定。访问旧路径时，GitHub Pages 先返回 HTTP 404，随后脚本将浏览器转到主站。主站上不存在的路径仍可能返回 404。

禁用 JavaScript 后，根入口和旧路径回退页会通过 `meta refresh` 自动转到主站首页，原路径、查询参数和片段都会丢失。如果浏览器拦截自动跳转，请点击页面上的首页链接。Calligra 兼容页则会停留在原处，方便你打开文档或演示。

永久撤稿文章在主站保留 404 或 410。转发测试使用示例路径，无需恢复原文或提供替代页面。

## 维护

替代机制验证前请保持仓库可用。其他项目独立部署，仓库改名本身无法保留 Pages 地址。修改路由后检查 HTTPS、备用链接、查询参数和片段。变更目标白名单须经过审查与测试。

在 [Issues](https://github.com/styayur/styayur.github.io/issues) 提交可复现的错误跳转地址，先移除敏感值。安全问题按 [SECURITY.md](SECURITY.md) 私下报告。保留[许可证](LICENSE)及 Git 历史中的渲染器声明。
