# CogniBox 技术架构

> 本地优先 (Local-First) 的个人知识管理系统

## 架构理念

- **数据主权归用户** - 核心数据存储在本地设备
- **离线完整可用** - 无需网络即可使用全部功能
- **云端仅作同步** - 可选的自托管或商业同步服务
- **端到端加密** - 同步数据加密传输和存储

## 技术栈

### Desktop App
```
框架: Tauri 2.0 + Vue 3 + TypeScript
UI: TailwindCSS
存储: SQLite (sqlx-tauri)
AI: 远程 API + 可选本地 Ollama
```

### 为什么选择 Tauri?
- 包体积极小 (~3MB vs Electron ~150MB)
- 内存占用低，适合长时间驻留
- Rust 后端安全、性能高
- Vue 3 响应式、组件化

## 项目结构

```
src/                          # Vue 前端代码
├── components/              # UI 组件
├── views/                   # 页面视图
├── stores/                  # Pinia 状态管理
├── services/                # 业务逻辑
│   ├── ai.ts               # AI 服务
│   ├── db.ts               # 数据库操作
│   └── sync.ts             # 同步服务
└── utils/                   # 工具函数

src-tauri/                   # Rust 后端
├── src/
│   ├── main.rs             # 入口
│   ├── lib.rs              # 库入口
│   ├── commands/           # 前端可调用的命令
│   └── db/                 # 数据库相关
└── Cargo.toml

public/                      # 静态资源
```

## 核心数据模型

```typescript
// 知识卡片
interface Card {
  id: string;
  title: string;
  content: string;          // Markdown
  htmlContent?: string;
  summary?: string;         // AI 摘要
  
  // 分类 (PARA)
  paraType: 'project' | 'area' | 'resource' | 'archive';
  folderId?: string;
  
  // 标签和连接
  tags: string[];
  links: string[];          // 关联卡片 ID
  
  // 元数据
  createdAt: number;
  updatedAt: number;
  sourceUrl?: string;
  sourceTitle?: string;
  
  // AI 处理
  embedding?: number[];     // 向量搜索
  keyPoints?: string[];
  questions?: string[];
  
  status: 'active' | 'archived';
}

// 复习计划 (间隔重复)
interface Review {
  id: string;
  cardId: string;
  nextReviewAt: number;
  interval: number;         // 间隔天数
  repetition: number;       // 复习次数
  easiness: number;         // 难度系数
}

// 输出项目
interface Output {
  id: string;
  title: string;
  content: string;
  type: 'article' | 'note' | 'thread';
  cardRefs: string[];       // 引用的卡片
  status: 'draft' | 'published';
  createdAt: number;
  updatedAt: number;
}
```

## 功能模块

### 1. 输入
- 文本编辑 (Markdown + 富文本)
- 文件导入 (PDF, Word, 图片 OCR)
- 浏览器剪藏 (通过插件)
- AI 对话摘录

### 2. 整理
- AI 自动摘要
- 智能标签推荐
- 双向链接建议
- 问题生成

### 3. 内化
- 间隔重复提醒
- 番茄钟专注
- 学习进度追踪
- 知识图谱浏览

### 4. 输出
- AI 写作辅助
- 素材推荐
- 多格式导出
- 发布平台集成

## 同步方案

### 自托管 (推荐)
用户自建轻量服务器，完全掌控数据

### P2P (实验性)
设备间直接同步，无需服务器

### 商业云 (可选)
付费托管服务，开箱即用

## 开发路线图

### Phase 1: Desktop MVP
- [x] 项目初始化 (Tauri + Vue)
- [ ] SQLite 数据库集成
- [ ] 基础卡片 CRUD
- [ ] Markdown 编辑器
- [ ] AI 摘要功能

### Phase 2: 核心功能
- [ ] 浏览器剪藏插件
- [ ] 双向链接 + 图谱
- [ ] PARA 分类系统
- [ ] 间隔重复提醒

### Phase 3: 完善
- [ ] 本地 AI (Ollama)
- [ ] 同步服务
- [ ] 导出功能
- [ ] 主题定制

### Phase 4: 移动端
- [ ] React Native 框架
- [ ] 离线同步
- [ ] 拍照/语音输入
