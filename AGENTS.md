# AGENTS.md（给自动化编码代理的工作指南）

本仓库是一个较老的 **Eclipse WTP Dynamic Web Project**：Spring MVC + JSP，源码在 `src/`，Web 资源在 `WebContent/`。本文件用于让自动化代理在修改代码时遵循一致的约定，并知道如何验证改动。

## 项目类型与关键约束

- **工程类型**：Eclipse WTP（`.project` / `.classpath` 存在），非 Maven/Gradle（仓库中无 `pom.xml` / `build.gradle`）。
- **运行环境（来自 `.classpath`）**：目标为 **JDK 6**（`jdk6U4`）与 **Tomcat 6.0** 运行时。
- **依赖管理**：本仓库中未见 `WebContent/WEB-INF/lib/`，很多依赖可能来自 Eclipse/Tomcat 运行时或本地手工配置。自动化环境下不保证可直接编译/运行。

## 目录结构速览

- **Java 源码**：`src/com/hfh/**`
  - 常见分层：`bean/`、`dao/`、`service/`、`web/`、`management/**`、`upload/**`
- **配置与资源**：
  - `WebContent/WEB-INF/web.xml`：Servlet/Filter/Listener 配置
  - `WebContent/WEB-INF/springapp-servlet.xml`：Spring MVC（组件扫描、拦截器、视图解析、静态资源映射）
  - `WebContent/WEB-INF/applicationContext.xml`：Spring 根容器（数据源、JdbcTemplate、事务、邮件等）
  - `src/jdbc.properties`：数据库连接参数（MySQL）
  - `src/log4j.properties`：日志配置
  - `src/message_zh.properties` / `src/message_en.properties`：i18n 文案
  - `WebContent/WEB-INF/jsp/`：JSP 视图（含 `management/` 后台页面）

## Web 路由与视图约定

- `web.xml` 中 `DispatcherServlet` 名称为 `springapp`，映射为 `/`，对应 Spring MVC 配置文件：
  - `WebContent/WEB-INF/springapp-servlet.xml`
- 视图解析器（`InternalResourceViewResolver`）：
  - **prefix**：`/WEB-INF/jsp/`
  - **suffix**：`.jsp`
  - 例如返回 `"index"` 会解析到 `/WEB-INF/jsp/index.jsp`
- `springapp-servlet.xml` 包含 `context:component-scan base-package="com.hfh"`：
  - 新增 Controller/Service/DAO 时，优先放在 `com.hfh` 包下并使用注解方式纳入扫描。

## 本地运行/调试（推荐路径：Eclipse）

由于无 Maven/Gradle，最可靠的方式是按 WTP 流程运行：

- **导入项目**：Eclipse → Import → Existing Projects into Workspace（或直接打开工作区）
- **配置运行时**：
  - Target Runtime：Apache Tomcat v6.0（或兼容版本）
  - Project Facets：Dynamic Web Module + Java
  - JRE：尽量使用旧版兼容（至少保证源码级别与依赖兼容）
- **发布到 Tomcat 并启动**：在 Servers 视图添加项目到 Tomcat
- **访问**：
  - 默认欢迎页：`index.jsp`（见 `web.xml` 的 welcome-file）
  - 后台路径通常在 `/management/**`（并有拦截器保护）

> 代理在云端/CI 环境中如果缺少 Tomcat/JDK6/依赖，无法启动属于正常情况；此时以“最小侵入改动 + 静态检查 + 代码审阅”优先。

## 配置说明（数据库 / 邮件 / 日志）

### 数据库

- 连接配置在 `src/jdbc.properties`，由 `applicationContext.xml` 的 `PropertyPlaceholderConfigurer` 读取。
- 使用 `org.apache.commons.dbcp.BasicDataSource` 与 `JdbcTemplate`。

修改 DAO/SQL 时的约束：

- 避免引入新的 SQL 方言特性（默认假设 MySQL）。
- 注意字符集与连接参数（`jdbc.url` 已包含 UTF-8 参数）。

### 邮件

- 邮件 Bean 在 `WebContent/WEB-INF/applicationContext.xml` 的 `mailSender`。
- **注意：仓库当前包含明文邮件凭证**。代理不得新增/扩散新的明文凭证；若修改相关代码，请优先引导改为环境变量/外部配置注入。

### 日志

- `src/log4j.properties` 使用 `${log.home}` 作为日志目录：
  - 运行时通常需要在 Tomcat 启动参数里设置 `-Dlog.home=/path/to/logs`（否则可能无法创建文件 appender）。
- 默认 rootLogger 为 `DEBUG`（可能较吵，修改前先确认需求）。

## 变更指导（代理工作方式）

- **优先小改动**：保持现有 Spring/JSP 结构不变，避免大范围重构（该项目年代较久，升级成本高）。
- **避免新增依赖**：
  - 若必须新增 jar，通常应放入 `WebContent/WEB-INF/lib/` 并同步更新 Eclipse classpath/部署路径；但当前仓库未包含该目录，新增依赖需非常谨慎。
- **编码风格**：
  - 保持现有命名/分层习惯（Controller/Service/Dao/RowMapper 等）。
  - JSP/Controller 之间的 view name 约定保持一致，避免拼写大小写不一致导致 404。
- **国际化**：
  - 文案优先落在 `message_zh.properties` / `message_en.properties`，并通过 `messageSource` 使用。

## 最小验证清单（提交前自检）

在无法完整启动 Tomcat 的环境下，至少完成：

- **配置一致性**：新增的 Controller/Bean 位于 `com.hfh` 包下可被扫描；新增 JSP 放在 `WebContent/WEB-INF/jsp/` 下并与 view name 匹配。
- **无明显破坏性改动**：不要更改 `web.xml` 的 servlet mapping（除非明确需要）。
- **敏感信息检查**：
  - 不要提交新的密码/密钥/Token。
  - 如果发现现有明文凭证相关改动被触发，应在 PR/变更说明里提示需要轮换与迁移到外部配置。

