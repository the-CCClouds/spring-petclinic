# Spring PetClinic 示例应用 [![构建状态](https://github.com/spring-projects/spring-petclinic/actions/workflows/maven-build.yml/badge.svg)](https://github.com/spring-projects/spring-petclinic/actions/workflows/maven-build.yml)[![构建状态](https://github.com/spring-projects/spring-petclinic/actions/workflows/gradle-build.yml/badge.svg)](https://github.com/spring-projects/spring-petclinic/actions/workflows/gradle-build.yml)

> 本项目基于 [spring-petclinic](https://github.com/spring-projects/spring-petclinic) 搬运，遵循其开源协议（Apache-2.0）。

> 一个经典示例应用，展现了Spring Boot的基础用法。文档和示例齐全，是Spring官方示范系列的一部分。非常适合拿来做模板或快速启动项目。

[![在 Gitpod 中打开](https://gitpod.io/button/open-in-gitpod.svg)](https://gitpod.io/#https://github.com/spring-projects/spring-petclinic) [![在 GitHub Codespaces 中打开](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&repo=7517918)

## 通过一些图表理解 Spring Petclinic 应用

[查看演示文稿](https://speakerdeck.com/michaelisvy/spring-petclinic-sample-application)

## 本地运行 Petclinic

Spring Petclinic 是一个使用 [Spring Boot](https://spring.io/guides/gs/spring-boot) 构建的应用，支持 [Maven](https://spring.io/guides/gs/maven/) 或 [Gradle](https://spring.io/guides/gs/gradle/)。你可以打包成 jar 文件并在命令行中运行（适用于 Java 17 及以上版本）：

```bash
git clone https://github.com/spring-projects/spring-petclinic.git
cd spring-petclinic
./mvnw package
java -jar target/*.jar
```

（在 Windows 上，或者如果你的 shell 无法展开通配符，你可能需要在命令末尾显式指定 JAR 文件名。）

然后你可以在 <http://localhost:8080/> 访问 Petclinic。

<img width="1042" alt="petclinic-screenshot" src="https://cloud.githubusercontent.com/assets/838318/19727082/2aee6d6c-9b8e-11e6-81fe-e889a5ddfded.png">

你也可以直接通过 Maven 使用 Spring Boot 插件运行。这样的话，你在项目中所做的更改会立即生效（Java 源文件的更改仍需编译，大多数人会使用 IDE 完成这一点）：

```bash
./mvnw spring-boot:run
```

> 注意：如果你更喜欢使用 Gradle，可以通过 `./gradlew build` 构建应用，JAR 文件会生成在 `build/libs` 目录下。


## 构建容器

本项目没有提供 `Dockerfile`。你可以使用 Spring Boot 的构建插件生成容器镜像（需要本地有 docker daemon）：

```bash
./mvnw spring-boot:build-image
```

## 如果你发现了 bug 或有改进建议

我们的 issue 跟踪器在 [这里](https://github.com/spring-projects/spring-petclinic/issues)。

## 数据库配置

默认情况下，Petclinic 使用内存数据库（H2），启动时会自动填充数据。H2 控制台可以通过 `http://localhost:8080/h2-console` 访问，你可以通过 `jdbc:h2:mem:<uuid>` URL 检查数据库内容（UUID 会在启动时打印到控制台）。

如果需要持久化数据库配置，项目也提供了 MySQL 和 PostgreSQL 的配置。注意：切换数据库类型时，应用需要使用不同的配置文件：  
- MySQL: `spring.profiles.active=mysql`  
- PostgreSQL: `spring.profiles.active=postgres`

具体参考 [Spring Boot 文档](https://docs.spring.io/spring-boot/how-to/properties-and-configuration.html#howto.properties-and-configuration.set-active-spring-profiles)。

你可以在本地安装 MySQL 或 PostgreSQL，或者使用 Docker 启动：

```bash
docker run -e MYSQL_USER=petclinic -e MYSQL_PASSWORD=petclinic -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=petclinic -p 3306:3306 mysql:9.2
```

或

```bash
docker run -e POSTGRES_USER=petclinic -e POSTGRES_PASSWORD=petclinic -e POSTGRES_DB=petclinic -p 5432:5432 postgres:17.5
```

更多文档：  
- [MySQL 配置](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/resources/db/mysql/petclinic_db_setup_mysql.txt)  
- [PostgreSQL 配置](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/resources/db/postgres/petclinic_db_setup_postgres.txt)

除了使用 `docker`，你还可以使用 `docker-compose.yml` 启动数据库容器。每个服务都和 Spring 配置文件对应：

```bash
docker compose up mysql
```

或

```bash
docker compose up postgres
```

## 测试应用

开发时推荐使用在 `PetClinicIntegrationTests` 中设置的 `main()` 方法（默认使用 H2 数据库并集成 Spring Boot Devtools）、`MySqlTestApplication` 和 `PostgresIntegrationTests`。这些配置可以让你在 IDE 中直接运行应用以快速反馈，同时也能作为集成测试运行。  
MySQL 测试使用 Testcontainers 启动数据库容器，Postgres 测试使用 Docker Compose。

## 编译 CSS

`src/main/resources/static/resources/css` 中有一个 `petclinic.css` 文件，它是从 `petclinic.scss` 源文件结合 [Bootstrap](https://getbootstrap.com/) 生成的。如果你修改了 `scss` 文件或升级了 Bootstrap，需要使用 Maven 的 `css` 配置文件重新编译资源：

```bash
./mvnw package -P css
```

## 在 IDE 中使用 Petclinic

### 前提条件

你需要在系统中安装以下工具：

- Java 17 或以上（完整 JDK，而不是 JRE）
- [Git 命令行工具](https://help.github.com/articles/set-up-git)
- 你喜欢的 IDE，例如：
  - Eclipse（需要 m2e 插件，检查 `Help -> About` 中是否有 m2 图标）
  - [Spring Tools Suite](https://spring.io/tools) (STS)
  - [IntelliJ IDEA](https://www.jetbrains.com/idea/)
  - [VS Code](https://code.visualstudio.com)

### 步骤

1. 命令行运行：

    ```bash
    git clone https://github.com/spring-projects/spring-petclinic.git
    ```

2. 在 Eclipse 或 STS 中：

    - 打开 `File -> Import -> Maven -> Existing Maven project`，选择克隆的项目根目录。  
    - 使用命令行 `./mvnw generate-resources` 或 Eclipse 的 `Run As -> Maven install` 生成 CSS。  
    - 右键运行主类 `Run As -> Java Application`。

3. 在 IntelliJ IDEA 中：

    - `File -> Open`，选择 `pom.xml` 并点击打开。  
    - CSS 文件会在 Maven 构建时生成，可以在命令行运行 `./mvnw generate-resources`，或在 IDEA 中右键项目 `Maven -> Generate sources and Update Folders`。  
    - 如果你使用的是较新的 Ultimate 版本，会自动生成 `PetClinicApplication` 运行配置。否则，右键 `PetClinicApplication` 主类并运行。

4. 访问应用：

    打开浏览器，进入 [http://localhost:8080](http://localhost:8080)。

## 想查找特定内容？

| Spring Boot 配置项 | 类或 Java 配置文件 |
|--------------------|-------------------|
| 主类 | [PetClinicApplication](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/java/org/springframework/samples/petclinic/PetClinicApplication.java) |
| 配置文件 | [application.properties](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/resources) |
| 缓存 | [CacheConfiguration](https://github.com/spring-projects/spring-petclinic/blob/main/src/main/java/org/springframework/samples/petclinic/system/CacheConfiguration.java) |

## 有趣的分支与 fork

Spring Petclinic 的 "main" 分支位于 [spring-projects](https://github.com/spring-projects/spring-petclinic)，是基于 Spring Boot 和 Thymeleaf 的“官方实现”。  
在 [spring-petclinic](https://github.com/spring-petclinic) 组织下有很多不同技术栈的 fork，如果你想用其他技术栈实现 PetClinic，可以加入社区讨论。

## 与其他开源项目的互动

开发 Spring Petclinic 的过程中，我们有机会与许多开源项目直接交流，发现并提交了很多 bug 与改进建议（涉及 Spring、Spring Data、Bean Validation 甚至 Eclipse）。很多问题都在几天内得到修复或实现。以下是一些例子：

| 名称 | Issue |
|------|-------|
| Spring JDBC: 简化 NamedParameterJdbcTemplate 使用 | [SPR-10256](https://github.com/spring-projects/spring-framework/issues/14889), [SPR-10257](https://github.com/spring-projects/spring-framework/issues/14890) |
| Bean Validation / Hibernate Validator: 简化 Maven 依赖和兼容性 | [HV-790](https://hibernate.atlassian.net/browse/HV-790), [HV-792](https://hibernate.atlassian.net/browse/HV-792) |
| Spring Data: 提供更灵活的 JPQL 查询 | [DATAJPA-292](https://github.com/spring-projects/spring-data-jpa/issues/704) |

## 贡献

我们推荐通过 [issue 跟踪器](https://github.com/spring-projects/spring-petclinic/issues) 提交 bug 报告、功能请求和 PR。  

编辑器配置文件在 [.editorconfig](.editorconfig)，可用于常见编辑器，详情见 <https://editorconfig.org>。  
所有提交必须在提交信息末尾包含 **Signed-off-by**，以表明贡献者同意开发者认证协议（DCO）。更多详情请参考博客：[Hello DCO, Goodbye CLA: Simplifying Contributions to Spring](https://spring.io/blog/2025/01/06/hello-dco-goodbye-cla-simplifying-contributions-to-spring)。

## 许可证

Spring PetClinic 示例应用基于 [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0) 发布。
