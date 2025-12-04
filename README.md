# Drawnix 项目概要

## 核心定位
- 开源白板 SaaS，基于 Plait 框架，支持思维导图、流程图、自由画笔等场景，核心以 React 组件形式提供。
- 技术栈：Nx 管理的单仓工作区，React 19 + Vite + TypeScript + SCSS；插件化架构可扩展工具与富文本能力。
- 形态：官方站点（apps/web）与 npm 包 `@drawnix/drawnix`，支持在其他 React 应用中嵌入。

## 功能亮点
- 图元类型与工具：思维导图、流程图、箭头、文本、图片、自由画笔/橡皮擦、标注链接等。
- 交互体验：撤销/重做/复制/粘贴、快捷键体系（含触控防误触处理）、缩放/平移的无限画布、主题切换、移动端适配与新手教程。
- 扩展能力：插件体系覆盖绘图、分组、Mind 扩展、自由画、铅笔模式、文本链接、热键与国际化；支持 Mermaid 转流程图、Markdown 转思维导图。
- 数据与导出：浏览器自动保存画布，支持导出 PNG/JPG/JSON(.drawnix) 与 JSON 导入。

## 代码结构
- `apps/web`：官方 Web 应用，负责启动页面、教程提示、本地存储与整体样式，Vite 构建。
- `packages/drawnix`：白板核心 React 组件，组合 Plait 插件、工具栏、弹窗、国际化、快捷键等。
- `packages/react-board`：基于 Plait 的 SVG 画板视图层，处理 viewport、渲染宿主与指针事件。
- `packages/react-text`：Slate 富文本渲染/编辑插件，实现文本节点的输入、快捷键与样式。
- 其他：`dist` 为构建产物，`scripts` 包含版本发布与发布脚本，`Dockerfile` 生成静态站点镜像。

## 开发与运行
- 安装/启动：`npm install` 后 `npm run start`（Nx serve web，默认 7200 端口）。
- 质量工具：`npm run lint` 统一 ESLint，`npm run test` 运行 Nx/Vitest/Jest。
- 构建/发布：`npm run build` 或 `npm run build:web` 输出到 `dist/apps/web`；`npm run release` 生成版本号与 changelog，`npm run pub` 构建后发布包。
- 部署：Cloudflare Pages 配置见 `CFPAGE-DEPLOY.md`；也可使用 `docker pull pubuzhixing/drawnix:latest` 或仓库自带 Dockerfile 打包静态资源。

## 关键依赖
- Plait 系列（core/common/draw/mind/layouts/text-plugins）提供图元、布局与插件体系。
- Slate（文本编辑）、floating-ui（浮层定位）、localforage（浏览器持久化）、ahooks/classnames 等前端基础库。

## 版本与更新
- `CHANGELOG.md` 记录 0.4.0-0 起的修复与特性，包括触控文本编辑、箭头标记、橡皮擦、国际化与移动端交互改进等。
