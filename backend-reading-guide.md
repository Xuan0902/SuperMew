# SuperMew 后端代码阅读导览

按依赖关系从底层到上层排列，共 16 个文件，建议 2.5-3 小时读完。

每个文件标注了：阅读时间 | 核心函数/类 | 读完后应能回答的问题

---

## 第0层：项目配置（快速扫读，不计时）

### 0.1  pyproject.toml
- 了解依赖范围：FastAPI、LangChain、Milvus、SQLAlchemy、Redis、JWT
- optional 的 study 依赖可忽略

### 0.2  .env.example
- 环境变量分组：Model / Embedding / Rerank / Milvus / Database / Auth / Tools
- 知道 GRADE_MODEL 和 MODEL 可以不同

---

## 第1层：基础设施（4个文件，约 15 分钟）

### 1.1  backend/database.py（2 分钟）

```
核心内容       →  engine / SessionLocal / init_db()
关注           →  init_db() 在 app.py 启动时调用
```

### 1.2  backend/models.py（5 分钟）

```
核心内容       →  4 个 ORM 模型

关系链:
  User (id, username, role)
    → ChatSession (id, session_id, user_id FK)
      → ChatMessage (id, session_ref_id FK, message_type, content, rag_trace)
  ParentChunk (id, chunk_id, filename, level, content, metadata)

关注           →  ChatMessage.rag_trace 是 JSON 字段，存 RAG 可观测数据
```

### 1.3  backend/cache.py（3 分钟）

```
核心方法       →  get_json / set_json(带TTL) / delete
关注           →  set_json 对 dict/list 自动 json.dumps，取出时自动 json.loads
```

### 1.4  backend/schemas.py（5 分钟）

```
核心内容       →  Pydantic 请求/响应模型
关注           →  SSEEvent / ChatRequest / ChatResponse，理解接口协议
```

---

## 第2层：向量与存储（4个文件，约 40 分钟）

### 2.1  backend/embedding.py ⭐ 核心（15 分钟）

```
核心类         →  EmbeddingService

稠密向量        →  HuggingFaceEmbeddings（BGE模型），normalize_embeddings=True
稀疏向量        →  手写 BM25
                  · tokenize()：中文逐字 + 英文单词
                  · _sparse_vector_for_text_unlocked()：BM25 公式实现
                  · increment_add_documents() / increment_remove_documents()：文件级增量同步
持久化          →  _vocab（词→维度下标）、_doc_freq（词→文档频次）、_total_docs
                  写入 bm25_state.json
单例            →  第219行 embedding_service，写入和检索共用同一份

读后应能回答:
  - 稠密向量和稀疏向量各自解决什么问题？
  - BM25 统计如何持久化？文档删除时怎么同步？
  - 词表下标为什么不能回收？
```

### 2.2  backend/milvus_client.py ⭐ 核心（15 分钟）

```
核心类         →  MilvusManager

create_collection()   →  双向量 schema: FLOAT_VECTOR + SPARSE_FLOAT_VECTOR
hybrid_retrieve()     →  两个 AnnSearchRequest + RRFRanker(k=60)
dense_retrieve()      →  纯稠密降级路径
query_all()           →  分页拉取，解决单次 query 的 limit 服务端上限

读后应能回答:
  - 混合检索的两个向量分别是什么类型？
  - RRF 是什么？k 值作用是什么？
```

### 2.3  backend/milvus_writer.py（5 分钟）

```
核心函数       →  write_embeddings()：批量写入稠密+稀疏向量到 Milvus
```

### 2.4  backend/parent_chunk_store.py（5 分钟）

```
核心内容       →  L1/L2 父块的读写
关注           →  PostgreSQL 写入 + Redis 缓存读
```

---

## 第3层：文档处理（2个文件，约 15 分钟）

### 3.1  backend/document_loader.py ⭐（10 分钟）

```
核心函数       →  load_and_split_document()：加载 PDF/Word → 三级滑动窗口

分块元数据:
  chunk_id          →  当前块唯一 ID
  parent_chunk_id   →  父块 ID
  root_chunk_id     →  根块 ID
  chunk_level       →  1 / 2 / 3

结构:
  L1 (2000字)
  ├── L2 (800字)
  │   ├── L3 (300字)
  │   └── L3 (300字)
  └── L2 (800字)
      ├── L3 (300字)
      └── L3 (300字)

读后应能回答:
  - 三级分块的嵌套关系是什么？
  - 每个块的 chunk_id 怎么生成的？
```

### 3.2  backend/upload_jobs.py（3 分钟）

```
核心内容       →  内存中的上传进度追踪（dict[str, JobStatus]）
关注           →  进度怎么从 0% 更新到 100%
```

---

## 第4层：RAG 核心（3个文件，约 55 分钟）⭐ 最重点

### 4.1  backend/rag_utils.py ⭐（20 分钟）

```
核心函数:

  retrieve_documents() (行245)
    → 首次检索入口
    → hybrid → dense fallback → empty 三层降级

  _rerank_documents() (行108)
    → Jina API 精排
    → 失败跳过，不阻塞流程

  _auto_merge_documents() (行81)
    → 两段合并：L3→L2 → L2→L1
    → 返回合并元数据

  _merge_to_parent_level() (行39)
    → 同父块下 >= threshold 个子块命中，替换为父块
    → 去重

  step_back_expand() (行227)
    → 生成退步问题 + 退步答案

  generate_hypothetical_document() (行211)
    → HyDE 假设文档生成

读后应能回答:
  - 检索失败时的降级路径是什么？
  - Auto-merging 的阈值什么意思？
  - Step-Back 和 HyDE 分别做什么？
```

### 4.2  backend/rag_pipeline.py ⭐（20 分钟）

```
核心内容       →  LangGraph 状态机

RAGState (行77)  →  TypedDict，定义节点间传递的数据契约

图结构:
  retrieve_initial
       ↓
  grade_documents
       ↓ (yes) → END（直接生成回答）
       ↓ (no)
  rewrite_question
       ↓
  retrieve_expanded
       ↓
  END

四个节点函数:

  1. retrieve_initial() (行103)
     → Hybrid 检索 + auto-merge
     → 构建初始 rag_trace

  2. grade_documents_node() (行158)
     → 结构化输出 yyy/no
     → 路由决定方向
     → grader 不可用时自动走重写路径

  3. rewrite_question_node() (行192)
     → LLM 选策略：step_back / hyde / complex
     → 生成扩展查询

  4. retrieve_expanded() (行245)
     → 根据策略多路检索
     → 去重合并

读后应能回答:
  - RAG 完整流程是什么？
  - 什么时候触发查询重写？
  - 谁决定用哪种重写策略？
```

### 4.3  backend/tools.py ⭐（15 分钟）

```
核心函数:

  set_rag_step_queue() (行41)
    → 设置 RAG 步骤队列
    → 捕获当前事件循环（子线程无法获取主线程 loop）

  emit_rag_step() (行55)
    → 跨线程事件推送
    → loop.call_soon_threadsafe(queue.put_nowait, step)
    → 这是"实时思考链路"的关键

  search_knowledge_base() (行128)
    → 调用 run_rag_graph()
    → 第133行：工具调用次数守卫，一回合只能调一次
    → 返回格式化结果 + 设置 rag_context

  get_current_weather() (行67)
    → 外部 API 调用示例，可忽略细节

读后应能回答:
  - Agent 在子线程运行，怎么往前端发 RAG 步骤消息？
  - 为什么用 call_soon_threadsafe 而不是直接 put_nowait？
  - 工具调用守卫怎么防止死循环？
```

---

## 第5层：上层编排与接口（4个文件，约 50 分钟）

### 5.1  backend/agent.py ⭐（20 分钟）

```
核心内容:

  create_agent_instance() (行210)
    → LangChain Agent 构造
    → tools = [get_current_weather, search_knowledge_base]
    → system prompt：策略约束（最多一次知识库调用、不能连续调工具等）

  chat_with_agent_stream() (行310)  ← 流式架构的核心
    → 统一 output_queue (asyncio.Queue)
    → _RagStepProxy：将 emit_rag_step 的输出包装后入队
    → _agent_worker 后台任务：agent.astream() 逐 token 产出
    → 主循环：
        while True:
            event = await output_queue.get()
            yield f"data: {json.dumps(event)}\n\n"
    → GeneratorExit 处理（行386-394）：
        前端断开 → agent_task.cancel() → 停止 LLM 推理

  ConversationStorage (行20)
    → PostgreSQL + Redis 双存储
    → 缓存失效策略：写入后删除 session 列表缓存
    → 会话摘要压缩：超过 50 条消息时压缩前 40 条

读后应能回答:
  - SSE 流式输出的代码结构是怎样的？
  - 用户点击"终止回答"，后端发生了什么？
  - RAG 步骤怎么和 token 输出共用同一个 SSE 流？
```

### 5.2  backend/auth.py（10 分钟）

```
核心函数:

  create_access_token() / decode_token()
    → JWT 生成与校验

  get_password_hash() / verify_password()
    → PBKDF2 + bcrypt 兼容
    → 新用户 PBKDF2，旧用户 bcrypt 平滑迁移

  require_role("admin")
    → RBAC 权限装饰器
    → 文档操作需 admin，聊天只需普通用户

读后应能回答:
  - JWT 的 payload 包含什么信息？
  - 权限隔离怎么实现的？
```

### 5.3  backend/api.py ⭐（20 分钟）

```
核心接口:

  POST /chat/stream
    → StreamingResponse(event_generator(), media_type="text/event-stream")
    → SSE headers：Cache-Control / Connection / X-Accel-Buffering
    → 生成器内处理 GeneratorExit

  POST /documents/upload
    → 同名文件先清理旧数据：
      拉取旧 chunk → increment_remove → 删 Milvus → 删 DocStore → 删物理文件
    → 新数据：分块 → 写 DocStore → 写 Milvus → increment_add
    → 返回 job_id，前端轮询进度

  DELETE /documents/{filename}
    → 按文件名分页拉取旧 chunk
    → increment_remove → 删 Milvus → 删 DocStore

  POST /auth/register
    → 区分普通用户 / admin（邀请码）

  POST /auth/login
    → 返回 JWT token

  GET/DELETE /sessions/{session_id}
    → 用户隔离，只能操作自己的会话

前端挂载:
  app.mount("/", StaticFiles(directory="frontend", html=True))
  → FastAPI 同端口服务前端 SPA

读后应能回答:
  - 文档上传完整链路是什么？
  - 同名文件覆盖上传怎么保证数据一致性？
  - 前端怎么通过同一个端口访问前后端？
```

### 5.4  backend/app.py（2 分钟）

```
核心内容       →  挂载前端静态文件
                 CORS 配置
                 启动时 init_db()
```

---

## 阅读建议

### 顺序
按 0→1→2→3→4→5 的顺序读，每一层依赖下一层

### 每读完一个文件，问自己三个问题
1. 这个文件的核心类/函数是什么？
2. 它和其他文件怎么交互？
3. 如果让我重写，我会怎么改？

### 核心掌握程度
- **第4层（RAG 核心）**：必须能画出完整的流程图
- **第5层（API + Agent）**：必须能说出 SSE 流的数据流向
- **第2层（向量存储）**：必须能解释稠密/稀疏/BM25 的关系

### 时间分配
| 层 | 文件数 | 时间 | 掌握要求 |
|---|--------|------|---------|
| 第0层 | 2 | 扫读 | 了解技术栈 |
| 第1层 | 4 | 15min | 了解数据模型和接口协议 |
| 第2层 | 4 | 40min | 理解向量和 BM25 机制 |
| 第3层 | 2 | 15min | 理解三级分块 |
| 第4层 | 3 | 55min | **精通：面试核心** |
| 第5层 | 4 | 50min | **精通：流式与API** |
| **合计** | **18** | **约3h** | |
