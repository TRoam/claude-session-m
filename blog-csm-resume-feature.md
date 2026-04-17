# CSM：用 Ink 构建终端 AI 会话管理器，并实现一键恢复会话

> 本文完整介绍 CSM（Claude Session Manager）项目的架构设计、全部实现细节，以及新增「一键恢复会话」功能的开发过程。适合对终端 TUI 开发、React for CLI、AI 工具链感兴趣的同学。

---

## 一、项目背景：为什么需要 CSM

### 1.1 问题

Claude Code 和 OpenAI Codex 等 AI 编程助手在本地以 JSONL 文件存储会话记录：

- Claude Code：`~/.claude/projects/<encoded-dir>/*.jsonl`
- OpenAI Codex：`~/.codex/sessions/*.jsonl`

随着使用频率增加，会话文件越来越多，面临几个痛点：

1. 找不到之前的会话——文件名是 UUID，无法直观识别
2. 无法快速了解会话内容——需要手动解析 JSONL
3. 恢复会话流程繁琐——需要记住 session ID、cd 到正确目录、手动执行 resume 命令
4. 清理旧会话困难——没有批量操作工具

### 1.2 CSM 的定位

CSM 是一个终端 TUI（Text User Interface）工具，提供：

- 按项目分组浏览所有 AI 会话
- 查看每个会话的 token 用量、工具调用、消息预览
- 搜索过滤、批量删除、重命名
- **一键恢复会话**（本文重点）

---

## 二、技术选型

| 技术 | 选择 | 理由 |
|------|------|------|
| 运行时 | Bun | 启动快、原生 TypeScript 支持、可编译为单文件二进制 |
| UI 框架 | Ink 6.x | React for CLI，组件化开发终端界面 |
| Token 计算 | js-tiktoken | 使用 `cl100k_base` 编码精确计算 token 数 |
| Markdown 渲染 | @inkkit/ink-markdown | 在终端中渲染会话消息的 Markdown 内容 |
| 语言 | TypeScript (strict) | 类型安全，bundler 模式的模块解析 |

### 为什么选 Ink 而不是 blessed / bubbletea？

Ink 让你用 React 的方式写终端 UI——JSX、组件、hooks、状态管理，前端开发者零学习成本。对比：

```tsx
// Ink：和写 React Web 组件一模一样
export function ListView({ sessions, onSelect }: Props) {
  const [expanded, setExpanded] = useState(new Set());
  useInput((input, key) => { /* 键盘处理 */ });
  return (
    <Box flexDirection="column">
      {sessions.map(s => <Text key={s.id}>{s.slug}</Text>)}
    </Box>
  );
}
```

---

## 三、项目结构总览

```
csm/
├── package.json           # 依赖与脚本
├── tsconfig.json          # TypeScript 严格模式配置
├── index.ts               # （未使用的占位文件）
├── src/
│   ├── index.tsx           # 入口：CLI 参数解析 → Provider 创建 → Ink render
│   ├── types.ts            # 核心类型定义
│   ├── scanner.ts          # Claude 会话文件系统扫描
│   ├── parser.ts           # JSONL 解析 + tiktoken 计算
│   ├── providers/
│   │   ├── IProvider.ts    # Provider 接口（策略模式）
│   │   ├── ClaudeProvider.ts  # Claude Code 实现
│   │   ├── CodexProvider.ts   # OpenAI Codex 实现
│   │   └── index.ts        # Provider 工厂函数
│   └── components/
│       ├── App.tsx          # 主组件：全局状态 + 视图路由
│       ├── ProjectView.tsx  # 项目列表视图
│       ├── ListView.tsx     # Session 列表视图
│       ├── DetailView.tsx   # Session 详情视图
│       └── StatusBar.tsx    # 底部快捷键提示栏
└── stubs/
    └── react-devtools-core.js  # Ink devtools 依赖的 stub
```

---

## 四、核心类型系统

所有数据结构定义在 `src/types.ts` 中，是整个项目的基石：

```typescript
// src/types.ts

// 项目元数据——按工作目录分组
export interface ProjectMeta {
  path: string;        // 实际工作目录，如 /Users/foo/my-project
  dirName: string;     // 编码后的目录名（Claude）或 base64url ID（Codex）
  sessionCount: number;
  totalSize: number;
  lastModified: Date;
  source?: 'claude' | 'codex';
}

// Session 元数据——列表视图展示用
export interface SessionMeta {
  id: string;           // Session UUID，resume 命令的关键参数
  slug: string;         // 会话标题/摘要
  projectPath: string;  // 工作目录路径（cd 的目标）
  filePath: string;     // JSONL 文件的绝对路径
  fileSize: number;
  lastModified: Date;
  messageCount: number;
  firstMessage: string; // 第一条用户消息（用于预览）
  searchText: string;   // 所有用户消息拼接（用于搜索）
  inputTokens: number;
  outputTokens: number;
  source?: 'claude' | 'codex';
}

// 消息预览
export interface MessagePreview {
  role: string;
  content: string;
  timestamp: string;
  tokens: number;
}

// Session 详情——详情视图展示用，继承 SessionMeta
export interface SessionDetail extends SessionMeta {
  toolCalls: Record<string, number>;  // 工具调用统计，如 { "Edit": 5, "Bash": 3 }
  filesChanged: string[];             // 修改过的文件列表
  messages: MessagePreview[];         // 前 10 条消息预览
  inputTokens: number;
  outputTokens: number;
}

// 视图状态机
export type ViewMode = 'projects' | 'list' | 'detail';
```

关键设计：
- `SessionMeta` 和 `SessionDetail` 是继承关系，列表只加载轻量的 Meta，进入详情才解析完整 Detail
- `projectPath` 存储了会话的实际工作目录，这是实现「一键恢复」的关键数据
- `searchText` 预先拼接所有用户消息，避免搜索时重复解析

---

## 五、Provider 架构（策略模式）

### 5.1 接口定义

```typescript
// src/providers/IProvider.ts
import type { ProjectMeta, SessionMeta, SessionDetail } from '../types.ts';

export interface IProvider {
  scanProjects(): ProjectMeta[];
  scanProject(projectId: string): SessionMeta[];
  getDetail(filePath: string): SessionDetail | null;
  deleteProject(project: ProjectMeta): void;
  deleteSession(session: SessionMeta): void;
  renameSession(session: SessionDetail, newName: string): void;
  resumeCommand(session: SessionMeta): { cmd: string; args: string[] };
}
```

`IProvider` 抽象了所有与具体 AI 工具相关的操作。上层组件只依赖接口，不关心底层是 Claude 还是 Codex。

### 5.2 工厂函数

```typescript
// src/providers/index.ts
export function createProvider(source: 'claude' | 'codex', dir?: string): IProvider {
  if (source === 'codex') return new CodexProvider(dir);
  return new ClaudeProvider(dir);
}
```

入口处根据 `--source` 参数创建对应 Provider，注入到 App 组件。

### 5.3 ClaudeProvider 实现

Claude Code 的会话存储在 `~/.claude/projects/` 下，目录名是工作路径的编码形式（`/` 变 `-`，`.` 变 `-`）。

```typescript
// src/providers/ClaudeProvider.ts
export class ClaudeProvider implements IProvider {
  constructor(private claudeDir?: string) {}

  scanProjects(): ProjectMeta[] {
    return scanProjects(this.claudeDir);  // 委托给 scanner.ts
  }

  scanProject(dirName: string): SessionMeta[] {
    return scanProject(dirName, this.claudeDir);
  }

  getDetail(filePath: string): SessionDetail | null {
    return parseDetail(filePath);  // 委托给 parser.ts
  }

  deleteProject(project: ProjectMeta): void {
    const dirPath = path.join(getBaseDir(this.claudeDir), project.dirName);
    fs.rmSync(dirPath, { recursive: true });
  }

  deleteSession(session: SessionMeta): void {
    fs.unlinkSync(session.filePath);
  }

  // 一键恢复的命令生成
  resumeCommand(session: SessionMeta): { cmd: string; args: string[] } {
    return { cmd: 'claude', args: ['--resume', session.id] };
  }

  renameSession(session: SessionDetail, newSlug: string): void {
    // 读取 JSONL 文件，追加 custom-title 记录或修改 slug 字段
    const content = fs.readFileSync(session.filePath, 'utf-8');
    const lines = content.split('\n').filter(l => l.trim());
    const hasCustomTitle = lines.some(line => {
      try { return JSON.parse(line).type === 'custom-title'; }
      catch { return false; }
    });
    const trailing = content.endsWith('\n') ? '' : '\n';
    if (hasCustomTitle) {
      // 追加新的 custom-title 记录（Claude Code 会读取最后一条）
      const newRecord = JSON.stringify({
        type: 'custom-title', customTitle: newSlug, sessionId: session.id
      }) + '\n';
      fs.writeFileSync(session.filePath, content + trailing + newRecord, 'utf-8');
    } else {
      // 尝试替换 slug 字段，失败则追加 summary 记录
      let updated = false;
      const newLines = lines.map(line => {
        if (updated) return line;
        const replaced = line.replace(
          /"slug"\s*:\s*"((?:[^"\\]|\\.)*)"/,
          `"slug":${JSON.stringify(newSlug)}`
        );
        if (replaced !== line) { updated = true; return replaced; }
        return line;
      });
      if (updated) {
        fs.writeFileSync(session.filePath, newLines.join('\n') + '\n', 'utf-8');
      } else {
        fs.writeFileSync(session.filePath, content + trailing +
          JSON.stringify({ type: 'summary', sessionId: session.id, slug: newSlug }) + '\n', 'utf-8');
      }
    }
  }
}
```

### 5.4 CodexProvider 实现

Codex 的存储结构不同——使用 `session_index.jsonl` 作为索引文件，会话文件按 UUID 命名。

```typescript
// src/providers/CodexProvider.ts（关键部分）
export class CodexProvider implements IProvider {
  private indexPath: string;
  private sessionsDir: string;
  private index: Map<string, IndexEntry>;

  constructor(private codexDir?: string) {
    const base = getCodexDir(codexDir);
    this.indexPath = path.join(base, 'session_index.jsonl');
    this.sessionsDir = path.join(base, 'sessions');
    this.index = this.loadIndex();  // 启动时加载索引到内存
  }

  // 通过 base64url 编码 cwd 作为 projectId，将会话按项目分组
  scanProjects(): ProjectMeta[] {
    const files = walkJsonlFiles(this.sessionsDir);
    const projectMap = new Map<string, { cwd: string; files: string[]; ... }>();
    for (const filePath of files) {
      const cwd = this.getCwd(filePath) || '(unknown)';
      const projectId = encodeProjectId(cwd);  // Buffer.from(cwd).toString('base64url')
      // ... 按 projectId 分组聚合
    }
    // 返回按最后修改时间排序的项目列表
  }

  // 从 JSONL 第一行的 session_meta.payload.cwd 获取工作目录
  private getCwd(filePath: string): string {
    const first = readFirstLine(filePath);
    if (first && first.type === 'session_meta') {
      const payload = first.payload as Record<string, unknown> | undefined;
      if (payload && typeof payload.cwd === 'string') return payload.cwd;
    }
    return '';
  }

  resumeCommand(session: SessionMeta): { cmd: string; args: string[] } {
    return { cmd: 'codex', args: ['--resume', session.id] };
  }

  // 删除会话时同步更新索引文件
  deleteSession(session: SessionMeta): void {
    fs.unlinkSync(session.filePath);
    const entries = Array.from(this.index.values()).filter(e => e.id !== session.id);
    this.index.delete(session.id);
    this.writeIndex(entries);
  }

  // 重命名通过更新 session_index.jsonl 中的 thread_name 实现
  renameSession(session: SessionDetail, newName: string): void {
    const entries = Array.from(this.index.values()).map(e =>
      e.id === session.id ? { ...e, thread_name: newName } : e
    );
    this.writeIndex(entries);
  }
}
```

两个 Provider 的核心差异对比：

| 维度 | ClaudeProvider | CodexProvider |
|------|---------------|---------------|
| 存储位置 | `~/.claude/projects/<encoded-dir>/` | `~/.codex/sessions/` |
| 项目分组 | 按目录名（编码的路径） | 按 JSONL 中的 cwd 字段 |
| 会话索引 | 无，直接扫描目录 | `session_index.jsonl` |
| 重命名 | 修改 JSONL 文件内容 | 修改索引文件 |
| Resume 命令 | `claude --resume <id>` | `codex --resume <id>` |

---

## 六、文件扫描与 JSONL 解析

### 6.1 Scanner（Claude 专用）

```typescript
// src/scanner.ts

// Claude Code 的目录编码规则：'/' → '-'，'.' → '-'
// 例如 /Users/foo/.claude → -Users-foo--claude
function decodeProjectPath(dirName: string): string {
  return dirName.replace(/--/g, '/.').replace(/-/g, '/');
}

export function getBaseDir(claudeDir?: string): string {
  return claudeDir || path.join(os.homedir(), '.claude', 'projects');
}

// 优先从 JSONL 文件中读取 cwd（更准确），回退到目录名解码
function readCwdFromJsonl(filePath: string): string {
  const content = fs.readFileSync(filePath, 'utf-8');
  for (const line of content.split('\n')) {
    if (!line.trim()) continue;
    const obj = JSON.parse(line) as { cwd?: string };
    if (obj.cwd) return obj.cwd;
  }
  return '';
}

export function scanProjects(claudeDir?: string): ProjectMeta[] {
  const baseDir = getBaseDir(claudeDir);
  // 遍历 baseDir 下的每个子目录
  // 每个子目录 = 一个项目，包含多个 .jsonl 会话文件
  // 统计 sessionCount、totalSize、lastModified
  // 按 lastModified 降序排列
}

export function scanProject(dirName: string, claudeDir?: string): SessionMeta[] {
  // 遍历指定项目目录下的所有 .jsonl 文件
  // 对每个文件调用 parseMeta() 解析元数据
  // 按 lastModified 降序排列
}
```

### 6.2 Parser（JSONL 解析 + Token 计算）

```typescript
// src/parser.ts
import { getEncoding } from 'js-tiktoken';

const enc = getEncoding('cl100k_base');

function countTokens(text: string): number {
  try {
    return enc.encode(text).length;  // 精确计算
  } catch {
    return Math.ceil(text.length / 4);  // 回退估算
  }
}

// Claude JSONL 的消息内容可能是字符串或结构化数组
function extractText(content: string | Array<{ type: string; text?: string }>): string {
  if (typeof content === 'string') {
    // 处理 slash command 格式：提取 command-name 和 command-args
    const cmdName = content.match(/<command-name>([^<]+)<\/command-name>/)?.[1] ?? '';
    if (cmdName) return /* 格式化的命令文本 */;
    return content;
  }
  // 结构化数组：过滤 type=text 的块，拼接文本
  return content.filter(c => c.type === 'text' && c.text).map(c => c.text!).join(' ');
}

// 轻量解析：只提取列表视图需要的元数据
export function parseMeta(filePath: string): SessionMeta | null {
  const lines = fs.readFileSync(filePath, 'utf-8').split('\n').filter(l => l.trim());
  // 遍历每行 JSON，提取 sessionId、slug、cwd、消息计数、token 估算
  // customTitle（来自 /rename 命令）优先级高于 slug
}

// 完整解析：详情视图需要的所有数据
export function parseDetail(filePath: string): SessionDetail | null {
  const meta = parseMeta(filePath);
  // 在 meta 基础上额外解析：
  // - toolCalls：统计每种工具的调用次数
  // - filesChanged：从工具调用参数中提取文件路径
  // - messages：前 10 条消息的完整预览（使用 tiktoken 精确计算 token）
}

// 从工具调用参数中提取文件路径
function extractFilePaths(toolName: string, input: Record<string, unknown>, set: Set<string>) {
  // 支持 Edit、Write、Read、Bash、NotebookEdit、MultiEdit
  // 从 file_path、notebook_path、path 等字段提取
  // Bash 工具特殊处理：用正则从命令字符串中提取路径
}
```

Token 计算的两级策略：
1. 列表视图用 `Math.ceil(text.length / 4)` 快速估算（性能优先）
2. 详情视图用 `js-tiktoken` 的 `cl100k_base` 编码精确计算（准确性优先）

---

## 七、组件架构与视图系统

### 7.1 整体数据流

```
┌─────────────────────────────────────────────────────┐
│  src/index.tsx                                       │
│  CLI 参数解析 → createProvider() → render(<App />)   │
└──────────────────────┬──────────────────────────────┘
                       │ provider, source
                       ▼
┌─────────────────────────────────────────────────────┐
│  App.tsx — 状态中心                                   │
│                                                      │
│  状态：projects, sessions, view, detail, filter...   │
│  处理：enter/delete/rename/resume/filter             │
│                                                      │
│  ┌──────────┐  ┌──────────┐  ┌───────────┐          │
│  │ProjectView│  │ ListView │  │DetailView │          │
│  │           │  │          │  │           │          │
│  │ projects  │  │ sessions │  │  detail   │          │
│  │ onEnter   │  │ onEnter  │  │  onRename │          │
│  │ onDelete  │  │ onResume │  │  onDelete │          │
│  │           │  │ onFilter │  │           │          │
│  └──────────┘  └──────────┘  └───────────┘          │
│                                                      │
│  ┌──────────────────────────────────────────┐        │
│  │ StatusBar — 根据当前 view 显示快捷键提示   │        │
│  └──────────────────────────────────────────┘        │
└─────────────────────────────────────────────────────┘
```

### 7.2 视图状态机

```
  projects ──Enter──→ list ──Enter──→ detail
     ↑                  │                │
     │      Esc/b ◄─────┘    Esc/b ◄────┘
     │
   q/Esc → 退出
```

### 7.3 入口文件

```typescript
// src/index.tsx
import React from 'react';
import { render } from 'ink';
import { App } from './components/App.tsx';
import { createProvider } from './providers/index.ts';

const VERSION = '1.1.0';
const args = process.argv.slice(2);

// --version / --help 处理（省略）

// 解析 --path 和 --source 参数
let claudeDir: string | undefined;
const pathIdx = args.indexOf('--path');
if (pathIdx !== -1 && args[pathIdx + 1]) claudeDir = args[pathIdx + 1];

const sourceIdx = args.indexOf('--source');
const source = (sourceIdx !== -1 ? args[sourceIdx + 1] : 'claude') as 'claude' | 'codex';

const provider = createProvider(source, claudeDir);
render(<App provider={provider} source={source} />);
```

### 7.4 App 组件（状态中心）

App.tsx 是整个应用的大脑，管理所有状态和业务逻辑：

```typescript
// src/components/App.tsx
export function App({ provider, source }: AppProps) {
  const { exit } = useApp();

  // ===== 状态定义 =====
  const [projects, setProjects] = useState<ProjectMeta[]>([]);
  const [projectIndex, setProjectIndex] = useState(0);
  const [allSessions, setAllSessions] = useState<SessionMeta[]>([]);
  const [sessions, setSessions] = useState<SessionMeta[]>([]);     // 过滤后的
  const [sessionIndex, setSessionIndex] = useState(0);
  const [view, setView] = useState<ViewMode>('projects');
  const [detail, setDetail] = useState<SessionDetail | null>(null);
  const [filterText, setFilterText] = useState('');
  const [isFiltering, setIsFiltering] = useState(false);
  const [confirmDelete, setConfirmDelete] = useState(false);
  const [selectedIds, setSelectedIds] = useState<Set<string>>(new Set());
  const [isRenaming, setIsRenaming] = useState(false);
  const [statusMessage, setStatusMessage] = useState('');

  // ===== 初始化 =====
  useEffect(() => {
    setProjects(provider.scanProjects());
  }, []);

  // ===== 过滤逻辑 =====
  useEffect(() => {
    if (!filterText) { setSessions(allSessions); return; }
    const lower = filterText.toLowerCase();
    setSessions(allSessions.filter(s =>
      s.slug.toLowerCase().includes(lower) ||
      s.searchText.toLowerCase().includes(lower)
    ));
    setSessionIndex(0);
  }, [filterText, allSessions]);

  // ===== 导航处理 =====
  const handleEnterProject = useCallback(() => {
    const project = projects[projectIndex];
    if (!project) return;
    const loaded = provider.scanProject(project.dirName);
    setAllSessions(loaded);
    setSessions(loaded);
    setView('list');
  }, [projects, projectIndex, provider]);

  const handleEnterSession = useCallback(() => {
    const session = sessions[sessionIndex];
    if (!session) return;
    setDetail(provider.getDetail(session.filePath));
    setView('detail');
  }, [sessions, sessionIndex, provider]);

  // ===== 一键恢复（核心新功能）=====
  const handleResumeSession = useCallback(() => {
    if (sessions.length === 0) return;
    const session = sessions[sessionIndex];
    if (!session) return;
    const { cmd, args } = provider.resumeCommand(session);
    const cwd = session.projectPath;
    exit();  // 退出 Ink TUI
    setTimeout(() => {
      process.stdout.write(`\nResuming session in ${cwd}...\n`);
      process.stdout.write(`$ cd ${cwd} && ${cmd} ${args.join(' ')}\n\n`);
      spawnSync(cmd, args, { cwd, stdio: 'inherit' });
    }, 100);
  }, [sessions, sessionIndex, provider, exit]);

  // ===== 删除处理（支持单个和批量）=====
  const handleDeleteConfirm = useCallback(() => {
    // 批量删除：过滤模式下选中的多个会话
    if (isFilterActive && selectedIds.size > 0) {
      for (const id of selectedIds) {
        const s = allSessions.find(x => x.id === id);
        if (s) try { provider.deleteSession(s); } catch {}
      }
      setAllSessions(prev => prev.filter(s => !selectedIds.has(s.id)));
      setSelectedIds(new Set());
      return;
    }
    // 单个删除
    const session = view === 'detail' && detail ? detail : sessions[sessionIndex];
    if (!session) return;
    provider.deleteSession(session);
    setAllSessions(prev => prev.filter(s => s.id !== session.id));
  }, [/* deps */]);

  // ===== 全局快捷键 =====
  useInput((input, key) => {
    if (confirmDelete) {
      if (input === 'y') { /* 确认删除 */ }
      else { setConfirmDelete(false); }
      return;
    }
    if (!isFiltering && (input === 'q' || (key.escape && view === 'projects'))) {
      exit();
    }
  });

  // ===== 渲染 =====
  return (
    <Box flexDirection="column">
      {view === 'projects' && <ProjectView ... />}
      {view === 'list' && <ListView ... onResume={handleResumeSession} />}
      {view === 'detail' && <DetailView ... />}
      {statusMessage && <Text color="green">{statusMessage}</Text>}
      <StatusBar view={view} ... />
    </Box>
  );
}
```

### 7.5 ProjectView 组件

项目列表视图，展示所有按工作目录分组的项目：

```tsx
// src/components/ProjectView.tsx
export function ProjectView({ projects, selectedIndex, source, onSelect, onEnter, onDelete }) {
  const { stdout } = useStdout();
  const termWidth = stdout?.columns || 100;

  useInput((input, key) => {
    if (key.upArrow) onSelect(Math.max(0, selectedIndex - 1));
    else if (key.downArrow) onSelect(Math.min(projects.length - 1, selectedIndex + 1));
    else if (key.return) onEnter();
    else if (input === 'd') onDelete();
  });

  // 虚拟滚动：只渲染可见区域
  const maxVisible = Math.max(5, (stdout?.rows || 24) - 8);
  const start = Math.max(0, Math.min(selectedIndex - Math.floor(maxVisible / 2),
                                      projects.length - maxVisible));
  const visible = projects.slice(start, start + maxVisible);

  return (
    <Box flexDirection="column">
      <Box borderStyle="round" borderColor="cyan" flexDirection="column" paddingX={1}>
        {/* 标题栏 + Provider 标识 */}
        <Text color="cyan" bold> CSM - Session Manager </Text>
        <Text color={source === 'codex' ? 'yellow' : 'green'}>
          [{source === 'codex' ? 'Codex' : 'Claude'}]
        </Text>

        {/* 表头：Project | Sessions | Size | Date */}
        {/* 分隔线 */}

        {/* 项目列表，选中行高亮 */}
        {visible.map((p, i) => {
          const isSelected = (start + i) === selectedIndex;
          return (
            <Box key={p.path}>
              <Text color={isSelected ? 'yellow' : 'whiteBright'} bold={isSelected}>
                {isSelected ? '>' : ' '}{/* 行号 */}
              </Text>
              <Text color={isSelected ? 'white' : 'cyan'} backgroundColor={isSelected ? 'blue' : undefined}>
                {shortenPath(p.path)}
              </Text>
              {/* Sessions 数量、文件大小、最后修改日期 */}
            </Box>
          );
        })}
      </Box>
    </Box>
  );
}
```

### 7.6 ListView 组件（含一键恢复）

Session 列表视图，支持导航、过滤、多选、预览、恢复：

```tsx
// src/components/ListView.tsx
interface ListViewProps {
  sessions: SessionMeta[];
  selectedIndex: number;
  filterText: string;
  isFiltering: boolean;       // 是否处于过滤输入模式
  isFilterActive: boolean;    // 是否有活跃的过滤条件
  selectedIds: Set<string>;   // 多选的 session ID 集合
  projectPath: string;
  source: 'claude' | 'codex';
  onSelect: (index: number) => void;
  onEnter: () => void;
  onBack: () => void;
  onDelete: () => void;
  onFilterChange: (text: string) => void;
  onFilterToggle: () => void;
  onSelectionToggle: (id: string) => void;
  onClearFilter: () => void;
  onResume: () => void;       // ← 一键恢复回调
}

export function ListView({ ...props }: ListViewProps) {
  const [expandedIds, setExpandedIds] = useState<Set<string>>(new Set());

  useInput((input, key) => {
    // 过滤输入模式：所有按键都作为搜索文本输入
    if (isFiltering) {
      if (key.escape) { onFilterToggle(); return; }
      if (key.return) { onFilterToggle(); return; }  // 确认过滤
      if (key.backspace) { onFilterChange(filterText.slice(0, -1)); return; }
      if (input && !key.ctrl && !key.meta) {
        onFilterChange(filterText + input);
      }
      return;
    }

    // 普通浏览模式
    if (key.escape || input === 'b') {
      if (isFilterActive) { onClearFilter(); }
      else { onBack(); }
      return;
    }

    if (key.upArrow) onSelect(Math.max(0, selectedIndex - 1));
    else if (key.downArrow) onSelect(Math.min(sessions.length - 1, selectedIndex + 1));
    else if (key.return) onEnter();          // Enter → 进入详情
    else if (input === 'j') onResume();      // j → 一键恢复会话 ✨
    else if (input === 'd') onDelete();      // d → 删除
    else if (input === '/') onFilterToggle(); // / → 进入过滤模式
    else if (input === ' ') {
      // Space：过滤模式下切换选中，普通模式下展开/折叠预览
      const id = sessions[selectedIndex]?.id;
      if (isFilterActive) { onSelectionToggle(id); }
      else { /* 切换 expandedIds */ }
    }
  });

  // 表格渲染：# | ID | Slug | Date | Msgs | ↑in | ↓out
  // 支持 CJK 字符宽度计算的 truncate 函数
  // 展开行显示 firstMessage 预览
}
```

CJK 字符宽度处理是一个细节亮点：

```typescript
// 计算字符串的视觉宽度（CJK 字符占 2 列）
function visualWidth(s: string): number {
  let w = 0;
  for (const c of s) {
    const cp = c.codePointAt(0) ?? 0;
    const wide =
      (cp >= 0x1100 && cp <= 0x115F) ||   // 韩文 Jamo
      (cp >= 0x2E80 && cp <= 0x9FFF) ||   // CJK 统一汉字
      (cp >= 0xAC00 && cp <= 0xD7AF) ||   // 韩文音节
      (cp >= 0xF900 && cp <= 0xFAFF) ||   // CJK 兼容汉字
      (cp >= 0x1F300 && cp <= 0x1F9FF) || // Emoji
      (cp >= 0x20000 && cp <= 0x2A6DF);   // CJK 扩展 B
    w += wide ? 2 : 1;
  }
  return w;
}

// 按视觉宽度截断字符串，末尾补空格对齐
function truncate(s: string, maxLen: number): string {
  // ... 逐字符累加宽度，超出时截断并加 '…'
}
```

### 7.7 DetailView 组件

会话详情视图，展示完整的会话分析：

```tsx
// src/components/DetailView.tsx
export function DetailView({ detail, source, onBack, onDelete, onRename, onRenameModeChange }) {
  const [isRenaming, setIsRenaming] = useState(false);
  const [renameText, setRenameText] = useState('');

  useInput((input, key) => {
    if (isRenaming) {
      // 重命名模式：Esc 取消，Enter 确认，其他字符输入
      if (key.escape) { exitRename(); return; }
      if (key.return) { onRename(renameText.trim()); exitRename(); return; }
      if (key.backspace) { setRenameText(t => t.slice(0, -1)); return; }
      if (input) { setRenameText(t => t + input); }
      return;
    }
    if (key.escape || input === 'b') onBack();
    else if (input === 'd') onDelete();
    else if (input === 'r') enterRename();
  });

  return (
    <Box flexDirection="column">
      {/* Session 标题 + Provider 标识 */}
      {/* 元数据：ID、Project、Date、Messages、Size */}
      {/* Token 统计：↑ input / ↓ output / ∑ total */}

      {/* 左右分栏：Tool Calls | Files Changed */}
      <Box flexDirection="row">
        <Box width={halfW}>
          {/* TOOL CALLS：Edit ×5, Bash ×3, Read ×12 ... */}
        </Box>
        <Box>│</Box>
        <Box width={halfW}>
          {/* FILES CHANGED：~/src/app.tsx, ~/package.json ... */}
        </Box>
      </Box>

      {/* MESSAGES PREVIEW：使用 @inkkit/ink-markdown 渲染 */}
      {detail.messages.map(m => (
        <Box key={i}>
          <Text color={m.role === 'user' ? 'green' : 'blue'}>[{m.role}]</Text>
          <Markdown>{m.content}</Markdown>
        </Box>
      ))}
    </Box>
  );
}
```

### 7.8 StatusBar 组件

根据当前视图和状态动态显示快捷键提示：

```tsx
// src/components/StatusBar.tsx
export function StatusBar({ view, isFiltering, confirmDelete, isFilterActive, ... }) {
  // 删除确认状态
  if (confirmDelete) return <Text color="red">[y] Confirm  [N] Cancel</Text>;

  // 重命名状态
  if (isRenaming) return <Text>[Enter] Confirm  [Esc] Cancel</Text>;

  // 过滤输入状态
  if (isFiltering) return <Text>[Enter] Apply  [Esc] Cancel</Text>;

  // 项目视图
  if (view === 'projects') return <Text>[↑↓] Navigate  [Enter] Open  [d] Delete  [q] Quit</Text>;

  // 过滤激活的列表视图
  if (isFilterActive && view === 'list') return <Text>[Space] Select  [d] Delete(n)  [/] Re-filter</Text>;

  // 普通列表视图
  if (view === 'list') return (
    <Text>[↑↓] Navigate  [Enter] Detail  [j] Resume  [d] Delete  [/] Filter  [Space] Preview</Text>
  );

  // 详情视图
  return <Text>[↑↓] Scroll  [r] Rename  [d] Delete  [Esc/b] Back</Text>;
}
```

---

## 八、重点功能：一键恢复会话的实现

### 8.1 需求

在 session 列表中选中某个会话，按 `j` 键后：
1. 退出 TUI 界面
2. cd 到该 session 对应的工作目录
3. 执行 resume 命令恢复会话

### 8.2 改动范围

| 层级 | 文件 | 改动 |
|------|------|------|
| 接口层 | `IProvider.ts` | 已有 `resumeCommand` 声明 |
| 实现层 | `ClaudeProvider.ts` | +4 行：实现 `resumeCommand` |
| 实现层 | `CodexProvider.ts` | +4 行：实现 `resumeCommand` |
| 视图层 | `ListView.tsx` | +3 行：`onResume` prop + `j` 键绑定 |
| 控制层 | `App.tsx` | +15 行：`handleResumeSession` + import spawnSync |
| 视图层 | `StatusBar.tsx` | +2 行：`[j] Resume` 提示 |
| 入口层 | `index.tsx` | +1 行：帮助文本 |

总计约 30 行新增代码。

### 8.3 完整调用链路

```
用户按下 j 键
    │
    ▼
ListView.useInput()
    │  input === 'j' → onResume()
    ▼
App.handleResumeSession()
    │
    ├── 1. provider.resumeCommand(session)
    │       Claude → { cmd: 'claude', args: ['--resume', 'abc-123'] }
    │       Codex  → { cmd: 'codex',  args: ['--resume', 'abc-123'] }
    │
    ├── 2. exit()  ← 退出 Ink TUI，释放终端控制
    │
    └── 3. setTimeout(100ms)  ← 等待 Ink 清理
            │
            ├── stdout.write("Resuming session in /path/to/project...")
            ├── stdout.write("$ cd /path && claude --resume abc-123")
            │
            └── spawnSync('claude', ['--resume', 'abc-123'], {
                  cwd: '/path/to/project',  ← 直接设置工作目录
                  stdio: 'inherit'           ← 继承终端 I/O
                })
                    │
                    ▼
              Claude/Codex 接管终端，恢复会话 ✅
```

### 8.4 关键设计决策

**为什么用 `spawnSync` + `cwd` 而不是 `cd && command`？**

```typescript
// ✅ 安全方式：cwd 参数直接设置工作目录
spawnSync(cmd, args, { cwd: session.projectPath, stdio: 'inherit' });

// ❌ 不安全：需要 shell: true，路径中的特殊字符可能出问题
spawnSync(`cd ${cwd} && ${cmd} ${args.join(' ')}`, { shell: true });
```

`cwd` 参数不经过 shell 解析，避免路径中空格、特殊字符导致的问题。

**为什么需要 `setTimeout(100ms)`？**

Ink 的 `exit()` 是异步的，需要时间：
1. 恢复终端的 raw mode 设置
2. 清理渲染输出缓冲区
3. 还原光标位置

如果立即 spawn，终端可能还在 Ink 的 raw mode 下，导致 claude 的交互式界面异常。

**为什么用 `stdio: 'inherit'`？**

让子进程直接继承父进程的 stdin/stdout/stderr，claude/codex 的交互式界面无缝接管终端。

### 8.5 踩坑记录

**坑 1：Claude CLI 参数格式**

最初写成 `claude --resume --session-id <id>`，运行报错：

```
Error: --session-id can only be used with --continue or --resume
if --fork-session is also specified.
```

正确用法是 `claude --resume <session_id>`，session ID 直接作为 `--resume` 的值。

**坑 2：快捷键选择——Shift+Enter 的兼容性问题**

最初设计用 Shift+Enter 触发。Ink 6.x 通过 Kitty Keyboard Protocol 支持 `key.shift` 检测：

```typescript
// Ink 的 Key 类型确实有 shift 属性
export type Key = {
  return: boolean;
  shift: boolean;  // ✅
  // ...
};
```

但 Kitty Protocol 需要终端支持（Kitty、WezTerm、Ghostty 等），传统终端中 Shift+Enter 和 Enter 发送相同的 `\r`，无法区分。最终改为 `j` 键，所有终端通用。

---

## 九、全局安装

### 9.1 Bun 编译为二进制

```bash
bun run build
# 等价于：bun build src/index.tsx --compile --outfile csm
```

### 9.2 macOS Gatekeeper 问题

编译出的未签名二进制被 macOS 直接 kill：

```bash
$ ./csm --version
[1] 7290 killed ./csm --version
```

### 9.3 最终方案：Shell Wrapper

```bash
# 创建全局命令
sudo tee /usr/local/bin/csm << 'EOF'
#!/bin/bash
exec bun run /path/to/csm/src/index.tsx "$@"
EOF
sudo chmod +x /usr/local/bin/csm

# 验证
$ csm --version
csm v1.1.0  ✅
```

优缺点：
- ✅ 绕过 Gatekeeper，所有终端可用
- ✅ 源码修改后立即生效，无需重新编译
- ❌ 依赖 Bun 运行时和源码路径固定
- ❌ 启动速度略慢于原生二进制（约 200ms）

---

## 十、使用指南

### 10.1 安装

```bash
git clone https://github.com/borneygit/csm
cd csm
bun install
```

### 10.2 运行

```bash
# 开发模式
bun run dev                        # Claude Code 会话（默认）
bun run dev -- --source codex      # OpenAI Codex 会话
bun run dev -- --path /custom/dir  # 自定义目录

# 全局安装后
csm                                # Claude Code 会话
csm --source codex                 # Codex 会话
csm --help                         # 查看帮助
csm --version                      # 查看版本
```

### 10.3 完整快捷键表

| 视图 | 按键 | 功能 |
|------|------|------|
| 所有视图 | `q` | 退出程序 |
| 所有视图 | `Esc` | 返回上一级 / 退出 |
| 项目列表 | `↑` `↓` | 上下导航 |
| 项目列表 | `Enter` | 进入项目，查看会话列表 |
| 项目列表 | `d` | 删除项目（需确认） |
| 会话列表 | `↑` `↓` | 上下导航 |
| 会话列表 | `Enter` | 进入会话详情 |
| 会话列表 | `j` | **一键恢复会话（cd + resume）** |
| 会话列表 | `d` | 删除会话（需确认） |
| 会话列表 | `/` | 进入搜索过滤模式 |
| 会话列表 | `Space` | 展开/折叠消息预览 |
| 会话列表 | `b` | 返回项目列表 |
| 过滤模式 | 任意字符 | 输入搜索关键词 |
| 过滤模式 | `Enter` | 确认过滤 |
| 过滤模式 | `Esc` | 取消过滤 |
| 过滤结果 | `Space` | 切换选中/取消选中 |
| 过滤结果 | `d` | 批量删除选中的会话 |
| 过滤结果 | `Esc` | 清除过滤条件 |
| 会话详情 | `↑` `↓` | 滚动内容 |
| 会话详情 | `r` | 重命名会话 |
| 会话详情 | `d` | 删除会话（需确认） |
| 会话详情 | `Esc` / `b` | 返回会话列表 |

### 10.4 典型工作流

**场景：恢复昨天的编程会话**

```
1. 终端输入 csm，进入项目列表
2. ↑↓ 选择项目 ~/my-project，按 Enter
3. 看到该项目下的所有会话，按时间排序
4. ↑↓ 选择昨天的会话（可以按 Space 预览首条消息确认）
5. 按 j

   → CSM 自动退出
   → 终端显示：
     Resuming session in /Users/you/my-project...
     $ cd /Users/you/my-project && claude --resume abc-123-def

   → Claude Code 启动，恢复到昨天的对话上下文 ✅
```

**场景：清理旧会话**

```
1. csm → 进入项目 → 按 / 输入关键词过滤
2. Space 逐个选中要删除的会话
3. 按 d → 确认批量删除
```

---

## 十一、架构总结

### 设计模式

| 模式 | 应用位置 | 效果 |
|------|---------|------|
| 策略模式 | IProvider + Claude/Codex Provider | 新增 AI 工具只需实现接口 |
| 工厂模式 | createProvider() | 根据参数创建对应 Provider |
| 单向数据流 | App → 子组件 (props + callbacks) | 状态可预测，调试方便 |
| 状态机 | ViewMode: projects → list → detail | 视图切换清晰 |
| 懒加载 | Meta (列表) vs Detail (详情) | 列表快速加载，详情按需解析 |
| 虚拟滚动 | 所有列表视图 | 大量数据不卡顿 |

### 扩展性

如果要支持新的 AI 工具（比如 Cursor），只需：

1. 实现 `IProvider` 接口
2. 在 `createProvider` 工厂中注册
3. 完成。所有 UI 组件无需修改。

---

## 十二、可以继续优化的方向

- 在 DetailView 中也支持 `j` 键恢复，不必回到列表
- resume 失败时的错误处理和用户提示
- 支持配置自定义 resume 命令模板
- 会话标签/收藏功能，快速定位常用会话
- 跨项目搜索会话内容
