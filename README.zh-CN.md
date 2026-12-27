# Logoly — 在线文字 Logo 生成工具

**简体中文** · [English](README.md)

<img align="right" src="https://postimg.aliavv.com/mbp/adpsj.png" alt="Logoly logo preview"/>

在浏览器中输入文字、选择版式、编辑颜色和字号，即可将设计导出 PNG/SVG。它是文字 Logo 风格生成器，不是成人内容、媒体托管或视频服务。

本仓库保留 [bestony/logoly 上游项目](https://github.com/bestony/logoly)。[原站点演示](https://logoly.pro/)、历史徽章、截图与支持渠道均来自上游，不表示本仓库的部署已经验证。

![原项目界面](https://i.loli.net/2019/03/24/5c96e02e97aff.png)

## 功能

- 横向和竖向 PornHub 风格文字标志、OnlyFans 风格文字标志。
- 可自定义输入文字、Logo 颜色与字号。
- 导出 PNG 或 SVG。
- Vue 3、Vite 5、Vue Router、Pinia 和 Vuetify 前端；实现见 [package.json](package.json)。

有关品牌与商标并不代表授权或隶属关系；对输出的设计和使用负责。

## 本地运行

安装与项目依赖兼容的 Node.js/npm，运行：

```bash
git clone https://github.com/ksda9001/logoly.git
cd logoly
npm ci
npm run dev
```

打开 Vite 日志显示的本地网址。已配置首页 `/`、竖版 `/vertical-ph`、OnlyFans 风格 `/onlyfans`、关于 `/about`（见 [路由](src/router/index.js)）。在界面中输入例如 Hello 与 World 两段文字，选择布局，修改字号/颜色，再点击 Export 选择 PNG 或 SVG。预期得到一个可以下载的风格化文字 Logo。若下载失败，先确认浏览器下载权限和外部字体、资源加载情况。

生产构建与本机预览：

```bash
npm run build
npm run preview
```

构建后的静态资源可在本地预览，不需要直接发布。源码含统计集成，不能据此承诺全部资源离线或无网络请求。

## 源码导航

| 路径 | 用途 |
| --- | --- |
| [src/components/generator/](src/components/generator/) | 各生成器版式组件 |
| [src/router/index.js](src/router/index.js) | 页面路由 |
| [src/components/ExportBtn.vue](src/components/ExportBtn.vue) | 导出按钮 |
| [package.json](package.json) | 依赖、编译与格式化命令 |

格式化和 lint 脚本可能修改源码，提交前检查差异。本次文档更新没有重新构建或实际下载图片。

## 上游计划与资料

原有 TODO：Facebook 分享、自定义字体，属于历史计划，不表示现已完成。

- [更新记录](Changelog.md)
- [贡献指南](Contributing.md)
- [上游问题反馈](https://github.com/bestony/logoly/issues/new/choose)
- [小程序相关项目](https://github.com/GHLandy/logoly-pro)
- 上游赞助：[LeanCloud](http://www.leancloud.app/)

## 许可

[WTFPL 2](LICENSE)，保留上游署名。
