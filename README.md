# 通用 RAG 模板 · 3 天交付版

> 面向 200-1500 人规模游戏公司的**客服/知识库 RAG 试点**脚手架。
> 3 天交付可用版本：Day 1 数据接入 → Day 2 调参验收 → Day 3 上线 + 验收。

## 你拿到什么

| 交付物 | 位置 | 用途 |
|---|---|---|
| 3 天交付 SOP | [sop/3day-delivery.md](sop/3day-delivery.md) | 客户照着跑 3 天就上线 |
| 8 层验收清单 | [sop/acceptance-checklist.md](sop/acceptance-checklist.md) | 客户验收时逐项打勾 |
| 定价与交付边界 | [PRICING.md](PRICING.md) | 明确「交付什么 / 不交付什么 / 多少钱」 |

## 核心卖点（3 句话）

1. **零 API 成本起步**：默认本地嵌入 + Mock LLM，不花 1 块钱跑通全流程；要接真 LLM 改一行环境变量。
2. **规则引擎兜底 + LLM 可选增强**：支持 4 后端（OpenAI / Anthropic / 本地 / Mock），客户成本可选。
3. **8 层质量门已内置**：异常处理 / 幻觉防御 / 可观测性 / 韧性 / 资源 / 类型 / 安全 / 边界。

## 代码仓库

代码实现（不含本销售页）在独立仓库，避免客户直接改代码导致版本混乱：

- 仓库地址：`https://github.com/Nothern131/rag-template`（如私有，请联系交付方获取访问权限）
- 交付方本地路径：`E:\rag-template`（6 个核心模块 + 6 个测试）

## 3 步快速验证（你 10 分钟能跑通）

```bash
# 1. 拉代码仓库（地址见上）
git clone https://github.com/Nothern131/rag-template.git
cd rag-template

# 2. 装依赖
pip install -r requirements.txt

# 3. 跑 6 个测试（无需网络、无需 API key）
pytest tests/ -v
```

全部通过 = 模板可交付，**这就是客户验收的凭证**。

## 接单方式

- **免费试用**：客户自己跑 10 分钟验证，0 成本
- **3 天交付**：5000-8000 元/单，详见 [PRICING.md](PRICING.md)
- **1 对 1 咨询**：500-2000 元/次，只做「要不要做 / 怎么做」决策

> **禁止**：未经 [sop/acceptance-checklist.md](sop/acceptance-checklist.md) 全部通过不得交付；禁止在客户环境硬编码 API key（一律走 `.env`）。

## 仓库结构

```
rag-delivery-repo/
  README.md                  本文件（销售页）
  PRICING.md                 定价 + 交付边界 + 不做什么
  sop/
    3day-delivery.md         3 天交付 SOP（客户照着跑）
    acceptance-checklist.md  8 层验收清单（客户验收用）
```

**代码不在此仓库**，避免客户看到销售页后直接改代码导致版本混乱。

## 联系

- GitHub: [Nothern131](https://github.com/Nothern131)
- 接单渠道：Issue 提需求 / 私信 GitHub / 脉脉搜索
