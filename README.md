# Housekeeping 🧹

> 基于 unibest 跨平台开发体系的高品质现代家政生活服务移动端应用。

[![Vue 3](https://img.shields.io/badge/Vue-3.4-brightgreen?style=flat-square&logo=vuedotjs)](https://vuejs.org/)
[![Vite](https://img.shields.io/badge/Vite-5.2-purple?style=flat-square&logo=vite)](https://vitejs.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.8-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![UnoCSS](https://img.shields.io/badge/UnoCSS-Atomic-yellow?style=flat-square)](https://unocss.dev/)
[![Wot Design Uni](https://img.shields.io/badge/UI-Wot%20Design%20Uni-red?style=flat-square)](https://wot-design-uni.netlify.app/)
[![License](https://img.shields.io/badge/license-MIT-blue?style=flat-square)](LICENSE)

---

## 📖 项目简介

**Housekeeping** 是一套专注于家政保洁、居家养老、上门维修等现代生活生活服务场景的跨端移动应用。

前端采用业界领先的跨平台架构方案，一份代码同时编译运行于 **微信小程序、支付宝小程序、抖音小程序、H5、Android 与 iOS**，兼备极致的开发体验与运行性能。

---

## ✨ 核心特性

- ⚡ **现代化技术底座**：基于 Vue 3 + Vite 5 + TypeScript 5.8 驱动，冷启动秒开，毫秒级 HMR 模块热替换。
- 🎨 **原子化样式与轻量组件**：
  - 集成 **UnoCSS** 高性能原子化 CSS 引擎，自动按需编译。
  - 集成 **Wot Design Uni** 移动端组件库，开箱即用。
- 🌐 **高可靠网络请求层**：
  - 基于 **Alova** 轻量级请求库（搭载 Uni-app 专属适配器），支持开箱即用的请求缓存与防抖节流。
- 📦 **自动化路由与自动导入**：
  - `vite-plugin-uni-pages` 自动根据目录结构生成 `pages.json` 路由表。
  - `unplugin-auto-import` 自动引入 Vue 与 Pinia API，无需手动繁琐 `import`。
- 📱 **完备的分页与滚动增强**：
  - 内置 `z-paging` 高性能下拉刷新与虚拟滚动分页组件。
- 🛡️ **严格的代码规范工程**：
  - ESLint 9 + TypeScript 强类型校验 + Commitlint + Husky 代码提交拦截。

---

## 🛠️ 技术栈清单

| 分类 | 技术选型 | 说明 |
| :--- | :--- | :--- |
| **基础框架** | Uni-app + Vue 3 | 跨平台移动端解决方案 |
| **构建工具** | Vite 5.2 | 新一代前端构建引擎 |
| **开发语言** | TypeScript 5.8 | 静态类型安全保障 |
| **状态管理** | Pinia 2.0 | 轻量级状态管理方案（支持持久化） |
| **UI 组件库** | Wot Design Uni | 全端高质量 Uni-app 组件库 |
| **样式方案** | UnoCSS + SCSS | 原子化 CSS 引擎 |
| **请求工具** | Alova 3.3 | 针对 Uni-app 优化的轻量请求库 |
| **分页滚动** | z-paging 2.8 | 高性能虚拟滚动分页组件 |

---

## 🚀 快速启动与开发

### 1. 安装 pnpm 与项目依赖

```bash
# 必须使用 pnpm 包管理器
pnpm install
```

### 2. 本地开发调试

```bash
# 启动 H5 网页端调试
pnpm dev:h5

# 启动 微信小程序 调试（输出至 dist/dev/mp-weixin，使用微信开发者工具打开）
pnpm dev:mp-weixin

# 启动 支付宝小程序 调试
pnpm dev:mp-alipay

# 启动 App (Android/iOS) 调试
pnpm dev:app
```

### 3. 项目打包与交付

```bash
# 构建 H5 生产产物
pnpm build:h5

# 构建 微信小程序 生产产物
pnpm build:mp-weixin

# 构建 Android / iOS App 生产产物
pnpm build:app
```

---

## 📁 目录结构说明

```text
├── src/
│   ├── components/       # 公共自定义业务组件
│   ├── layouts/          # 页面布局模版
│   ├── pages/            # 页面视图（根据文件路径自动生成路由）
│   │   ├── index/        # 首页
│   │   ├── order/        # 订单中心
│   │   └── user/         # 个人中心
│   ├── service/          # API 接口服务定义（Alova）
│   ├── store/            # Pinia 全局状态管理
│   ├── static/           # 图片、图标等静态资产
│   ├── App.vue           # 应用入口主组件
│   └── main.ts           # 应用初始化脚本
├── vite.config.ts        # Vite 插件与构建配置
├── uno.config.ts         # UnoCSS 原子化配置
└── package.json          # 依赖与命令配置
```

---

## 📄 开源协议

本项目遵循 [MIT 协议](LICENSE) 开源。
