# styayur — legacy URL compatibility

[简体中文](README.zh-CN.md) · [Current website](https://styayur.co.uk)

For projects and writing, visit [styayur.co.uk](https://styayur.co.uk). This repository keeps older GitHub Pages bookmarks working and redirects the original calligraphy demo to [Calligra](https://styayur.github.io/calligra/).

## Routes

| Entry | Destination | Mechanism |
| --- | --- | --- |
| [Root](https://styayur.github.io/) and `/index.html` | [styayur.co.uk](https://styayur.co.uk) | JavaScript redirect preserves query/fragment; `/index.html` normalizes to `/` |
| Old paths such as `/projects/` or `/writing/` | Same path on [styayur.co.uk](https://styayur.co.uk) | Minimal `404.html` browser fallback preserves path/query/fragment |
| [`/calligraphy-studio/`](https://styayur.github.io/calligraphy-studio/) | [Calligra demo](https://styayur.github.io/calligra/) | Compatibility page preserves query/hash while redirecting |

The destination host is fixed. GitHub Pages serves missing paths with HTTP 404 before the script redirects. The destination site may also return 404 if the path is missing there.

With JavaScript disabled, the root and missing-path pages use a meta refresh to open the homepage. The original path, query and fragment are lost. If the browser blocks automatic redirects, follow the homepage link. The Calligra compatibility page stays open and offers links to the documentation and demo.

Permanently withdrawn articles keep their missing-path status (404 or 410) on the main site. Verify forwarding with synthetic paths. No live article or replacement is required.

## Maintenance

Keep this repository available until a replacement has been tested. Other projects deploy independently. Renaming a repository alone cannot preserve its Pages URLs. Verify HTTPS, the fallback links and query and fragment handling after route changes. Review and test any change to the destination allowlist.

Report broken redirects in [Issues](https://github.com/styayur/styayur.github.io/issues) with a reproducible URL stripped of sensitive values. Use [SECURITY.md](SECURITY.md) for private reports. Preserve the [license](LICENSE) and historical renderer notices in Git history.
