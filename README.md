# styayur — legacy URL compatibility

[简体中文](README.zh-CN.md) · [Current website](https://styayur.co.uk)

This repository keeps old GitHub Pages URLs usable. It is a minimal redirect entry, not an independently maintained portfolio or the production website source.

## Routes

| Entry | Destination | Mechanism |
| --- | --- | --- |
| [Root](https://styayur.github.io/) and `/index.html` | [styayur.co.uk](https://styayur.co.uk) | JavaScript redirect preserves query/fragment; `/index.html` normalizes to `/` |
| Old paths such as `/projects/` or `/writing/` | Same path on [styayur.co.uk](https://styayur.co.uk) | Minimal `404.html` browser fallback preserves path/query/fragment |
| [`/calligraphy-studio/`](https://styayur.github.io/calligraphy-studio/) | [Calligra demo](https://styayur.github.io/calligra/) | Compatibility page preserves query/hash while redirecting |

The destination host is fixed. GitHub Pages serves missing paths with HTTP 404 before the script redirects. Without JavaScript, the root and missing-path fallbacks link to the homepage and the Calligra page stays readable with links to documentation and the interactive demo. Dynamic path, query and fragment forwarding requires JavaScript. A forwarded path may still be missing on the destination site.

Permanently withdrawn articles keep their missing-path status (404 or 410) on the main site. Verify forwarding with synthetic paths. No live article or replacement is required.

## Maintenance

Keep this repository available until a replacement has been tested. Other projects deploy independently. Renaming a repository alone cannot preserve its Pages URLs. Verify HTTPS, the fallback links and query and fragment handling after route changes. Review and test any change to the destination allowlist.

Report broken redirects in [Issues](https://github.com/styayur/styayur.github.io/issues) with a reproducible URL stripped of sensitive values. Use [SECURITY.md](SECURITY.md) for private reports. Preserve the [license](LICENSE) and historical renderer notices in Git history.
