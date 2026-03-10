
# Ollama API Chat：正确传递 Tools 参数的完整指南

调用 Ollama 的 `/api/chat` 接口时，如何正确传递 `tools`（工具调用）参数的格式，我会给你完整的示例（包括 Python 代码调用和原始 HTTP 请求格式），让你能直接复用。

### 核心说明

Ollama 的 `/api/chat` 接口支持 `tools` 参数（需模型支持工具调用，如 Qwen2.5、DeepSeek-R1 等），格式遵循「工具定义 + 调用参数」的规范，核心结构是：

1. `tools` 数组：定义可用的工具列表（名称、描述、参数schema）；

2. `tool_choice`（可选）：指定模型是否/如何调用工具（`auto`/`required`/`none`/指定工具名）。

---

### 示例1：Python 代码调用（ollama-python 0.6.1）

这是最常用的方式，直接用 `client.chat()` 传递 `tools` 参数：

```Python

from ollama import Client, ResponseError
import json

# 初始化客户端
client = Client(host="http://localhost:11434")

# 1. 定义工具列表（核心：每个工具需包含 name/description/parameters）
tools = [
    {
        # 工具名称（唯一标识）
        "name": "get_weather",
        # 工具描述（告诉模型该工具的用途，越详细越好）
        "description": "获取指定城市的实时天气信息",
        # 工具参数的 JSON Schema 定义（模型据此生成参数）
        "parameters": {
            "type": "object",
            "properties": {
                "city": {
                    "type": "string",
                    "description": "城市名称，如北京、上海、广州"
                },
                "unit": {
                    "type": "string",
                    "description": "温度单位，可选值：摄氏度（℃）、华氏度（℉），默认摄氏度",
                    "enum": ["℃", "℉"],
                    "default": "℃"
                }
            },
            # 必填参数（模型必须生成的参数）
            "required": ["city"]
        }
    },
    {
        "name": "calculate",
        "description": "执行简单的数学计算（加减乘除）",
        "parameters": {
            "type": "object",
            "properties": {
                "expression": {
                    "type": "string",
                    "description": "数学表达式，如 1+2*3、(8-4)/2"
                }
            },
            "required": ["expression"]
        }
    }
]

try:
    # 2. 调用 /api/chat 接口，传递 tools 参数
    response = client.chat(
        model="qwen2.5:7b",  # 需使用支持工具调用的模型
        messages=[
            {"role": "user", "content": "帮我查一下香港今天的天气，再计算 100*20+50 的结果"}
        ],
        tools=tools,  # 传递工具定义
        tool_choice="auto",  # 自动决定是否调用工具（可选：required/强制调用，none/不调用）
        stream=False  # 非流式返回，便于查看完整工具调用结果
    )

    # 3. 解析响应（模型会返回 tool_calls 字段）
    print("=== 完整响应 ===")
    print(json.dumps(response, indent=2, ensure_ascii=False))

    # 提取工具调用结果
    if "tool_calls" in response["message"]:
        print("\n=== 模型调用的工具 ===")
        for tool_call in response["message"]["tool_calls"]:
            print(f"工具名称：{tool_call['function']['name']}")
            print(f"调用参数：{json.dumps(tool_call['function']['arguments'], indent=2, ensure_ascii=False)}")

except ResponseError as e:
    print(f"调用失败：{e.error}（状态码：{e.status_code}）")
```

#### 代码执行后的典型响应（关键部分）：

```JSON

{
  "message": {
    "role": "assistant",
    "content": "",  // 工具调用时content为空
    "tool_calls": [
      {
        "function": {
          "name": "get_weather",
          "arguments": {
            "city": "香港",
            "unit": "℃"
          }
        }
      },
      {
        "function": {
          "name": "calculate",
          "arguments": {
            "expression": "100*20+50"
          }
        }
      }
    ]
  },
  "done": true
}
```

---

### 示例2：原始 HTTP POST 请求格式（curl 命令）

如果你不用 Python SDK，直接调用 `/api/chat` 接口，请求体格式如下：

```Bash

curl http://localhost:11434/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5:7b",
    "messages": [
      {"role": "user", "content": "帮我查一下香港今天的天气，再计算 100*20+50 的结果"}
    ],
    "tools": [
      {
        "name": "get_weather",
        "description": "获取指定城市的实时天气信息",
        "parameters": {
          "type": "object",
          "properties": {
            "city": {
              "type": "string",
              "description": "城市名称，如北京、上海、广州"
            },
            "unit": {
              "type": "string",
              "description": "温度单位，可选值：摄氏度（℃）、华氏度（℉），默认摄氏度",
              "enum": ["℃", "℉"],
              "default": "℃"
            }
          },
          "required": ["city"]
        }
      },
      {
        "name": "calculate",
        "description": "执行简单的数学计算（加减乘除）",
        "parameters": {
          "type": "object",
          "properties": {
            "expression": {
              "type": "string",
              "description": "数学表达式，如 1+2*3、(8-4)/2"
            }
          },
          "required": ["expression"]
        }
      }
    ],
    "tool_choice": "auto",
    "stream": false
  }'
```

---

### 关键格式要点

1. **tools 数组的必填字段**：

    - `name`：工具唯一名称（英文/数字，无特殊字符）；

    - `description`：工具用途描述（模型依赖此判断是否调用）；

    - `parameters`：JSON Schema 格式，定义工具的入参（`type`/`properties`/`required` 是核心）。

2. **tool_choice 参数可选值**：

    - `auto`：模型自动判断是否调用工具（默认）；

    - `required`：强制模型调用至少一个工具；

    - `none`：禁止模型调用工具（仅返回文本）；

    - `"工具名"`：强制调用指定工具（如 `"get_weather"`）。

3. **响应格式**：

    - 模型调用工具时，`message.content` 为空，`message.tool_calls` 包含调用的工具列表；

    - 模型不调用工具时，`tool_calls` 字段不存在，`content` 为文本回答。

---

### 总结

1. `/api/chat` 的 `tools` 参数是**数组格式**，每个元素需包含 `name`/`description`/`parameters`（JSON Schema）；

2. `tool_choice` 控制模型是否调用工具，建议先设为 `auto` 测试；

3. 响应中通过 `message.tool_calls` 提取模型的工具调用指令，后续可根据指令执行真实工具逻辑。

