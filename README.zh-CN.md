# styayur — 旧 URL 兼容入口

[English](README.md) · [当前主站](https://styayur.co.uk)

浏览项目和文章请前往 [styayur.co.uk](https://styayur.co.uk)。这里保留旧版 GitHub Pages 书签的跳转规则，原书法演示入口会转到 [Calligra](https://styayur.github.io/calligra/)。

## 路由

| 入口 | 目标 | 机制 |
| --- | --- | --- |
| [根目录](https://styayur.github.io/)及 `/index.html` | [styayur.co.uk](https://styayur.co.uk) | JavaScript 保留 query/fragment；`/index.html` 归一为 `/` |
| `/projects/`、`/writing/` 等旧路径 | [styayur.co.uk](https://styayur.co.uk) 上的同一路径 | 最小 `404.html` 浏览器回退保留路径、query 和 fragment |
| [`/calligraphy-studio/`](https://styayur.github.io/calligraphy-studio/) | [Calligra 演示](https://styayur.github.io/calligra/) | 兼容页面跳转时保留 query/hash |

目标主机固定。旧路径由 GitHub Pages 先返回 HTTP 404，再由脚本跳转。禁用 JavaScript 时，根入口和旧路径回退页指向主站首页，Calligra 兼容页保留说明、文档和演示链接。动态保留路径、查询参数和片段需要 JavaScript。主站上不存在的路径仍可能返回 404。

永久撤稿文章在主站保留 404 或 410。转发测试使用示例路径，无需恢复原文或提供替代页面。

## 维护

替代机制验证前请保持仓库可用。其他项目独立部署，仓库改名本身无法保留 Pages 地址。修改路由后检查 HTTPS、备用链接、查询参数和片段。变更目标白名单须经过审查与测试。

在 [Issues](https://github.com/styayur/styayur.github.io/issues) 提交可复现的错误跳转地址，先移除敏感值。安全问题按 [SECURITY.md](SECURITY.md) 私下报告。保留[许可证](LICENSE)及 Git 历史中的渲染器声明。
