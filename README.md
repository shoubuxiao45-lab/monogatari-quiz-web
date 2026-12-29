# 怪异·记忆｜物语系列冷知识测验

[在线答题 ↗](https://shoubuxiao45-lab.github.io/monogatari-quiz-web/)

题目整理自「物语系列 B 萌群第七届冷知识竞赛」，涵盖动画和小说。每轮从 51 道题中随机抽取 30 道，同一轮不重复，每题的三个选项也会随机排序。

点击选项或按数字键 `1`、`2`、`3` 作答。选定后立即显示对错和正确答案，按 `Enter` 继续。答完后可以查看得分、正确率和称号，展开错题对照自己的选择与正确答案，或再抽 30 题。

## 本地运行

只想离线答题，下载仓库后用浏览器打开 [docs/index.html](docs/index.html) 即可。题库、样式和脚本都已内嵌，无需安装依赖。

开发 React 版需要 Node.js 22.13.0 或更高版本。在仓库根目录运行以下命令，然后打开终端显示的本地地址。

```sh
npm install
npm run dev
```

`npm run build` 构建 [vinext](https://github.com/cloudflare/vinext) 应用。开发和构建脚本使用 Unix 风格的环境变量赋值，Windows 用户可在 WSL 中运行。

## 更新 GitHub Pages

React 版和静态版共用 [题库](app/questions.ts) 和 [样式](app/globals.css)。两版分别在 [app/page.tsx](app/page.tsx) 和 [github-pages/app.js](github-pages/app.js) 实现答题交互。修改交互时请同步检查两处，单独修改 React 页面不会影响在线演示。

1. 修改题库、样式、[静态模板](github-pages/template.html) 或静态版脚本。
2. 在仓库根目录运行 `npm run build:pages`，重新生成 `docs/index.html` 和 `docs/.nojekyll`。这一步只用到 Node.js 内置模块。
3. 打开 `docs/index.html`，检查抽题、作答和错题回顾。将源码和生成的文件一起提交到 `main` 分支。GitHub Pages 从该分支的 `/docs` 目录发布。

现有的 `npm test` 仍检查初始模板的加载占位页，尚未覆盖测验流程。

## 可选的 Sites 配置

当前测验无需登录或数据库。[Sites 配置](.openai/hosting.json) 中的 D1 和 R2 均未启用。如需在 Sites 上扩展登录功能，请使用 [身份验证辅助函数](app/chatgpt-auth.ts)，并将依赖用户身份的服务端页面设为 `force-dynamic`。登录、退出和回调路径由平台管理，工作区访问权限需另行配置。
