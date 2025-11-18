# CSYE6220 Final Project

## 项目简介

这是一个基于 Jakarta EE 10 的企业级 Web 应用程序项目。

## 技术栈

- **Java**: 11
- **Jakarta EE**: 10.0.0
- **构建工具**: Maven
- **应用服务器**: Jakarta EE 兼容服务器（如 GlassFish, Payara, WildFly 等）

## 项目结构

```
root/
├── src/
│   ├── main/
│   │   ├── java/          # Java 源代码
│   │   ├── resources/     # 资源文件
│   │   └── webapp/        # Web 应用文件
│   └── test/              # 测试代码
├── docs/                  # 项目文档
├── scripts/               # 脚本文件
├── pom.xml               # Maven 配置文件
└── README.md             # 项目说明
```

## 目录说明

### 主要包结构

- `config/` - 配置类（数据库、安全、Web）
- `controller/` - 控制器（API 和 Web MVC）
- `service/` - 业务逻辑层
- `dao/` - 数据访问层
- `model/` - 数据模型（实体、枚举、可嵌入对象）
- `dto/` - 数据传输对象
- `exception/` - 异常处理
- `filter/` - 过滤器和拦截器
- `validator/` - 验证器
- `util/` - 工具类

## 构建和运行

### 构建项目

```bash
mvn clean install
```

### 运行项目

将生成的 WAR 文件部署到 Jakarta EE 兼容的应用服务器。

## 开发指南

请参考 `docs/` 目录下的文档获取更多信息：
- API 文档：`docs/api/`
- 架构文档：`docs/architecture/`
- 数据库文档：`docs/database/`
- 用户指南：`docs/user-guide/`

## 许可证

[在此添加许可证信息]

