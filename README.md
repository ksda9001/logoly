<img align="right" src="https://postimg.aliavv.com/mbp/adpsj.png"/>

# Logoly — online logo generator

[简体中文](README.zh-CN.md) · **English**

![](https://img.shields.io/badge/Deployed%20on-Vercel-9cf) ![GitHub last commit](https://img.shields.io/github/last-commit/bestony/logoly.svg) ![GitHub issues](https://img.shields.io/github/issues/bestony/logoly.svg) ![GitHub stars](https://img.shields.io/github/stars/bestony/logoly.svg?style=social)

**Create stylized text logos in your browser, customize their appearance, and export the result.**

This repository is a copy of the upstream [bestony/logoly](https://github.com/bestony/logoly) project. The badges, screenshots, demo and support links refer to upstream, not a verified deployment of this repository.

## Project overview

- Vue 3, Vite 5, Vue Router, Pinia and Vuetify; see [`package.json`](package.json).
- Routes include horizontal and vertical Pornhub-inspired text-logo styles, OnlyFans-inspired style, and an About page.
- Generator components are in [`src/components/generator/`](src/components/generator/), routing in [`src/router/index.js`](src/router/index.js), and export controls in [`src/components/ExportBtn.vue`](src/components/ExportBtn.vue).
- This is a logo-style generator, not a content-hosting or streaming service. Use exported designs responsibly; the referenced brands are not affiliated with this project.

## Screenshot

![](https://i.loli.net/2019/03/24/5c96e02e97aff.png)

## Features

- generate logo like **PornHub** or **OnlyFans**
- download your own logo in PNG/SVG format
- customize logo color
- customize logo font size

## How to Use

1. open the Logoly website: [https://logoly.pro/](https://logoly.pro/)
2. edit the text in the box
3. change color & font size as you like
4. click the **Export** button to download the image

## Local example and troubleshooting

After `npm run dev`, open the URL printed by Vite. The checked-in routes are `/`, `/vertical-ph`, `/onlyfans`, and `/about` (see the router). Use a text-only example such as “Hello” / “World”, select a layout, adjust size and colors, and use Export to save PNG or SVG. Expect a stylized downloadable logo. If exporting fails, check browser download permissions and font/resources loading, then preview the production build locally with `npm run build` and `npm run preview`. No live site, account or hosted deployment is required. The source includes analytics integration; do not claim that every use is fully offline.

## Upstream TODO (historical)

- share it on Facebook
- customize fonts

## Changelog

See [Changelog](Changelog.md)

## How to Contribute

For those who want to request new features or submit bug reports, click [this link](https://github.com/bestony/logoly/issues/new/choose) to open a new issue.

For those who want to play around with this project, read the `Get Started` section.

At the end of this section, I suggest you read the [Contributing Guide](Contributing.md).

## Requirements

- Node.js

## Get Started

Run from a local checkout with a Node.js/npm version compatible with the package dependencies:

```bash
git clone https://github.com/ksda9001/logoly.git
cd logoly
npm ci
npm run dev
```

Use `npm run build` to create the Vite production build and `npm run preview` to preview it locally. Lint/format scripts are listed in the manifest and can modify files; review staged changes before committing. No hosted deployment is required for a local preview.

## Related Project

- [Logoly.pro MiniProgram](https://github.com/GHLandy/logoly-pro)

## Sponsors

[<img src="https://postimg.aliavv.com/picgo/20190331211014.png" height=40>](http://www.leancloud.app/)

## License

[WTFPL 2](LICENSE)
