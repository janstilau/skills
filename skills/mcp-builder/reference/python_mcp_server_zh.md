# Python MCP Server 实现指南

## 概览

本文档提供了使用 MCP Python SDK 实现 MCP server 的 Python 具体最佳实践和示例。内容涵盖服务器设置、工具注册模式、使用 Pydantic 进行输入验证、错误处理以及完整的工作示例。

---

## 快速参考

### 关键导入
```python
from mcp.server.fastmcp import FastMCP
from pydantic import BaseModel, Field, field_validator, ConfigDict
from typing import Optional, List, Dict, Any
from enum import Enum
import httpx
```

### 服务器初始化
```python
mcp = FastMCP("service_mcp")
```

### 工具注册模式
```python
@mcp.tool(name="tool_name", annotations={...})
async def tool_function(params: InputModel) -> str:
    # 实现
    pass
```

---

## MCP Python SDK 和 FastMCP

官方 MCP Python SDK 提供了 FastMCP，这是一个用于构建 MCP server 的高级框架。它提供：
- 从函数签名和文档字符串自动生成 description 和 inputSchema
- 用于输入验证的 Pydantic 模型集成
- 基于装饰器的工具注册 `@mcp.tool`

**获取完整的 SDK 文档，请使用 WebFetch 加载：**
`https://raw.githubusercontent.com/modelcontextprotocol/python-sdk/main/README.md`

## 服务器命名规范

Python MCP server 必须遵循以下命名模式：
- **格式**: `{service}_mcp` (小写，下划线分隔)
- **示例**: `github_mcp`, `jira_mcp`, `stripe_mcp`

名称应当：
- 通用（不绑定特定功能）
- 描述正在集成的服务/API
- 易于从任务描述中推断
- 不包含版本号或日期

## 工具实现

### 工具命名

工具名称使用 snake_case（蛇形命名法）（例如 "search_users", "create_project", "get_channel_info"），并使用清晰、面向动作的名称。

**避免命名冲突**：包含服务上下文以防止重叠：
- 使用 "slack_send_message" 而不仅是 "send_message"
- 使用 "github_create_issue" 而不仅是 "create_issue"
- 使用 "asana_list_tasks" 而不仅是 "list_tasks"

### 使用 FastMCP 的工具结构

使用 `@mcp.tool` 装饰器定义工具，并使用 Pydantic 模型进行输入验证：

```python
from pydantic import BaseModel, Field, ConfigDict
from mcp.server.fastmcp import FastMCP

# 初始化 MCP server
mcp = FastMCP("example_mcp")

# 定义用于输入验证的 Pydantic 模型
class ServiceToolInput(BaseModel):
    '''服务工具操作的输入模型。'''
    model_config = ConfigDict(
        str_strip_whitespace=True,  # 自动去除字符串空白
        validate_assignment=True,    # 赋值时验证
        extra='forbid'              # 禁止额外字段
    )

    param1: str = Field(..., description="第一个参数描述 (例如 'user123', 'project-abc')", min_length=1, max_length=100)
    param2: Optional[int] = Field(default=None, description="带约束的可选整数参数", ge=0, le=1000)
    tags: Optional[List[str]] = Field(default_factory=list, description="要应用的标签列表", max_items=10)

@mcp.tool(
    name="service_tool_name",
    annotations={
        "title": "人类可读的工具标题",
        "readOnlyHint": True,     # 工具不修改环境
        "destructiveHint": False,  # 工具不执行破坏性操作
        "idempotentHint": True,    # 重复调用无额外影响
        "openWorldHint": False     # 工具不与外部实体交互
    }
)
async def service_tool_name(params: ServiceToolInput) -> str:
    '''工具描述会自动成为 'description' 字段。

    该工具在服务上执行特定操作。它在处理之前使用 ServiceToolInput Pydantic 模型
    验证所有输入。

    Args:
        params (ServiceToolInput): 包含以下内容的已验证输入参数:
            - param1 (str): 第一个参数描述
            - param2 (Optional[int]): 带默认值的可选参数
            - tags (Optional[List[str]]): 标签列表

    Returns:
        str: 包含操作结果的 JSON 格式响应
    '''
    # 在此实现
    pass
```

## Pydantic v2 关键特性

- 使用 `model_config` 代替嵌套的 `Config` 类
- 使用 `field_validator` 代替已废弃的 `validator`
- 使用 `model_dump()` 代替已废弃的 `dict()`
- 验证器需要 `@classmethod` 装饰器
- 验证器方法需要类型提示

```python
from pydantic import BaseModel, Field, field_validator, ConfigDict

class CreateUserInput(BaseModel):
    model_config = ConfigDict(
        str_strip_whitespace=True,
        validate_assignment=True
    )

    name: str = Field(..., description="用户全名", min_length=1, max_length=100)
    email: str = Field(..., description="用户邮箱地址", pattern=r'^[\w\.-]+@[\w\.-]+\.\w+$')
    age: int = Field(..., description="用户年龄", ge=0, le=150)

    @field_validator('email')
    @classmethod
    def validate_email(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("邮箱不能为空")
        return v.lower()
```

## 响应格式选项

支持多种输出格式以增加灵活性：

```python
from enum import Enum

class ResponseFormat(str, Enum):
    '''工具响应的输出格式。'''
    MARKDOWN = "markdown"
    JSON = "json"

class UserSearchInput(BaseModel):
    query: str = Field(..., description="搜索查询")
    response_format: ResponseFormat = Field(
        default=ResponseFormat.MARKDOWN,
        description="输出格式：'markdown' 为人类可读，'json' 为机器可读"
    )
```

**Markdown 格式**:
- 使用标题、列表和格式化以清晰展示
- 将时间戳转换为人类可读格式 (例如 "2024-01-15 10:30:00 UTC" 而不是 epoch)
- 显示带 ID 的显示名称 (例如 "@john.doe (U123456)")
- 省略冗长的元数据 (例如只显示一个头像 URL，而不是所有尺寸)
- 逻辑分组相关信息

**JSON 格式**:
- 返回适合程序处理的完整、结构化数据
- 包含所有可用字段和元数据
- 使用一致的字段名称和类型

## 分页实现

对于列出资源的工具：

```python
class ListInput(BaseModel):
    limit: Optional[int] = Field(default=20, description="返回的最大结果数", ge=1, le=100)
    offset: Optional[int] = Field(default=0, description="分页跳过的结果数", ge=0)

async def list_items(params: ListInput) -> str:
    # 使用分页进行 API 请求
    data = await api_request(limit=params.limit, offset=params.offset)

    # 返回分页信息
    response = {
        "total": data["total"],
        "count": len(data["items"]),
        "items": data["items"],
        # ...
    }
```
