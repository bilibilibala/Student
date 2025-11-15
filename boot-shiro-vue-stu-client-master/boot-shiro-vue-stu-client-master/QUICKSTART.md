# boot-shiro-vue-stu-client 快速运行指南

## 前置要求
- Node.js >= 14（旧依赖亦兼容 10/12，但建议使用长期维护版）
- npm 或 cnpm
- 后端服务已在本地或可访问服务器运行，端口默认 8089

## 安装与启动
```powershell
# 进入前端项目目录
cd boot-shiro-vue-stu-client-master\boot-shiro-vue-stu-client-master

# 安装依赖（如国内网络慢可用 cnpm 或 npm --registry）
npm install

# 启动开发服务（默认 http://localhost:8080 ）
npm run dev

# 构建生产包（输出到 dist/）
npm run build
```

## 接口地址配置
当前在 `src\utils\http.js` 中写死：
```js
baseURL: 'http://192.168.43.152:8089/'
```
若后端在本机：修改为
```js
baseURL: 'http://localhost:8089/'
```
可以将该地址提取为环境变量：编辑 `config\dev.env.js` 与 `config\prod.env.js`，添加：
```js
module.exports = {
  NODE_ENV: '"development"',
  VUE_APP_API_BASE: '"http://localhost:8089/"'
}
```
然后在 `http.js` 中使用：
```js
baseURL: process.env.VUE_APP_API_BASE
```

## 常见问题
| 问题 | 处理 |
|------|------|
| node-sass 安装失败 | 升级到 `sass`： `npm install sass sass-loader@^10 -D` 并修改 loader 配置 |
| 端口占用 | 修改 `config\index.js` 中 `dev.port` |
| 跨域问题 | 确认后端允许 `Origin` 或使用 Nginx 代理 |
| 依赖过旧安全警告 | 分批升级；先锁定版本运行，通过后再重构 webpack 到 v5 |

## 一键启动脚本 (PowerShell)
```powershell
# 变量
$CLIENT_DIR = "boot-shiro-vue-stu-client-master/boot-shiro-vue-stu-client-master"

cd $CLIENT_DIR
if (!(Test-Path node_modules)) { npm install }
# 替换 baseURL 为 localhost (仅示例，不会覆盖已有自定义)
(Get-Content src/utils/http.js) -replace "192.168.43.152", "localhost" | Set-Content src/utils/http.js
npm run dev
```

## 后续建议
- 引入 .editorconfig 和 ESLint 统一代码风格
- 抽离 baseURL 到环境变量，避免硬编码 IP
- 添加最小单元测试（Jest + @vue/test-utils）
