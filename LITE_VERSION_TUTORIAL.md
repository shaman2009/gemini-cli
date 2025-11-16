# Gemini CLI Lite 版本实现教程

> 本教程将教你从零开始实现一个简化版的 Gemini CLI，只保留核心功能，去除复杂的 UI 和高级特性。

---

## 📋 目录

1. [项目概述](#项目概述)
2. [核心功能分析](#核心功能分析)
3. [Lite 版本架构设计](#lite-版本架构设计)
4. [分步实现指南](#分步实现指南)
5. [完整代码示例](#完整代码示例)
6. [测试和运行](#测试和运行)
7. [扩展建议](#扩展建议)

---

## 项目概述

### 什么是 Gemini CLI Lite?

Gemini CLI Lite 是原始 Gemini CLI 的简化版本，专注于核心功能：

- ✅ **基础功能**: 与 Google Gemini API 交互
- ✅ **简单工具系统**: 支持文件读写、Shell 命令
- ✅ **命令行界面**: 纯文本交互，无复杂 UI
- ❌ **不包含**: MCP 集成、复杂主题、IDE 集成、沙箱等

### 技术栈选择

```
语言: TypeScript (或 JavaScript)
运行时: Node.js (>= 20.0.0)
核心依赖:
  - @google/genai: Gemini API SDK
  - yargs: 命令行参数解析
  - readline: 交互式输入
```

---

## 核心功能分析

### 完整版 vs Lite 版功能对比

| 功能模块 | 完整版 | Lite 版 | 说明 |
|---------|--------|---------|------|
| Gemini API 集成 | ✅ | ✅ | 核心功能 |
| 流式响应 | ✅ | ✅ | 提升体验 |
| 工具调用 (Function Calling) | ✅ | ✅ (简化) | 关键特性 |
| 对话历史管理 | ✅ | ✅ (简化) | 必需功能 |
| 认证 (OAuth2) | ✅ | ✅ (仅 API Key) | 简化认证 |
| React/Ink UI | ✅ | ❌ | 使用简单 readline |
| MCP 集成 | ✅ | ❌ | 高级功能 |
| 沙箱执行 | ✅ | ❌ | 安全特性 |
| 主题系统 | ✅ | ❌ | UI 美化 |
| IDE 集成 | ✅ | ❌ | 高级功能 |
| 政策引擎 | ✅ | ❌ | 企业特性 |
| Token 缓存 | ✅ | ❌ | 优化功能 |
| 上下文压缩 | ✅ | ❌ | 优化功能 |
| 循环检测 | ✅ | ❌ | 安全特性 |
| 遥测系统 | ✅ | ❌ | 监控功能 |

### 核心执行流程（简化版）

```
┌─────────────────────────────────────────┐
│  1. 启动 CLI                             │
│     - 加载配置                           │
│     - 初始化 API 客户端                  │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  2. 用户输入循环                         │
│     - 读取用户提示                       │
│     - 构建请求                           │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  3. 发送到 Gemini API                    │
│     - 包含对话历史                       │
│     - 包含工具定义                       │
│     - 流式接收响应                       │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  4. 处理响应                             │
│     - 显示文本内容                       │
│     - 检测工具调用                       │
└─────────────────────────────────────────┘
              ↓
┌─────────────────────────────────────────┐
│  5. 执行工具 (如果有)                    │
│     - 执行文件读写/Shell 等              │
│     - 将结果返回给 API                   │
│     - 继续对话                           │
└─────────────────────────────────────────┘
              ↓
         返回步骤 2
```

---

## Lite 版本架构设计

### 目录结构

```
gemini-cli-lite/
├── src/
│   ├── index.ts              # 主入口
│   ├── config.ts             # 配置管理
│   ├── client.ts             # Gemini API 客户端
│   ├── chat.ts               # 聊天管理
│   ├── tools/                # 工具系统
│   │   ├── base.ts           # 工具基类
│   │   ├── registry.ts       # 工具注册表
│   │   ├── read-file.ts      # 读文件工具
│   │   ├── write-file.ts     # 写文件工具
│   │   └── shell.ts          # Shell 工具
│   └── utils/                # 工具函数
│       ├── format.ts         # 格式化输出
│       └── errors.ts         # 错误处理
├── package.json
├── tsconfig.json
└── .env.example              # API Key 配置示例
```

### 核心类设计

```typescript
// 1. Config - 配置管理
class Config {
  apiKey: string;
  model: string;
  temperature: number;
}

// 2. GeminiClient - API 客户端
class GeminiClient {
  async sendMessage(message: string): Promise<Response>
  async *streamResponse(): AsyncGenerator<Chunk>
}

// 3. ChatManager - 对话管理
class ChatManager {
  history: Message[];
  addMessage(role: string, content: string): void
  getHistory(): Message[]
}

// 4. Tool - 工具基类
abstract class Tool {
  name: string;
  description: string;
  abstract execute(params: any): Promise<ToolResult>
}

// 5. ToolRegistry - 工具注册
class ToolRegistry {
  tools: Map<string, Tool>;
  registerTool(tool: Tool): void
  getTool(name: string): Tool | undefined
  getFunctionDeclarations(): FunctionDeclaration[]
}
```

---

## 分步实现指南

### 第一步: 项目初始化

```bash
# 1. 创建项目目录
mkdir gemini-cli-lite
cd gemini-cli-lite

# 2. 初始化 npm 项目
npm init -y

# 3. 安装依赖
npm install @google/genai dotenv yargs
npm install -D typescript @types/node @types/yargs tsx

# 4. 初始化 TypeScript
npx tsc --init
```

**配置 `tsconfig.json`**:

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "outDir": "./dist",
    "rootDir": "./src",
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "resolveJsonModule": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules"]
}
```

**配置 `package.json`**:

```json
{
  "name": "gemini-cli-lite",
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "tsx src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js"
  },
  "bin": {
    "gemini-lite": "./dist/index.js"
  }
}
```

---

### 第二步: 配置管理 (`src/config.ts`)

```typescript
/**
 * 配置管理模块
 * 负责加载和管理 API Key、模型选择等配置
 */
import dotenv from 'dotenv';
import fs from 'fs';
import path from 'path';
import os from 'os';

dotenv.config();

export interface ConfigOptions {
  apiKey?: string;
  model?: string;
  temperature?: number;
  maxTokens?: number;
}

export class Config {
  private apiKey: string;
  private model: string;
  private temperature: number;
  private maxTokens: number;
  private configDir: string;

  constructor(options: ConfigOptions = {}) {
    this.configDir = path.join(os.homedir(), '.gemini-lite');
    this.ensureConfigDir();

    // 优先级: 参数 > 环境变量 > 配置文件 > 默认值
    this.apiKey =
      options.apiKey ||
      process.env.GEMINI_API_KEY ||
      this.loadSavedApiKey() ||
      '';

    this.model = options.model || 'gemini-2.0-flash-exp';
    this.temperature = options.temperature ?? 0.7;
    this.maxTokens = options.maxTokens ?? 8192;

    if (!this.apiKey) {
      throw new Error(
        'API Key not found. Please set GEMINI_API_KEY environment variable ' +
        'or create ~/.gemini-lite/config.json with your API key.'
      );
    }
  }

  private ensureConfigDir(): void {
    if (!fs.existsSync(this.configDir)) {
      fs.mkdirSync(this.configDir, { recursive: true });
    }
  }

  private loadSavedApiKey(): string | null {
    const configPath = path.join(this.configDir, 'config.json');
    if (fs.existsSync(configPath)) {
      try {
        const config = JSON.parse(fs.readFileSync(configPath, 'utf-8'));
        return config.apiKey || null;
      } catch (error) {
        console.warn('Failed to load config file:', error);
        return null;
      }
    }
    return null;
  }

  saveApiKey(apiKey: string): void {
    const configPath = path.join(this.configDir, 'config.json');
    const config = { apiKey };
    fs.writeFileSync(configPath, JSON.stringify(config, null, 2));
  }

  getApiKey(): string {
    return this.apiKey;
  }

  getModel(): string {
    return this.model;
  }

  getTemperature(): number {
    return this.temperature;
  }

  getMaxTokens(): number {
    return this.maxTokens;
  }

  getHistoryPath(): string {
    return path.join(this.configDir, 'history.json');
  }
}
```

---

### 第三步: 工具系统实现

#### 3.1 工具基类 (`src/tools/base.ts`)

```typescript
/**
 * 工具基类
 * 所有工具都继承自这个基类
 */
import type { FunctionDeclaration } from '@google/genai';

export interface ToolResult {
  success: boolean;
  output: string;
  error?: string;
}

export abstract class Tool {
  constructor(
    public readonly name: string,
    public readonly description: string,
    public readonly parameters: Record<string, any>
  ) {}

  /**
   * 执行工具
   */
  abstract execute(params: Record<string, any>): Promise<ToolResult>;

  /**
   * 获取 Gemini API 函数声明
   */
  getDeclaration(): FunctionDeclaration {
    return {
      name: this.name,
      description: this.description,
      parameters: {
        type: 'object',
        properties: this.parameters,
        required: Object.keys(this.parameters),
      },
    };
  }
}
```

#### 3.2 读文件工具 (`src/tools/read-file.ts`)

```typescript
/**
 * 读文件工具
 */
import fs from 'fs/promises';
import path from 'path';
import { Tool, type ToolResult } from './base.js';

export class ReadFileTool extends Tool {
  constructor() {
    super(
      'read_file',
      'Reads the contents of a file from the filesystem. Returns the file content as text.',
      {
        file_path: {
          type: 'string',
          description: 'The absolute or relative path to the file to read',
        },
      }
    );
  }

  async execute(params: { file_path: string }): Promise<ToolResult> {
    try {
      const filePath = path.resolve(params.file_path);

      // 安全检查: 确保文件存在
      const stats = await fs.stat(filePath);
      if (!stats.isFile()) {
        return {
          success: false,
          output: '',
          error: `Path is not a file: ${filePath}`,
        };
      }

      // 读取文件内容
      const content = await fs.readFile(filePath, 'utf-8');

      return {
        success: true,
        output: `File: ${filePath}\n\n${content}`,
      };
    } catch (error: any) {
      return {
        success: false,
        output: '',
        error: `Failed to read file: ${error.message}`,
      };
    }
  }
}
```

#### 3.3 写文件工具 (`src/tools/write-file.ts`)

```typescript
/**
 * 写文件工具
 */
import fs from 'fs/promises';
import path from 'path';
import { Tool, type ToolResult } from './base.js';

export class WriteFileTool extends Tool {
  constructor() {
    super(
      'write_file',
      'Writes content to a file. Creates the file if it does not exist, or overwrites it if it does.',
      {
        file_path: {
          type: 'string',
          description: 'The absolute or relative path to the file to write',
        },
        content: {
          type: 'string',
          description: 'The content to write to the file',
        },
      }
    );
  }

  async execute(params: { file_path: string; content: string }): Promise<ToolResult> {
    try {
      const filePath = path.resolve(params.file_path);

      // 确保目录存在
      const dir = path.dirname(filePath);
      await fs.mkdir(dir, { recursive: true });

      // 写入文件
      await fs.writeFile(filePath, params.content, 'utf-8');

      return {
        success: true,
        output: `Successfully wrote ${params.content.length} characters to ${filePath}`,
      };
    } catch (error: any) {
      return {
        success: false,
        output: '',
        error: `Failed to write file: ${error.message}`,
      };
    }
  }
}
```

#### 3.4 Shell 工具 (`src/tools/shell.ts`)

```typescript
/**
 * Shell 命令执行工具
 */
import { exec } from 'child_process';
import { promisify } from 'util';
import { Tool, type ToolResult } from './base.js';

const execAsync = promisify(exec);

export class ShellTool extends Tool {
  constructor() {
    super(
      'shell',
      'Executes a shell command and returns the output. Use with caution.',
      {
        command: {
          type: 'string',
          description: 'The shell command to execute',
        },
      }
    );
  }

  async execute(params: { command: string }): Promise<ToolResult> {
    try {
      const { stdout, stderr } = await execAsync(params.command, {
        timeout: 30000, // 30 秒超时
        maxBuffer: 1024 * 1024, // 1MB 最大输出
      });

      const output = [
        `Command: ${params.command}`,
        stdout ? `\nStdout:\n${stdout}` : '',
        stderr ? `\nStderr:\n${stderr}` : '',
      ].join('');

      return {
        success: true,
        output,
      };
    } catch (error: any) {
      return {
        success: false,
        output: error.stdout || '',
        error: `Command failed: ${error.message}\n${error.stderr || ''}`,
      };
    }
  }
}
```

#### 3.5 工具注册表 (`src/tools/registry.ts`)

```typescript
/**
 * 工具注册表
 * 管理所有可用工具
 */
import type { FunctionDeclaration } from '@google/genai';
import type { Tool, ToolResult } from './base.js';
import { ReadFileTool } from './read-file.js';
import { WriteFileTool } from './write-file.js';
import { ShellTool } from './shell.js';

export class ToolRegistry {
  private tools: Map<string, Tool> = new Map();

  constructor() {
    // 注册内置工具
    this.registerTool(new ReadFileTool());
    this.registerTool(new WriteFileTool());
    this.registerTool(new ShellTool());
  }

  registerTool(tool: Tool): void {
    if (this.tools.has(tool.name)) {
      console.warn(`Tool ${tool.name} is already registered. Overwriting.`);
    }
    this.tools.set(tool.name, tool);
  }

  getTool(name: string): Tool | undefined {
    return this.tools.get(name);
  }

  getAllTools(): Tool[] {
    return Array.from(this.tools.values());
  }

  getFunctionDeclarations(): FunctionDeclaration[] {
    return this.getAllTools().map(tool => tool.getDeclaration());
  }

  async executeTool(name: string, params: Record<string, any>): Promise<ToolResult> {
    const tool = this.getTool(name);
    if (!tool) {
      return {
        success: false,
        output: '',
        error: `Tool not found: ${name}`,
      };
    }

    try {
      return await tool.execute(params);
    } catch (error: any) {
      return {
        success: false,
        output: '',
        error: `Tool execution failed: ${error.message}`,
      };
    }
  }
}
```

---

### 第四步: Gemini 客户端实现 (`src/client.ts`)

```typescript
/**
 * Gemini API 客户端
 * 处理与 Google Gemini API 的所有交互
 */
import { GoogleGenerativeAI, type Content, type Part } from '@google/genai';
import type { Config } from './config.js';
import type { ToolRegistry } from './tools/registry.js';

export interface Message {
  role: 'user' | 'model';
  parts: Part[];
}

export class GeminiClient {
  private genAI: GoogleGenerativeAI;
  private model: any;
  private history: Content[] = [];

  constructor(
    private config: Config,
    private toolRegistry: ToolRegistry
  ) {
    this.genAI = new GoogleGenerativeAI(config.getApiKey());
    this.initializeModel();
  }

  private initializeModel(): void {
    const tools = this.toolRegistry.getFunctionDeclarations();

    this.model = this.genAI.getGenerativeModel({
      model: this.config.getModel(),
      generationConfig: {
        temperature: this.config.getTemperature(),
        maxOutputTokens: this.config.getMaxTokens(),
      },
      tools: tools.length > 0 ? [{ functionDeclarations: tools }] : undefined,
      systemInstruction: this.getSystemInstruction(),
    });
  }

  private getSystemInstruction(): string {
    return `You are a helpful AI assistant with access to file system and shell tools.

When using tools:
- Always verify file paths before reading or writing
- Use relative paths when possible
- For shell commands, explain what you're doing
- Ask for confirmation before destructive operations

Current working directory: ${process.cwd()}
Available tools: ${this.toolRegistry.getAllTools().map(t => t.name).join(', ')}`;
  }

  /**
   * 发送消息并处理响应
   */
  async *sendMessage(
    userMessage: string
  ): AsyncGenerator<string, void, unknown> {
    // 添加用户消息到历史
    this.history.push({
      role: 'user',
      parts: [{ text: userMessage }],
    });

    let continueConversation = true;
    let turnCount = 0;
    const MAX_TURNS = 10; // 防止无限循环

    while (continueConversation && turnCount < MAX_TURNS) {
      turnCount++;

      // 发送请求
      const chat = this.model.startChat({ history: this.history });
      const result = await chat.sendMessageStream(userMessage);

      let fullText = '';
      let functionCalls: any[] = [];

      // 流式接收响应
      for await (const chunk of result.stream) {
        const chunkText = chunk.text();
        if (chunkText) {
          fullText += chunkText;
          yield chunkText; // 实时输出文本
        }

        // 检测函数调用
        const part = chunk.candidates?.[0]?.content?.parts?.[0];
        if (part && 'functionCall' in part) {
          functionCalls.push(part.functionCall);
        }
      }

      // 获取完整响应
      const response = await result.response;
      const modelMessage = response.candidates?.[0]?.content;

      if (modelMessage) {
        this.history.push(modelMessage);
      }

      // 处理函数调用
      if (functionCalls.length > 0) {
        yield '\n\n🔧 Executing tools...\n';

        const functionResponses: Part[] = [];

        for (const funcCall of functionCalls) {
          yield `\n➤ Tool: ${funcCall.name}\n`;
          yield `  Parameters: ${JSON.stringify(funcCall.args, null, 2)}\n`;

          // 执行工具
          const result = await this.toolRegistry.executeTool(
            funcCall.name,
            funcCall.args
          );

          if (result.success) {
            yield `  ✓ Success\n`;
          } else {
            yield `  ✗ Error: ${result.error}\n`;
          }

          // 构建函数响应
          functionResponses.push({
            functionResponse: {
              name: funcCall.name,
              response: {
                success: result.success,
                output: result.output,
                error: result.error,
              },
            },
          });
        }

        // 将函数响应添加到历史
        this.history.push({
          role: 'user',
          parts: functionResponses,
        });

        // 继续对话以获取模型的最终响应
        userMessage = ''; // 空消息，让模型基于工具结果继续
        continue;
      }

      // 没有更多函数调用，结束
      continueConversation = false;
    }

    if (turnCount >= MAX_TURNS) {
      yield '\n\n⚠️ Maximum conversation turns reached.\n';
    }
  }

  getHistory(): Content[] {
    return this.history;
  }

  clearHistory(): void {
    this.history = [];
  }
}
```

---

### 第五步: 主程序入口 (`src/index.ts`)

```typescript
#!/usr/bin/env node
/**
 * Gemini CLI Lite - 主入口文件
 */
import readline from 'readline';
import yargs from 'yargs';
import { hideBin } from 'yargs/helpers';
import { Config } from './config.js';
import { GeminiClient } from './client.js';
import { ToolRegistry } from './tools/registry.js';
import chalk from 'chalk'; // 可选: 用于彩色输出

interface Args {
  apiKey?: string;
  model?: string;
  temperature?: number;
  prompt?: string;
}

async function main() {
  // 解析命令行参数
  const argv = await yargs(hideBin(process.argv))
    .option('api-key', {
      alias: 'k',
      type: 'string',
      description: 'Gemini API Key',
    })
    .option('model', {
      alias: 'm',
      type: 'string',
      description: 'Model to use',
      default: 'gemini-2.0-flash-exp',
    })
    .option('temperature', {
      alias: 't',
      type: 'number',
      description: 'Temperature for generation',
      default: 0.7,
    })
    .option('prompt', {
      alias: 'p',
      type: 'string',
      description: 'Single prompt (non-interactive mode)',
    })
    .help()
    .alias('help', 'h')
    .version('1.0.0')
    .parse() as Args;

  try {
    // 初始化配置
    const config = new Config({
      apiKey: argv.apiKey,
      model: argv.model,
      temperature: argv.temperature,
    });

    // 初始化工具注册表
    const toolRegistry = new ToolRegistry();

    // 初始化 Gemini 客户端
    const client = new GeminiClient(config, toolRegistry);

    console.log('🤖 Gemini CLI Lite v1.0.0');
    console.log(`📦 Model: ${config.getModel()}`);
    console.log(`🌡️  Temperature: ${config.getTemperature()}`);
    console.log('');

    // 非交互模式: 单次提示
    if (argv.prompt) {
      await handleSinglePrompt(client, argv.prompt);
      return;
    }

    // 交互模式
    await startInteractiveMode(client);

  } catch (error: any) {
    console.error('❌ Error:', error.message);
    process.exit(1);
  }
}

/**
 * 处理单次提示（非交互模式）
 */
async function handleSinglePrompt(client: GeminiClient, prompt: string) {
  try {
    for await (const chunk of client.sendMessage(prompt)) {
      process.stdout.write(chunk);
    }
    console.log('\n');
  } catch (error: any) {
    console.error('Error:', error.message);
    process.exit(1);
  }
}

/**
 * 交互模式
 */
async function startInteractiveMode(client: GeminiClient) {
  const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout,
    prompt: '💬 You> ',
  });

  console.log('Type your message and press Enter. Type /exit to quit.\n');
  rl.prompt();

  rl.on('line', async (line: string) => {
    const input = line.trim();

    // 处理特殊命令
    if (input === '/exit' || input === '/quit') {
      console.log('👋 Goodbye!');
      rl.close();
      process.exit(0);
    }

    if (input === '/clear') {
      client.clearHistory();
      console.log('🗑️  History cleared.\n');
      rl.prompt();
      return;
    }

    if (input === '/history') {
      const history = client.getHistory();
      console.log('\n📜 Conversation History:');
      console.log(JSON.stringify(history, null, 2));
      console.log('');
      rl.prompt();
      return;
    }

    if (!input) {
      rl.prompt();
      return;
    }

    try {
      // 发送消息并流式显示响应
      process.stdout.write('\n🤖 Assistant> ');

      for await (const chunk of client.sendMessage(input)) {
        process.stdout.write(chunk);
      }

      console.log('\n');
    } catch (error: any) {
      console.error('\n❌ Error:', error.message, '\n');
    }

    rl.prompt();
  });

  rl.on('close', () => {
    console.log('\n👋 Goodbye!');
    process.exit(0);
  });
}

// 启动应用
main().catch((error) => {
  console.error('Fatal error:', error);
  process.exit(1);
});
```

---

## 完整代码示例

### 项目文件清单

```
gemini-cli-lite/
├── src/
│   ├── index.ts              # ✅ 主入口
│   ├── config.ts             # ✅ 配置管理
│   ├── client.ts             # ✅ Gemini 客户端
│   ├── tools/
│   │   ├── base.ts           # ✅ 工具基类
│   │   ├── registry.ts       # ✅ 工具注册表
│   │   ├── read-file.ts      # ✅ 读文件工具
│   │   ├── write-file.ts     # ✅ 写文件工具
│   │   └── shell.ts          # ✅ Shell 工具
├── package.json              # ✅
├── tsconfig.json             # ✅
├── .env.example              # ✅
└── README.md
```

### `.env.example`

```bash
# Gemini API Key
# Get your API key from: https://aistudio.google.com/app/apikey
GEMINI_API_KEY=your_api_key_here
```

---

## 测试和运行

### 1. 安装依赖

```bash
npm install
```

### 2. 配置 API Key

```bash
# 方式 1: 环境变量
export GEMINI_API_KEY="your_api_key_here"

# 方式 2: .env 文件
cp .env.example .env
# 编辑 .env 文件，填入你的 API Key

# 方式 3: 配置文件
mkdir -p ~/.gemini-lite
echo '{"apiKey": "your_api_key_here"}' > ~/.gemini-lite/config.json
```

### 3. 运行（开发模式）

```bash
# 交互模式
npm run dev

# 单次提示模式
npm run dev -- --prompt "Hello, who are you?"

# 指定模型
npm run dev -- --model gemini-2.0-flash-exp
```

### 4. 构建和安装

```bash
# 构建
npm run build

# 全局安装
npm install -g .

# 使用
gemini-lite
gemini-lite --prompt "Write a hello world in Python"
```

### 5. 测试示例

#### 基础对话

```
💬 You> Hello! Can you help me write a Python script?

🤖 Assistant> Of course! I'd be happy to help you write a Python script.
What would you like the script to do?
```

#### 使用工具 - 创建文件

```
💬 You> Create a file called hello.py with a simple hello world program

🤖 Assistant>
🔧 Executing tools...

➤ Tool: write_file
  Parameters: {
    "file_path": "hello.py",
    "content": "print('Hello, World!')\n"
  }
  ✓ Success

I've created a file called hello.py with a simple "Hello, World!" program.
```

#### 使用工具 - 读取文件

```
💬 You> Read the hello.py file we just created

🤖 Assistant>
🔧 Executing tools...

➤ Tool: read_file
  Parameters: {
    "file_path": "hello.py"
  }
  ✓ Success

The hello.py file contains:
```python
print('Hello, World!')
```
```

#### 使用工具 - 执行命令

```
💬 You> Run the hello.py script

🤖 Assistant>
🔧 Executing tools...

➤ Tool: shell
  Parameters: {
    "command": "python hello.py"
  }
  ✓ Success

The script executed successfully and printed:
Hello, World!
```

---

## 扩展建议

### 1. 添加更多工具

```typescript
// src/tools/list-files.ts
export class ListFilesTool extends Tool {
  constructor() {
    super(
      'list_files',
      'Lists files in a directory',
      {
        directory: {
          type: 'string',
          description: 'Directory path to list',
        },
      }
    );
  }

  async execute(params: { directory: string }): Promise<ToolResult> {
    const files = await fs.readdir(params.directory);
    return {
      success: true,
      output: files.join('\n'),
    };
  }
}
```

### 2. 添加对话历史持久化

```typescript
// src/utils/history.ts
export class HistoryManager {
  constructor(private historyPath: string) {}

  async save(history: Content[]): Promise<void> {
    await fs.writeFile(
      this.historyPath,
      JSON.stringify(history, null, 2)
    );
  }

  async load(): Promise<Content[]> {
    try {
      const data = await fs.readFile(this.historyPath, 'utf-8');
      return JSON.parse(data);
    } catch {
      return [];
    }
  }
}
```

### 3. 添加 Markdown 渲染

```bash
npm install marked terminal-kit
```

```typescript
import { marked } from 'marked';
import { terminal } from 'terminal-kit';

function renderMarkdown(text: string) {
  const html = marked(text);
  // 使用 terminal-kit 渲染彩色输出
  terminal.markdown(text);
}
```

### 4. 添加进度指示器

```bash
npm install ora
```

```typescript
import ora from 'ora';

const spinner = ora('Thinking...').start();
// ... API 调用
spinner.succeed('Done!');
```

### 5. 添加配置命令

```typescript
// 添加 /config 命令
if (input === '/config') {
  console.log('Current configuration:');
  console.log(`  API Key: ${config.getApiKey().slice(0, 10)}...`);
  console.log(`  Model: ${config.getModel()}`);
  console.log(`  Temperature: ${config.getTemperature()}`);
  rl.prompt();
  return;
}
```

### 6. 添加工具权限确认

```typescript
async function confirmToolExecution(toolName: string, params: any): Promise<boolean> {
  if (toolName === 'shell' || toolName === 'write_file') {
    const answer = await question(
      `⚠️  Allow tool "${toolName}" with params ${JSON.stringify(params)}? (y/n) `
    );
    return answer.toLowerCase() === 'y';
  }
  return true; // 自动允许安全工具
}
```

---

## 核心概念对照表

| 完整版 | Lite 版 | 说明 |
|--------|---------|------|
| `GeminiClient` (packages/core/src/core/client.ts) | `GeminiClient` (src/client.ts) | API 客户端，简化版去除了压缩、循环检测等高级功能 |
| `ToolRegistry` (packages/core/src/tools/tool-registry.ts) | `ToolRegistry` (src/tools/registry.ts) | 工具注册表，简化版只支持基础工具 |
| `AppContainer` (Ink React) | `readline` (纯 Node.js) | UI 层，简化版使用标准 readline |
| `Config` (多层配置系统) | `Config` (单文件配置) | 配置管理，简化为单一配置类 |
| `@google/genai` | `@google/genai` | 都使用官方 SDK |
| `startChat()` + 历史管理 | `sendMessage()` + 历史数组 | 对话管理，简化为数组存储 |

---

## 学习路径建议

### 第一阶段: 基础实现
1. ✅ 完成基础项目搭建
2. ✅ 实现配置管理
3. ✅ 实现 Gemini API 集成
4. ✅ 实现基础对话循环

### 第二阶段: 工具系统
5. ✅ 实现工具基类
6. ✅ 实现文件读写工具
7. ✅ 实现 Shell 工具
8. ✅ 集成工具到客户端

### 第三阶段: 优化体验
9. 🔄 添加流式输出
10. 🔄 添加彩色输出
11. 🔄 添加历史持久化
12. 🔄 添加工具权限确认

### 第四阶段: 高级功能
13. 🔄 添加上下文管理
14. 🔄 添加 Token 计数
15. 🔄 添加错误重试
16. 🔄 添加模型切换

---

## 常见问题

### Q1: 如何获取 API Key?

访问 [Google AI Studio](https://aistudio.google.com/app/apikey) 创建免费 API Key。

### Q2: Lite 版本缺少哪些重要功能?

- MCP 服务器集成
- 复杂的 UI (Ink React)
- 沙箱执行环境
- Token 缓存和优化
- 政策引擎
- 遥测系统

### Q3: 如何添加自定义工具?

1. 继承 `Tool` 基类
2. 实现 `execute` 方法
3. 在 `ToolRegistry` 中注册

```typescript
class MyCustomTool extends Tool {
  constructor() {
    super('my_tool', 'Tool description', { /* params */ });
  }

  async execute(params: any): Promise<ToolResult> {
    // 实现逻辑
  }
}

// 注册
toolRegistry.registerTool(new MyCustomTool());
```

### Q4: 如何处理大文件?

添加文件大小限制:

```typescript
const MAX_FILE_SIZE = 1024 * 1024; // 1MB
const stats = await fs.stat(filePath);
if (stats.size > MAX_FILE_SIZE) {
  return { success: false, error: 'File too large' };
}
```

### Q5: 如何支持多轮工具调用?

代码已经支持! 查看 `client.ts` 中的 `while` 循环和 `continueConversation` 逻辑。

---

## 总结

通过这个教程，你学习了:

1. ✅ **Gemini CLI 的核心架构** - 理解完整版的设计思路
2. ✅ **简化实现方法** - 从零构建 Lite 版本
3. ✅ **工具系统设计** - Function Calling 的实现
4. ✅ **流式响应处理** - 提升用户体验
5. ✅ **扩展开发方法** - 如何添加新功能

### 下一步建议

- 📖 阅读完整版源码，学习高级特性
- 🔧 实现自己的自定义工具
- 🎨 添加更好的 UI (如 Ink)
- 🌐 集成 MCP 服务器
- 🔒 添加安全策略引擎

祝你学习愉快! 🚀
