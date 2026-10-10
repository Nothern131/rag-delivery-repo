# 3 天交付 SOP

> 客户照着这个跑，3 天从 0 到上线。
> 代码仓库：`https://github.com/Nothern131/rag-template`，本 SOP 不修改任何源码。

## 前置条件（Day 0 客户自检）

- [ ] 克隆代码仓库到本地（`git clone https://github.com/Nothern131/rag-template.git`）
- [ ] 客户自备 3 份文档（txt / md / csv / json / jsonl / html 任选）
- [ ] 客户有 Python 3.9+ 环境
- [ ] 客户想好「RAG 要回答哪类问题」（例：游戏客服 FAQ / 内部知识库检索）
- [ ] 如果要接真 LLM：客户自备 API key（OpenAI / Anthropic / 本地 / Mock 任选）

## Day 1：数据接入

**客户做**（约 1-2 小时）：
1. 装依赖
   ```bash
   cd rag-template
   pip install -r requirements.txt
   ```
2. 把 3 份文档丢进 `data/` 目录
3. 跑 `python app.py`，打开 Gradio 界面，手动问 1 个问题看返回

**交付物**：Gradio 界面能跑通，客户能问出 1 个答案。

**故障排查**：
- 端口被占用 → 改 `config.py` 的 `port`
- 文档格式不支持 → 看代码仓库里 `loader.py` 的支持列表
- 嵌入慢 → 默认 `all-MiniLM-L6-v2`，首次会下载模型（约 90MB）

## Day 2：调参 + 验收

**客户做**（约 3-4 小时）：
1. 按客户场景改 `config.py`（常用 3 个参数）：
   | 参数 | 默认 | 何时改 |
   |---|---|---|
   | `chunk_size` | 400 | 文档段落短 → 200；文档是长 FAQ → 600 |
   | `top_k` | 5 | 答案要更全 → 8-10；要更准 → 3 |
   | `min_score` | 0.25 | 误召回多 → 0.4；召回少 → 0.15 |
2. 跑 6 个测试
   ```bash
   pytest tests/ -v
   ```
3. 对照 [acceptance-checklist.md](acceptance-checklist.md) 逐项打勾

**交付物**：6 个测试全过 + 8 层验收清单至少 6/8 通过（剩下 2 层进 Day 3 修）。

## Day 3：上线 + 验收

**客户做**（约 2-3 小时）：
1. 启动 API 服务
   ```bash
   python server.py
   ```
2. 用 Postman / curl 调 `/ask` 接口，验证 5 个真实问题
3. 对照 [acceptance-checklist.md](acceptance-checklist.md) 剩余 2 层打勾
4. 输出《交付验收报告》（模板见下）

**交付物**：
- 代码仓库里的 `server.py` 跑在客户服务器
- 《交付验收报告》1 份

### 交付验收报告模板

```
# RAG 交付验收报告
日期：YYYY-MM-DD
客户：
环境：本地 / 客户服务器

## 测试通过情况
pytest tests/ -v → 6 passed（截图）

## 8 层验收
| 层 | 状态 | 证据 |
|---|---|---|
| 异常处理 | ✅ | 截图 /health 返回 |
| 幻觉防御 | ✅ | Mock 后端下回答不带编造内容 |
| 可观测性 | ✅ | /metrics 返回 |
| 韧性 | ✅ | 杀 LLM 进程后自动降级到 Mock |
| 资源 | ✅ | chroma 目录大小 |
| 类型 | ✅ | mypy 无错误 |
| 安全 | ✅ | 无硬编码 key，.env 已配置 |
| 边界 | ✅ | 空问题/超长问题有处理 |

## 5 个真实问题验证
1. Q: ... → A: ...（相关度 0.87）
2. Q: ... → A: ...（相关度 0.74）
...

## 遗留事项（进季度维护）
- 向量库替换（Milvus）
- 飞书机器人入口
```

## 故障排查（Day 2-3 常见）

| 症状 | 原因 | 处理 |
|---|---|---|
| 答案不准 | `min_score` 太低 / `top_k` 太少 | 调到 0.4 / 8，重跑 |
| 答案太长 | `llm_max_tokens` 默认 512 太大 | 改 256 |
| 响应慢 | 嵌入后端用了 openai | 改回 local（默认） |
| 端口 8000 冲突 | 改 `config.py` 的 `port` | 8080 / 9000 |
| Chroma 报错 | `chroma/` 目录残留旧数据 | 删掉重跑 |

## 禁止事项

- **禁止**：跳过 Day 2 直接进 Day 3（没调参就上线 = 客户验收必然不通过）
- **禁止**：在客户环境硬编码 API key（一律 `.env`）
- **禁止**：3 天交付期内改需求（要改走季度维护）
- **禁止**：未跑 [acceptance-checklist.md](acceptance-checklist.md) 就宣布交付完成
