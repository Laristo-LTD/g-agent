# Hướng Dẫn Phát Triển Plugin

Hướng dẫn này bao gồm mọi thứ bạn cần biết để tạo, phát triển và phân phối plugin cho OpenCode AI.

## Tổng Quan Plugin

### Plugin Là Gì?

Plugin là các module mở rộng giúp tăng cường khả năng của OpenCode thông qua:
- Công Cụ Tùy Chỉnh: Thêm các công cụ AI mới
- Xác Thực: Triển khai các nhà cung cấp xác thực
- Chat Interceptor: Sửa đổi xử lý tin nhắn
- Tool Hook: Chặn và biến đổi việc thực thi công cụ
- Thành Phần UI: Thêm các thành phần TUI (Terminal UI)

### Các Loại Plugin

| Loại | Phần Mở Rộng | Ngữ Cảnh | Trường Hợp Sử Dụng |
|------|-----------|---------|----------|
| Server Plugin | `.server` | Phía máy chủ | Công cụ, xác thực, interceptor |
| TUI Plugin | `.tui` | Giao diện Terminal | Thành phần UI, lệnh |

## Cấu Trúc Plugin

### Cấu Trúc Plugin Tối Thiểu

```
my-plugin/
├── package.json
├── src/
│   ├── index.ts          # Điểm vào chính
│   └── tools/
│       └── my-tool.ts
├── dist/                  # Output đã biên dịch
└── tsconfig.json
```

### package.json

```json
{
  "name": "my-opencode-plugin",
  "version": "1.0.0",
  "type": "module",
  "main": "dist/index.js",
  "exports": {
    ".": {
      "server": "./dist/index.js"
    }
  },
  "engines": {
    "opencode": ">=1.0.0 <2.0.0"
  }
}
```

## Điểm Vào Plugin

### Điểm Vào Server Plugin

```typescript
import { Plugin } from "@opencode-ai/plugin"
import { MyTool } from "./tools/my-tool"

export const server: Plugin = async (input, options) => {
  return {
    tool: {
      my_tool: MyTool,
    },
  }
}
```

### Điểm Vào TUI Plugin

```typescript
import { TuiPlugin } from "@opencode-ai/plugin"

export const tui: TuiPlugin = async (api) => {
  return {
    commands: [
      {
        name: "my-command",
        description: "Lệnh tùy chỉnh của tôi",
        execute: async () => {
          api.ui.toast("Xin chào từ plugin!")
        },
      },
    ],
  }
}
```

## Tham Khảo API Plugin

### PluginInput

```typescript
export type PluginInput = {
  client: ReturnType<typeof createOpencodeClient>
  project: Project
  directory: string
  worktree: string
  serverUrl: URL
  $: BunShell
}
```

## Tạo Plugin Mới

### Bước 1: Khởi Tạo Dự Án

```bash
mkdir my-plugin && cd my-plugin
npm init -y
npm install -D typescript @types/node
npm install @opencode-ai/plugin
```

### Bước 2: Tạo Code Plugin

```typescript
import { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin/tool"

const myTool = tool({
  description: "Thực hiện thao tác tùy chỉnh với đầu vào đã cho",
  args: {
    input: tool.schema.string().describe("Văn bản đầu vào cần xử lý"),
    options: tool.schema.object({
      verbose: tool.schema.boolean().optional(),
    }).optional(),
  },
  async execute(args, context) {
    const result = await performOperation(args.input, args.options)
    return JSON.stringify(result, null, 2)
  },
})

export const server: Plugin = async (input, options) => {
  return {
    tool: {
      my_custom_tool: myTool,
    },
  }
}
```

### Bước 3: Cài Đặt Plugin

Chỉnh sửa `opencode.jsonc`:

```jsonc
{
  "plugins": [
    "my-plugin"
  ]
}
```

## Plugin Hooks

### Event Hook

```typescript
export const server: Plugin = async (input) => {
  return {
    event: async ({ event }) => {
      console.log("Đã nhận event:", event.type)
    },
  }
}
```

### Tool Execute Hooks

```typescript
export const server: Plugin = async (input) => {
  return {
    "tool.execute.before": async ({ tool, args }, output) => {
      console.log(`Tool ${tool} được gọi với:`, args)
      output.args = sanitizeArgs(args)
    },
    "tool.execute.after": async ({ tool, title, output, metadata }, result) => {
      console.log(`Tool ${tool} hoàn thành:`, title)
      await logToolUsage(tool, metadata)
    },
  }
}
```

## Phát Triển Công Cụ

### Tool Definition Helper

```typescript
import { tool } from "@opencode-ai/plugin/tool"

const MyTool = tool({
  description: "Mô tả công cụ làm gì",
  args: {
    requiredString: tool.schema.string().min(1).max(1000),
    count: tool.schema.number().int().min(0).max(100).default(10),
    verbose: tool.schema.boolean().optional(),
    format: tool.schema.enum(["json", "yaml", "xml"]).default("json"),
  },
  async execute(args, context) {
    return "Chuỗi kết quả"
  },
})
```

### ToolContext

```typescript
interface ToolContext {
  sessionID: string
  messageID: string
  agent: string
  directory: string
  worktree: string
  abort: AbortSignal
  metadata(input: { key: string; value: unknown }): void
  ask(input: AskInput): Promise<void>
}
```

## Kiểm Thử Plugin

### Kiểm Thử Đơn Vị

```typescript
import { describe, it, expect } from "bun:test"
import { MyTool } from "./my-tool"

describe("MyTool", () => {
  it("nên xử lý đầu vào đúng cách", async () => {
    const context = createMockContext()
    const result = await MyTool.execute({ input: "test" }, context)
    expect(result).toContain("test")
  })
})
```

## Phân Phối Plugin

### npm Registry

```bash
npm publish --access public
```

Người dùng có thể cài đặt với:

```bash
opencode plugin add my-package
```

Hoặc thêm vào `opencode.jsonc`:

```jsonc
{
  "plugins": ["my-package"]
}
```

### Khả Năng Tương Thích Phiên Bản

```json
{
  "engines": {
    "opencode": ">=1.0.0 <2.0.0"
  }
}
```

## Template Plugin Hoàn Chỉnh

```typescript
import { Plugin } from "@opencode-ai/plugin"
import { tool } from "@opencode-ai/plugin/tool"

const MyTool = tool({
  description: "Mô tả công cụ này làm gì",
  args: {
    input: tool.schema.string().describe("Đầu vào"),
    options: tool.schema.object({
      verbose: tool.schema.boolean().optional(),
    }).optional(),
  },
  async execute(args, context) {
    const result = doSomething(args.input, args.options)
    return JSON.stringify(result)
  },
})

export const server: Plugin = async (input, options) => {
  return {
    event: async ({ event }) => {},
    tool: {
      my_tool: MyTool,
    },
    "chat.message": async (input, output) => {},
    "tool.execute.before": async (input, output) => {},
    "tool.execute.after": async (input, output) => {},
  }
}
```
