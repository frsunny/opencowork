feat: 实现智能上下文压缩系统，分离上下文长度与输出长度配置
## 新增功能

### 1. 核心压缩模块
- 新增 electron/agent/compression/types.ts - 完整的类型定义
- CompressionStrategy: SMART_SUMMARY | TRUNCATE | NONE
- CompressionConfig: 完整的压缩配置接口
- CompressionTrigger: 压缩触发条件
- CompressionResult: 压缩结果数据结构

- 新增 electron/agent/compression/Summarizer.ts - AI 摘要生成器
- 使用 Claude API 生成高质量对话摘要
- 智能保留工具结果和关键上下文
- 支持可配置的摘要长度限制

- 新增 electron/agent/compression/ContextCompressor.ts - 核心压缩逻辑
- 多级压缩策略：智能摘要 → 滑动窗口截断 → 无压缩
- 自动回退机制：摘要失败时降级到截断
- Token 估算：基于字符数的粗略估算（中文 x2，英文 /4）

### 2. 配置系统重构（分离 Context Length 与 Max Tokens）
- 修改 electron/config/ConfigStore.ts
- ProviderConfig 新增 contextLength 字段（模型支持的输入上下文上限）
- 新增默认值：DEFAULT_MAX_TOKENS=8192（输出），DEFAULT_CONTEXT_LENGTH=200000（输入）
- getCompressionConfig() 现在使用 contextLength 作为 maxContextSize
- 新增方法：getContextLength(), setContextLength(), getProviderContextLength(), setProviderContextLength()
- 添加迁移逻辑：自动为旧配置添加 contextLength 字段

### 3. 后端集成
- 修改 electron/agent/AgentRuntime.ts
- 初始化时创建 ContextCompressor 实例
- runLoop() 中在每次请求前检查是否需要压缩
- updateConfig() 支持 contextLength 热更新
- 新增详细的 API 请求/响应日志

- 修改 electron/main.ts
- 新增 IPC 处理：config:get-compression, config:set-compression
- 新增 IPC 处理：config:get-context-length, config:set-context-length
- config:set-all 现在传递 contextLength 给 Agent

### 4. 前端 UI
- 修改 src/components/SettingsView.tsx
- API 设置页面新增"上下文长度"输入框（独立于 maxTokens）
- Advanced 标签页新增完整的压缩配置面板：
* 启用/禁用智能压缩开关
* 压缩触发阈值滑块（50%-95%）
* AI 摘要压缩开关及触发阈值
* 最大摘要 Token 数配置
* 截断回退策略配置
* 激进模式开关
- 实时显示压缩触发条件信息框

## 压缩策略

### 智能摘要（推荐）
1. 保留最近 10 条对话保持连贯性
2. 使用 AI 生成旧对话摘要
3. 保留重要工具结果
4. 压缩比可达 60%-80%

### 滑动窗口截断（回退策略）
1. 保留最近 N 条消息（可配置）
2. 保留最近 M 个工具结果（可配置）
3. 添加截断提示信息
4. 确保不丢失关键上下文

## 日志增强
- API 请求日志：模型、tokens、消息数、工具数
- API 响应日志：内容块、工具调用、思考过程
- 压缩前后对比：消息数、tokens、压缩比
- 压缩策略和触发原因记录

## 配置说明
- contextLength: 模型支持的输入上下文上限（如 Claude 3.5 Sonnet = 200k）
- maxTokens: 单次对话输出最大 token 数（默认 8192）
- compressionThreshold: 压缩触发阈值（默认 75%，即达到 150k tokens 时触发）
- 压缩会在对话上下文达到 contextLength * threshold% 时自动触发