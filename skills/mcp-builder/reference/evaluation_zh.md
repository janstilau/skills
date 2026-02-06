# MCP 服务器评估指南

## 概述

本文档提供了为 MCP 服务器创建综合评估的指导。评估测试 LLM 是否可以仅使用提供的工具有效地使用您的 MCP 服务器来回答现实、复杂的问题。

---

## 快速参考

### 评估要求
- 创建 10 个可读的问题
- 问题必须是**只读**、**独立**、**非破坏性**的
- 每个问题需要多次工具调用（可能几十次）
- 答案必须是单一、可验证的值
- 答案必须是**稳定**的（不会随时间变化）

### 输出格式
```xml
<evaluation>
   <qa_pair>
      <question>Your question here</question>
      <answer>Single verifiable answer</answer>
   </qa_pair>
</evaluation>
```

---

## 评估的目的

MCP 服务器质量的衡量标准**不是**服务器实现工具的好坏或全面程度，而是这些实现（输入/输出模式、文档字符串/描述、功能）能在多大程度上使没有其他上下文且**仅**能访问 MCP 服务器的 LLM 回答现实且困难的问题。

## 评估概述

创建 10 个需要**仅**只读、独立、非破坏性和幂等操作来回答的可读问题。每个问题应该是：
- 现实的
- 清晰简洁
- 无歧义
- 复杂的，可能需要几十次工具调用或步骤
- 可以用您预先确定的单一、可验证的值来回答

## 问题指南

### 核心要求

1. **问题必须是独立的**
   - 每个问题**不应**依赖于任何其他问题的答案
   - 不应假设处理另一个问题时的先前写入操作

2. **问题必须仅需要非破坏性和幂等的工具使用**
   - 不应指示或要求修改状态以得出正确答案

3. **问题必须是现实、清晰、简洁和复杂的**
   - 必须要求另一个 LLM 使用多个（可能几十个）工具或步骤来回答

### 复杂性和深度

4. **问题必须需要深入探索**
   - 考虑需要多个子问题和顺序工具调用的多跳问题
   - 每一步都应受益于在先前问题中发现的信息

5. **问题可能需要大量分页**
   - 可能需要翻阅多页结果
   - 可能需要查询旧数据（1-2 年前的数据）以查找小众信息
   - 问题必须是**困难**的

6. **问题必须需要深入理解**
   - 而不仅仅是表面层面的知识
   - 可以提出复杂的想法作为需要证据的判断题
   - 可以使用多项选择格式，LLM 必须搜索不同的假设

7. **问题不能通过简单的关键词搜索解决**
   - 不要包含目标内容中的特定关键词
   - 使用同义词、相关概念或释义
   - 需要多次搜索、分析多个相关项目、提取上下文，然后得出答案

### 工具测试

8. **问题应压力测试工具返回值**
   - 可能会引出返回大型 JSON 对象或列表的工具，使 LLM 不堪重负
   - 应要求理解多种形式的数据：
     - ID 和名称
     - 时间戳和日期时间（月、日、年、秒）
     - 文件 ID、名称、扩展名和 MIME 类型
     - URL、GID 等
   - 应探测工具返回所有有用形式数据的能力

9. **问题应主要反映真实的人类用例**
   - 由 LLM 辅助的人类会关心的那种信息检索任务

10. **问题可能需要几十次工具调用**
    - 这挑战了上下文有限的 LLM
    - 鼓励 MCP 服务器工具减少返回的信息

11. **包含模棱两可的问题**
    - 可能是模棱两可的，或者需要就调用哪些工具做出艰难的决定
    - 迫使 LLM 可能犯错或误解
    - 确保尽管有**歧义**，但**仍然有一个单一的可验证答案**

### 稳定性

12. **问题的设计必须使答案不会改变**
    - 不要问依赖于动态的“当前状态”的问题
    - 例如，不要统计：
      - 帖子的反应数
      - 帖子的回复数
      - 频道中的成员数

13. **不要让 MCP 服务器限制您创建的问题类型**
    - 创建具有挑战性和复杂的问题
    - 有些可能无法用可用的 MCP 服务器工具解决
    - 问题可能需要特定的输出格式（日期时间 vs. epoch 时间，JSON vs. MARKDOWN）
    - 问题可能需要几十次工具调用才能完成

## 答案指南

### 验证

1. **答案必须可以通过直接字符串比较进行验证**
   - 如果答案可以用多种格式重写，请在**问题**中明确指定输出格式
   - 示例：“使用 YYYY/MM/DD。”，“回答 True 或 False。”，“回答 A, B, C, 或 D，不要回答其他内容。”
   - 答案应该是一个单一的**可验证**值，例如：
     - 用户 ID、用户名、显示名称、名字、姓氏
     - 频道 ID、频道名称
     - 消息 ID、字符串
     - URL、标题
     - 数值数量
     - 时间戳、日期时间
     - 布尔值（用于判断题）
     - 电子邮件地址、电话号码
     - 文件 ID、文件名、文件扩展名
     - 多项选择答案
   - 答案不得需要特殊格式或复杂的结构化输出
   - 答案将使用**直接字符串比较**进行验证

### 可读性

2. **答案通常应首选人类可读的格式**
   - 示例：姓名、名字、姓氏、日期时间、文件名、消息字符串、URL、是/否、对/错、a/b/c/d
   - 而不是不透明的 ID（尽管 ID 是可接受的）
   - **绝大多数**答案应该是人类可读的

### 稳定性

3. **答案必须是稳定/静止的**
   - 查看旧内容（例如，已结束的对话、已启动的项目、已回答的问题）
   - 基于“封闭”概念创建**问题**，这些概念将始终返回相同的答案
   - 问题可能会要求考虑一个固定的时间窗口，以隔离非平稳答案
   - 依赖**不太可能**改变的上下文
   - 示例：如果查找论文名称，请足够**具体**，以便答案不会与后来发表的论文混淆

4. **答案必须清晰且无歧义**
   - 问题的设计必须使得有一个单一、清晰的答案
   - 答案可以从使用 MCP 服务器工具中得出

### 多样性

5. **答案必须是多样化的**
   - 答案应该是多种形式和格式的单一**可验证**值
   - 用户概念：用户 ID、用户名、显示名称、名字、姓氏、电子邮件地址、电话号码
   - 频道概念：频道 ID、频道名称、频道主题
   - 消息概念：消息 ID、消息字符串、时间戳、月、日、年

6. **答案不得是复杂的结构**
   - 不是值的列表
   - 不是复杂的对象
   - 不是 ID 或字符串的列表
   - 不是自然语言文本
   - **除非**答案可以使用**直接字符串比较**直接验证
   - 并且可以真实地再现
   - LLM 以任何其他顺序或格式返回相同列表的可能性应该很小

## 评估过程

### 步骤 1: 文档检查

阅读目标 API 的文档以了解：
- 可用的端点和功能
- 如果存在歧义，从网络获取更多信息
- **尽可能**并行化此步骤
- 确保每个子代理**仅**检查文件系统或网络上的文档

### 步骤 2: 工具检查

列出 MCP 服务器中可用的工具：
- 直接检查 MCP 服务器
- 了解输入/输出模式、文档字符串和描述
- 在此阶段**不**调用工具本身

### 步骤 3: 建立理解

重复步骤 1 和 2，直到您有很好的理解：
- 迭代多次
- 思考您想要创建的任务类型
- 完善您的理解
- 在任何阶段，您都不应**阅读** MCP 服务器本身的实现代码
- 使用您的直觉和理解来创建合理、现实但**非常**具有挑战性的任务

### 步骤 4: 只读内容检查

了解 API 和工具后，**使用** MCP 服务器工具：
- **仅**使用**只读**和**非破坏性**操作检查内容
- 目标：识别特定内容（例如，用户、频道、消息、项目、任务）以创建现实问题
- **不应**调用任何修改状态的工具
- **不会**阅读 MCP 服务器本身的实现代码
- 与进行独立探索的单个子代理并行化此步骤
- 确保每个子代理仅执行**只读**、**非破坏性**和**幂等**操作
- **小心**：**某些工具**可能会返回**大量数据**，这会导致您耗尽**上下文**
- 进行**增量、小规模和有针对性**的工具调用以进行探索
- 在所有工具调用请求中，使用 `limit` 参数来限制结果（<10）
- 使用分页

### 步骤 5: 任务生成

检查内容后，创建 10 个可读的问题：
- LLM 应该能够使用 MCP 服务器回答这些问题
- 遵循上述所有问题和答案指南

## 输出格式

每个问答对由一个问题和一个答案组成。输出应为具有此结构的 XML 文件：

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
   <qa_pair>
      <question>Look for pull requests that modified files in the /api directory and were merged between January 1 and January 31, 2024. How many different contributors worked on these PRs?</question>
      <answer>7</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the repository with the most stars that was created before 2023. What is the repository name?</question>
      <answer>data-pipeline</answer>
   </qa_pair>
</evaluation>
```

## 评估示例

### 好的问题

**示例 1: 需要深入探索的多跳问题 (GitHub MCP)**
```xml
<qa_pair>
   <question>Find the repository that was archived in Q3 2023 and had previously been the most forked project in the organization. What was the primary programming language used in that repository?</question>
   <answer>Python</answer>
</qa_pair>
```
这个问题很好，因为：
- 需要多次搜索才能找到已归档的存储库
- 需要识别归档前分叉最多的存储库
- 需要检查存储库详细信息以获取语言
- 答案是一个简单、可验证的值
- 基于不会改变的历史（封闭）数据

**示例 2: 无需关键词匹配即可理解上下文 (Project Management MCP)**
```xml
<qa_pair>
   <question>Locate the initiative focused on improving customer onboarding that was completed in late 2023. The project lead created a retrospective document after completion. What was the lead's role title at that time?</question>
   <answer>Product Manager</answer>
</qa_pair>
```
这个问题很好，因为：
- 不使用特定的项目名称（“initiative focused on improving customer onboarding”）
- 需要从特定时间范围查找已完成的项目
- 需要识别项目负责人及其角色
- 需要从回顾文档中理解上下文
- 答案是人类可读且稳定的
- 基于已完成的工作（不会改变）

**示例 3: 需要多个步骤的复杂聚合 (Issue Tracker MCP)**
```xml
<qa_pair>
   <question>Among all bugs reported in January 2024 that were marked as critical priority, which assignee resolved the highest percentage of their assigned bugs within 48 hours? Provide the assignee's username.</question>
   <answer>alex_eng</answer>
</qa_pair>
```
这个问题很好，因为：
- 需要按日期、优先级和状态过滤错误
- 需要按受让人分组并计算解决率
- 需要理解时间戳以确定 48 小时窗口
- 测试分页（可能有许多错误需要处理）
- 答案是单个用户名
- 基于特定时间段的历史数据

**示例 4: 需要跨多种数据类型进行综合 (CRM MCP)**
```xml
<qa_pair>
   <question>Find the account that upgraded from the Starter to Enterprise plan in Q4 2023 and had the highest annual contract value. What industry does this account operate in?</question>
   <answer>Healthcare</answer>
</qa_pair>
```
这个问题很好，因为：
- 需要理解订阅层级更改
- 需要识别特定时间范围内的升级事件
- 需要比较合同价值
- 必须访问帐户行业信息
- 答案简单且可验证
- 基于已完成的历史交易

### 糟糕的问题

**示例 1: 答案随时间变化**
```xml
<qa_pair>
   <question>How many open issues are currently assigned to the engineering team?</question>
   <answer>47</answer>
</qa_pair>
```
这个问题很糟糕，因为：
- 随着问题的创建、关闭或重新分配，答案会发生变化
- 不基于稳定/静止的数据
- 依赖于动态的“当前状态”

**示例 2: 使用关键词搜索太容易**
```xml
<qa_pair>
   <question>Find the pull request with title "Add authentication feature" and tell me who created it.</question>
   <answer>developer123</answer>
</qa_pair>
```
这个问题很糟糕，因为：
- 可以通过对确切标题的直接关键词搜索来解决
- 不需要深入探索或理解
- 不需要综合或分析

**示例 3: 模棱两可的答案格式**
```xml
<qa_pair>
   <question>List all the repositories that have Python as their primary language.</question>
   <answer>repo1, repo2, repo3, data-pipeline, ml-tools</answer>
</qa_pair>
```
这个问题很糟糕，因为：
- 答案是一个可能以任何顺序返回的列表
- 难以通过直接字符串比较进行验证
- LLM 可能会采用不同的格式（JSON 数组、逗号分隔、换行符分隔）
- 最好询问特定的聚合（计数）或最高级（最多星标）

## 验证过程

创建评估后：

1. **检查 XML 文件**以了解模式
2. **加载每个任务指令**，并行使用 MCP 服务器和工具，尝试**自己**解决任务以识别正确答案
3. **标记任何**需要写入或破坏性操作的操作
4. **累积所有正确**答案并替换文档中的任何错误答案
5. **移除任何**需要写入或破坏性操作的 `<qa_pair>`

记得并行解决任务以避免耗尽上下文，然后累积所有答案并在最后对文件进行更改。

## 创建高质量评估的提示

1. **认真思考并提前计划**，然后再生成任务
2. **在有机会时并行化**以加快流程并管理上下文
3. **关注现实用例**，即人类实际上想要完成的任务
4. **创建具有挑战性的问题**，测试 MCP 服务器的功能极限
5. **通过使用历史数据和封闭概念确保稳定性**
6. **验证答案**，通过自己使用 MCP 服务器工具解决问题
7. **迭代和完善**，根据您在过程中学到的内容

---

# 运行评估

创建评估文件后，您可以使用提供的评估工具来测试您的 MCP 服务器。

## 设置

1. **安装依赖项**

   ```bash
   pip install -r scripts/requirements.txt
   ```

   或手动安装：
   ```bash
   pip install anthropic mcp
   ```

2. **设置 API 密钥**

   ```bash
   export ANTHROPIC_API_KEY=your_api_key_here
   ```

## 评估文件格式

评估文件使用带有 `<qa_pair>` 元素的 XML 格式：

```xml
<evaluation>
   <qa_pair>
      <question>Find the project created in Q2 2024 with the highest number of completed tasks. What is the project name?</question>
      <answer>Website Redesign</answer>
   </qa_pair>
   <qa_pair>
      <question>Search for issues labeled as "bug" that were closed in March 2024. Which user closed the most issues? Provide their username.</question>
      <answer>sarah_dev</answer>
   </qa_pair>
</evaluation>
```

## 运行评估

评估脚本 (`scripts/evaluation.py`) 支持三种传输类型：

**重要：**
- **stdio transport**: 评估脚本会自动为您启动和管理 MCP 服务器进程。不要手动运行服务器。
- **sse/http transports**: 您必须在运行评估之前单独启动 MCP 服务器。脚本连接到指定 URL 上已运行的服务器。

### 1. 本地 STDIO 服务器

对于本地运行的 MCP 服务器（脚本自动启动服务器）：

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  evaluation.xml
```

带有环境变量：
```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -e API_KEY=abc123 \
  -e DEBUG=true \
  evaluation.xml
```

### 2. 服务器发送事件 (SSE)

对于基于 SSE 的 MCP 服务器（您必须先启动服务器）：

```bash
python scripts/evaluation.py \
  -t sse \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  -H "X-Custom-Header: value" \
  evaluation.xml
```

### 3. HTTP (可流式 HTTP)

对于基于 HTTP 的 MCP 服务器（您必须先启动服务器）：

```bash
python scripts/evaluation.py \
  -t http \
  -u https://example.com/mcp \
  -H "Authorization: Bearer token123" \
  evaluation.xml
```

## 命令行选项

```
usage: evaluation.py [-h] [-t {stdio,sse,http}] [-m MODEL] [-c COMMAND]
                     [-a ARGS [ARGS ...]] [-e ENV [ENV ...]] [-u URL]
                     [-H HEADERS [HEADERS ...]] [-o OUTPUT]
                     eval_file

positional arguments:
  eval_file             Path to evaluation XML file

optional arguments:
  -h, --help            Show help message
  -t, --transport       Transport type: stdio, sse, or http (default: stdio)
  -m, --model           Claude model to use (default: claude-3-7-sonnet-20250219)
  -o, --output          Output file for report (default: print to stdout)

stdio options:
  -c, --command         Command to run MCP server (e.g., python, node)
  -a, --args            Arguments for the command (e.g., server.py)
  -e, --env             Environment variables in KEY=VALUE format

sse/http options:
  -u, --url             MCP server URL
  -H, --header          HTTP headers in 'Key: Value' format
```

## 输出

评估脚本生成详细报告，包括：

- **摘要统计**:
  - 准确率 (正确/总数)
  - 平均任务持续时间
  - 每个任务的平均工具调用数
  - 总工具调用数

- **每个任务的结果**:
  - 提示和预期响应
  - 代理的实际响应
  - 答案是否正确 (✅/❌)
  - 持续时间和工具调用详细信息
  - 代理对其方法的总结
  - 代理对工具的反馈

### 将报告保存到文件

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_server.py \
  -o evaluation_report.md \
  evaluation.xml
```

## 完整示例工作流

这是创建和运行评估的完整示例：

1. **创建您的评估文件** (`my_evaluation.xml`):

```xml
<evaluation>
   <qa_pair>
      <question>Find the user who created the most issues in January 2024. What is their username?</question>
      <answer>alice_developer</answer>
   </qa_pair>
   <qa_pair>
      <question>Among all pull requests merged in Q1 2024, which repository had the highest number? Provide the repository name.</question>
      <answer>backend-api</answer>
   </qa_pair>
   <qa_pair>
      <question>Find the project that was completed in December 2023 and had the longest duration from start to finish. How many days did it take?</question>
      <answer>127</answer>
   </qa_pair>
</evaluation>
```

2. **安装依赖项**:

```bash
pip install -r scripts/requirements.txt
export ANTHROPIC_API_KEY=your_api_key
```

3. **运行评估**:

```bash
python scripts/evaluation.py \
  -t stdio \
  -c python \
  -a my_mcp_server.py \
  -o report.md \
  my_evaluation.xml
```
