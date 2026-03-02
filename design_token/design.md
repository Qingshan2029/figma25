# Figma Design Token 操作手册

## 目录
1. [快速入门](#快速入门)
2. [Figma 变量系统](#figma-变量系统)
3. [Design Token 设置](#design-token-设置)
4. [原型设计工作流](#原型设计工作流)
5. [数据库同步](#数据库同步)
6. [最佳实践](#最佳实践)
7. [常见问题](#常见问题)

---

## 快速入门

### 1.1 创建 Figma 项目
```
1. 打开 Figma (figma.com)
2. 点击 "New file" 创建新项目
3. 命名项目为 "Design System" 或相应名称
4. 邀请团队成员加入项目
```

### 1.2 导入 Design Token 库
```
1. 右侧面板找到 "Assets" 标签
2. 点击库图标 (书籍符号)
3. 选择 "Add file to library"
4. 上传预定义的 Design Token 文件
```

### 1.3 启用版本控制
```
1. 菜单 → File → Version history
2. 点击 "Enable version history"
3. 定期保存版本快照
```

---

## Figma 变量系统

### 2.1 变量类型

#### 颜色变量 (Color Variables)
```
名称规范: color/{category}/{state}
示例:
- color/primary/default     # 主色
- color/primary/hover       # 悬停状态
- color/primary/active      # 激活状态
- color/primary/disabled    # 禁用状态
- color/neutral/background  # 背景色
- color/semantic/error      # 语义色
```

**创建步骤:**
1. 右侧面板 → "Variables" 标签
2. 点击 "+" 新建变量
3. 选择 "Color" 类型
4. 输入变量名称 (遵循命名规范)
5. 选择颜色值
6. 保存变量

#### 尺寸变量 (Sizing Variables)
```
名称规范: size/{category}/{value}
示例:
- size/spacing/xs         # 4px
- size/spacing/sm         # 8px
- size/spacing/md         # 16px
- size/spacing/lg         # 24px
- size/spacing/xl         # 32px
- size/font/sm            # 12px
- size/font/md            # 14px
- size/font/lg            # 16px
```

#### 字体变量 (Typography Variables)
```
名称规范: typography/{level}/{property}
示例:
- typography/h1/size      # 32px
- typography/h1/weight    # 700
- typography/body/size    # 14px
- typography/body/weight  # 400
```

#### 自定义变量 (Custom Variables)
```
类型: STRING, NUMBER, BOOLEAN
示例:
- animation/duration/short    # 200ms
- animation/timing/easing     # cubic-bezier
- border/radius/sm           # 4px
```

### 2.2 变量集合 (Variable Collections)

**创建变量集合:**
1. Variables 面板 → "Collections"
2. 点击 "+" 创建新集合
3. 命名集合 (如 "Light Theme", "Dark Theme")
4. 添加模式 (Mode) - 用于主题切换

**示例:**
```
Collection: Themes
├── Mode: Light
│   ├── color/primary/default → #007AFF
│   ├── color/background → #FFFFFF
│   └── ...
└── Mode: Dark
    ├── color/primary/default → #0A84FF
    ├── color/background → #1C1C1E
    └── ...
```

### 2.3 应用变量

**在设计中使用变量:**
1. 选择图层或组件
2. 在属性面板 (Properties) 中选择颜色/数值字段
3. 点击变量绑定按钮 (╧ 符号)
4. 从列表选择对应变量
5. 自动同步所有应用该变量的设计元素

---

## Design Token 设置

### 3.1 组织 Design Token 结构

```
设计令牌层级:
Design System
├── Colors
│   ├── Primary
│   ├── Secondary
│   ├── Neutral
│   └── Semantic
├── Typography
│   ├── Heading
│   ├── Body
│   ├── Caption
│   └── Mono
├── Spacing
│   ├── xs (4px)
│   ├── sm (8px)
│   ├── md (16px)
│   ├── lg (24px)
│   └── xl (32px)
├── Sizing
│   ├── Icon
│   ├── Button
│   └── Component
├── Border
│   ├── Radius
│   └── Width
└── Shadow
    ├── sm
    ├── md
    └── lg
```

### 3.2 设置 Token 库

**步骤:**
1. 创建主 Design System 文件
2. 定义所有基础 Token
3. 发布为 Shared Library
4. 在其他文件中链接库
5. 使用 "Components" 创建可重用组件库

### 3.3 导出 Token 配置

**导出为 JSON (用于开发):**
```
1. Plugins → "Tokens Studio for Figma"
2. 或使用 Figma REST API
3. 导出格式示例:

{
  "Color": {
    "Primary": {
      "Default": {
        "value": "#007AFF",
        "type": "color"
      }
    }
  },
  "Spacing": {
    "xs": {
      "value": "4",
      "type": "sizing"
    }
  }
}
```

---

## 原型设计工作流

### 4.1 原型基础设置

**步骤:**
1. 进入 "Prototype" 标签
2. 选择交互元素 (按钮、链接等)
3. 右侧点击 "+" 添加交互
4. 配置:
   - **Trigger** (触发方式): Click, Hover, Press, Drag 等
   - **Action** (动作): Navigate to Frame, Open overlay, Close overlay 等
   - **Animation** (动画): Instant, Dissolve, Slide 等
   - **Easing** (缓动): Ease in/out

### 4.2 常见交互模式

#### 4.2.1 页面导航
```
Trigger: On Click
Action: Navigate to [目标页面]
Animation: Slide right
```

#### 4.2.2 模态框/对话框
```
Trigger: On Click
Action: Open overlay [组件]
Animation: Fade
Background: 半透明遮罩
```

#### 4.2.3 组件状态切换
```
Trigger: On Click
Action: Change to variant [状态]
Animation: Instant
```

#### 4.2.4 条件流程
```
示例: 登录成功/失败
Trigger: On Click
Action: If [条件] Navigate to [Frame1]
Else Navigate to [Frame2]
```

### 4.3 使用变量驱动原型

**动态内容示例:**
1. 创建 STRING 变量 (如: `user_name`)
2. 在文本层绑定变量
3. 使用交互修改变量值
4. 文本自动更新

**步骤:**
```
1. Text 层 → 点击变量绑定按钮
2. 选择或创建 STRING 变量
3. 在交互中选择 "Change variable" 修改值
4. 预览时变量值动态变化
```

### 4.4 高级原型功能

#### 使用 Code Connect
```
连接 Figma 和代码:
1. 安装 VS Code 扩展 "Figma to Code"
2. 在代码中使用 figma.connect() 映射组件
3. 开发者可直接在 Figma 看到代码实现
```

#### 制作交互演示
```
1. 创建多个页面表示不同流程
2. 链接页面形成用户旅程
3. 使用 "Share" 生成可交互的预览链接
4. 团队成员可测试原型交互
```

---

## 数据库同步

### 5.1 同步架构

```
┌─────────────┐
│   Figma     │
│ Design      │
│ Tokens      │
└──────┬──────┘
       │ API/Export
       ↓
┌─────────────────────┐
│  Token Pipeline     │
│ (Transform & Map)   │
└──────┬──────────────┘
       │
       ↓
┌─────────────────────────────────────┐
│     Database (PostgreSQL/MongoDB)   │
│  - tokens table                     │
│  - token_versions table             │
│  - component_mapping table          │
└─────────────────────────────────────┘
```

### 5.2 数据库表设计

```sql
-- Tokens 表
CREATE TABLE design_tokens (
    id UUID PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    category VARCHAR(100),
    type VARCHAR(50), -- color, sizing, typography, etc.
    value VARCHAR(500),
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    figma_id VARCHAR(255) UNIQUE,
    status VARCHAR(50) -- active, deprecated, archived
);

-- Token 版本历史
CREATE TABLE token_versions (
    id UUID PRIMARY KEY,
    token_id UUID REFERENCES design_tokens(id),
    version INT,
    value_before VARCHAR(500),
    value_after VARCHAR(500),
    changed_by VARCHAR(255),
    changed_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 组件映射表
CREATE TABLE component_mapping (
    id UUID PRIMARY KEY,
    component_name VARCHAR(255),
    component_path VARCHAR(500),
    figma_file_id VARCHAR(255),
    figma_component_id VARCHAR(255),
    token_ids TEXT[] -- 关联的 tokens
);

-- Token 使用统计
CREATE TABLE token_usage (
    id UUID PRIMARY KEY,
    token_id UUID REFERENCES design_tokens(id),
    component_id UUID REFERENCES component_mapping(id),
    usage_count INT DEFAULT 1,
    last_used TIMESTAMP,
    status VARCHAR(50) -- active, deprecated
);
```

### 5.3 同步实现方案

#### 方案 A: 定时同步 (Recommended)
```
1. 设置定时任务 (每小时/每天)
2. 调用 Figma API 获取变量
3. 比较数据库现有记录
4. 执行 INSERT/UPDATE/DELETE
5. 记录变更日志
6. 发送通知到团队
```

**伪代码:**
```javascript
async function syncFigmaTokens() {
    const figmaTokens = await fetchFigmaVariables(FILE_ID);
    
    for (const token of figmaTokens) {
        const existing = await db.tokens.findOne({
            figma_id: token.id
        });
        
        if (!existing) {
            // 新增
            await db.tokens.insert({
                name: token.name,
                value: token.defaultValue,
                figma_id: token.id,
                type: token.type
            });
        } else if (existing.value !== token.defaultValue) {
            // 更新
            await db.token_versions.insert({
                token_id: existing.id,
                value_before: existing.value,
                value_after: token.defaultValue
            });
            
            await db.tokens.update(existing.id, {
                value: token.defaultValue,
                updated_at: new Date()
            });
        }
    }
}
```

#### 方案 B: Webhook 实时同步
```
1. 在 Figma 设置 Webhook
2. Figma 变量变化时自动触发
3. 立即更新数据库
4. 实时通知团队
```

#### 方案 C: 导出 JSON 同步
```
1. Figma → Export as JSON
2. 验证 JSON 格式
3. 解析 Token 并入库
4. 生成变更报告
```

### 5.4 同步 API 端点

```
POST /api/tokens/sync
- 触发完整同步
- 返回变更统计

GET /api/tokens
- 获取所有 Token
- 支持过滤、搜索、分页

GET /api/tokens/:id
- 获取单个 Token 详情
- 包含版本历史

PUT /api/tokens/:id
- 更新 Token 值
- 自动记录版本

DELETE /api/tokens/:id
- 标记为已删除
- 保留历史数据

GET /api/tokens/usage/report
- 获取 Token 使用统计报告
```

### 5.5 同步验证

```
验证步骤:
1. ✓ 数据完整性检查
   - 所有必填字段是否存在
   - 值格式是否正确

2. ✓ 一致性检查
   - Figma 和数据库值是否一致
   - 版本号是否递增

3. ✓ 冲突检查
   - 是否存在冲突变更
   - 是否有孤立的 Token

4. ✓ 审计日志
   - 记录谁做了什么改变
   - 记录何时进行了同步
```

---

## 最佳实践

### 6.1 命名规范

**遵循 BEM 风格:**
```
block__element--modifier

示例:
color/button__primary--hover
size/input__padding--small
typography/heading__level-1
shadow/card__elevation--elevated
```

**分层命名:**
```
[category]/[subcategory]/[state]/[variation]

示例:
color/semantic/action/primary-default
color/semantic/feedback/error-hover
border/radius/component/button-small
```

### 6.2 版本管理

```
✓ 遵循语义化版本 (Semantic Versioning)
  - 主版本号: 破坏性变更 (如删除 Token)
  - 次版本号: 新增功能 (新增 Token)
  - 补丁版本号: 修复 (修改 Token 值)

✓ 为每个变更编写变更日志 (CHANGELOG)
  - 记录变更内容
  - 标注影响范围
  - 提供迁移指南
```

### 6.3 团队协作

```
✓ 建立 Token 治理流程
  1. 提议新 Token (JIRA/Notion)
  2. 设计评审
  3. 开发评审
  4. 合并至主 library
  5. 通知团队

✓ 权限管理
  - Design Lead: 编辑权限
  - Designer: 编辑权限
  - Developer: 只读权限

✓ 文档维护
  - Token 变更日志
  - 使用指南
  - 常见问题
```

### 6.4 代码生成

**推荐工具:**
- Tokens Studio for Figma
- Style Dictionary
- Tailwind Figma Plugin
- Pricetag

**自动生成代码:**
```
Figma Design Tokens
       ↓
    导出 JSON
       ↓
   Style Dictionary (转换)
       ↓
  ├─ CSS Variables
  ├─ SCSS Variables
  ├─ JavaScript Objects
  ├─ TypeScript Types
  └─ Android/iOS Resources
```

---

## 常见问题

### Q1: 如何在 Figma 中创建多主题?
```
A: 使用 Variable Collections 和 Modes
   1. 创建 "Themes" 集合
   2. 添加 "Light" 和 "Dark" 两个 Mode
   3. 为相同变量在不同 Mode 下设置不同值
   4. 设计中绑定变量后，切换 Mode 即可切换主题
```

### Q2: 如何同步开发代码和设计系统?
```
A: 使用 Figma Tokens API 或导出
   1. 定期导出 Token 为 JSON
   2. 使用 Style Dictionary 转换为代码
   3. 提交至 Git 仓库
   4. 在构建流程中自动生成 CSS/JS

   或使用 Tokens Studio:
   - 同步至 GitHub
   - 自动创建 PR
   - 持续集成验证
```

### Q3: 如何管理已弃用的 Token?
```
A: 建立弃用流程
   1. 创建 "deprecated" 标签
   2. 在 Token 中添加弃用说明
   3. 推荐替代 Token
   4. 设置弃用截止日期
   5. 定期审查使用情况
   6. 最后才完全删除
```

### Q4: 如何处理 Token 冲突?
```
A: 版本控制和合并策略
   1. 使用 Git 追踪 Token 变更
   2. 创建功能分支进行修改
   3. Pull Request 评审
   4. 冲突时手动解决
   5. 合并后通知所有使用者
```

### Q5: 如何优化 Token 性能?
```
A: 性能优化建议
   1. ✓ 避免过度嵌套变量引用
   2. ✓ 定期清理未使用的 Token
   3. ✓ 使用 CSS 变量缓存
   4. ✓ 压缩生成的代码
   5. ✓ 按需加载主题
```

### Q6: 如何在移动应用中使用?
```
A: 移动端 Token 集成
   - iOS: 使用 SwiftUI tokens
   - Android: 使用 Material Design tokens
   - React Native: 使用 JavaScript 对象
   
   步骤:
   1. 导出 Token 为移动端格式
   2. 在应用中导入 Token 文件
   3. 使用 Token 替代硬编码的值
   4. 支持运行时主题切换
```

---

## 快速检查清单

使用此清单确保 Design Token 系统完整:

- [ ] **设计阶段**
  - [ ] 所有颜色已定义为 Token
  - [ ] 所有尺寸已定义为 Token
  - [ ] 所有排版已定义为 Token
  - [ ] 所有阴影已定义为 Token
  - [ ] 创建了多主题 (Light/Dark) 变量集

- [ ] **开发阶段**
  - [ ] Token 已导出为代码
  - [ ] CSS/SCSS 变量已生成
  - [ ] TypeScript 类型定义已生成
  - [ ] 代码已包含在项目中
  - [ ] 打包时已验证 Token

- [ ] **维护阶段**
  - [ ] 建立了 Token 审核流程
  - [ ] 记录了变更日志
  - [ ] 数据库已同步
  - [ ] 团队文档已更新
  - [ ] 版本号已递增

---

## 资源链接

- [Figma 官方文档](https://help.figma.com)
- [Figma Variables](https://help.figma.com/hc/en-us/articles/15145852043927-Variables)
- [Tokens Studio](https://tokens.studio/)
- [Style Dictionary](https://amzn.github.io/style-dictionary/)
- [Design Systems 101](https://www.designsystems.com/)

---

**最后更新**: 2026年3月2日
**版本**: 1.0
**维护者**: Design System Team
