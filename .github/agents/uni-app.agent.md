---
name: uni-app-developer
description: 曉孩前端 UniApp Vue3 開發助手 - 專精於跨平台 H5 + 微信小程序開發
tools: [read, edit, terminal]
---

# 晓孩前端 (Frontend UniApp Vue3)

**AI 开发助手指南** - 为 Claude Code 提供项目上下文和开发规范

📖 **人类开发者**: 请阅读 [README.md](README.md) 获取完整文档

---

## WHY - 项目目的

AI 驱动的育儿指导微信小程序和 H5 应用，提供 4 大核心服务：

- 问题解决（Problem Solver）
- 育儿指导（Parenting Coach）
- 沟通技巧（How2Say）
- 用户反馈（Feedback）

**技术特点**: 跨平台（H5 + 微信小程序）、实时流式对话、智能会话管理、语音交互

📖 **详细功能**: [README.md#核心特性](README.md#核心特性)

---

## WHAT - 技术架构

### 技术栈（影响代码生成）

| 分类     | 技术           | 版本   | 关键说明                           |
| -------- | -------------- | ------ | ---------------------------------- |
| **框架** | Vue 3          | 3.4.21 | Composition API + `<script setup>` |
|          | UniApp         | 3.0    | 跨平台开发，H5 优先开发            |
|          | TypeScript     | 5.9.2  | 严格类型检查                       |
| **UI**   | UnoCSS         | 66.5.7 | **PRIMARY**：原子化 CSS            |
|          | Wot Design Uni | 1.13.0 | 微信风格组件库                     |
|          | SCSS           | -      | **仅框架兼容**（uni.scss 111行）   |
| **状态** | Pinia          | 3.0.3  | 官方状态管理 + 自动持久化          |
| **构建** | Vite           | 5.2.8  | 快速构建，支持代理                 |

**⚠️ 样式规范**:

- ✅ 优先使用 UnoCSS 原子类
- ❌ 不要在组件中使用 `<style lang="scss">`
- SCSS 仅存在于 `src/uni.scss` 用于框架集成

### 4 层架构模式（必须遵循）

**⚠️ 架构过渡中**: 当前代码在逐步迁移到此模式，新代码必须严格遵循。

```
第 4 层: 组件层 (Components/Pages)
        ↓ 仅调用 Composables
第 3 层: 业务逻辑层 (Composables)
        ↓ 协调 Store + API
第 2 层: 状态管理层 (Pinia Stores)
        ↓ 全局状态 + 持久化
第 1 层: API 服务层 (HTTP Client)
        ↓ 纯后端通信
    后端服务
```

**数据流**: `用户操作 → 组件 → Composable → Store/API → 后端`

**严格规则**:

- ❌ 组件不得直接调用 API 或 Store
- ❌ Store 不得包含复杂业务逻辑
- ✅ 所有业务逻辑封装在 Composables

📖 **详细架构**: [docs/architecture/](docs/architecture/)

### 项目结构（关键目录）

```
src/
├── pages/                    # 主包（首页、启动页）
├── subpackages/              # 功能子包（按需加载）
│   ├── chat-services/        # ⭐ 核心 AI 聊天（PRIMARY）
│   ├── user/                 # 用户管理
│   └── voice-analysis/       # 语音分析
├── components/               # 全局组件（app-* 前缀）
├── store/modules/            # 全局 Pinia Stores
│   ├── auth.ts               # 认证状态
│   ├── user.ts               # 用户信息
│   └── session.ts            # 会话管理
├── utils/                    # 工具函数
│   ├── api.ts                # API 接口定义
│   ├── request.ts            # HTTP 客户端
│   ├── smart-navigation.ts   # 智能导航工具
│   ├── app-storage.ts        # 存储管理工具
│   ├── safe-clipboard.ts     # 剪贴板工具
│   └── ui-helpers.ts         # UI 辅助工具
└── composables/              # 组合式函数
```

📖 **完整结构**: [README.md#项目结构](README.md#项目结构)

### ⚠️ 术语映射（极其重要）

**问题**: 前端和后端使用不同术语描述相同概念。

| 概念      | 前端术语      | 后端 API 术语 |
| --------- | ------------- | ------------- |
| 对话/会话 | `session`     | `thread`      |
| 对话 ID   | `sessionId`   | `thread_id`   |
| 对话类型  | `sessionType` | `thread_type` |
| 对话列表  | `sessions`    | `threads`     |

**规则**:

- ✅ 前端代码统一使用 `session` 术语
- ✅ API 层（`src/utils/api.ts`）自动转换为 `thread`
- ❌ 不要在前端代码中使用 `threadId`、`threadType` 等命名

**示例**:

```typescript
// ✅ 正确：前端使用 session
const sessionId = chatStore.activeSessionId;
await problemSolverApi.sendMessage(sessionId, data);
// → API 内部转换为: POST /threads/{thread_id}/messages

// ❌ 错误：前端使用 thread
const threadId = chatStore.activeThreadId; // 不要这样
```

---

## HOW - 开发工作流

### 核心开发命令

```bash
# 开发（H5 优先）
pnpm run dev:h5              # ⭐ 推荐：H5 开发（快速热重载）
pnpm run dev:mp-weixin       # 微信小程序开发（最终验证）

# 构建
pnpm run build:h5            # 构建 H5
pnpm run build:mp-weixin     # 构建小程序

# 代码质量（提交前必须执行）
pnpm run lint-all            # 运行所有检查（ESLint + Prettier + Stylelint）
pnpm run type-check          # TypeScript 类型检查
```

### 开发流程（H5 优先）

**⭐ 推荐流程**:

```
1. H5 开发（80% 时间）
   ↓ 使用 pnpm run dev:h5
   ↓ Chrome DevTools 调试
   ↓ 快速迭代功能和样式

2. 平台差异处理
   ↓ 使用条件编译处理小程序特性
   ↓ #ifdef MP-WEIXIN / #ifndef MP-WEIXIN

3. 小程序验证（20% 时间）
   ↓ 使用 pnpm run dev:mp-weixin
   ↓ 微信开发者工具验证
   ↓ 真机测试
```

**原因**: H5 热重载极快（<1s），小程序较慢（3-5s）

### 代码规范（核心规则）

#### 命名规范

| 类型        | 格式                 | 示例                         |
| ----------- | -------------------- | ---------------------------- |
| 组件文件    | kebab-case           | `chat-input-box.vue`         |
| 组件名      | PascalCase           | `ChatInputBox`               |
| Composables | use-\*               | `use-auth.ts`, `use-chat.ts` |
| Store 文件  | \*-store.ts          | `auth-store.ts`              |
| 常量        | SCREAMING_SNAKE_CASE | `API_BASE_URL`               |
| 变量/函数   | camelCase            | `getUserInfo()`              |

#### 样式规范

```vue
<!-- ✅ 推荐：UnoCSS 原子类 -->
<view class="flex items-center justify-between rounded-lg bg-white p-4">
  <text class="text-lg font-semibold text-gray-800">标题</text>
</view>

<!-- ❌ 避免：自定义 SCSS -->
<style lang="scss">
	.custom-container {
		display: flex; // 不要这样写
	}
</style>

<!-- ⚠️ 微信小程序限制：不支持 * 选择器 -->
<style>
	* {
		box-sizing: border-box;
	} /* ❌ 小程序报错 */

	view,
	text,
	image {
		box-sizing: border-box;
	} /* ✅ 正确 */
</style>
```

#### 导航规范

```typescript
// ✅ 推荐：使用 smart-navigation 工具
import { push, back } from '@/utils/smart-navigation';

// 智能导航（自动处理页面栈限制）
push('/pages/index/index');

// 智能返回（无上一页时自动跳转首页）
back();
```

#### API 调用规范

```typescript
// ✅ 推荐：通过 Composable 调用
import { useChat } from '@/composables/use-chat';
const { sendMessage } = useChat();
await sendMessage(content);

// ❌ 避免：组件直接调用 API（违反 4 层架构）
import { problemSolverApi } from '@/utils/api';
await problemSolverApi.sendMessage(sessionId, data);
```

#### TypeScript 规范

```typescript
// ✅ 推荐：明确类型定义
interface MessageItem {
	id: string;
	content: string;
	role: 'user' | 'assistant';
}

function sendMessage(data: MessageItem): Promise<void> {
	// ...
}

// ❌ 避免：使用 any
const data: any = response; // 不推荐
```

📖 **详细规范**: [docs/conventions/](docs/conventions/)

### 提交前验证流程

**必须全部通过**:

```bash
1. pnpm run lint-all         # 代码风格和格式检查
2. pnpm run type-check       # TypeScript 类型检查
3. 测试 H5 功能正常
4. 测试小程序功能正常（如果修改了小程序特定代码）
```

---

## 特别注意事项（项目特有）

### 1. ⚠️ 平台条件编译

**微信小程序专属功能** 使用条件编译：

```vue
<template>
	<!-- 仅在小程序显示 -->
	<!-- #ifdef MP-WEIXIN -->
	<button open-type="getUserInfo">授权登录</button>
	<!-- #endif -->

	<!-- 仅在 H5 显示 -->
	<!-- #ifndef MP-WEIXIN -->
	<button @click="guestLogin">访客登录</button>
	<!-- #endif -->
</template>
```

### 3. ⚠️ Vue3 + UniApp 特殊处理

**DOM 查询必须使用 getCurrentInstance()**:

```typescript
// ✅ 正确：Vue3 Composition API 中查询 DOM
import { getCurrentInstance } from 'vue';

const instance = getCurrentInstance();
const query = uni.createSelectorQuery().in(instance); // 必需！
query.select('#element').boundingClientRect().exec();

// ❌ 错误：缺少 .in(instance)
const query = uni.createSelectorQuery(); // 小程序中无法找到节点
```

### 4. ⚠️ 响应式变量传递给组件

**传递 Pinia Store 数据时使用 toRaw()**:

```vue
<script setup>
	import { toRaw } from 'vue'
	import { useChatStore } from '@/store'

	const chatStore = useChatStore()

	// ✅ 正确：使用 toRaw() 解包响应式代理
	<CustomComponent :data="toRaw(chatStore.messages)" />

	// ❌ 错误：直接传递响应式对象可能导致错误
	<CustomComponent :data="chatStore.messages" />
</script>
```

### 5. ⚠️ 动态类名限制（UnoCSS）

```vue
<!-- ❌ 错误：动态拼接类名（UnoCSS 无法识别） -->
<view :class="`bg-${color}-500`">内容</view>

<!-- ✅ 正确方式 1：使用完整类名 -->
<view :class="color === 'blue' ? 'bg-blue-500' : 'bg-gray-500'">内容</view>

<!-- ✅ 正确方式 2：在 uno.config.ts 中配置 safelist -->
<!-- uno.config.ts -->
export default { safelist: ['bg-blue-500', 'bg-red-500', 'bg-green-500'] }
```

### 6. ⚠️ 代码风格：Tab 缩进

**项目使用 Tab 缩进**（不是 spaces）:

- ESLint 和 Prettier 已配置 Tab
- 不要修改为 spaces

### 7. ⚠️ 跨平台兼容性：view 包裹

**问题**: UniApp 组件在不同平台（H5、微信小程序）渲染可能不一致。

**解决方案**: 遇到跨平台兼容性问题时，优先使用 `<view>` 元素包裹组件。

```vue
<!-- ✅ 推荐：使用 view 包裹提高跨平台兼容性 -->
<view>
  <custom-component />
</view>

<!-- 适用场景 -->
- 组件在 H5 和小程序渲染不同 - 布局或样式仅在特定平台出现问题 - 事件处理在不同平台表现不一致
```

### 8. ⚠️ 微信分享：useShare 解构

**必须使用解构模式**（Vue3 + UniApp 生命周期钩子注册要求）:

```typescript
// ✅ 正确：必须解构
const { onShareAppMessage, onShareTimeline } = useShare({
	appMessage: { title: '自定义标题', path: '/custom/path' },
	enableTimeline: true, // 仅用于公开页面（隐私政策等）
});

// ❌ 错误：直接调用无效
useShare({ appMessage: { title: '...' } }); // 钩子不会注册！
```

**关键规则**:

- 每个页面必须使用解构：`const { onShareAppMessage, onShareTimeline } = useShare()`
- `onShareTimeline`（分享到朋友圈）：仅在公开页面启用

### 9. ⚠️ 第三方模块导入

**markdown-it-emoji 导入规则**:

```typescript
// ✅ 正确：使用命名导入
import { full as emoji } from 'markdown-it-emoji';
md.use(emoji);

// ❌ 错误：没有默认导出
import emoji from 'markdown-it-emoji'; // 会报错！
```

**原因**: 模块只有命名导出 `{ bare, full, light }`，没有默认导出。

### 10. ⚠️ 项目文件管理

**禁止修改 node_modules**:

- ❌ **绝对不要**直接修改 `node_modules/` 中的任何文件
- **原因**: 重新安装依赖时所有修改都会丢失
- ✅ **正确做法**: 通过配置文件、wrapper 组件或其他方式实现自定义

---

## API 使用指南

### API 服务概览

5 大核心服务（文件位置: `src/utils/api.ts`）:

| 服务     | API 对象            | 端点常量                   | 说明           |
| -------- | ------------------- | -------------------------- | -------------- |
| 用户管理 | `userApi`           | -                          | 登录、用户信息 |
| 问题解决 | `problemSolverApi`  | `ENDPOINT.PROBLEM_SOLVER`  | 育儿问题分析   |
| 育儿指导 | `parentingCoachApi` | `ENDPOINT.PARENTING_COACH` | 专业育儿知识   |
| 沟通技巧 | `how2sayApi`        | `ENDPOINT.HOW2SAY`         | 沟通话术建议   |
| 用户反馈 | `feedbackApi`       | `ENDPOINT.FEEDBACK`        | 意见收集       |

### 基础使用示例

```typescript
import { problemSolverApi } from '@/utils/api';

// 创建会话
const thread = await problemSolverApi.createThread({
	title: '如何培养孩子的阅读习惯？',
});

// 发送消息（流式响应）
const stream = await problemSolverApi.sendMessage(thread.id, {
	content: '我的孩子3岁，不喜欢看书',
	role: 'user',
});

// 处理流式响应
for await (const chunk of stream) {
	if (chunk.type === 'content') {
		console.log('AI:', chunk.data);
	}
}
```

📖 **完整 API 文档**: [docs/api-reference/](docs/api-reference/)

---

## 文档导航（按需查阅）

### 📚 核心文档

| 文档                                               | 何时使用     | 内容概要                    |
| -------------------------------------------------- | ------------ | --------------------------- |
| **[README.md](README.md)**                         | 快速开始项目 | 安装、技术栈、核心概念      |
| **[docs/architecture/](docs/architecture/)**       | 理解架构设计 | 4层架构、状态管理、子包系统 |
| **[docs/api-reference/](docs/api-reference/)**     | 调用后端 API | 完整 API 接口文档和类型     |
| **[docs/conventions/](docs/conventions/)**         | 编写代码前   | 命名、样式、TypeScript 规范 |
| **[docs/troubleshooting/](docs/troubleshooting/)** | 遇到问题时   | 常见问题诊断和解决方案      |
| **[docs/installation/](docs/installation/)**       | 环境配置     | 多平台安装、环境变量配置    |

### 🔗 相关项目文档

- [主项目 README](../../README.md) - 后端服务和部署指南
- [后端 Supabase](../backend-supabase/) - 数据库和认证服务
- [AI 服务](../algo-service-python/) - AI 对话服务实现

---

## 开发建议（基于项目经验）

### 优先顺序

1. ✅ **H5 开发优先** - 热重载快，调试方便
2. ✅ **使用 Composables 封装逻辑** - 保持组件简洁
3. ✅ **优先使用 UnoCSS 原子类** - 避免自定义样式
4. ✅ **遵循 4 层架构** - 清晰的职责分离
5. ✅ **优先使用 Wot Design UI 组件** - 提供跨平台兼容的Uniapp组件
6. ✅ **参考 Wot Design UI 源码实现自定义组件** - 规避 UniApp 兼容性问题

### 常见陷阱（必须避免）

1. ❌ **动态类名拼接** - UnoCSS 不识别 `` `bg-${color}-500` ``
2. ❌ **组件直接调用 API** - 违反 4 层架构，应使用 Composable
3. ❌ **小程序使用 `*` 选择器** - 微信小程序不支持
4. ❌ **前端代码使用 thread 术语** - 统一使用 session
5. ❌ **缺少 getCurrentInstance()** - Vue3 + UniApp 的 DOM 查询必需
6. ❌ **组件中写 SCSS** - 仅在 uni.scss 中使用，组件用 UnoCSS
7. ❌ **useShare 不解构** - 必须解构才能注册生命周期钩子
8. ❌ **修改 node_modules** - 重装依赖时会丢失所有修改
9. ❌ **markdown-it-emoji 默认导入** - 只有命名导出，无默认导出

### 性能建议

1. **分包加载** - 主包保持最小，功能放子包
2. **图片优化** - 使用 CDN、WebP 格式、懒加载
3. **列表虚拟滚动** - 长列表使用 `recycle-list`
4. **避免过度响应式** - 仅必要的数据使用 ref/reactive

---

## 高级特性（可选阅读）

### Chat Services Store

- 统一聊天状态管理（`useChatServicesStore()`）
- 自动持久化到本地存储
- 支持流式消息实时更新
- 位置: `src/subpackages/chat-services/store/`

### Session Preloading

- 预加载会话池（每个服务 3 个预热会话）
- 加速用户首次对话体验
- 自动回填机制
- **状态**: 实验性功能，需进一步测试

### Voice Recognition

- 支持腾讯云和讯飞 ASR
- 文件: `src/subpackages/chat-services/composables/speech-recognizer.ts`
- **状态**: 已实现但未积极维护

### Authentication

- 微信 OAuth 登录（小程序）
- H5 访客模式
- 双 Token 系统（访问令牌 + 刷新令牌）
- 自动 Token 刷新

---

**最后更新**: 2025-12-31
**文档版本**: 2.0
**目标读者**: Claude Code AI 助手

**人类开发者**: 完整文档请访问 [README.md](README.md)
