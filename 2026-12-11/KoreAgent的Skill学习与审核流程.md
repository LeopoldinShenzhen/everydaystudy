# KoreAgent 的 Skill 学习与审核流程

## 一、完整流程

假设让 KoreAgent 连续执行两次 Java Bug 修复任务。

### 1. Run 完成，提取 Tool Trace

第一次 Run 的工具调用示例：

```text
read_file → grep_search → write_file → shell
```

系统只处理正常完成、非 Plan Mode 且尚未处理过的 Run。它保留有成功结果的工具调用，排除 `get_current_time` 和 `memory_list` 后，至少需要两个有效操作；并不要求所有工具调用都成功。

### 2. 计算 Hash 和 Jaccard，积累候选

系统根据有效调用的工具名称、调用顺序和参数名称计算 Hash 签名，然后：

- 从按更新时间排列的最近 200 条候选中，跳过 `approved`、`promoted` 和 `quarantined`，寻找工具名称集合的 Jaccard 相似度 ≥ 0.8 的首条记录。
- 找到相似候选：使用该候选的 ID 查询并更新 `success_count`。
- 没找到：按本次 Hash 查询数据库；若找到可继续学习的候选则更新，未找到则新建候选，次数为 1。若 Hash 对应的候选已审核、已晋升或已隔离，则跳过。

假设第二次 Run 的轨迹也相似：

```text
Run 1 → Candidate A（success_count = 1，observing）
Run 2 → Candidate A（success_count = 2，ready）
```

候选记录从第一次符合条件的 Run 就创建，不需要等 LLM 提炼才创建。

### 3. 判断新增还是更新

每次学习时，KoreAgent 都会调用 `_overlap_action()`：将候选 Skill 的标题、描述关键词，与已有项目级 Skill 的名称、描述关键词计算 Jaccard 相似度。这里比较的不是 Tool Trace。

| 判断结果 | action |
| --- | --- |
| 最高相似度 ≥ 0.55 | `update`，记录要更新的 Skill 名称 |
| 最高相似度 < 0.55，或没有项目级 Skill | `create`，准备创建新 Skill |

### 4. LLM 提炼 Skill

当候选达到 `ready` 且配置了提炼模型时，调用 `_distill()`。

- 输入：候选记录中的执行流程、工具调用证据和初步指令。
- 输出：更规范的 Skill 内容，包括 `title`、`description`、`instructions` 和 `applicability`。
- 没有配置模型或提炼结果未通过校验时，保留程序生成的初始指令。

### 5. 保存候选，等待人工审核

系统扫描敏感信息、提示词注入等风险并保存候选。人工需要检查五项：

1. `relevance`：是否有价值。
2. `source`：来源是否可靠。
3. `applicability`：适用范围是否合理。
4. `sensitive_information`：是否有敏感信息。
5. `prompt_injection`：是否有提示词注入。

通过审核还要求审核人非空、候选状态为 `ready`、来源 Run 存在且已完成，并且重新扫描没有风险命中。满足条件后状态变成 `approved`；安装后标记为 `promoted`。

## 二、流程速记

```text
Run 完成 → 提取有效 Tool Trace，计算 Hash
  → Jaccard 匹配候选，累计成功次数
  → 判断 action：create / update
  → 达到 2 次：ready；若配置模型则提炼 Skill
  → 风险扫描并保存 → 人工审核
  → approved → 安装 → promoted
```

## 三、三个容易混淆的地方

| 名称 | 比较或包含什么 | 目的 |
| --- | --- | --- |
| Jaccard ≥ 0.8 | Tool Trace 的工具名称集合 | 判断两次 Run 是否属于相似执行流程 |
| Hash | 工具名称、顺序、参数名称 | 精确定位历史候选记录 |
| Jaccard ≥ 0.55 | 候选的标题、描述与已有项目级 Skill 的名称、描述关键词 | 判断新增还是更新已有 Skill |

## 四、候选 Skill 的主要字段

| 字段 | 含义 |
| --- | --- |
| `id` | 工具调用轨迹的 Hash 签名 |
| `name` | Skill 名称 |
| `title` | 任务标题 |
| `description` | 能力描述 |
| `tool_sequence` | 工具调用顺序 |
| `tool_counts` | 各工具调用次数 |
| `success_count` | 累计成功次数 |
| `example_run_ids` | 相关历史 Run ID，最多保留 8 个 |
| `evidence` | 工具名称、参数名称、执行结果摘要等证据 |
| `instructions` | 提炼出的执行流程 |
| `confidence` | 基于成功次数等计算的置信度 |
| `status` | 观察中、待审核、已审核、已晋升、已隔离 |
| `action` | 建议新增还是更新已有 Skill |
| `risk_flags` | 敏感信息、Prompt 注入等风险标记 |
| `created_at` / `updated_at` | 创建与更新时间 |

## 五、面试口述表述

> 我们的 Skill 学习机制是从成功执行的工具轨迹里发现可复用的流程。一个 Run 正常完成、不是 Plan Mode，并且至少有两个有效的成功工具操作时，系统会提取工具名称、调用顺序和参数名称，生成 Hash，同时用工具名称集合的 Jaccard 相似度匹配已有候选。相似度达到 0.8 就累计成功次数；没有匹配时再按 Hash 查找或创建候选。所以第一次符合条件的 Run 就可以产生候选，不需要等大模型提炼。
>
> 每次学习时，系统还会比较候选的标题和描述与已有项目级 Skill 的名称和描述，判断是创建还是更新；最高相似度达到 0.55 就建议更新。候选累计两次成功后变成 `ready`，如果配置了模型，就基于执行流程和证据提炼指令；没有模型或提炼结果不合格时，保留程序生成的指令。
>
> 最后，候选要经过风险扫描和人工审核，审核会检查价值、来源、适用范围、敏感信息和提示词注入。审核通过后才能安装，安装后标记为 `promoted`。整个过程不会因为发现重复流程就自动启用 Skill。
