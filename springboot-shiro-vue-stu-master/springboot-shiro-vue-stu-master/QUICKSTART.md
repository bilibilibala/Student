# springboot-shiro-vue-stu 快速运行指南

## 前置要求

- JDK 1.8 (与当前 Spring Boot 1.5.9 匹配)
- Maven 3.5+
- MySQL 5.7/8.0 (依赖驱动为 8.0.11)
- 已创建数据库 `boot_shiro_vue_stu`

## 初始化数据库

```powershell
# 进入后端项目资源目录
cd springboot-shiro-vue-stu-master/springboot-shiro-vue-stu-master/src/main/resources
# 使用图形工具或命令导入脚本 boot_shiro_vue_stu.sql
```

手动命令方式（示例，需已登录 mysql shell）：
```sql
SOURCE /绝对路径/boot_shiro_vue_stu.sql;
```

## 配置修改

编辑 `application.yml` 若需调整：
```yaml
spring:
  datasource:
    url: jdbc:mysql://localhost:3306/boot_shiro_vue_stu?serverTimezone=UTC&useUnicode=true&characterEncoding=utf-8&useSSL=false
    username: root
    password: <修改为你的密码>
```
可拆分属性到 `application-dev.yml` 并使用启动参数：
```powershell
mvn spring-boot:run -Dspring-boot.run.profiles=dev
```

## 启动后端

```powershell
cd springboot-shiro-vue-stu-master/springboot-shiro-vue-stu-master
# 编译 + 单元测试（若后续添加）
mvn clean package -DskipTests
# 运行
java -jar target/spring-shiro-vue-stu-1.0-SNAPSHOT.jar
# 或直接
mvn spring-boot:run
```

默认端口：`8089`。

## 接口联调注意

前端当前在 `src/utils/http.js` 写死：
```js
baseURL: 'http://192.168.43.152:8089/'
```
若后端本机运行，请改为：
```js
baseURL: 'http://localhost:8089/'
```

## 一键组合启动脚本 (PowerShell 示例)

```powershell
# 变量
$BACKEND = "springboot-shiro-vue-stu-master/springboot-shiro-vue-stu-master"
$FRONTEND = "boot-shiro-vue-stu-client-master/boot-shiro-vue-stu-client-master"

# 后端启动
cd $BACKEND
mvn clean package -DskipTests
Start-Process -FilePath "java" -ArgumentList "-jar target/spring-shiro-vue-stu-1.0-SNAPSHOT.jar" -WindowStyle Minimized

# 前端启动
cd ../../$FRONTEND
if (!(Test-Path node_modules)) { npm install }
(Get-Content src/utils/http.js) -replace "192.168.43.152", "localhost" | Set-Content src/utils/http.js
npm run dev
```

## 常见问题

| 问题 | 说明 | 解决 |
|------|------|------|
| 启动时驱动异常 | MySQL 版本与驱动不匹配 | 升级/降级驱动版本与服务端保持一致 |
| 中文乱码 | 数据库未使用 UTF8MB4 | 修改库字符集并检查 JDBC URL 参数 |
| 端口占用 8089 | 其他进程占用 | 修改 `server.port` 或释放端口 |
| 登录跨域失败 | 前端直接访问后端 | 添加 CORS 过滤器或使用代理 |
| 权限 401/403 | Shiro 会话/角色未正确分配 | 查看角色授权逻辑与数据库数据 |

## 后续增强建议

- 添加 `src/test/java` 单元与集成测试
- 使用 SpringDoc/OpenAPI 生成接口文档
- 敏感信息改为环境变量或使用 Jasypt 加密
- 升级到 Spring Boot 2.x 后再逐步升级其他依赖
