# CangJie-RAG

## 本地部署
### 1) 准备环境
- Python `3.12+`
- 包管理建议：`uv`（推荐`uv`，也可用`pip`）
- Docker / Docker Compose（用于启动 Redis、PostgresSQL、Milvus 依赖）

### 2) 修改 `.env` 文件
在项目根目录下的 `.env`文件中添加你的API Key：

`API_KEY = [your api key]`

`RERANK_API_KEY = [your api key]`

`AMAP_API_KEY = [your api key]`

同时，本项目使用的是 siliconflow 平台的API，天气查询使用的是高德地图，可根据需要修改模型提供商。

### 3) 使用 pyproject.toml 安装依赖
在项目根目录执行：

```bash
uv sync
source .venv/bin/activate
```

### 4) Docker 部署（数据库 + 缓存 + 向量库）
当前仓库的 `docker-compose.yml` 同时承载业务依赖与 Milvus 依赖：
- 业务依赖：`postgres`、`redis`
- 向量依赖：`etcd`、`minio`、`standalone`、`attu`

```bash
# 启动向量库依赖
docker compose up -d

# 查看服务状态
docker compose ps

# 查看日志（可选）
docker compose logs -f standalone
```

所使用的端口：
- PostgreSQL：`5432`
- Redis：`6379`
- Milvus：`19530`
- Milvus 健康检查：`9091`
- MinIO API：`9000`
- MinIO Console：`9001`
- Attu：`8080`

### 5) 启动应用并访问
在 docker 的服务启动后，运行后端应用：

```bash
uv run python backend/app.py
```

浏览器访问：
- 前端页面：`http://127.0.0.1:8000/`
- API 文档：`http://127.0.0.1:8000/docs`

## 项目核心功能
基于LangChain架构，引入“层级化分块动态合并”与“混合检索 + RRF + 精排”的高级检索链路，结合查询重写与流式思考轨迹可视化，解决传统RAG语义截断、低召回率以及用户“静默等待”体验差的问题。
- LangChain Agent + 自定义工具。
- 文档上传后执行三级滑动窗口分块，叶子分块向量化写入 Milvus，父级分块写入 PostgreSQL。
- 会话记忆与摘要，聊天与历史记录落地 PostgreSQL，并引入 Redis 缓存热点会话与父文档。

## 创新点
- 层级分块与动态合并：采用三级滑窗与Leaf-only架构，Milvus存叶子块，PostgreSQL存父块，优先召回细粒度分块，达阈值自动聚合父块，解决传统RAG语义截断问题。
- 混合检索与精排：构建Milvus稠密和BM25稀疏双路召回，经RRF融合与Jina Rerank精排。设计检索异常自动降级容灾机制，并实现BM25词频的底层增量更新。
- 动态评估与查询重写：基于LLM结构化输出构建相关性门控，对召回结果进行评估，证据不足时自动路由并触发Step-Back或HyDE策略进行Query重写与二次检索，实现RAG流程闭环纠错。
- 全链路异步流式与记忆优化：基于SSE技术，将Agent思考轨迹（检索/评估/重写）实时推送至前端展示，并基于Redis缓存热点数据。设计长短期混合记忆，通过后台自动摘要旧消息注入Prompt，兼顾长上下文与Token成本控制。




