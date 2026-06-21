# ai-sales

Spring Boot + LangChain4j 的智能销售数据分析项目。

## 运行环境

- JDK 21+
- Maven 3.9+

## 启动前配置

项目中的数据库、Redis 和大模型配置都已改为环境变量读取。

大模型部分只要服务兼容 OpenAI 接口、模型名和协议格式正确即可。

启动前请先配置：

```powershell
$env:DB_URL="jdbc:mysql://localhost:3306/jc-ai?useUnicode=true&characterEncoding=utf8&serverTimezone=Asia/Shanghai"
$env:DB_USERNAME="root"
$env:DB_PASSWORD="your_db_password"

$env:REDIS_HOST="localhost"
$env:REDIS_PORT="6379"
$env:REDIS_PASSWORD=""
$env:REDIS_DATABASE="0"

$env:LLM_API_KEY="your_api_key"
$env:LLM_BASE_URL="https://api.deepseek.com"
$env:LLM_CHAT_MODEL="deepseek-v4-flash"
$env:LLM_STREAM_MODEL="deepseek-v4-pro"
```

然后启动项目：

```powershell
mvn spring-boot:run
```

默认端口：

```text
9000
```

## 说明

- 数据库、Redis 和大模型密钥都不再写入仓库。
- 仓库中不保存任何大模型 API Key。
- 只要目标服务兼容 OpenAI 接口，就可以替换为任意供应商的大模型。
