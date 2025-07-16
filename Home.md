Welcome to the twikoo wiki!

> **这里是与开发 Twikoo 相关的文档，有关如何部署、使用请跳转至 [twikoo.js.org](https://twikoo.js.org/)**

# 本地开发

1. 安装 node.js 14 或以上版本
2. 执行 `npm i -g yarn` 安装 yarn
3. 拉取 twikoo 源代码，进入源代码根目录
4. 执行 `yarn`
5. 执行 `yarn dev`
6. 浏览器打开 `http://localhost:9820` 即可调试
7. 执行 `yarn build` 即可编译打包，最终产物在 `dist` 目录中

# 文档本地预览

1. 安装 node.js 14 或以上版本
2. 执行 `npm i -g yarn` 安装 yarn
3. 拉取 twikoo 源代码，进入源代码根目录
4. 执行 `cd docs`
5. 执行 `yarn`
6. 执行 `yarn docs:dev`
7. 浏览器打开 `http://localhost:8080` 即可调试

# 修改文档本地预览端口号

编辑 `docs/.vuepress/config.js`，在 `module.exports = {` 后面加一行 `port: 9821,`

# 云函数代码调试

腾讯云云函数暂时无法调试，Vercel function 调试请 [参考 vercel CLI 文档](https://vercel.com/docs/cli#commands/dev)

# Vercel 一键部署无法选择 git scope 且无法输入 repository name 临时解决方案

以下几种解决方法，选择其一即可——

1. 使用 Microsoft Edge 以外的浏览器。
1. 关闭 `增强 Web 安全性` 功能。
1. 添加 `[*.]vercel.com` 到例外。
1. 手动部署。
    1. fork twikoo 仓库
    1. 在 https://vercel.com/dashboard 中点击 new project
    1. 在左侧选择刚刚 fork 的 twikoo 仓库，点击 import
    1. 点击 ROOT DIRECTORY 右侧的 edit，依次选择 src、vercel-min
    1. 点击 Environment Variables，把数据库地址（`MONGODB_URI`）配进去
    1. 点击 deploy
