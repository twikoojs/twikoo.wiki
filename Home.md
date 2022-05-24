Welcome to the twikoo wiki!

> **这里是与开发 Twikoo 相关的文档，有关如何部署、使用请跳转至 [twikoo.js.org](https://twikoo.js.org/)**

# 本地开发

1. 安装 node.js 14 或以上版本
2. 执行 `npm i -g yarn` 安装 yarn
3. 拉取 twikoo 源代码，进入源代码根目录
4. 执行 `yarn`
5. 执行 `yarn dev`
6. 浏览器打开 `http://localhost:9820` 即可调试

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